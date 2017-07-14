### 드라이버 파일 다운로드
- 아래 링크에서 드라이버를 다운로드 합니다.
  - https://github.com/ROBOTIS-GIT/OpenCM9.04/blob/master/arduino/opencm_arduino/tools/driver/opencm_driver.zip

### OpenCM9.04를 PC와 연결
- USB 드라이버 설치를 위해서 간단히 아래와 같이 PC와 OpenCM9.04를 USB 케이블을 통해 연결합니다.
- 단 USB 허브에서 다수의 USB 장치와 함께 연결하는 경우는 되도록 피하고 가급적 PC와 직접 연결하는 방법을 추천합니다. 간혹 허브에서 전류가 충분하지 않으면 다운로드를 실패하는 경우가 발생합니다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows3.png)

### 드라이버 설치 

- Window8,10의 경우 "시작설정-> 업데이트 복구-> 복구-> 고급시작옵션-> 문제해결-> 고급옵션-> 시작설정-> 다시시작-> 7)드라이버 서명 하지 않음 선택 후 재부팅" 설정 후 관리자 권한으로 설치 하시기 바랍니다.
- 이전 단계에서 OpenCM 보드와 PC를 연결하면 아래와 같이 장치관리자에서 “ROBOTIS Virtual COM Port”라는 장치가 나타납니다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows4.png)

- 그 장치를 선택하고 “마우스 오른쪽 버튼 -> 드라이버 소프트웨어 업데이트”를 실행 합니다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows5.png)

- 다음으로 “컴퓨터에서 드라이버 소프트웨어 찾아보기”를 선택한다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows6.png)

- “찾아보기”를 클릭해서 위에서 다운로드한 드라이버 압축파일을 해제한 디렉토리를 지정한다
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows7.png)

- 다음을 클릭하면 설치가 진행된다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows8.png)

- 성공적으로 USB 드라이버를 설치하였다면 아래와 같이 “드라이버 소프트웨어를 업데이트했습니다”라는 창이 나타난다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows9.png)

- 여기서 중요한 점은 장치관리자에서 방금 설치하였던 ROBOTIS Virtual COM Port가 COM 포트가 몇 번인지 확인해야 한다.
다른 USB의 포트에 연결하면 COM포트의 번호가 변경될 수 있으니 다른 포트에 연결했다면 다시 확인하고 다운로드를 해야한다.
![](http://support.robotis.com/ko/images/product/opencm/os/opencm9.04_windows10.png)


