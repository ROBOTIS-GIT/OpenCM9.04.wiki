## Overview

![](http://support.robotis.com/ko/images/product/auxdevice/controller/opencm9_04/9.04_map.jpg)

**(1) Power Switch**
   * 보드와 다이나믹셀 전원을 on/off하는 스위치 입니다. 단, USB 연결시 보드 전원은 on/off되지 않습니다.

**(2) 직렬 배터리 소켓**
   * LBS-04 리튬 이온 배터리 2개를 직렬 연결하는 커넥터 입니다. 배터리를 2개 직렬 연결한 상태에서 충전할 경우 쇼트위험이 있으므로 반드시 보드와 연결을 분리해서 충전해주세요.


## Specification 

  * CPU : STM32F103CB (ARM Cortex-M3)
  * Operation Voltage : 5V~16V
  * I/O : GPIO 26
  * Timer : 4 ( 16bit )
  * Analog In(ADC) : 10 ( 12bit )
  * Flash : 128 Kbytes
  * SRAM : 20 Kbytes
  * Clock : 72Mhz
  * USB : 1 ( 2.0 Full-Speed ) Micro B type
  * CAN : 1
  * USART : 3
  * SPI : 2
  * I2C(TWI) : 2
  * Debug : JTAG & SWD
  * Dynamixel TTL Bus 3pin : 4
  * SIZE : 27mm X 66.5mm



## Piin Map 

![](http://support.robotis.com/ko/images/product/auxdevice/controller/opencm9_04/opencm9.04_9.png)


Name             | Arduino Pin   || 
---              | ---           |---| 
Serial/SerialUSB | USB Port      || 
Serial1          | D11, D12      |DXL Port| 
Serial2          | A4,  A5       || 
Serial3          | D24, D25      || 
SPI1             | A1, A6, A7    || 
SPI2             | D19, D20, D21 ||
PWM              | A2 ~ D14      ||
ADC              | A0 ~ A9       ||
LED              | D14           ||
EXTI             | A0 ~ D25      ||
I2C              | D24, D25      ||
BUTTON           | D23           ||
5PIN #1          | D2, D6, D7    ||
5PIN #2          | D3, D8, D9    ||
5PIN #3          | D0, D10, D11  ||
5PIN #4          | D1, D12, D13  ||
4PIN UART        | D1, D12, D13  | Serial2 |