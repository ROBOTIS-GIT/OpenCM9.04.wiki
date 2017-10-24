# Position

This example shows position control using Dynamixel.
You need to set parameters of BAUDRATE and ID.
**begin** function set an portHandler and **ping** function get an item of connected Dynamixel. 
**jointMode** function make joint(position) mode.
If Dynamixel is set correctly, **goalPosition** function make it move to position.

```C++
#include <DynamixelWorkbench.h>

#define DXL_BUS_SERIAL1 "1"            //Dynamixel on Serial1(USART1)  <-OpenCM9.04
#define DXL_BUS_SERIAL2 "2"            //Dynamixel on Serial2(USART2)  <-LN101,BT210
#define DXL_BUS_SERIAL3 "3"            //Dynamixel on Serial3(USART3)  <-OpenCM 485EXP
#define DXL_BUS_SERIAL4 "/dev/ttyUSB0" //Dynamixel on Serial3(USART3)  <-OpenCR

#define BAUDRATE  1000000
#define DXL_ID    1

DynamixelWorkbench dxl_wb;

void setup() 
{
  Serial.begin(57600);
  while(!Serial);

  dxl_wb.begin(DXL_BUS_SERIAL3, BAUDRATE);
  dxl_wb.ping(DXL_ID);

  dxl_wb.jointMode(DXL_ID);
}

void loop() 
{
  dxl_wb.goalPosition(DXL_ID, 0);
  
  delay(2000);

  dxl_wb.goalPosition(DXL_ID, 2000);

  delay(2000);
}
```