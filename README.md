<div align="center">

[![시연 영상](https://img.youtube.com/shorts/XCVWKAqvQ0w/hqdefault.jpg)](https://www.youtube.com/shorts/XCVWKAqvQ0w)

**무인 점포에서 주문부터 제조, 서빙까지 전 과정을 자동화한 서비스 로봇 시스템**

</div>

## 서비스 소개

기존 무인 점포는 인건비를 절감하고 24시간 운영할 수 있다는 장점이 있지만, 대부분 단일 기능 자판기 형태에 머물러 있어 메뉴 확장성과 일정한 품질 유지에 한계가 있습니다. 이러한 제약을 해결하기 위해 하나의 다관절 로봇팔로 다양한 제조 작업을 수행하고, 주문부터 서빙까지 매장 운영 전 과정을 자동화하는 시스템을 기획했습니다.

전체 시스템은 통합 관리 시스템, 수직 5축 다관절 제조 로봇, 자율주행 서빙 로봇의 세 파트로 나누어 구현했습니다. HTML·CSS·JavaScript 기반 키오스크와 RFID 결제로 접수된 주문 정보를 Firebase와 Ubuntu 22.04·ROS·MQTT 통신으로 로봇에 전달하고, SolidWorks 설계와 3D 프린팅으로 제작한 5축 로봇팔을 C/C++·OpenCR·Dynamixel(MX 시리즈) 기반 정·역기구학 위치 제어 및 전 축 동기화 제어로 구동했습니다. 제조가 완료되면 YD LiDAR 기반 2D SLAM과 IMU 센서를 적용한 4륜 서빙 로봇이 장애물을 회피하며 목표 테이블까지 전달하도록 통합했습니다.

## 주요 기능 소개

### 1. 통합 관리 시스템

웹 키오스크에서 메뉴와 옵션을 선택하고 RFID로 결제하면, 주문 정보를 Firebase와 ROS 통신을 통해 제조·서빙 로봇에 실시간으로 전달합니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

### 2. 제조 로봇

전달받은 주문에 맞춰 역기구학으로 5축 관절 각도를 산출하고, Dynamixel 모터의 속도·가감속을 동기 제어해 목표 좌표로 정밀하게 이동하며 메뉴를 제조합니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

### 3. 서빙 로봇

제조가 완료된 메뉴를 받아 YD LiDAR 기반 2D SLAM으로 매장 맵과 최적 경로를 계산하고, 장애물을 회피하며 목표 테이블까지 자율주행으로 서빙합니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

## 인프라

<img width="447" height="447" alt="images" src="https://github.com/user-attachments/assets/85b2baf8-fc28-404c-b014-687192dd26d1" />

## 팀원 소개

| 팀장 | 다관절 로봇 제어 | 서빙 로봇 제어 | 통신 연동 | 키오스크 UI | 기구 설계 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 이홍진 | 이준혁 | 최민규 | 최원섭 | 곽동현 | 김진환 |
