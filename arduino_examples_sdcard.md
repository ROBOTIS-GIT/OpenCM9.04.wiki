## 개요
아두이노 IDE에는 기본적으로 SPI 라이브러리를 이용한 SD카드 제어 라이브러리가 포함되어 있다. OpenCM9.04는 기본 SD 라이브러리를 지원하고 있다. 

## 회로연결

- OpenCM9.04 SPI 포트 

![](https://http://support.robotis.com/ko/images/product/auxdevice/controller/opencm9_04/opencm9.04_9.png)

- SD 카드 연결

![](https://https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/sdcard_bb.png)




## 아두이노 코드
Servo라이브러리 예제이며 OpenCM9.04의 A2핀을 사용한다. 입력 값의 범위는 0~180도이다. 

```C++
#include <Servo.h>

Servo myservo;  // create servo object to control a servo


void setup() {
  myservo.attach(A2);  // attaches the servo on pin 2 to the servo object
}

void loop() {  
  myservo.write(0);                    // sets the servo position according to the scaled value
  delay(1000);                         // waits for the servo to get there
  myservo.write(180);                  // sets the servo position according to the scaled value
  delay(1000);                         // waits for the servo to get there
}
```
