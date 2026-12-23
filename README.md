# Twinlink_USB (V1.0)

**Twinlink_USB** 是一款面向“至少一台设备断网”场景的 **双 `ESP32-S3-WROOM-1` 离线 USB 文字通信桥接硬件方案**。  
采用 **“A 公头 + C 母座”** 一体化形态，通过 USB 复合设备（如免驱虚拟网卡 `CDC-NCM/RNDIS` + 内置网页，或虚拟 `MSC` / `CDC`）实现**免 `.exe`、跨平台**的少量文字离线互传。

> **当前版本**：`V1.0`  
> **EDA 工程名**：`usb_connect_zb`（嘉立创EDA专业版）

---

## 系统架构

```mermaid
flowchart LR
    HA["设备 A (Host A)"] -- "USB-A 公头 (J1)" --> D1["USBLC6-2SC6 (D1)"]
    D1 --> U1["ESP32-S3-WROOM-1 (U1)"]
    HA -. "VBUS_A (5V)" .-> LDO1["AMS1117-3.3 (U3)"]
    LDO1 -. "3V3_A (独立供电)" .-> U1

    U1 -- "UART_A_TX → R7 (220Ω)" --> U2["ESP32-S3-WROOM-1 (U2)"]
    U2 -- "UART_B_TX → R8 (220Ω)" --> U1

    U2 --> D2["USBLC6-2SC6 (D2)"]
    D2 -- "USB-C 16P 母座 (J2) + 2×5.1kΩ CC" --> HB["设备 B (Host B)"]
    HB -. "VBUS_B (5V)" .-> LDO2["AMS1117-3.3 (U4)"]
    LDO2 -. "3V3_B (独立供电)" .-> U2
```

---

## 核心特性与安全设计

- **一公一母（A 公 + C 母）**：
  - **A 端（`J1`）**：USB 2.0 Type-A 沉板卧式公头（`U-G-04WS-W-01`），可直插设备 A；
  - **B 端（`J2`）**：USB Type-C 16P 卧贴母座（`TYPE-C-31-M-12`），配齐 `CC1`/`CC2` 双 `5.1kΩ` 下拉电阻，直接兼容 **A-to-C** 与 **C-to-C** 线材（含新笔记本、平板、手机）。
- **两侧电源物理隔离、防倒灌**：`VBUS_A` / `3V3_A` 与 `VBUS_B` / `3V3_B` **完全分离**，分别由独立 `AMS1117-3.3` 降压供电，仅共享连续完整的 `GND` 地平面。
- **跨区串口限流保护**：两颗主控之间仅通过 `UART TX ↔ RX`（各串 `220Ω` 限流保护电阻 `R7`/`R8`）与 `GND` 互联，避免单侧上电时发生 IO 倒灌。
- **USB ESD 防护**：两侧差分线 `D-` / `D+` 均接入 `USBLC6-2SC6` TVS 保护阵列。
- **双端独立调试/烧录**：两颗 `ESP32-S3` 均引出独立 `RST` / `BOOT` 按键、绿色电源灯与蓝色状态灯（`IO4`），直接通过对应侧 USB 口（原生 USB-Serial/JTAG）烧录固件，无需外部下载器。
- **单面贴装工艺友好**：`70 × 45 mm`（圆角 `R1.5 mm`），**全部 36 颗元器件均位于 Top 层**，两天线位于对角并全层禁布。

---

## 硬件规格速览

| 项目 | 规格 |
| :--- | :--- |
| 版本 | `V1.0` |
| 主控芯片 | `2 × ESP32-S3-WROOM-1`（内置 Flash、晶振、板载 PCB 天线） |
| PCB 尺寸 | `70 × 45 mm`（`R1.5 mm` 圆角，2 层板，Top 单面贴装） |
| A 端接口 | `J1`：USB 2.0 Type-A 沉板卧式公头（`C97324`，`1A`） |
| B 端接口 | `J2`：USB Type-C 16P 卧贴母座（`C165948`，`5A`，含双 `5.1kΩ` CC 下拉） |
| 器件 / 网络规模 | 36 颗器件 / 29 条网络 |
| 关键验证状态 | 原理图 DRC 0 error；PCB 间距/连接错误 0、盘中孔 0 |

---

## 文档目录

- [docs/bom.md](docs/bom.md) — 完整 36 颗立创商城 BOM 物料清单（含真实 C 编号与封装）
- [docs/user_manual.md](docs/user_manual.md) — 产品使用说明书（接口、按键、指示灯、烧录救砖、注意事项、FAQ）
- [docs/layout_report.md](docs/layout_report.md) — 硬件与 PCB 布局验证报告（分区约束、天线净空、盘中孔排查、DRC 结果）

---

## 说明

- 本仓库当前收录 `Twinlink_USB V1.0` **硬件方案与技术文档**。
- 固件层可按需实现 USB 复合设备（如 `CDC-NCM/RNDIS` + 内嵌 WebSocket 网页，或只读/监听型 `MSC` 虚拟 U 盘）以达成免 `.exe`、跨平台使用体验。
