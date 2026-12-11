# 日拱一卒 久久为功

**陈涛 Kunwu Chan · Linux 内核开发者｜内存管理 · RCU / SRCU · 虚拟化性能**

[English](README.md) · [Kernel 主线提交](https://github.com/torvalds/linux/commits/master/?author=KunWuChan) · [联系我](mailto:kunwu.chan@gmail.com)

陈涛，字昆吾，社区名 Kunwu Chan。毕业于**哈尔滨工业大学计算机科学与技术专业**，[**“笑傲内核”发起人之一**](https://aicoding.csdn.net/6a5df69e10ee7a33f28f90a2.html)。

拥有丰富的Linux 内核性能分析与调优、子系统设计及内存安全相关经验，方向覆盖**内存管理、DAMON、swap、MGLRU 和 RCU/SRCU**。

近期工作包括虚拟化环境中的内存热度分析、ARM SPE 硬件采样与 DAMON 集成，以及 SRCU 同步性能与正确性改进；同时关注 AI 云和虚拟化场景下的内存效率问题。

## CLK 2026 官方报道
- **[KVM 的 SRCU 为什么会等这么久？从调度追踪到 Atomic SRCU 快路径](https://mp.weixin.qq.com/s/JbGMmbprA-NEdFKUN6CdjA)**
- **[开启透明大页后，DAMON 为什么报出更多热内存？从粒度偏差到细粒度观测](https://mp.weixin.qq.com/s/xfg_4DegrqJHN8kvWsJJVA)**
- **[聚焦开源生态与AI前沿：第二十一届中国Linux内核开发者大会圆满落幕](https://mp.weixin.qq.com/s/OokU2Cs3KimoqPR_Yf4L-A)**
- **[虚拟化架构分论坛议程一览，底层机制、AI 负载与内存判定有何新解？｜CLK 2026](https://mp.weixin.qq.com/s/FXH2Fkvf0qL20YTdlb7juQ)**
- [CLK 2026 · 虚拟化架构分论坛](https://developer.aliyun.com/article/1785241) | 演讲：**从 KVM SRCU 延迟到 Atomic SRCU：Grace Period 延迟分析与性能优化**
- [CLK 2026 · 虚拟化架构分论坛](https://developer.aliyun.com/article/1785241) | 与王炼联合报告：**KVM/THP 场景下 Host-side DAMON 热度判定的粒度偏差与 Demotion 依据** 

## LPC 2026：演讲与 ARM SPE 引用

- **演讲主题**：与王炼联合报告 **Host-side DAMON Hotness under KVM/THP: Granularity Gaps and Evidence for Demotion** — [LPC 2026 议题页](https://lpc.events/event/20/contributions/2453/)
- **ARM SPE 被引用**：
  - 被 LPC 2026 的《Breaking through Accessed Bit Limits of DAMON》报告介绍 — [报告 PDF](https://lpc.events/event/20/contributions/2453/attachments/2032/4710/damon_extension.pdf)
  - Ravi Jonnalagadda 在《Beyond Weighted Interleaving》报告第 7 页明确提及 **“Arm SPE via Kunwu's AUX backend”**，将Kunwu的 AUX backend 列为通过 ARM SPE 扩展内存热度信息来源的技术路径 — [报告 PDF](https://lpc.events/event/20/contributions/2453/attachments/2032/4915/beyond-weighted-interleaving.pdf#page=7)
    
## 代表贡献

### RCU / SRCU：同步性能与正确性

参与 Atomic SRCU 的实现完善，完成**无读者快路径（reader-free fastpath）**、原子上下文正确性修复及配套测试，相关补丁已进入 Linux 主线。无读者快路径减少了无需等待读者时的宽限期处理；配套工作包括 IRQ 状态保持，以及 rcutorture、KCSAN 和 lockdep 测试覆盖。

[提交 1](https://github.com/torvalds/linux/commit/30d89cea5fa0118e4aec52511ab8210da4c363d9) · [提交 2](https://github.com/torvalds/linux/commit/13fbbaefb0ac4e4a37e357e0083ca67e84302cd6) · [提交 3](https://github.com/torvalds/linux/commit/ddd326d8f36d6943a510e93ddf16c43037fef1c1)

我的技术分析 [Atomic SRCU 技术分析](https://docs.google.com/document/d/1zcfgDfvlwvuXPaiql91ydBdf89IQTEJ3A-i6-1qEWio/edit) 被收录到 Paul E. McKenney 维护的 [资料集](https://docs.google.com/document/d/1GCdQC8SDbb54W1shjEXqGZ0Rq8a6kIeYutdSIajfpLA/edit) 中。

### 内存管理：从负载复现到方案验证

与 Barry Song（宋宝华）、Lian Wang（王炼）合作开展 **per-VMA lock、缺页处理及高阶内存分配**研究，参与压力场景构造、性能测试和代码评审。在针对高阶内存分配过度回收问题的公开 RFC 中，作为共同开发者署名。

[RFC 1](https://lore.kernel.org/all/20260404091936.51961-1-lianux.mm@gmail.com/) · [RFC 2](https://lore.kernel.org/all/20260422021842.78495-1-baohua@kernel.org/)

### DAMON：虚拟化热度分析

参与 DAMON 自测试修复，并与王炼共同分析 KVM/THP 场景下宿主机内存热度观测的粒度偏差，相关研究在 LPC 2026 和 CLK 2026 分享。

[提交](https://github.com/torvalds/linux/commit/0185159faf9ec26a2d26b1f371f84109af9c49df) · [LPC 2026](https://lpc.events/event/20/contributions/2453/)

### DAMON PMU硬件采样支持
开发的 **ARM SPE**，将硬件采样得到的访问信息接入 DAMON，并提交硬件采样路径的可观测性框架 RFC。ARM SPE 后端 RFC 被 LPC 2026 的《Breaking through Accessed Bit Limits of DAMON》和《Beyond Weighted Interleaving》两个报告引用，相关工作也被 DAMON 维护者的发布简报介绍。

[RFC 1](https://lore.kernel.org/all/20260816142222.689624-1-kunwu.chan@linux.dev/) · 
[RFC 2](https://lore.kernel.org/all/20260818061031.827057-1-kunwu.chan@linux.dev/) · 
[报告1 PDF](https://lpc.events/event/20/contributions/2453/attachments/2032/4710/damon_extension.pdf) · 
[报告2 PDF](https://lpc.events/event/20/contributions/2453/attachments/2032/4915/beyond-weighted-interleaving.pdf#page=7)
[LKML 简报](https://lkml.iu.edu/2608.3/12340.html)

### 内核健壮性与安全修复

早期贡献包括内存分配失败和空指针问题修复，其中 **6 项缺陷随后获得 CVE 编号**，涉及 PowerPC、pstore、电源管理和 DMA 驱动。

<details>
<summary>查看 6 项 CVE 及对应的主线修复</summary>

| CVE | 修复内容 | 主线提交 |
| --- | --- | --- |
| [CVE-2023-52675](https://www.cve.org/CVERecord?id=CVE-2023-52675) | PowerPC IMC PMU：分配失败检查 | [提交](https://github.com/torvalds/linux/commit/0a233867a39078ebb0f575e2948593bbff5826b3) |
| [CVE-2023-52607](https://www.cve.org/CVERecord?id=CVE-2023-52607) | PowerPC 页表缓存：空指针修复 | [提交](https://github.com/torvalds/linux/commit/f46c8a75263f97bda13c739ba1c90aced0d3b071) |
| [CVE-2023-52686](https://www.cve.org/CVERecord?id=CVE-2023-52686) | PowerPC PowerNV：分配失败检查 | [提交](https://github.com/torvalds/linux/commit/8649829a1dd25199bbf557b2621cedb4bf9b3050) |
| [CVE-2024-35940](https://www.cve.org/CVERecord?id=CVE-2024-35940) | pstore：日志读取路径分配失败检查 | [提交](https://github.com/torvalds/linux/commit/98bc7e26e14fbb26a6abf97603d59532475e97f8) |
| [CVE-2024-35943](https://www.cve.org/CVERecord?id=CVE-2024-35943) | TI 电源域：初始化路径分配失败检查 | [提交](https://github.com/torvalds/linux/commit/5d7f58ee08434a33340f75ac7ac5071eea9673b3) |
| [CVE-2024-26771](https://www.cve.org/CVERecord?id=CVE-2024-26771) | TI EDMA：设备探测路径分配失败检查 | [提交](https://github.com/torvalds/linux/commit/6e2276203ac9ff10fc76917ec9813c660f627369) |

</details>

## 会议分享

| 会议 | 主题与角色 |
| --- | --- |
| [CLK 2026 官方报道](https://mp.weixin.qq.com/s/OokU2Cs3KimoqPR_Yf4L-A) | **聚焦开源生态与AI前沿：第二十一届中国Linux内核开发者大会圆满落幕** |
| [CLK 2026 虚拟化架构分论坛](https://mp.weixin.qq.com/s/FXH2Fkvf0qL20YTdlb7juQ) | **虚拟化架构分论坛议程一览，底层机制、AI 负载与内存判定有何新解？** |
| [LPC 2026](https://lpc.events/event/20/contributions/2453/) | 与王炼联合报告 **Host-side DAMON Hotness under KVM/THP: Granularity Gaps and Evidence for Demotion** |
| [CLK 2026](https://developer.aliyun.com/article/1785241) | 演讲：**从 KVM SRCU 延迟到 Atomic SRCU：Grace Period 延迟分析与性能优化** |
| [CLK 2026](https://developer.aliyun.com/article/1785241) | 与王炼联合报告：**KVM/THP 场景下 Host-side DAMON 热度判定的粒度偏差与 Demotion 依据** |

## 技术与工具

C、Rust、Linux 内核调试与性能分析；内存管理、DAMON、swap、MGLRU、RCU/SRCU、KVM；并发与内存序分析、perf / ARM SPE、rcutorture、KCSAN、lockdep。

## 代码之外

喜欢徒步、骑行、马拉松。完成过麦理浩径 100 公里重装徒步，登顶过四姑娘山二峰（5,270 米），持有中国登山协会初级山地户外指导员、三级山地户外运动员资质。

*日拱一卒，久久为功。*
