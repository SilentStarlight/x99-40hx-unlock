# 寨板 X99 解锁工具 —— CMP 40HX 算力满血 + PCIe Gen2 x16

> 面向 **X99 寨板（C612 / C610 系列 PCH，非消费级 X99）** 上 NVIDIA CMP 40HX 矿卡的解锁方案：
> **算力解锁**（FP16 ~1.06 T → ~67.7 T）+ **PCIe Gen2 x16 提速**，开机自动生效、免 U 盘、免联网、不碰反作弊。

---

## 这是什么

CMP 40HX 是矿卡：出厂被人为压了算力（寄存器 SS0 锁住），PCIe 链路压到 Gen1。在 **X99 寨板**上，常见的
OnlyEFI 解锁固件会卡在 **SEC2 起核**这一步，**算力解不开**。本工具换用了另一条路线——用
**nv-uefi-unlocker 的解锁 EFI**（small-WPR 机制）来完成算力解锁，再配合 **40HX Oneclick** 久经测试的
「写 ESP + NVRAM 启动项 + Gen2 开机任务」框架，把两件事打包成**双击即装**的一键工具。

一句话：**算力解锁用 nv-uefi-unlocker，Gen2 与装机框架用 40HX Oneclick，两者各取所长。**

---

## 上游项目与致谢

本项目不是从零写的，它建立在下面两个开源项目之上：

| 项目 | 作用 | 许可 |
|---|---|---|
| [**40HX Oneclick**](https://github.com/nie2100/40hx-unlock-recovery)（`nie2100/40hx-unlock-recovery`） | 完整的装机框架：写 ESP、NVRAM 启动项、PCIe Gen2 开机任务、状态自检 / 一键卸载 / 一键诊断 | 自写部分保留所有权利 + 上游 MIT，详见其仓库 |
| [**nv-uefi-unlocker**](https://github.com/physicsdolphin/nv-uefi-unlocker)（`physicsdolphin/nv-uefi-unlocker`） | 算力解锁的 EFI 固件（small-WPR 机制）—— **X99 寨板上唯一能解开算力的实现** | GPL-2.0 |

> 组合方式与各组件来源的逐项说明，见本仓库 `THIRD_PARTY.md` 与 `LICENSE`。

**为什么 X99 寨板要换 nv-uefi-unlocker**：在 C612/C610 PCH 平台上，OnlyEFI 方案的 SEC2 起核会失败，
导致算力解锁的固件阶段跑不起来。nv-uefi-unlocker 的 small-WPR 机制绕开了这一点，实测 FP16 张量吞吐
从约 1.06 T 回到约 67.7 T，同时 PCIe Gen2 x16 也一并落地。

---

## 这个包做两件事

1. **解锁算力**（SS0 = 0x88888888）—— 由 nv-uefi-unlocker 的解锁 EFI 在**开机固件阶段**（进 Windows 之前）完成，
   FP32 从约 1.9 TFLOPs 回到约 8.35 TFLOPs，FP16 张量约 67.7 T。
2. **把 PCIe 拉到 Gen2 x16**（双向量测带宽约 6 GB/s，Gen1 只有约 3.4 GB/s）—— 由 40HX Oneclick 的 Windows 侧工具完成。

两件事**每次开机自动保持**：开机时固件写寄存器解锁算力，进 Windows 后开机任务重训链路到 Gen2。

> 说明：工具包脚本里还保留了 ReBAR（8 GiB 大 BAR）的相关功能（来自上游 40HX Oneclick 的框架），
> 但在 X99 寨板场景下 ReBAR 不是本工具的重点 —— 40HX 的挖矿 VBIOS 对 ReBAR 支持有限，建议保持 BIOS 的
> Re-Size BAR 关闭、专注「算力 + Gen2」这两件事即可。

---

## 三步装

1. **解压**，把整个文件夹拷到那台装 40HX 的电脑上（U 盘 / 网络都行），放在哪都行（例如 `D:\x99-40hx-unlock`）。
2. **双击 `一键解锁40HX.bat`**（唯一入口，会自动弹管理员授权）→ 它先跑一遍**只读体检**（不碰硬件、不写任何东西），
   然后打印推荐项和「哪些 BIOS 设置项要先去改」，直接回车采纳推荐即可。
3. **完全关机再开机**（开始菜单 → 关机，**不是"重启"**）→ 开机时先闪一段解锁固件跑码界面 → 进 Windows 后
   双击 `状态自检.bat` 看到 `全绿` = 成功。

> ⚠️ **必须"关机"不能"重启"**：解锁由每次开机的固件写显卡寄存器实现，"重启"清不掉显卡残留状态，
> 残留状态不对就会表现成"开机黑屏一会儿 + 设备管理器里 40HX 提示代码 43"。

---

## 装之前：进一次 BIOS，把这几项一次设完

| 项（各家叫法） | 设成 | 说明 |
|---|---|---|
| **Secure Boot**（安全启动） | **Disabled** | 硬门槛：解锁固件未签名，开着就不会被执行 |
| **CSM** | **Disabled** | 关着 CSM，above-4GB MMIO 才能被自动打开 |
| **Above 4G Decoding** | **Enabled**（板子没这项就跳过） | 解锁固件要在 4 GB 以上放载荷 |
| **Fast Boot**（快速启动） | **Disabled** | 开着可能跳过启动顺序直进 Windows，解锁固件那次开机就没跑到 |
| 该 x16 槽的 **PCIe 速率** | **Auto**（别锁 Gen1） | 锁死 Gen1 就永远上不了 Gen2 x16 |

> 只想先看缺哪些：双击 `一键解锁40HX.bat` 选 `r`（只体检，什么都不改），它会逐条打出来并指路。

---

## 怎么判断成功

| 方法 | 怎么操作 | 看到什么算成功 |
|---|---|---|
| ① 状态自检（最省事） | 双击 `状态自检.bat`（不要管理员） | `全绿` |
| ② 完整复核 | `powershell -ExecutionPolicy Bypass -File Install-40HXUnlock.ps1 -Mode Verify` | 算力 PASS / PCIe Gen2 PASS / GSP PASS / 无代码 43 |
| ③ 看固件日志 | 打开 ESP 分区里的 `40hx_log.txt` | 时间戳是本次开机，且有 `*** UNLOCKED ***` |

小提示：`nvidia-smi` 里 `pcie.link.gen.current` 空闲时会显示 1（省电降速），**别被吓到**，要看满负载时或 `-Mode Verify` 的结论。

---

## 卸载 / 回滚

- **卸载**：双击 `一键卸载.cmd`（删启动项 / 开机任务 / 驱动，下次开机回原生状态）。
- **回滚**：若装后无法开机，进 BIOS 把 `Windows Boot Manager` 调回第一启动项即可（解锁项不跑就不生效）。

---

## 出问题怎么办

- **开机黑屏 / 代码 43**：完全关机断电 10 秒再开机。
- **算力没解锁**：确认 Secure Boot 关、CSM 关、Above 4G 开、GSP 开。
- **Gen2 没落地**：看 `C:\ProgramData\CMP40HXGen2\windows\logs\postbind.log` 末尾；或跑 `一键修复Gen2.cmd`。
- **任何报错**：打开 `排查指引.md`，按日志里那句话 / 退出码搜索。

---

## 免责声明

- 解锁会改引导链、注册内核驱动、写固件启动项 —— **有变砖风险**（本包已尽力做备份与回滚，见 `文档\风险与恢复.md`）。
- 只对 **CMP 40HX（`10DE:1F0B`）** 在 X99 / C612 平台做过实测；其它卡、其它平台请自担风险。
- 矿卡本身可能有暗病，那与解锁无关。
- 解锁行为可能违反 NVIDIA/游戏厂商的服务条款，请自行判断用途。

---

## 许可

本仓库的授权**分两部分**，全文见包根 **`LICENSE`**，逐项来源见 **`THIRD_PARTY.md`**：

- **算力解锁固件与配套文件**：来自 [nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)（GPL-2.0），按 GPL-2.0 再分发。
- **装机框架与脚本**：来自 [40HX Oneclick](https://github.com/nie2100/40hx-unlock-recovery)（自写部分保留所有权利 + 上游 MIT）。
- **第三方内核驱动**（`WinRing0x64.sys` / `inpoutx64.sys`）：归各自作者所有，按原样分发。
