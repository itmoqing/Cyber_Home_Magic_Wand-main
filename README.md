# Cyber Home Magic Wand 

这是一个基于 **Cyberry Potter 基础** 的赛博家居魔杖项目，集成了 **手势识别（NNOM） + 红外控制 + WiFi MQTT 控制**。  
可以通过手势或按键控制灯光、风扇等设备，是一个融合 AI 与物联网的演示性项目。

---

## 特性

- 手势识别：基于 IMU（如 MPU6050） + NNOM 模型，识别多种手势  
- 红外模块：支持红外学习与发射，用于控制传统红外家电  
- WiFi + MQTT：通过 ESP8266 模块连接 MQTT 服务器，远程控制智能插座 / 灯  
- 本地按键测试：支持通过板载按键进行开灯 / 关灯测试  
- 模块化设计：手势、红外、WiFi 都是可独立测试的子模块  

---

## 仓库结构



---

## 硬件连接指南

| 模块            | STM32 引脚                    | 说明                             |
| --------------- | ----------------------------- | -------------------------------- |
| IMU（MPU6050）  | I2C — PB6 (SCL), PB7 (SDA)    | 手势输入传感器                   |
| 红外模块        | USART3 — PB10 (TX), PB11 (RX) | 用于学习和发射红外信号           |
| ESP8266（WiFi） | USART2 — PA2 (TX), PA3 (RX)   | 用于与 MQTT 服务器通信           |
| LED / 指示灯    | PA6、PA5、PA4 / PA7           | 用于指示手势识别、状态输出       |
| 按键测试        | PC13（开灯）、PC15（关灯）    | 用于调试和验证 MQTT 发布功能     |
| 电源            | 独立 3.3V 电源                | ESP8266 需稳定供电，建议 ≥ 500mA |

---

## MQTT 设置与主题

| 功能              | Topic | Payload |
| ----------------- | ----- | ------- |
| 开风扇 / 打开插座 | **    | `a1`    |
| 关风扇 / 关闭插座 | **    | `b1`    |
| 开灯              | **    | `e`     |
| 关灯              | **    | `f`     |

ESP8266 连接与订阅命令示例：

```text
AT+MQTTUSERCFG=0,1,"ESP8266_Client","","",0,0,""
AT+MQTTCONN=0,"MQTT服务器",1883,0
AT+MQTTSUB=0,"主题",1
```

---

## 手势识别模型（NNOM）

手势识别部分使用 NNOM 在 Python 环境下训练与量化。  
支持识别如下几种手势：RightAngle、SharpAngle、Lightning、Triangle、Letter_h、letter_R、letter_W、letter_phi、Circle、UpAndDown、Horn、Wave、NoMotion。

训练脚本在 `Cyber_Home_Magic_Wand\CNN\CNNTrainRaw.py` 中；模型转换脚本在 `Cyber_Home_Magic_Wand\CNN\CNNTestSerialRaw.py`。

---

## 快速上手

```bash
git clone https://github.com/XTai5760/Cyber_Home_Magic_Wand.git
```

1. 在 STM32CubeMX + Keil 中导入工程  
2. 硬件连接各模块、电源、共地  
3. 烧录固件后自动：初始化 IMU、加载模型、连接 MQTT、等待手势或按键输入  
4. 用手势或按键控制灯光 / 插座  

---

## 测试技巧

- 按 PC13 = 发送开灯 (`e`)，按 PC15 = 发送关灯 (`f`)
- 使用串口监控 ESP8266 返回 `OK` / `+MQTTCONNECTED`  
- 确保 ESP8266 供电稳定（推荐独立 3.3V ≥ 500mA）

---

## 演示



---

## 作者 & 许可

- 作者：XTai5760  
- 项目地址：[https://github.com/XTai5760/Cyber_Home_Magic_Wand](https://github.com/XTai5760/Cyber_Home_Magic_Wand)  
- 许可：Apache‑2.0 License
- 参考：
  [nnom](https://github.com/majianjia/nnom/tree/master)
  [Cyberry_Potter_Electromagic_Wand](https://github.com/lyg09270/Cyberry_Potter_Electromagic_Wand)

---

欢迎 Star ⭐、Fork、Issue 一起改进项目！
