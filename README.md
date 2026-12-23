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
