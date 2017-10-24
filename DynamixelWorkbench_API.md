
# DynamixelWorkbench

## Dynamixel Item
This file has control table of Dynamixel Series (AX, RX, EX, MX, XL, XM, XH, PRO).

## Dynamixel tool Class
This class loads control table in file of Dynamixel item.

## Dynamixel Driver Class
This class includes functions(register, sync and bulk communication) for controlling Dynamixel using [Dynamixel SDK](https://github.com/ROBOTIS-GIT/DynamixelSDK).

## Dynamixel Workbench Class
This class helps control Dynamixel with simple functions. It includes many [examples](https://github.com/ROBOTIS-GIT/OpenCM9.04/wiki/DynamixelWorkbench_Examples) for Dynamixel users.

```C++
class DynamixelWorkbench
{
 ...

 public:
  DynamixelWorkbench();
  ~DynamixelWorkbench();

  bool begin(char* device_name = "/dev/ttyUSB0", uint32_t baud_rate = 57600);
 
  uint8_t  scan(uint8_t *get_id, float protocol_version = 0.0);
  uint16_t ping(uint8_t id, float protocol_version = 0.0);

  bool reboot(uint8_t id);
  bool reset(uint8_t id);

  bool setID(uint8_t id, uint8_t new_id);
  bool setBaud(uint8_t id, uint32_t new_baud);
  bool setPacketHandler(float protocol_version);

  bool ledOn(uint8_t id, int32_t data);
  bool ledOff(uint8_t id);

  bool jointMode(uint8_t id, uint16_t vel = 0, uint16_t acc = 0);
  bool wheelMode(uint8_t id, uint16_t vel = 0, uint16_t acc = 0);
  bool currentMode(uint8_t id, uint8_t cur = 50);

  bool goalPosition(uint8_t id, uint16_t goal);
  bool goalSpeed(uint8_t id, int32_t goal);

  bool regWrite(uint8_t id, char* item_name, int32_t value); // write register
  bool syncWrite(char *item_name, int32_t* value);            // sync write
  bool bulkWrite(void);                                       // bulk write

  int32_t  regRead(uint8_t id, char* item_name);  // read register
  int32_t* syncRead(char* item_name);              // sync read
  int32_t  bulkRead(uint8_t id, char* item_name);  // bulk read

  bool addSyncWrite(char* item_name);
  bool addSyncRead(char* item_name);

  bool initBulkWrite();
  bool initBulkRead();

  bool addBulkWriteParam(uint8_t id, char *item_name, int32_t data);
  bool addBulkReadParam(uint8_t id, char *item_name);
  bool setBulkRead();

  ...
};
```