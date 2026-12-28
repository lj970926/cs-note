---
title: PCIe BAR：CPU 和 RDMA 网卡如何访问 GPU 显存
tags:
  - mlsys
  - gpu
  - pcie
  - rdma
aliases:
  - PCIe BAR
  - GPU BAR1
  - 显存映射与 RDMA 内存注册
created: 2026-12-28
---

# PCIe BAR：CPU 和 RDMA 网卡如何访问 GPU 显存

GPU 显存里有一个 32 位整数 `42`。CPU 想把它读出来，本机的网卡想把它发给另一台机器。两边都知道 CUDA 返回的 `gpu_ptr`，还缺什么？

- CPU 要有一个能解引用的**用户空间地址**。
- 网卡要知道**允许读哪段内存，以及该往哪个 PCIe 地址发读请求**。

以支持 PCIe P2P 的独立显卡和网卡为例，两条路径可以通向同一页显存。

```text
CPU 读 cpu_ptr[0] ──→ CPU 页表 ─────────┐
                                         ├─→ GPU BAR1 窗口 → 显存里的 42
网卡读 4 字节 ──────→ 网卡的地址转换表 ──┘
```

这里先看 GPU 怎么响应一个 PCIe 读请求，再看 CPU 和网卡各自怎么发出这个请求。下面的地址都是示意值，假设主机物理地址、网卡 DMA 地址和 PCIe 总线地址数值相同。实际平台还可能经过[主机桥或 IOMMU 的地址转换](https://docs.kernel.org/core-api/dma-api-howto.html)。

## 1. GPU 怎么知道这个地址归自己管？

系统枚举 PCIe 设备时，固件或操作系统会给设备分配地址范围，把起始地址写进设备配置空间的 **BAR（Base Address Register，基地址寄存器）**。大家说“BAR1 有 256 MiB”时，指的是这个寄存器描述的地址窗口有多大。

假设系统给一张 NVIDIA GPU 分配了两个窗口。

| 窗口 | PCIe 地址范围 | 大小 | 用途 |
| --- | --- | --- | --- |
| BAR0 | `0xD0000000 ~ 0xD0FFFFFF` | 16 MiB | 读写 GPU 控制寄存器 |
| BAR1 | `0xE0000000 ~ 0xEFFFFFFF` | 256 MiB | 访问映射进窗口的显存 |

CPU 往 BAR0 里某个地址写值，就能配置 GPU。CPU 从 BAR1 里某个地址读数据，就能读到驱动映射好的显存。这种用内存地址访问设备资源的方式叫 MMIO。预留 256 MiB 的地址范围不会占掉 256 MiB 主机内存。

> [!note]- 在 PCI 配置空间里看哪些寄存器？
> 普通 Endpoint 的 Type 0 配置头里，`0x10 ~ 0x24` 有 6 个 32 位 BAR 槽位。Memory BAR 低 4 位记录属性。若 BAR1 是 64 位的，它占用 `0x14` 和 `0x18` 两个槽位，所以下一个独立窗口可能直接叫 BAR3。
>
> `0x04` 处的 Command 寄存器中，bit 1（Memory Space Enable）允许设备响应内存空间访问，bit 2（Bus Master Enable）允许设备主动发起访存。网卡读显存时，网卡是请求方，GPU 是响应方。参见 [Linux pci_regs.h](https://codebrowser.dev/linux/linux/include/uapi/linux/pci_regs.h.html)。

## 2. 256 MiB 的窗口对应 24 GiB 显存里的哪一段？

可以把窗口拆成一页页来看。假设每页 4 KiB，256 MiB 就有 65536 页。驱动可以把窗口里相邻的两页映射到显存中相隔很远的地方。

先用一个数组模拟这张**页表**。数组下标是窗口内的页号，数组元素是对应显存页的起始地址。

```cpp
uint64_t page_table[65536];
page_table[0] = 0x80000000;
page_table[1] = 0xC0000000;
page_table[2] = 0x50000000;
```

假设 GPU 收到了地址为 `0xE0001008` 的 PCIe 读请求。它要去哪里取这 4 个字节？

```text
窗口内偏移 = 0xE0001008 - 0xE0000000 = 0x1008
页号       = 0x1008 / 4096 = 1
页内偏移   = 0x1008 % 4096 = 8
显存地址   = page_table[1] + 8 = 0xC0000008
```

如果驱动把第 1 页重新映射到 `0x50000000`，等新映射生效后，同一个 PCIe 地址就会读到 `0x50000008`。整个过程中 BAR1 的基地址都可以保持不变。

### 硬件怎么找到这张表？

把上面的大数组分成多张小表，再用一个数组存放各张小表的地址，这个数组就叫**页目录**。GPU 还需要知道页目录放在哪里。可以把 NVIDIA 的 **Instance Block** 理解成一块按硬件规定的格式存放配置的内存，其中一个字段就是页目录的起始地址。

以 NVIDIA Maxwell GM107 的 BAR1 虚拟地址模式为例，驱动通过 BAR0 配置一个叫 `NV_PBUS_BAR1_BLOCK` 的寄存器。

```c
#define NV_PBUS_BAR1_BLOCK 0x00001704
```

`0x1704` 是寄存器在 BAR0 内的偏移。按上面的例子，驱动写的是 `0xD0001704`。写进去的值里才包含 Instance Block 的地址编码，以及存放位置和工作模式。

```text
BAR0 + 0x1704 处的控制寄存器
    └─→ Instance Block（配置结构）
          └─→ NV_RAMIN_PAGE_DIR_BASE（页目录基址字段）
                └─→ 页目录 → 页表 → 显存页
```

可以类比 [[system-programming/x86 registers|x86 的 CR3]]。CPU 通过 CR3 找页表根，这个 GPU 示例多了一步，先找到配置结构，再从里面取页目录基址。具体布局随架构变化，见 GM107 的 [dev_bus.h](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/common/inc/swref/published/maxwell/gm107/dev_bus.h) 和 [dev_ram.h](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/common/inc/swref/published/maxwell/gm107/dev_ram.h)。

## 3. CPU 怎么读到这个整数？

[[UVA、UVM 与 GPUDirect RDMA|UVA]] 让 CPU 程序可以持有 `gpu_ptr`，但普通独立显卡上的设备内存通常没有对应的 CPU 页表映射。CPU 直接执行 `gpu_ptr[0]` 仍然可能触发访问异常。

### 谁调用 pci_iomap？

Linux 内核用 `struct pci_dev` 表示 PCI 设备，其中的 `resource[1]` 记录 BAR1 对应的主机资源范围和属性。下面是**内核驱动**可以使用的接口。

```c
void __iomem *bar1 = pci_iomap(pdev, 1, 0);  // 1 选 BAR1，0 表示映射整个窗口
if (bar1) {
    u32 value = ioread32(bar1 + 0x1008);    // 假设 GPU 侧已建立上面的映射
    pci_iounmap(pdev, bar1);
}
```

这个地址只供内核使用。用户进程想直接读显存，需要驱动支持用户态映射。用户进程可以单独建立映射，无须先拿到内核的 `bar1` 指针。参见 [Linux PCI 接口](https://docs.kernel.org/driver-api/pci/pci.html)。

### 用户态 demo：用 mmap 读写显存

在支持的 Linux x86-64 机器上，可以用 CUDA 13.3+ 把一块显存导出成 DMA-BUF 文件描述符，再用 `mmap()` 映射到当前进程。这里仅导出自己分配的 2 MiB，显式要求走 PCIe BAR1。CPU 拿到的 `cpu` 已经指向这块分配的开头，无需自己再加 BAR1 偏移。

```text
CUDA 写入 41 → CPU 通过 cpu[0] 读到 41，写入 42 → CUDA 从原 GPU 地址读回 42
```

最后一次 `cuMemcpyDtoH` 只用于校验。CPU 通过 `cpu[0]` 读写时没有调用它。GPU 侧先同步，CPU 写完后处理 x86 写合并映射的顺序问题。这里没有让 GPU kernel 和 CPU 并发修改同一位置。

> [!example]- 完整示例 bar1_mmap.cpp
> 保存为 `bar1_mmap.cpp`，使用文件开头的命令编译，再执行 `./bar1_mmap`。预期最后一行为 `CPU read = 41, CUDA readback = 42, PASS`。示例做过编译检查，未在 NVIDIA GPU 上实测。
>
> ```cpp
> // Linux x86-64, CUDA 13.3+ headers and compatible NVIDIA driver.
> // g++ -std=c++17 -O2 -I/usr/local/cuda/include bar1_mmap.cpp -lcuda -o bar1_mmap
> #include <cuda.h>
> #include <sys/mman.h>
> #include <unistd.h>
> #include <emmintrin.h>
> #include <cstdint>
> #include <cstdio>
>
> #if CUDA_VERSION < 13030
> #error "This example needs CUDA 13.3+ headers."
> #endif
>
> // 出错时也按映射、文件描述符、显存、上下文的顺序释放资源。
> struct Demo {
>     CUcontext ctx = nullptr;
>     CUdeviceptr gpu = 0;
>     int fd = -1;
>     void *mapping = MAP_FAILED;
>     size_t bytes = 0;
>     ~Demo() {
>         if (mapping != MAP_FAILED) munmap(mapping, bytes);
>         if (fd >= 0) close(fd);
>         if (gpu) cuMemFree(gpu);
>         if (ctx) cuCtxDestroy(ctx);
>     }
> };
>
> #define CHECK(call) do {                                     \
>     CUresult rc = (call);                                    \
>     if (rc != CUDA_SUCCESS) {                                \
>         const char *msg = nullptr;                           \
>         cuGetErrorString(rc, &msg);                          \
>         std::fprintf(stderr, "%s: %s (%d)\n", #call,         \
>                      msg ? msg : "CUDA error", int(rc));     \
>         return 1;                                            \
>     }                                                        \
> } while (0)
>
> int main() {
>     Demo d;
>     CHECK(cuInit(0));
>     int version = 0;
>     CHECK(cuDriverGetVersion(&version));
>     if (version < 13030) {
>         std::fprintf(stderr, "Need driver support for CUDA 13.3+, got %d\n", version);
>         return 1;
>     }
>     CUdevice dev;
>     CHECK(cuDeviceGet(&dev, 0));
>     int can_export = 0, can_mmap = 0;
>     CHECK(cuDeviceGetAttribute(&can_export, CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED, dev));
>     CHECK(cuDeviceGetAttribute(&can_mmap, CU_DEVICE_ATTRIBUTE_DMA_BUF_MMAP_SUPPORTED, dev));
>     if (!can_export || !can_mmap) {
>         std::fprintf(stderr, "GPU 0: DMA-BUF export=%d, mmap=%d. Both required.\n",
>                      can_export, can_mmap);
>         return 1;
>     }
>     CHECK(cuCtxCreate(&d.ctx, nullptr, 0, dev));
>
>     // 1. 在显存里放一个 32 位整数。导出的地址和长度须按主机页对齐。
>     long page = sysconf(_SC_PAGESIZE);
>     if (page <= 0) return 1;
>     d.bytes = 2 * 1024 * 1024;
>     CHECK(cuMemAlloc(&d.gpu, d.bytes));
>     if (d.gpu % page || d.bytes % page) {
>         std::fprintf(stderr, "GPU allocation is not host-page aligned\n");
>         return 1;
>     }
>     CHECK(cuMemsetD32(d.gpu, 41, 1));
>     CHECK(cuCtxSynchronize());
>
>     // 2. 只导出这块显存。显式要求走 PCIe BAR1，不支持时返回错误。
>     CHECK(cuMemGetHandleForAddressRange(&d.fd, d.gpu, d.bytes,
>         CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE));
>
>     // 3. 用户进程自己调用 mmap，拿到 CPU 可以解引用的地址。
>     d.mapping = mmap(nullptr, d.bytes, PROT_READ | PROT_WRITE, MAP_SHARED, d.fd, 0);
>     if (d.mapping == MAP_FAILED) {
>         std::perror("mmap");
>         return 1;
>     }
>     std::printf("GPU VA = 0x%llx, CPU VA = %p\n",
>                 static_cast<unsigned long long>(d.gpu), d.mapping);
>     auto *cpu = static_cast<volatile uint32_t *>(d.mapping);
>     uint32_t before = cpu[0];  // CPU 直接读显存
>     cpu[0] = 42;               // CPU 直接写显存
>     _mm_mfence();              // x86 写合并映射，先完成前面的 CPU 访存
>
>     // 4. 通过原来的 GPU 地址独立读回，只用于校验。
>     uint32_t after = 0;
>     CHECK(cuMemcpyDtoH(&after, d.gpu, sizeof(after)));
>     bool ok = before == 41 && after == 42;
>     std::printf("CPU read = %u, CUDA readback = %u, %s\n",
>                 unsigned(before), unsigned(after), ok ? "PASS" : "FAIL");
>     return ok ? 0 : 1;
> }
> ```

驱动需要支持 DMA-BUF 导出和 CPU 侧的 `mmap`，两项能力可以分别查询。即使能导出，也不保证能映射给 CPU。另一种做法是通过 [GDRCopy](https://github.com/NVIDIA/gdrcopy) 的 `gdr_pin_buffer`、`gdr_map` 获取用户态映射。详见 [CUDA 13.3 的 cuMemGetHandleForAddressRange](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__MEM.html)。

## 4. 换成网卡读，谁来建立映射？

现在假设显存里已经有了 `42`，GPU 也已经完成写入。本机网卡要从这块显存取 4 字节，发给另一台机器。CPU 可以只提交发送任务，**不必先把显存映射到自己的进程，更不必把 42 读回主机内存**。

网卡需要先注册这段显存，得到 MR（Memory Region）。下面是两种可选的注册方式。片段假设已经创建保护域 `pd`，缓冲区首地址按主机页对齐，省略错误检查。最后一个参数 `0` 表示只用默认的本地读取权限。

### 路径 A：直接传 GPU 指针

在配置了 `nvidia-peermem` 和兼容 RDMA 驱动的环境里，应用可以像注册普通内存一样传入 GPU 指针。

```cpp
void* gpu_ptr = nullptr;
cudaMalloc(&gpu_ptr, size);
ibv_mr* mr = ibv_reg_mr(pd, gpu_ptr, size, 0);
```

内核中的 `nvidia-peermem` 负责协调 RDMA 和 NVIDIA 驱动。只拿到指针数值，网卡并不能自己遍历 CUDA 进程的 GPU 页表。

### 路径 B：导出 DMA-BUF，再注册

```cpp
CUdeviceptr gpu_ptr;
cuMemAlloc(&gpu_ptr, size);
int fd;
cuMemGetHandleForAddressRange(&fd, gpu_ptr, size,
    CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, 0);
ibv_mr* mr = ibv_reg_dmabuf_mr(pd, 0, size, gpu_ptr, fd, 0);
close(fd);  // 注册成功后，MR 已持有对 DMA-BUF 的引用
```

这里 `fd` 指定哪块显存，第二个参数 `0` 指定从文件开头注册。第四个参数 `gpu_ptr` 则指定网卡访问这个 MR 时使用的虚拟基址（IOVA）。为了方便，程序把它设成和 GPU 指针一样的数值。网卡仍然要查自己的地址转换表。

```text
                    ┌─→ mmap(fd)                → CPU 可用的指针
GPU 显存 → DMA-BUF ─┤
                    └─→ ibv_reg_dmabuf_mr(fd)   → 网卡可用的 MR 和 lkey
```

这两个调用可以各自独立使用。上面的网卡示例让 CUDA 选择默认映射类型，CPU demo 则显式要求 PCIe BAR1。具体选择取决于平台和拓扑。

[NVIDIA 建议](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-rdma.html)在支持时使用 DMA-BUF。[NCCL](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-dmabuf-enable) 从 2.13 起默认启用，检测到内核或驱动不支持时会禁用。[perftest](https://github.com/linux-rdma/perftest) 则可以在 `--use_cuda=0` 的基础上加 `--use_cuda_dmabuf`，单独测试这条路径。

## 5. 网卡怎么找到这 4 个字节？

以 ConnectX 网卡的 mlx5 驱动为例。注册后，程序拿到的 `ibv_mr` 里有一个 `lkey`。提交任务时带上它，网卡就可以定位并校验对应的内存区域。可以用一个简化的结构体来理解硬件保存的信息。

```cpp
struct Region {              // 示意，省略真实硬件的位域和编码
    uint64_t base;           // 这个 MR 的虚拟起始地址
    uint64_t length;         // 允许访问多长
    uint32_t pd;             // 属于哪个保护域
    uint32_t permissions;    // 允许做哪些操作
    uint64_t* dma_pages;     // 各页对应的 DMA 地址
};
```

mlx5 的 **MKey Context（MKC）** 保存基址、长度、保护域和权限等信息。在常见的 MTT（Memory Translation Table）模式下，网卡用地址转换表找到对应的 DMA 页。见 [MKC 字段定义](https://github.com/torvalds/linux/blob/master/include/linux/mlx5/mlx5_ifc.h) 和 [mlx5 的 MR 注册实现](https://codebrowser.dev/linux/linux/drivers/infiniband/hw/mlx5/mr.c.html)。

沿用第 2 节的地址。假设 MR 的第一页映射到 `0xE0000000`，网卡按 64 KiB 一页做转换。要发送的整数在 MR 内偏移 `0x1008` 处，仍在网卡的第一页里。

```text
发送请求里的地址     = MR.base + 0x1008
网卡算出的 DMA 地址  = 0xE0000000 + 0x1008 = 0xE0001008
GPU 算出的窗口偏移   = 0xE0001008 - 0xE0000000 = 0x1008
GPU 查前面的 4 KiB 表 → 第 1 页内偏移 8 → 0xC0000008 → 42
```

两边各查自己的表，页大小也可以不同。网卡发出 PCIe Memory Read，GPU 在返回包中带回这 4 字节，网卡再把数据发往对端。

## 6. 谁通知网卡开始读？

这里做一次普通的 `SEND`。假设队列对（QP）已经连好，对端已提交接收请求。选用非 inline 发送，让网卡自己去显存取数据。

```cpp
ibv_sge sge{};                        // 要发送的内存片段
sge.addr   = mr_base + 0x1008;        // mr_base 是注册时选定的虚拟基址
sge.length = 4;
sge.lkey   = mr->lkey;

ibv_send_wr wr{};                     // 一次发送请求
wr.opcode     = IBV_WR_SEND;
wr.sg_list    = &sge;
wr.num_sge    = 1;
wr.send_flags = IBV_SEND_SIGNALED;    // 请求完成通知

ibv_send_wr* bad = nullptr;
ibv_post_send(qp, &wr, &bad);
```

1. **写队列。** 用户态 mlx5 驱动把发送请求编码成 WQE（Work Queue Element），放进发送队列 SQ。WQE 的数据段里有 `addr`、`byte_count`、`lkey`。此时队列里存的是去哪里取数据的指令，整数还在显存里。
2. **通知网卡。** 驱动更新内存中的 Doorbell Record，记录队列写到了哪里。随后通过 MMIO 写网卡 BAR 中的 Doorbell 寄存器，通知网卡有新任务。可跟读 [mlx5_post_send_db()](https://github.com/linux-rdma/rdma-core/blob/master/providers/mlx5/mlx5_post_send_body.h#L130)。
3. **取数并发送。** 网卡校验 `lkey`、保护域和访问范围，按第 5 节的路径读取显存。这里 CPU 写的是**网卡的门铃**，网卡读的是 **GPU 的 BAR1**。
4. **等完成。** `ibv_post_send()` 成功表示请求已提交。程序用 `ibv_poll_cq()` 从完成队列 CQ 取回完成项 CQE，检查状态。确认所有使用这段内存的请求都已完成后，才能注销 MR、释放显存。

> [!question] 网卡读了显存，为什么操作码是 SEND？
> “读显存”说的是本机网卡取发送数据时发起的 PCIe 读。`IBV_WR_RDMA_READ` 则表示主动从**远端**注册的内存拉取数据，需要远端地址和 `rkey`。本例的 SEND 只需要本地 `lkey`，由对端提供接收缓冲区。参见 [ibv_reg_mr](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html) 和 [ibv_post_send](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)。

在这个例子里，CPU 还在生成 WQE 和写 Doorbell。[[IBGDA]] 进一步把这部分工作交给 GPU kernel。至于另一个进程怎么拿到它自己可用的 GPU 指针，见 [[CUDA IPC 与 cudaIpcGetMemHandle]]。

## 在机器上查看 BAR1

```bash
lspci -D | grep -i nvidia
lspci -vv -s 0000:01:00.0  # 换成上一步查到的 GPU 地址
nvidia-smi -q -d MEMORY
```

`lspci` 的 `Region 1` 给出 BAR1 的地址和窗口大小。支持 Resizable BAR 的设备允许系统从支持的尺寸中选择窗口大小。扩大窗口可以同时映射更多显存，显存容量和 PCIe 链路带宽保持不变。

`nvidia-smi` 中的 `FB Memory Usage` 统计显存用量，`BAR1 Memory Usage` 统计窗口映射资源的用量。若显存有剩余但注册失败，可以检查 BAR1 是否紧张。驱动会预留一部分窗口，映射也有粒度要求，数字不一定等于应用申请的字节数。见 [NVIDIA GPUDirect RDMA 文档](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html#displaying-gpu-bar-space)。
