# 飞镖系统 — 软件设计总览

> 飞镖的软件核心：**快速视觉制导 + 舵面 PID 控制**。

---

## 一、视觉制导算法

### 1.1 基于 OpenMV 的方案

```python
# OpenMV 飞镖制导伪代码
while True:
    img = sensor.snapshot()
    
    # 1. 检测目标（颜色块）
    blobs = img.find_blobs([target_color])
    
    if blobs:
        # 2. 计算偏差
        target = blobs[0]
        error_x = target.cx() - img.width()/2   # 水平偏差
        error_y = target.cy() - img.height()/2  # 垂直偏差
        
        # 3. PID 计算舵面偏转
        rudder_x = pid_x.calculate(error_x)
        rudder_y = pid_y.calculate(error_y)
        
        # 4. 输出到舵机
        servo_x.angle(rudder_x)
        servo_y.angle(rudder_y)
```

### 1.2 视觉挑战

- **高速**: 帧率必须 >100fps 才能在 2 秒飞行中修正足够多次
- **模糊**: 高速飞行中图像模糊，需要短曝光
- **目标丢失**: 飞镖可能暂时看不到目标（遮挡/超出视野），需要预测

---

## 二、PID 控制

飞镖的舵面控制是一个**快响应系统**：

| 参数 | 要求 |
|------|------|
| 控制频率 | ≥200Hz |
| 响应时间 | <5ms |
| 超调量 | 尽可能小（过度修正会导致振荡） |

---

## 三、飞控固件

飞镖内部的微型飞控需要：
- 极简的代码（存储空间有限）
- 高可靠性（飞行中不能死机）
- 低延迟（从检测到舵面输出 <10ms）
