# 烙铁不快拔

我关注嵌入式硬件设计，主要使用 OrCAD、Allegro 和嘉立创 EDA 专业版。这里记录我在原理图设计、四层 PCB 布局布线和设计验证中遇到的问题与解决方法。

## GD32F103ZET6 物联网开发板

**个人学习项目 · OrCAD Capture · Allegro PCB Editor · 四层 PCB**

[查看 Cadence 完整工程](https://github.com/21512ggs/GD32F103-IoT-Board) · [下载工程包](https://github.com/21512ggs/GD32F103-IoT-Board/blob/main/GD32F103-Cadence-v1.zip)

我先用 Cadence 完整做了一遍这块开发板，从 OrCAD 原理图绘制、封装核对和网表生成，到 Allegro 四层 PCB 布局布线及三维装配预览。原版包含 **192 个器件、167 个网络**。现在我正把同一套设计迁移到嘉立创 EDA 专业版。

### 硬件架构

| 模块 | 设计内容 |
| --- | --- |
| 主控与电源 | GD32F103ZET6 最小系统、时钟与复位、电源保护及去耦 |
| 通信接口 | RS-232、RS-485、CAN、USB、ESP-12F Wi-Fi 模块及低功耗蓝牙模块 |
| 外部存储 | FSMC 外扩 SRAM、SPI Flash、I²C EEPROM 和 TF 卡接口 |
| 采集与控制 | DS18B20 温度采集、电机驱动、继电器控制、按键与指示灯 |

### 从 Allegro 到嘉立创 EDA

- **Cadence 原版已完成**　我把主控、电源、通信、存储和控制电路分成多页原理图，再通过网表将连接关系传递到 Allegro。项目仓库保留了原理图、四层板文件、网表和 STEP 装配预览。
- **嘉立创版本迁移中**　我正在对照原版核对封装与焊盘编号，调整主控周边布局。以 FSMC 总线为例，A7 与 A10 在主控附近争用同一条出线通道。移动 A7 的过孔并调整局部走线后，两条地址线都已接通。其余网络仍在布线和复核中。
