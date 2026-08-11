# SwerveInfantry

基于 STM32H723 + FreeRTOS 的舵轮步兵机器人嵌入式软件系统。

本仓库包含两个独立 STM32 工程：

- `SwerveInfantry_Gimbal`：云台主控
- `SwerveInfantry_Chassis`：舵轮底盘主控

## 系统组成

### Gimbal

负责：

- Yaw / Pitch 云台控制
- BMI088 姿态解算
- DR16 遥控器
- 双摩擦轮控制
- Vision USB 通信
- 与底盘的 BoardComm 通信

### Chassis

负责：

- 四舵轮 Swerve 运动学
- 4 × M3508 Drive
- 4 × GM6020 Steer
- Feeder 拨弹机构
- BMI088
- 与云台的 BoardComm 通信

## 通信架构

云台与底盘通过 FDCAN 进行板间通信：

Gimbal MCU
    ↕ FDCAN
Chassis MCU

板间协议包含：

- GimbalState
- ChassisCommand
- ShootCommand
- ChassisState
- FeederState
- GimbalHeartbeat
- ChassisHeartbeat

## 软件架构

FreeRTOS Task  
↓  
App  
↓  
Module  
↓  
Driver / Service / Algorithm  
↓  
BSP  
↓  
STM32 HAL  

## Documentation

完整的软件架构、控制流程、CAN 协议、安全策略和实车调试说明见 `Docs/`。

## Status

当前软件框架已完成：

- Gimbal firmware：0 Error / 0 Warning
- Chassis firmware：0 Error / 0 Warning
- BoardComm 双端协议已对齐
- FreeRTOS Task 已接入
- CAN RX/TX 架构已完成

当前仍需进行实车参数标定与闭环调试。
