[README.md](https://github.com/user-attachments/files/36887645/README.md)
# USB 2.0 HUB 扩展坞（SL2.1A）

基于 **CoreChips SL2.1A** 的 USB 2.0 一分四扩展坞，Type-C 输入，4 路 USB-A 母座输出，板载 12MHz 晶振、电源滤波与指示灯。

## 功能特性

- 主控：SL2.1A（USB 2.0 HUB，SOP-16）
- 输入：1 路 USB-C 16P 母座
- 输出：4 路 USB-A 母座（180° 短体直边）
- 12MHz 无源晶振（20PF / 20PPM）
- 板载电源滤波电容、状态指示灯
- 1.5A 快恢复保险丝（过流保护）

## 实物展示

| 正面 | 背面 |
|---|---|
| ![实物正面](image/实物图正面.jpg) | ![实物背面](image/实物图背面.jpg) |

### 3D 预览

| 3D 正面 | 3D 背面 |
|---|---|
| ![3D正面](image/3D图正面.png) | ![3D背面](image/3D图背面.png) |

## 硬件清单

| 位号 | 数量 | 规格值 | 封装 | 订货型号 | 制造商 |
|---|---|---|---|---|---|
| C1, C3 | 2 | 4.7uF | C0805 | HGC0805R5475K500NSLJ | Chinocera(华瓷) |
| C2, C4, C6, C7, C9, C11, C13, C15 | 8 | 100nF | C0805 | CL21B104KCFNNNE | SAMSUNG(三星) |
| C5, C8, C10, C12, C14 | 5 | 10uF | C0805 | CGA0805X5R106K500MT | HRE(芯声) |
| LED1 | 1 | 指示灯 0805 红光 | LED0805-FD_GL0805UG01 | GL0805UG01 | Guiguang light(桂光光电) |
| R1, R2 | 2 | 5.1kΩ | R0805 | FRC0805F5101TS | FOJAN(富捷) |
| R3 | 1 | 2kΩ | R0805 | FRC0805F2001TS | FOJAN(富捷) |
| U1 | 1 | USB 2.0 HUB 控制芯片 | SOP-16 | SL2.1A | CoreChips(和芯润德) |
| U2 | 1 | 1.5A 快恢复保险丝 1206 | F1206 | 未绑定订货型号，按 1206 / 1.5A 快恢复自恢复保险丝选型 | — |
| USB0 | 1 | USB-C 16P 母座 | USB-C-SMD_KH-TYPE-C-16P | 未绑定订货型号，按 16P 板贴 Type-C 母座选型 | — |
| USB1, USB2, USB3, USB4 | 4 | USB-A 母座 180° 短体直边 | USB-A-SMD_WT_C9900004571 | 未绑定订货型号，按 180° 短体直边 USB-A 母座选型 | — |
| X1 | 1 | 12MHz 晶振 20PF 20PPM 6035 | CRYSTAL-SMD_2P 6035 | 6035 12M 20PF 20PPM 2P | SOSET(索斯特) |

> 完整 BOM 见 [BOM_Board1_PCB1.csv](BOM_Board1_PCB1.csv)

## 仓库目录结构

```
usb2.0扩展坞/
├── README.md                     # 项目说明（本文件）
├── LICENSE                       # 开源许可证（MIT）
├── USBHUB2.0.epro2               # 嘉立创EDA专业版工程源码（含原理图/PCB/工程内库）
├── BOM_Board1_PCB1.csv            # 物料清单
├── Gerber_PCB1.zip                 # 打板 Gerber 光绘文件
├── PickAndPlace_PCB1.csv          # SMT 贴片坐标文件
├── SCH_Schematic1.pdf             # 原理图 PDF
├── PCB_PCB1.pdf                   # PCB 图 PDF
└── image/                        # 实物图与 3D 预览图
```

## 文件说明

- **工程源码（.epro2）**：嘉立创EDA专业版归档，包含原理图、PCB、工程内用到的符号与封装；在专业版开始页「导入嘉立创EDA(专业版)」选择该文件即可继续编辑。
- **Gerber**：可直接发给板厂打板的光绘文件（含线路、钻孔、阻焊、丝印等层）。
- **坐标文件（PickAndPlace）**：SMT 贴片坐标，用于厂家自动贴装。
- **原理图 / PCB PDF**：免装 EDA 即可查看设计。

## 使用与复刻说明

1. **打板**：将 `Gerber_PCB1.zip` 发给 PCB 板厂下单。
2. **采购**：对照 BOM 表备料；标注「未绑定订货型号」的接插件/保险丝需按封装与参数自行选型。
3. **焊接**：先贴小器件（电阻、电容、晶振），再贴 SL2.1A，最后焊连接器；注意 SL2.1A 方向与 USB 座引脚对应。
4. **调试**：焊接完成后接入 USB 主机，确认 4 路 USB-A 口均可被系统枚举；如某路异常，检查对应引脚焊接与串联电阻。

## 设计工具

- 原理图 / PCB：嘉立创EDA专业版（EasyEDA Pro）
- 工程格式：.epro2（V3）

## 待完善 / 已知问题

- 保险丝、Type-C、USB-A 母座尚未绑定立创商城标准订货型号，后续补全。
- 可根据需要补充电源去耦方案、ESD 保护与过流保护实测数据。

## 许可证

本项目采用 [MIT License](LICENSE)，可自由使用、修改与分发，详见许可证文件。
