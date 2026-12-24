# 烙铁不快拔

我关注嵌入式硬件设计，主要使用 OrCAD、Allegro 和嘉立创 EDA 专业版。这里记录我在原理图设计、四层 PCB 布局布线和设计验证中遇到的问题与解决方法。

## 01 · GD32F103ZET6 物联网开发板｜Allegro 原版

**已完成硬件设计 · OrCAD Capture / Allegro PCB Editor**

这是我完整走过一次从原理图到四层 PCB 设计流程的学习项目。我按功能绘制多页原理图，核对封装并生成网表，在 Allegro 中完成 192 个器件的布局、167 个网络的布线设计和三维装配预览。

| 模块 | 设计内容 |
| --- | --- |
| 主控与电源 | GD32F103ZET6 最小系统、时钟与复位、电源保护及去耦 |
| 通信接口 | RS-232、RS-485、CAN、USB、ESP-12F Wi-Fi 模块及低功耗蓝牙模块 |
| 外部存储 | FSMC 外扩 SRAM、SPI Flash、I²C EEPROM 和 TF 卡接口 |
| 采集与控制 | DS18B20 温度采集、电机驱动、继电器控制、按键与指示灯 |

[查看 Allegro 项目](https://github.com/21512ggs/GD32F103-IoT-Board) · [获取 Cadence 工程包](https://github.com/21512ggs/GD32F103-IoT-Board/blob/main/GD32F103-Cadence-v1.zip)

## 02 · GD32F103ZET6 物联网开发板｜嘉立创 EDA 复刻

**布线进行中 · 嘉立创 EDA 专业版 · 仅公开项目介绍与进度**

我以 Allegro 原版为参照，重绘了 8 页功能电路，并在四层板上重新安排主控引脚扇出。复刻时，FSMC 地址线 A7 的过孔占用了 A10 的出线位置。我移动过孔并调整局部走线，复查确认两条地址线均已接通。

下一步将继续处理 FSMC 和 SDIO 周边的布线冲突，并复核全板连通性。

[查看嘉立创复刻项目与布线记录](https://github.com/21512ggs/GD32F103-IoT-Board-EasyEDA-Pro)

## 03 · USB 2.0 转百兆以太网适配器｜RTL8152B

**双层 PCB 硬件设计 · OrCAD / Allegro 与嘉立创 EDA 重绘 · 待打板联调**

我在 Allegro 中完成 USB 到百兆以太网的双层板设计，随后用嘉立创 EDA 重绘。复核了 147 个引脚的网络归属，并将 473 段走线逐条与 Gerber 比对。保留重开检查出现的 1 条网表错误，记录排查过程。

[查看 USB 转网卡](https://github.com/21512ggs/USB2-Ethernet-RTL8152B)

## 04 · 君正 X2000 嵌入式扩展主板

**OrCAD 16 页原理图 · 嘉立创 EDA 双板初步布局 · 待布线**

我将千兆以太网、MIPI、无线模块与 USB Hub、4G、串口等外设分配到两块 100 × 100 mm 扩展板上。核对原设计的 283 个位号和新增板间连接器的 80 个针位，并记录电源返回路径修订和 Wi-Fi 使能网络问题。

[查看 X2000 扩展主板](https://github.com/21512ggs/X2000-Expansion-Motherboard)

## 05 · USB 2.0 四口扩展坞｜SL2.1A

**嘉立创 EDA · 双层 PCB 已布线 · 已导出 Gerber**

我用 SL2.1A 将一路 Type-C 上行接口扩展到四个 Type-A 下行口，在 30 × 100 mm 双层板上完成布局布线。对照两个版本的供电网络，确认四个下行口已接入保险丝后的 +5V。四口并发和带载能力待实测。

[查看 USB Hub 项目](https://github.com/21512ggs/USB-Hub-SL2.1A)

## 06 · 51 单片机核心板｜STC89C52RC

**嘉立创 EDA · 双层 PCB · 备份副本 DRC 0 项违规 · 待实测**

从 Type-C 供电、晶振、复位、IO 上拉和串口扩展入手，完成核心板的原理图和双层 PCB 绘制，对照制造文件复核了 599 段走线和 151 个过孔，并记录了开关触点与电源网络的检查过程。

[查看 51 单片机核心板](https://github.com/21512ggs/STC89C52-Core-Board)

以上四个新增仓库仅公开项目介绍和展示图；完整工程文件、制造资料及内部复盘记录保留在本地。
