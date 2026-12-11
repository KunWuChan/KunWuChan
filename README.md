# One step at a time, keep going

**Kunwu Chan (陈涛) · Linux Kernel Developer | Memory Management · RCU / SRCU · Virtualization Performance**

[中文](README_cn.md) · [Kernel commits](https://github.com/torvalds/linux/commits/master/?author=KunWuChan) · [Contact](mailto:kunwu.chan@gmail.com)

My name is Chen Tao (陈涛), courtesy name Kunwu (昆吾); I go by Kunwu Chan in the kernel community. I graduated from Harbin Institute of Technology with a degree in Computer Science and Technology . And one of the founders of [**Kernel Mastery (笑傲内核)**](https://aicoding.csdn.net/6a5df69e10ee7a33f28f90a2.html).

I have broad experience in Linux kernel performance analysis and tuning, subsystem design, and memory safety, with a focus on memory management, DAMON, swap, MGLRU, and RCU/SRCU.

Recent work covers memory hotness analysis in virtualized environments, integrating ARM SPE hardware sampling with DAMON, and SRCU synchronization performance and correctness. I'm also interested in memory efficiency for AI-cloud and virtualization workloads.

## CLK 2026 — Official Coverage
- **[KVM 的 SRCU 为什么会等这么久？从调度追踪到 Atomic SRCU 快路径](https://mp.weixin.qq.com/s/JbGMmbprA-NEdFKUN6CdjA)**
- **[开启透明大页后，DAMON 为什么报出更多热内存？从粒度偏差到细粒度观测](https://mp.weixin.qq.com/s/xfg_4DegrqJHN8kvWsJJVA)**
- **[聚焦开源生态与AI前沿：第二十一届中国Linux内核开发者大会圆满落幕](https://mp.weixin.qq.com/s/OokU2Cs3KimoqPR_Yf4L-A)**
- **[虚拟化架构分论坛议程一览，底层机制、AI 负载与内存判定有何新解？｜CLK 2026](https://mp.weixin.qq.com/s/FXH2Fkvf0qL20YTdlb7juQ)**
- [CLK 2026 recap](https://developer.aliyun.com/article/1785241) — Talk: **From KVM SRCU latency to Atomic SRCU: grace-period latency analysis and optimization**
- [CLK 2026 recap](https://developer.aliyun.com/article/1785241) — Joint talk with Lian Wang: **Granularity gaps in host-side DAMON hotness under KVM/THP, and evidence for demotion**


## LPC 2026 — Talk & ARM SPE Citations

- **Talk** — joint talk with Lian Wang: **Host-side DAMON Hotness under KVM/THP: Granularity Gaps and Evidence for Demotion** — [session page](https://lpc.events/event/20/contributions/2453/)
- **ARM SPE cited**:
  - Introduced in the LPC 2026 report *Breaking through Accessed Bit Limits of DAMON* — [PDF](https://lpc.events/event/20/contributions/2453/attachments/2032/4710/damon_extension.pdf)
  - Ravi Jonnalagadda's *Beyond Weighted Interleaving* (page 7) explicitly mentions **"Arm SPE via Kunwu's AUX backend"**, pointing to the AUX backend as a way to extend memory-hotness information through ARM SPE — [PDF](https://lpc.events/event/20/contributions/2453/attachments/2032/4915/beyond-weighted-interleaving.pdf#page=7)

## Contributions

### RCU / SRCU — synchronization performance & correctness

I contributed to Atomic SRCU, including the **reader-free fastpath**, atomic-context correctness fixes, and the matching tests; these patches are now in mainline. The fastpath skips grace-period handling when no reader is waiting. Supporting work covers IRQ-state preservation and test coverage through rcutorture, KCSAN, and lockdep.

[commit 1](https://github.com/torvalds/linux/commit/30d89cea5fa0118e4aec52511ab8210da4c363d9) · [commit 2](https://github.com/torvalds/linux/commit/13fbbaefb0ac4e4a37e357e0083ca67e84302cd6) · [commit 3](https://github.com/torvalds/linux/commit/ddd326d8f36d6943a510e93ddf16c43037fef1c1)

My [technical analysis](https://docs.google.com/document/d/1zcfgDfvlwvuXPaiql91ydBdf89IQTEJ3A-i6-1qEWio/edit) is collected in the [reference list](https://docs.google.com/document/d/1GCdQC8SDbb54W1shjEXqGZ0Rq8a6kIeYutdSIajfpLA/edit) maintained by Paul E. McKenney.

### Memory management — from reproduction to validation

With Barry Song and Lian Wang, I worked on per-VMA locks, page-fault handling, and high-order memory allocation — building stress scenarios, running performance tests, and reviewing code. I'm a co-developer on a public RFC addressing over-reclaim of high-order memory allocations.

[RFC 1](https://lore.kernel.org/all/20260404091936.51961-1-lianux.mm@gmail.com/) · [RFC 2](https://lore.kernel.org/all/20260422021842.78495-1-baohua@kernel.org/)

### DAMON — virtualized hotness analysis

I fixed DAMON selftests and, with Lian Wang, analyzed the granularity gap in host-side memory-hotness observation under KVM/THP. This work was presented at LPC 2026 and CLK 2026.

[commit](https://github.com/torvalds/linux/commit/0185159faf9ec26a2d26b1f371f84109af9c49df) · [LPC 2026](https://lpc.events/event/20/contributions/2453/)

### DAMON — PMU / ARM SPE hardware sampling

I developed the ARM SPE backend, which feeds hardware-sampled access information into DAMON, and submitted the observability framework RFC for the hardware sampling path. The ARM SPE backend RFC is cited by both *Breaking through Accessed Bit Limits of DAMON* and *Beyond Weighted Interleaving*, and the work is also covered in the DAMON maintainer's release notes.

[RFC 1](https://lore.kernel.org/all/20260816142222.689624-1-kunwu.chan@linux.dev/) · [RFC 2](https://lore.kernel.org/all/20260818061031.827057-1-kunwu.chan@linux.dev/) · [report 1](https://lpc.events/event/20/contributions/2453/attachments/2032/4710/damon_extension.pdf) · [report 2](https://lpc.events/event/20/contributions/2453/attachments/2032/4915/beyond-weighted-interleaving.pdf#page=7) · [release notes](https://lkml.iu.edu/2608.3/12340.html)

### Robustness & security fixes

Early contributions include fixes for memory-allocation failures and null-pointer bugs, six of which later received CVE numbers across PowerPC, pstore, power management, and DMA drivers.

<details>
<summary>Six CVEs and their mainline fixes</summary>

| CVE | Fix | Mainline commit |
| --- | --- | --- |
| [CVE-2023-52675](https://www.cve.org/CVERecord?id=CVE-2023-52675) | PowerPC IMC PMU: allocation-failure check | [commit](https://github.com/torvalds/linux/commit/0a233867a39078ebb0f575e2948593bbff5826b3) |
| [CVE-2023-52607](https://www.cve.org/CVERecord?id=CVE-2023-52607) | PowerPC page-table cache: null-pointer fix | [commit](https://github.com/torvalds/linux/commit/f46c8a75263f97bda13c739ba1c90aced0d3b071) |
| [CVE-2023-52686](https://www.cve.org/CVERecord?id=CVE-2023-52686) | PowerPC PowerNV: allocation-failure check | [commit](https://github.com/torvalds/linux/commit/8649829a1dd25199bbf557b2621cedb4bf9b3050) |
| [CVE-2024-35940](https://www.cve.org/CVERecord?id=CVE-2024-35940) | pstore: allocation-failure check on log-read path | [commit](https://github.com/torvalds/linux/commit/98bc7e26e14fbb26a6abf97603d59532475e97f8) |
| [CVE-2024-35943](https://www.cve.org/CVERecord?id=CVE-2024-35943) | TI power domains: allocation-failure check on init path | [commit](https://github.com/torvalds/linux/commit/5d7f58ee08434a33340f75ac7ac5071eea9673b3) |
| [CVE-2024-26771](https://www.cve.org/CVERecord?id=CVE-2024-26771) | TI EDMA: allocation-failure check on probe path | [commit](https://github.com/torvalds/linux/commit/6e2276203ac9ff10fc76917ec9813c660f627369) |

</details>

## Talks

| Event | Topic & role |
| --- | --- |
| [CLK 2026](https://mp.weixin.qq.com/s/OokU2Cs3KimoqPR_Yf4L-A) | **聚焦开源生态与AI前沿：第二十一届中国Linux内核开发者大会圆满落幕** |
| [CLK 2026](https://mp.weixin.qq.com/s/FXH2Fkvf0qL20YTdlb7juQ) | **虚拟化架构分论坛议程一览，底层机制、AI 负载与内存判定有何新解？** |
| [LPC 2026](https://lpc.events/event/20/contributions/2453/) | Joint talk with Lian Wang: **Host-side DAMON Hotness under KVM/THP: Granularity Gaps and Evidence for Demotion** |
| [CLK 2026](https://developer.aliyun.com/article/1785241) | Talk: **From KVM SRCU latency to Atomic SRCU: grace-period latency analysis and optimization** |
| [CLK 2026](https://developer.aliyun.com/article/1785241) | Joint talk with Lian Wang: **Granularity gaps in host-side DAMON hotness under KVM/THP, and evidence for demotion** |

## Skills

C, Rust, Linux kernel debugging and performance analysis; memory management, DAMON, swap, MGLRU, RCU/SRCU, KVM; concurrency and memory-ordering analysis, perf / ARM SPE, rcutorture, KCSAN, lockdep.

## Outside of code

I enjoy hiking, cycling, and running marathons. I've done the 100 km MacLehose Trail carrying a full camping pack, and climbed Mount Siguniang's Second Peak (5,270 m). I hold the China Mountaineering Association's Primary Mountain Outdoor Instructor and Level 3 Mountain Outdoor Athlete certifications.

*One step at a time, keep going.*
