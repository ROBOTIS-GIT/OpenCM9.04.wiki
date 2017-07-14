## 개요
Servo 라이브러리를 이용하여 RC에서 사용하는 RC용 서보를 구동한다. RC 서보용 라이브러리는 OpenCM9.04의 하드웨어 타이머를 사용하고 있으며 PWM 출력핀에 연결하여 사용 가능한다. A2 ~ D14핀이 PWM 출력 핀이다. 


## 회로연결

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCM9.04/servo_bb.png)



## 아두이노 코드
아래 예제는 아두이노에서 제공하는 기본 tone예제에서 Buzzer핀만 변경한 것으로 Buzzer를 이용하여 멜로디를 연주한다. 

```C++
#include "pitches.h"

int buzzer_pin = A0;

// notes in the melody:
int melody[] = {
  NOTE_C4, NOTE_G3, NOTE_G3, NOTE_A3, NOTE_G3, 0, NOTE_B3, NOTE_C4
};

// note durations: 4 = quarter note, 8 = eighth note, etc.:
int noteDurations[] = {
  4, 8, 8, 4, 4, 4, 4, 4
};

void setup() {
  // iterate over the notes of the melody:
  for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second
    // divided by the note type.
    //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
    int noteDuration = 1000 / noteDurations[thisNote];
    tone(buzzer_pin, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.
    // the note's duration + 30% seems to work well:
    int pauseBetweenNotes = noteDuration * 1.30;
    delay(pauseBetweenNotes);
    // stop the tone playing:
    noTone(buzzer_pin);
  }
}
```
