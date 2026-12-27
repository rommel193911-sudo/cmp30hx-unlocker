# CMP 30HX Unlocker v1.0 (TU116-100 / `10de:2189`)

针对 **NVIDIA CMP 30HX (TU116-100, PCI ID `10de:2189`)** 的 **纯易失性 UEFI 解锁工具包**。  
**零刷写 VBIOS、零烧录 OTP 熔丝（`FUSE_WDATA = 0`）、零第三方漏驱（Zero-BYOVD）**，重启断电即恢复出厂状态，兼容 Windows 11 + Secure Boot + WDAC + HVCI。

> 配合社区常规 CMP 驱动补丁使用（如 `dartraiden/NVIDIA-patcher`）。

---

## 核心功能一览

| 功能模块 | 默认状态 | 触发标记文件（置于 U 盘/ESP 根目录） | 实测效果说明 |
|---|---|---|---|
| **PCIe 3.0 x16 + SM 满速** | 默认开启 | `tu116-gen3.txt` | 解除 TU116 PCIe Gen1 限制与 `OPT_SM_SPEED_SELECT` 算力限速；配合 `windows-tools/cmp30hx_gen3.py` 实测可达 **10.8~11.5 GB/s**（需确保延长线/主板支持 Gen3） |
| **NVDEC0 / NVENC0 视频编解码** | 默认开启 | `tu116-media.txt` | 解锁被屏蔽的硬件视频解码与编码引擎：DXVA/D3D11/CUDA 硬件解码（H.264 / HEVC 8-12bit / VP9 8K）直接可用；硬件编码支持 **D3D12VA**（如 FFmpeg `h264_d3d12va` / `hevc_d3d12va -bf 0`）¹ |
| **8 GiB Resizable BAR (ReBAR)** | 默认开启 | `tu116-rebar.txt` | 将 BAR1 窗口由 256 MiB 扩展至 **8 GiB**（显著改善 XeSS / 高吞吐计算与本地模型推理场景）；BIOS 空间不足时自动安全回滚 |
| **实验性开核（22 SM → 24 SM / 1536 CUDA）** | **可选包（默认关）** | `optional-packs/01-tpc-24sm-unlock/tu116-tpc-unlock.txt` | 尝试清除 `GPC1.TPC2` 的屏蔽/缺陷标志。**视个体硅片体质抽奖**，详见可选包内说明 |
| **静默极速启动 + 主板原生 Logo** | 可选包 | `optional-packs/02-fast-silent-boot/tx.ini` | 自动读取主板 ACPI BGRT 原生 Logo，实现黑底 Logo ~3 秒无感进入 Windows |

> ¹ 注：因保留原生 `10de:2189` 设备 ID，部分驱动的 `nvEncodeAPI64.dll` 用户态接口对 `2189` 会返回 `NV_ENC_ERR_UNSUPPORTED_DEVICE`，此时可通过 **D3D12VA** 路径直接调用已解锁的 NVENC 硬件编码器；NVDEC 硬件解码在播放器/浏览器/DXVA Checker 中均直接可用。

---

## 目录结构

```text
CMP30HX-Unlocker-v1.0/
├── README.md                              # 本说明文档
├── SHA256SUMS.txt                         # 全部文件 SHA-256 校验值
├── usb-root/                              # 【核心】直接全选复制到 FAT32 U 盘根目录
│   ├── EFI/BOOT/BOOTX64.EFI               # 无签名 UEFI 解锁程序
│   ├── tx.ini                             # 首次试跑安全配置（交互确认 + 输出 loader.log）
│   ├── tu116-gen3.txt                     # 开启 PCIe 3.0 + SM 满速
│   ├── tu116-media.txt                    # 开启 NVDEC0 + NVENC0 视频编解码
│   ├── tu116-rebar.txt                    # 开启 8 GiB ReBAR（如主板不支持可删掉此文件）
│   └── v67-tu11x-four-plm.bin             # TU116 4-gate 易失载荷（+ 6 个 610.43.03 固件切片）
├── optional-packs/
│   ├── 01-tpc-24sm-unlock/                # 【可选包】实验性开核 24 SM / 1536 CUDA
│   ├── 02-fast-silent-boot/               # 【可选包】~3s 静默极速启动 tx.ini
│   └── 03-secure-boot-signing/            # 【可选包】Secure Boot 自签名与校验脚本
└── windows-tools/                         # Windows 端零漏驱 PCIe 3.0 提速工具
    ├── cmp30hx_gen3.py                    # 通过官方 nvlddmkm RM Escape 拉升 Gen3 x16
    ├── install_boot_task.ps1              # 一键写 RMPcieLinkSpeed=0x5 并创建开机提速任务
    └── bench_pcie.py                      # CUDA PCIe 带宽实测脚本
```

---

## 快速上手（推荐先用 U 盘验证，再考虑固化硬盘）

### 第 1 步：准备 FAT32 测试 U 盘
1. 准备一个 **FAT32** 格式的 U 盘（容量 ≥ 128 MB 即可）。
2. 将 `usb-root/` 目录下的**全部文件和文件夹**直接复制到 U 盘根目录，确保存在 `U盘:\EFI\BOOT\BOOTX64.EFI`。
3. **BIOS 前置检查**：
   - 纯 UEFI 启动（关闭 CSM）。
   - 建议开启 **Above 4G Decoding**（启用 8 GiB ReBAR 需要；若主板不支持，删掉 U 盘根目录 `tu116-rebar.txt` 即可）。
   - **安全启动（Secure Boot）**：
     - 方案 A（最省事）：在 BIOS 中临时关闭 Secure Boot。
     - 方案 B（保留 Secure Boot）：使用 `optional-packs/03-secure-boot-signing/sign_efi_windows.ps1` 用你自己的代码签名证书给 `BOOTX64.EFI` 签名，并将公钥 `.cer/.esl` 追加导入主板 BIOS 的 `db` 数据库。

### 第 2 步：首次从 U 盘启动测试
1. 重启电脑，按主板启动菜单快捷键（华硕 `F8` / 微星 `F11` / 技嘉 `F12` 等），选择 **`UEFI: <你的U盘>`**。
2. 首次运行默认使用安全交互模式：屏幕提示确认时按 `Space` 或 `Enter`（等待超时也会中止并安全退出），解锁完成后自动链式引导进入 Windows。
3. 进系统后，可查看 U 盘根目录生成的 `loader.log` 核对以下关键行：
   - `CMP30HX-GEN3: POST-FLR PCIE LCAP=0x00453d03`（PCIe 3.0 已就绪）
   - `MEDIA-TEST: POST-FLR opt_nvdec=0x0 opt_nvenc=0x0 ... stat_nvdec=0x6 stat_nvenc=0x2`（视频引擎已解锁）
   - `CMP30HX-REBAR: RESULT outcome=Placed ...`（8 GiB ReBAR 已生效）

### 第 3 步：Windows 端启用 PCIe 3.0 x16（零漏驱）
UEFI 解锁硬件能力后，Windows 驱动默认可能仍停在 Gen1/Gen2。以**管理员身份**打开 PowerShell，进入 `windows-tools/` 目录运行：

```powershell
# 一键写入 RMPcieLinkSpeed=0x5 并创建开机自动拉 Gen3 的计划任务（需要 Python 3）
.\install_boot_task.ps1
```

重启一次后，可运行以下命令核验链路与实测带宽：

```powershell
python .\cmp30hx_gen3.py --status
python .\bench_pcie.py
```

- 预期输出：`cur=Gen3 x16 max=Gen3 x16`，H2D / D2H 实测约 **10.5 ~ 11.5 GB/s**（受主板平台与延长线影响；若仅使用 Gen2 延长线，可改用 `python .\cmp30hx_gen3.py --lock-gen2` 锁定 Gen2 约 6 GB/s）。

### 第 4 步：（可选）启用功能包 & 固化进内置硬盘 ESP
1. **想尝鲜“开核 24 SM”**：将 `optional-packs/01-tpc-24sm-unlock/tu116-tpc-unlock.txt` 复制到 U 盘根目录重启测试；如不稳定直接删除该文件重启即还原。
2. **想实现 ~3 秒无感极速启动**：在 U 盘验证完全稳定后，用 `optional-packs/02-fast-silent-boot/tx.ini` 覆盖根目录的 `tx.ini`。
3. **固化到内置硬盘 ESP（拔掉 U 盘自动生效）**：
   - 将所有根文件（`tx.ini`、`tu116-*.txt`、`*.bin`）复制到系统 EFI 分区（ESP）根目录，并将 `BOOTX64.EFI` 放到 `ESP:\EFI\CMP30HX\CMP30HX.EFI`（**切勿覆盖** `\EFI\Microsoft\Boot\bootmgfw.efi`）。
   - 用 `bcdedit` 或主板 BIOS 添加 UEFI 启动项指向 `\EFI\CMP30HX\CMP30HX.EFI` 并设为第一启动项。

---

## 常见问题与安全声明

- **会不会刷坏显卡？** 不会。全程不写 VBIOS、不执行 `FUSE_CTRL = CMD_WRITE`、`FUSE_WDATA` 恒为 `0`，所有修改均在易失性寄存器/影子寄存器内，断电即复原。
- **为什么进 Windows 还是 Gen1 或报错代码 43？** 请重点排查 PCIe 延长线是否支持 Gen3（老旧 Gen2 延长线强拉 Gen3 会掉线/代码 43），先用 `--lock-gen2` 验证。
- **支持其他显卡吗？** 仅硬编码锁定 **CMP 30HX (`10de:2189`, TU116)**，检测到其他设备会自动跳过，不产生写入。

---

## 致谢与上游项目
- 核心 UEFI 事务引擎与 ReBAR 放置架构基于 **[nv-uefi-unlocker](https://github.com/nv-uefi-unlocker)**
- TU116/Turing 易失性 PCIe Gen3 / ReBAR / 编解码思路与 RM Escape 控制参考 **[Cyridd/cmpunlocker](https://github.com/Cyridd/cmpunlocker)**
- 配合驱动推荐使用开源补丁项目 **[dartraiden/NVIDIA-patcher](https://github.com/dartraiden/NVIDIA-patcher)**
