# PGA113 程控增益放大器驱动


## 构建

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug "-DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake" -G "Ninja"
cmake --build build
```

## 烧录

```bash
cmake --build build --target flash
```

## 硬件接线

| PGA113 | STM32F407 | 说明 |
|--------|-----------|------|
| SCK    | PA5 (SPI1) | 时钟 |
| DIO    | PA7 (SPI1 MOSI) | 数据 |
| CS     | PC0 (GPIO) | 片选，低电平有效 |
| V+     | 3.3V | 正电源 |
| V-     | GND | 地 |
| VIN    | 信号源 | 被测信号 |
| VOUT   | 示波器/ADC | 放大后的信号 |

## CubeMX 配置

- SPI1: Transmit Only Master, CPOL=Low, CPHA=1Edge, Prescaler=8
- PC0: GPIO_Output (片选)

## 使用方法

```c
#include "pga113.h"

PGA113_BusTypeDef    pga_bus;
PGA113_HandleTypeDef pga;

// 初始化
PGA113_BusInitHalSpi(&pga_bus, &hspi1);
PGA113_Init(&pga, &pga_bus, GPIOC, GPIO_PIN_0);

// 设增益
PGA113_SetGainChannel(&pga, PGA113_GAIN_10, PGA113_CH_CH1);  // x10

// 休眠/唤醒
PGA113_Shutdown(&pga);
PGA113_Wakeup(&pga);
```

## 增益档位

| 枚举 | 倍数 |
|------|:----:|
| PGA113_GAIN_1   | ×1 |
| PGA113_GAIN_2   | ×2 |
| PGA113_GAIN_5   | ×5 |
| PGA113_GAIN_10  | ×10 |
| PGA113_GAIN_20  | ×20 |
| PGA113_GAIN_50  | ×50 |
| PGA113_GAIN_100 | ×100 |
| PGA113_GAIN_200 | ×200 |

## 自动量程示例

```c
// 根据 ADC 读数自动切换增益
void AutoRange(uint16_t adc_val)
{
    if      (adc_val < 50)   PGA113_SetGainChannel(&pga, PGA113_GAIN_200, PGA113_CH_CH1);
    else if (adc_val < 100)  PGA113_SetGainChannel(&pga, PGA113_GAIN_100, PGA113_CH_CH1);
    else if (adc_val < 200)  PGA113_SetGainChannel(&pga, PGA113_GAIN_50,  PGA113_CH_CH1);
    else if (adc_val < 500)  PGA113_SetGainChannel(&pga, PGA113_GAIN_20,  PGA113_CH_CH1);
    else if (adc_val < 1000) PGA113_SetGainChannel(&pga, PGA113_GAIN_10,  PGA113_CH_CH1);
    else if (adc_val < 2000) PGA113_SetGainChannel(&pga, PGA113_GAIN_5,   PGA113_CH_CH1);
    else if (adc_val < 3000) PGA113_SetGainChannel(&pga, PGA113_GAIN_2,   PGA113_CH_CH1);
    else                     PGA113_SetGainChannel(&pga, PGA113_GAIN_1,   PGA113_CH_CH1);
}
```

## 实测波形

**信号源设置（7mV 低电平，200 倍放大）**

![信号源](信号源界面设置.jpg)

**示波器 — ×200 增益后输出**

![示波器](示波器显示放大200倍后波形.jpg)
