# Fabless-internship-5th

## Information

- **Name**: Jeong Gwang Geun
- **Program**: Fabless Jump-up Work Experience Program
- **Organizer**: Korea Fabless Industry Association (KFIA)
- **Period**: 2026.11.16 ~ 2026.12.23
- **Location**: [PIXELPLUS, Seongnam, South Korea](https://www.pixelplus.com/announcement/directions)
- **Program Repository**: [Fabless Academy - 5th](https://github.com/Fabless-Academy/class-26-05)
- **Program Information**: [KFIA - Fabless Jump-up Program](https://www.k-fabless.com/kr/business/view/9491)

## About

전자공학을 전공했으며, 시스템반도체와 임베디드 시스템 개발에 관심을 가지고 있습니다.

학부 과정에서 C, C++, 자료구조 및 알고리즘, 임베디드 시스템, 딥러닝 등을 학습하며 하드웨어와 소프트웨어의 기초를 다졌습니다. 이후 다양한 프로젝트를 수행하며 소프트웨어 구현뿐 아니라 하드웨어의 동작 원리와 시스템 간 데이터 전달 구조를 이해하는 경험을 쌓았습니다.

특히 SoC 및 FPGA 기반 프로젝트를 통해 디지털 시스템의 구성 요소와 인터페이스 구조에 관심을 갖게 되었습니다. Verilog를 활용한 RTL 설계, AXI 인터페이스 구성, FPGA 기반 시스템 구현 등을 경험하며 설계한 기능이 실제 하드웨어 환경에서 어떻게 동작하는지 확인하는 과정에 집중하고 있습니다.

현재는 기존의 전자공학 및 소프트웨어 개발 경험을 바탕으로 시스템반도체, FPGA, 임베디드 소프트웨어 분야의 기술 역량을 확장하고 있습니다.

## Technical Interests

<details>
<summary><strong>System Semiconductor</strong></summary>

- SoC Architecture 및 주요 하드웨어 구성 요소 이해
- Processor, Memory, Bus 등 시스템 내부 구조 학습
- AXI 및 APB 기반 인터페이스 구조 분석
- 하드웨어 모듈 간 데이터 전달 및 제어 흐름 이해

</details>

<details>
<summary><strong>FPGA & RTL Design</strong></summary>

- Verilog HDL 기반 디지털 회로 설계
- RTL 모듈 구현 및 기능 검증
- FPGA 기반 하드웨어 구현 및 보드 테스트
- 시뮬레이션을 통한 설계 결과 분석
- 타이밍 제약과 하드웨어 리소스를 고려한 설계

</details>

<details>
<summary><strong>Embedded Systems</strong></summary>

- C/C++ 기반 임베디드 소프트웨어 개발
- MCU 및 주변 장치 제어
- UART, SPI, I2C 등 통신 인터페이스 이해
- 센서 데이터 수집 및 처리
- 하드웨어와 소프트웨어 간 인터페이스 구현

</details>

<details>
<summary><strong>AI Semiconductor</strong></summary>

- 딥러닝 및 컴퓨터 비전 기술 활용
- YOLO 기반 객체 탐지 모델 구현 경험
- AI 추론 과정과 데이터 처리 구조 이해
- FPGA 및 SoC 기반 AI 가속 기술 학습
- 엣지 디바이스 환경에서의 AI 활용 및 최적화

</details>

## Project Experience

<details>
<summary><strong>Telechips</strong> — Zonal Architecture 기반 주행 위험 판단 및 IVI 연동 시스템</summary>

**개인 프로젝트 · Python, Qt, D3-G, AI-G, VCP-G**

교육용 시스템에서 제공하는 YOLOv8s 객체 검출, LaneAF 차선 인식, SORT 추적 결과를 활용해 인접 차로를 달리는 차량과 자차 차로에 끼어드는 차량을 구분했습니다. 판단 결과를 IVI 경고와 모형차 출력에 연결했습니다.

#### 끼어들기 판정과 검출 누락 처리

- 차량 박스 하단 중앙의 높이에서 좌우 차선 위치를 구하고, 차로 상대 위치를 `r = (차량 x - 왼쪽 차선 x) / (오른쪽 차선 x - 왼쪽 차선 x)`로 계산했습니다.
- 같은 Track ID가 차로 밖에서 2회 이상 관측된 뒤 안쪽으로 8px 이상 이동하고 차로 안에서 2회 연속 확인되면 진입 방향을 표시했습니다.
- 우측 끼어들기 영상에서 같은 차량이 추론 결과 8개에서 연속으로 누락돼 경고가 나오지 않았습니다. 확정된 차로 밖 이력을 최대 9회 누락까지 유지하고, 재검출 후 차로 안 관측 횟수는 새로 세도록 수정했습니다.

#### 시나리오별 검증

| 시나리오 | 검증 방식 | 확인 결과 |
| --- | --- | --- |
| 우측 끼어들기 | 실제 주행 영상 추론 및 기록 재처리 | 수정 후 두 방식 모두 우측 진입 경고 확인 |
| 좌우 끼어들기 | 판정 함수에 합성 좌표 입력 | 20건 모두 진입 방향과 일치하는 경고 발생 |
| 차량 위치 고정, 차선 경계만 이동 | 합성 좌표 입력 | 20건 중 경고 0건 |
| 연속 10회 검출 누락 후 재등장 | 좌우 각 1건 합성 | 2건 모두 이전 이력에 의한 경고 없음 |
| 보행자 위험 | 보드·IVI 시연 및 모의 시험 | 경고 표시, 감속·정지 명령 생성 및 LED 출력 확인 |

합성 시험은 좌우 각 방향에서 누락 횟수를 0~9회로 바꿨습니다. 진입 시 차량 중심은 안쪽으로 40px 이동했고, 대조군은 중심을 고정했습니다. 두 조건 모두 상대 위치는 왼쪽에서 −0.1 → 0.1, 오른쪽에서 1.1 → 0.9로 바꿨습니다. 실영상 검출률과 전체 경고 지연시간은 측정하지 않았습니다.

</details>

<details>
<summary><strong>NEXTCHIP APACHE6</strong> — 멀티 카메라 기반 상황 인지형 주행·하차 안전 보조와 통합 대시보드</summary>

**팀 프로젝트 · 전방 보행자 위험 판단 및 경고 담당 · C/C++, Linux, SQLite**

통합 시스템에서 YOLOv8s가 검출한 사람과 차량을 SDK의 ByteTrack으로 추적하고, 보행자별 이동 이력으로 주행 경로 진입과 가림을 판단하는 로직을 구현했습니다.

#### 전방 경고와 보행자 기억

- **진입 예측** — 같은 ID의 검출 박스 하단 중앙을 발 위치로 사용했습니다. 촬영 시각과 위치 변화로 속도를 구하고, 1초 안에 주행 경로에 들어올 것으로 예상되면 주의를 표시했습니다.
- **근접 경고** — 경로 안에서 첫 관측 후 0.1초 이상 지나고 2회 이상 확인된 근접 보행자에게 경고했습니다. 여러 명이면 가장 높은 경고 단계와 이유를 표시했습니다.
- **경계 흔들림 완화** — 발 위치가 화면 높이의 76%에 도달하면 근접 상태로 전환하고, 이후에는 74%를 유지 기준으로 적용했습니다. 240px 높이의 예시에서 발 위치가 185px에서 181px로 돌아와도 경고가 유지됩니다.
- **가림 처리** — 0.2초 이상, 3회 이상 관측된 보행자가 같은 차량과 점차 겹치다 사라지면 차량 기준으로 최대 2초간 위치를 추정했습니다. 추정 영역이 경로와 겹치면 주의까지만 표시했습니다.

#### 전방 단독 시연 및 보드 시험

- 상대 위치를 탑뷰에 표시하고 현재 횡속도로 1.4초간 이동할 거리를 점선으로 나타냈습니다. 경고 전후 최대 3초씩의 영상과 이벤트 정보를 SQLite에 저장하고 최근 12개 클립을 순환 보관하도록 구현했습니다.
- APACHE6에서 동일한 JAAD 0129 영상 77프레임을 15 FPS로 입력해 모델별로 8회씩 시험했습니다. 두 모델 모두 8회 전부 경고했고, 원본 영상 기준 첫 경고 시점의 중앙값은 TRICHIMERA 1.00초, YOLOv8s 1.23초였습니다.

한 장면을 반복한 단독 시험으로 모델별 처리 프레임이 달랐습니다. 첫 경고 시점은 영상 내 사건의 시각이며, 실제 시스템 지연시간이나 검출 정확도를 나타내지 않습니다. 최종 통합 시연에는 YOLOv8s를 사용했습니다.

</details>

<details>
<summary><strong>V-TRAX Vision-AI-SoC</strong> — Zynq-7000 기반 FPGA 영상 처리 시스템</summary>

- Zynq-7000 및 Zybo Z7-20 기반 시스템 구성
- AXI4-Lite 인터페이스를 활용한 하드웨어 모듈 제어
- INT8 연산을 위한 4×4 Systolic Array 구현
- 카메라 입력 기반 영상 데이터 처리 구조 구성
- FPGA와 소프트웨어 간 데이터 연동 및 동작 검증

</details>

<details>
<summary><strong>Smart Streetlight System</strong> — 센서 및 AI 기반 보행자 사고 예방 시스템</summary>

- Arduino 및 PIR 센서를 활용한 보행자 감지 기능 구현
- AI 비전 센서를 활용한 객체 인식 기능 구성
- Android 애플리케이션 및 UDP 통신 연동
- 백그라운드 서비스와 사용자 알림 기능 구현
- 센서 민감도 및 주변 환경에 따른 오작동 테스트

</details>

<details>
<summary><strong>AI-based Object Detection Service</strong> — YOLO 기반 객체 탐지 서비스</summary>

- Python 및 YOLO 기반 객체 탐지 모델 활용
- Django 기반 백엔드 API 개발
- AWS 환경을 활용한 서비스 구성
- AI 모델과 웹 서비스 간 데이터 연동
- 팀 프로젝트에서 백엔드 개발 및 협업 경험

</details>