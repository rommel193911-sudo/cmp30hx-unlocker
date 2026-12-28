# CMP 30HX Unlocker v1.1 (TU116-100 / `10de:2189`)

> **made by rommel193911**

针对 **NVIDIA CMP 30HX (TU116-100, PCI ID `10de:2189`)** 的 **单文件图形化纯易失性 UEFI 解锁与验证套件**。  
**零刷写 VBIOS、零烧录 OTP 熔丝（`FUSE_WDATA = 0`）、零第三方漏驱（Zero-BYOVD）、无需安装 Python 或任何运行库**，断电重启即可还原出厂状态，兼容 Windows 10/11 + Secure Boot + WDAC + HVCI。

> 配合社区常规 CMP 驱动补丁使用（如 `dartraiden/NVIDIA-patcher`）。  
> **下载地址**：前往右侧 **[Releases](https://github.com/rommel193911-sudo/cmp30hx-unlocker/releases/latest)** 直接下载单个 **`CMP30HXUnlocker-v1.1.exe`** 即可使用，无需解压任何附加文件夹。

---

## 核心功能一览

| 功能模块 | 默认状态 | 说明与实测表现 |
|---|---|---|
| **单文件绿色图形界面** | 核心内置 | 所有 UEFI 载荷（`BOOTX64.EFI`）、TU116 固件切片、**GPU-Z** 与背景音乐均已打包进单个 `.exe` 资源段，双击即用 |
| **安全启动（Secure Boot）严格门禁** | 自动强制检测 | 检测到 Secure Boot 开启时**拒绝直接部署未签名 EFI**；引导用户手动进 BIOS 关闭，或使用内置 **【安全启动自签名助手】** 生成本地证书、导出 `.cer` 并签名 EFI 后手动导入 BIOS `db` 再部署 |
| **越南 PCIe 2.0 项目冲突清理** | 一键扫描移除 | 自动检测并安全清除 `ngthaihoc/CMP30HXmodtoGEN2` / `40HXUnlock` 残留计划任务、目录、注册表自启动、硬锁 Gen2 注册表值（`RMPcieLinkSpeed=0x80000009`）、`EnableGpuFirmware=1`、旧 ESP EFI 及冲突驱动服务 |
| **PCIe 3.0 / 2.0 自由切换 + SM 满速** | 默认开启 | UEFI 解除 TU116 PCIe Gen1 与算力限速；内置零漏驱 NVIDIA RM Escape，支持部署时选择开机目标 **Gen3 (~11 GB/s)** 或 **Gen2 (~6 GB/s，兼容老旧延长线)**，并支持面板内实时热切换 |
| **NVDEC0 / NVENC0 视频编解码** | 默认开启 | 解锁硬件视频解码与编码引擎：DXVA / D3D11 / CUDA 硬件解码（H.264 / HEVC 8-12bit / VP9 8K）直接可用；硬件编码支持 **D3D12VA**（如 FFmpeg `h264_d3d12va` / `hevc_d3d12va -bf 0`）¹ |
| **8 GiB Resizable BAR (ReBAR)** | 可选勾选 | 将 BAR1 窗口由 256 MiB 扩展至 **8 GiB**（建议在 BIOS 开启 Above 4G Decoding；平台空间不足时自动安全回滚） |
| **实验性开核（22 SM → 24 SM / 1536 CUDA）** | 可选勾选 | UEFI 阶段**自动动态扫描每张卡的 `GPC0 / GPC1 / GPC2` 屏蔽与缺陷基址**并清除，适配不同批次芯片；依赖个体硅片体质，建议先用 U 盘模式测试稳定后再固化硬盘 |
| **3 秒极速静默启动** | 默认开启（可取消） | 关闭冗余日志快速无感进系统；已移除主板 BGRT Logo 渲染以兼容各品牌主板（取消勾选可保留完整 `loader.log` 诊断日志） |
| **一键验证（速率 · 算力 · 状态）+ GPU-Z** | 核心内置 | 原生 `nvcuda.dll` + NVIDIA RM 实测 **PCIe H2D/D2H 带宽**、**显存 Copy 带宽**、**实时 FP32 单精度算力（GFLOPS / TFLOPS）**、SM 核数与 BAR1 大小；一键启动内置 **GPU-Z** 核验 |

> ¹ 注：本工具保留原生 `10de:2189` 设备 ID，不修改设备 ID。部分驱动的 `nvEncodeAPI64.dll` 用户态接口对 `2189` 会返回 `NV_ENC_ERR_UNSUPPORTED_DEVICE`，此时可通过 **D3D12VA** 路径直接调用已解锁的 NVENC 硬件编码器；NVDEC 硬件解码在播放器、浏览器与 DXVA Checker 中均直接可用。

---

## 快速使用指南

1. 从 **[Releases](https://github.com/rommel193911-sudo/cmp30hx-unlocker/releases/latest)** 下载单文件 **`CMP30HXUnlocker-v1.1.exe`** 并双击运行（自动请求管理员权限；首次运行自动释放校验缓存至 `%ProgramData%\CMP30HXUnlocker`，事后移动或删除原 `.exe` 不影响开机提速任务）。
2. 查看界面 **① 环境与安全启动 / 冲突扫描** 结果：
   - 若存在 **越南 PCIe 2.0 冲突项**：先点击 **【扫描并移除越南 Gen2 冲突】**。
   - 若 **安全启动 (Secure Boot) 已开启**：先手动进主板 BIOS 关闭 Secure Boot，或点击 **【安全启动自签名助手】** 签名并手动将 `.cer` 导入 BIOS `db` 数据库后勾选确认框。
3. 在 **② 解锁配置与部署** 中：
   - 选择开机目标链路速率：**PCIe 3.0 x16 (Gen3)** 或 **PCIe 2.0 x16 (Gen2)**；
   - 按需勾选 **8 GiB ReBAR**、**实验性动态全 GPC 开核** 与 **3 秒极速静默启动**；
   - 首次强烈建议先选择 **制作 FAT32 测试 U 盘** 验证稳定，再选择 **部署到本机内置硬盘 ESP** 实现拔盘自动生效。
4. 重启电脑（U 盘模式按 `F8/F11/F12` 选择 U 盘 UEFI 启动；ESP 模式自动生效）。
5. 进入 Windows 后，点击 **【一键验证（速率 · 算力 · 状态）】**、**【立即切换 Gen3 / Gen2】** 或 **【打开 GPU-Z】** 查看完整实测结果；如需恢复原厂状态，点击 **【卸载 / 还原】** 即可一键清理。

---

## 常见问题与安全声明

- **会不会刷坏显卡？** 不会。全程不刷写 VBIOS、不修改 PCI 设备 ID、不执行 `FUSE_CTRL = CMD_WRITE`、`FUSE_WDATA` 恒为 `0`，所有解锁均在易失性寄存器/影子寄存器内，断电即复原。
- **为什么强拉 Gen3 掉线或代码 43？** 请检查 PCIe 延长线是否支持 Gen3（老旧 Gen2 延长线强拉 Gen3 会不稳定），可直接在界面选择 **PCIe 2.0 (Gen2)** 档位或点击【立即切换 Gen2】排查。
- **支持其他显卡吗？** 仅针对 **CMP 30HX (`10de:2189`, TU116)** 解锁，非目标设备会自动跳过。

---

## 版权与致谢

- **作者与版权**：**`made by rommel193911`**
- 核心 UEFI 事务引擎与 ReBAR 放置架构基于 **[nv-uefi-unlocker](https://github.com/nv-uefi-unlocker)**
- TU116/Turing 易失性 PCIe Gen3 / ReBAR / 编解码思路与 RM Escape 控制参考 **[Cyridd/cmpunlocker](https://github.com/Cyridd/cmpunlocker)**
- 配合驱动推荐使用开源补丁项目 **[dartraiden/NVIDIA-patcher](https://github.com/dartraiden/NVIDIA-patcher)**
- 内置 TechPowerUp **GPU-Z** 用于硬件状态核验，版权归 TechPowerUp 所有。
