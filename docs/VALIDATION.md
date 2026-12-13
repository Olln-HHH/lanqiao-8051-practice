# 验证记录

## 实物验证

全部27个收录工程及其对应固件已实物验证通过。验证结果依据维护者在2026-11-23对整理后工程的明确确认记录；未补造测试仪器、测量数值或逐项评分结果。

## 电脑构建

Windows、Keil C51 9.59。下表记录目前保留的27个工程此前的构建结果，共0个错误、27条L16告警（保留接口中的未调用函数）。

| 工程 | 编译错误 | 编译告警 | 实物验证 |
| --- | --- | --- | --- |
| [01-LED跑马灯](../01-modules/01-led/README.md) | 0 | 1 | 已通过 |
| [02-蜂鸣器](../01-modules/02-buzzer/README.md) | 0 | 0 | 已通过 |
| [03-数码管静态显示](../01-modules/03-segment-static/README.md) | 0 | 0 | 已通过 |
| [04-数码管动态显示](../01-modules/04-segment-dynamic/README.md) | 0 | 0 | 已通过 |
| [05-独立按键的基本操作与拓展应用](../01-modules/05-key-independent/README.md) | 0 | 0 | 已通过 |
| [06-矩阵键盘的扫描原理与基本应用](../01-modules/06-key-matrix/README.md) | 0 | 0 | 已通过 |
| [07-外部中断的基本操作](../01-modules/07-interrupt/README.md) | 0 | 0 | 已通过 |
| [08-定时器实现秒闪功能](../01-modules/08-timer-blink/README.md) | 0 | 0 | 已通过 |
| [09-定时器的进阶综合案例](../01-modules/09-stopwatch/README.md) | 0 | 0 | 已通过 |
| [10-利用PWM控制灯光亮度](../01-modules/10-pwm/README.md) | 0 | 0 | 已通过 |
| [11-串口通信基本操作](../01-modules/11-uart-basic/README.md) | 0 | 0 | 已通过 |
| [12-串口通信进阶应用](../01-modules/12-uart-command/README.md) | 0 | 0 | 已通过 |
| [13-IO拓展](../01-modules/13-io-expand/README.md) | 0 | 0 | 已通过 |
| [14-基础技能综合实训](../01-modules/14-lighting-system/README.md) | 0 | 0 | 已通过 |
| [AT24C02](../01-modules/15-eeprom/README.md) | 0 | 4 | 已通过 |
| [ds1302](../01-modules/16-rtc/README.md) | 0 | 3 | 已通过 |
| [ds18b20](../01-modules/17-temperature/README.md) | 0 | 2 | 已通过 |
| [NE555](../01-modules/18-frequency-counter/README.md) | 0 | 0 | 已通过 |
| [PCF8591](../01-modules/19-adc-dac/README.md) | 0 | 4 | 已通过 |
| [超声波1](../01-modules/20-ultrasonic/README.md) | 0 | 0 | 已通过 |
| [频率测量](../01-modules/21-frequency-timers/README.md) | 0 | 0 | 已通过 |
| [第12届省赛练习](../03-past-exams/12-provincial/README.md) | 0 | 2 | 已通过 |
| [第13届省赛练习](../03-past-exams/13-provincial/README.md) | 0 | 0 | 已通过 |
| [第15届省赛练习](../03-past-exams/15-provincial/README.md) | 0 | 2 | 已通过 |
| [第16届省赛练习](../03-past-exams/16-provincial/README.md) | 0 | 6 | 已通过 |
| [第17届模拟练习](../03-past-exams/17-mock-1/README.md) | 0 | 0 | 已通过 |
| [国赛综合练习（原目录未注明届次）](../03-past-exams/national-practice-1/README.md) | 0 | 3 | 已通过 |

## 主机与仓库检查

- ADC全部256个输入码的电压换算。
- PWM的0%~100%全部101个占空比和周期回绕。
- DS18B20首次启动、转换忙、正确CRC、错误CRC和断线处理。
- 工程依赖、README链接、27份固件的SHA-256及压缩包完整性。

主机逻辑回归使用实际C函数和模拟寄存器/总线响应；实物验证状态来自维护者确认。历届练习不标为官方标准答案。
