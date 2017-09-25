
## DynamixelWorkbench Class

```C++
class DynamixelWorkbench
{
 private:
  DynamixelDriver driver_;
  char dxl_[64];

 public:
  DynamixelWorkbench();
  ~DynamixelWorkbench();

  bool begin(char* model_series, char* device_name = "/dev/ttyUSB0", uint32_t baud_rate = 57600);

  uint8_t  scan(uint8_t *get_id);
  uint16_t ping(uint8_t id);

  bool reboot(uint8_t id);
  bool reset(uint8_t id);

  bool setID(uint8_t id, uint8_t new_id);
  bool setBaud(uint8_t id, uint32_t new_baud);

  bool jointMode(uint8_t id, uint16_t accel = 0, uint16_t vel = 0);
  bool wheelMode(uint8_t id, uint16_t accel = 0, uint16_t vel = 0);

  bool goalPosition(uint8_t id, uint16_t goal);
  bool goalSpeed(uint8_t id, int32_t goal);

 private:
  bool setOperatingMode(uint8_t id);  //TODO
};
```