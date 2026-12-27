---
title: CUDA IPC 与 cudaIpcGetMemHandle
tags:
  - mlsys
  - cuda
  - gpu
  - nvshmem
aliases:
  - cudaIpcGetMemHandle
  - cudaIpcOpenMemHandle
  - CUDA IPC
created: 2026-12-27
updated: 2026-12-27
---

# CUDA IPC 与 cudaIpcGetMemHandle

假设单机两卡，每个 rank 一个进程。Rank 0 在 GPU 0 上用 `cudaMalloc` 分配了一块显存，Rank 1 怎么往里面写数据？

**Rank 0 用 `cudaIpcGetMemHandle` 导出句柄，Rank 1 收到句柄后用 `cudaIpcOpenMemHandle` 得到自己能用的设备指针。** 两个进程看到的地址可以不同，指向的却是 GPU 0 上的同一块物理显存。

```text
Rank 0 / GPU 0                         Rank 1 / GPU 1
cudaMalloc → ptr0
               │
     cudaIpcGetMemHandle
               └── handle ──进程间传递──→ cudaIpcOpenMemHandle
                                                │
             ptr0                            peer_ptr
               │                                │
               └──→ [ GPU 0 上的同一块显存 ] ←───┘
```

## 为什么不能直接把 ptr0 发过去？

[[UVA、UVM 与 GPUDirect RDMA|UVA]] 统一了同一进程内 CPU、GPU 的虚拟编址。把 `ptr0` 的数值发给另一个进程，接收方的地址空间里并不会自动建立对应的映射。

```cpp
cudaError_t cudaIpcGetMemHandle(cudaIpcMemHandle_t* handle, void* devPtr);
```

- `devPtr` 是输入，传入 `cudaMalloc` 返回的分配首地址。要共享其中一段时，导出基址，另传偏移量和长度。
- `handle` 是输出参数，CUDA 把句柄写入调用方提供的存储。句柄可以按字节传递，不能当设备指针解引用。

CUDA IPC（Inter-Process Communication）解决同一台机器上不同进程之间的显存共享。跨 GPU 直接访问还需要设备支持相应方向的 P2P，可以用 `cudaDeviceCanAccessPeer` 查询。实际传输可能走 NVLink 或 PCIe。

## 跟读 NVSHMEM-Tutorial

### 1. Rank 0 导出整块分配

在 [Buffer 构造函数](https://github.com/KuangjuX/NVSHMEM-Tutorial/blob/e6c64f4f148ccb20ae5ec428420ef25ba4788715/csrc/buffer.cu#L45-L71) 里，每个 rank 都分配自己的通信缓冲区，然后导出句柄。下文省略错误检查。

```cpp
cudaIpcGetMemHandle(&ipc_handles_[nvl_rank_], buffer_ptrs_[nvl_rank_]);
```

```text
分配首地址
↓
| 通信区 num_nvl_bytes_ | barrier 信号区 | 缓冲区指针表 | 信号指针表 |
```

例如 `num_nvl_bytes = 128 * 1024 * 1024` 表示每个 rank 预留 128 MiB 通信区。后面的信号和指针表额外占用显存，和通信区在同一次分配里。只需导出一次，其他 rank 就能从映射基址加偏移找到信号区。

### 2. Python 交换句柄

[buffer.py](https://github.com/KuangjuX/NVSHMEM-Tutorial/blob/e6c64f4f148ccb20ae5ec428420ef25ba4788715/nvshmem_tutorial/buffer.py#L39-L42) 通过 PyTorch 收集各 rank 的句柄。

```python
ipc_handles = [None] * self.group_size
local_ipc_handle = self.runtime.get_local_ipc_handle()
dist.all_gather_object(ipc_handles, local_ipc_handle, group)
```

这里交换的是句柄的字节内容。即使通信区有 128 MiB，这一步也不会把 128 MiB 显存内容发给其他 rank。

### 3. cudaIpcOpenMemHandle 如何让 Rank 1 访问 Rank 0 的显存？

[Buffer::sync](https://github.com/KuangjuX/NVSHMEM-Tutorial/blob/e6c64f4f148ccb20ae5ec428420ef25ba4788715/csrc/buffer.cu#L85-L119) 遍历同一 NVL 组内的其他 rank。以 Rank 1 打开 Rank 0 的句柄为例，下面的组内下标 `i = 0`。

```cpp
CUDA_CHECK(cudaIpcOpenMemHandle(&buffer_ptrs_[i], ipc_handles_[i],
                                cudaIpcMemLazyEnablePeerAccess));
```

**调用成功后，Rank 1 可以把 `buffer_ptrs_[0]` 传给自己的 CUDA kernel，读写 GPU 0 上的那块显存。** 这次调用只建立映射，显存仍在 GPU 0 上。

| 形参 | 项目中的实参 | 作用 |
|---|---|---|
| `void** devPtr` | `&buffer_ptrs_[i]` | 输出位置，CUDA 把当前进程可用的设备指针写入这里 |
| `cudaIpcMemHandle_t handle` | `ipc_handles_[i]` | 输入，Rank 0 导出并经 Python 传来的句柄 |
| `unsigned int flags` | `cudaIpcMemLazyEnablePeerAccess` | 允许 CUDA 在跨卡映射需要时尝试启用 P2P 访问 |

#### 为什么第一个参数要取地址？

`cudaIpcOpenMemHandle` 的返回值是 `cudaError_t`，由 `CUDA_CHECK` 检查。设备指针通过第一个参数写回。把 [buffer.cuh 中的指针数组](https://github.com/KuangjuX/NVSHMEM-Tutorial/blob/e6c64f4f148ccb20ae5ec428420ef25ba4788715/csrc/buffer.cuh#L95-L103) 拆开看就很清楚了。

```cpp
void* buffer_ptrs_[NUM_MAX_NVL_PEERS];  // 主机端的数组，每个槽位放一个设备指针
// buffer_ptrs_[0]   类型为 void*，成功后指向映射的显存
// &buffer_ptrs_[0]  类型为 void**，指向要写入的槽位
```

例如，下面两个虚拟地址都指向 GPU 0 上同一块显存的起点。地址仅作示意，CUDA 不保证两个进程拿到相同的地址。

```text
Rank 0 的 buffer_ptrs_[0] = 0x10000000（cudaMalloc）           ──┐
                                                               ├──→ GPU 0 显存
Rank 1 的 buffer_ptrs_[0] = 0x30000000（cudaIpcOpenMemHandle） ──┘
```

接下来 `Buffer::sync` 把主机端的指针表复制到本卡的 `buffer_ptrs_gpu_`，方便 kernel 查表。这里复制的只有地址，张量内容还留在原处。

#### Lazy 会指定走 NVLink 吗？

不会。`Lazy` 指按需启用 peer access。同卡跨进程共享显存无需跨卡 P2P。跨卡时，可以用 `cudaDeviceCanAccessPeer(&can_access, 1, 0)` 查询 **GPU 1 能否直接访问 GPU 0**，参数顺序是访问方在前、显存所属方在后。支持 P2P 时，硬件路径可能是 NVLink，也可能是 PCIe。这个标志无法让本身不支持 P2P 的设备对获得该能力。

#### 为什么能用同一个句柄找到 barrier 信号区？

通信区和信号区位于同一次分配中。Rank 1 拿到映射基址后，按字节跳过通信区，就能定位到 GPU 0 的信号区。

```cpp
barrier_signal_ptrs_[i] = reinterpret_cast<int*>(
    static_cast<uint8_t*>(buffer_ptrs_[i]) + num_nvl_bytes_);
```

先转成 `uint8_t*`，指针每加 1 就前进 1 字节。例如，通信区为 128 MiB 时，Rank 1 算出的信号区首地址是 `0x30000000 + 0x08000000 = 0x38000000`。这里使用本地的 `num_nvl_bytes_` 计算对端偏移，因此组内各 rank 必须约定相同的通信区大小和布局。

### 4. 哪一步真正传输了张量？

看 [Buffer::intranode_send](https://github.com/KuangjuX/NVSHMEM-Tutorial/blob/e6c64f4f148ccb20ae5ec428420ef25ba4788715/csrc/intranode.cu#L9-L20)。Rank 1 向 Rank 0 发送张量时，下面的 `rank` 等于 0。

```cpp
cudaMemcpy(buffer_ptrs_[rank], tensor.data_ptr(), tensor.nbytes(),
           cudaMemcpyDeviceToDevice);
```

源地址是 GPU 1 上的张量，目标地址是 Rank 1 通过 IPC 映射到的 GPU 0 缓冲区。**建立映射时没有复制张量，这次调用才搬运了 `tensor.nbytes()` 字节。**

## 同步和释放

> [!warning] 能访问显存，不代表数据已经写完
> 读写双方还要约定完成信号。项目的 [barrier kernel](https://github.com/KuangjuX/NVSHMEM-Tutorial/blob/e6c64f4f148ccb20ae5ec428420ef25ba4788715/csrc/sync.cuh#L36-L69) 就通过映射后的信号指针，用系统范围的原子操作协调各 GPU。

1. 等待使用这块显存的 GPU 工作完成。
2. 导入方每成功打开一次，就要对应关闭一次。本例中 Rank 1 调用 `cudaIpcCloseMemHandle(buffer_ptrs_[0])`，传入映射基址。不要把句柄、偏移后的信号区指针传给它，也不要对导入的指针调用 `cudaFree`。
3. 导出方确认所有导入方都关闭了映射，再调用 `cudaFree(ptr0)`。提前释放会导致未定义行为。

参考 [NVIDIA CUDA Runtime API · Device Management](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__DEVICE.html) 中的 `cudaIpcGetMemHandle`、`cudaIpcOpenMemHandle` 和 `cudaIpcCloseMemHandle`。
