# RS485 센서 데이터 수집 및 중계 시스템

## 개요

RS485 센서 2개의 데이터를 수신하여 LCD에 표시하고, 상위장치로 재전송하는 중계 시스템.

두 개의 보드가 역할을 분담하여 동작한다.

| 보드 | 역할 |
|------|------|
| **XIAO RP2040** + RS485 브레이크아웃 보드 | 센서 데이터 수신 (RS485 마스터) |
| **RP2350-LCD-4** (Waveshare) | 데이터 LCD 표시 + 상위장치 RS485 송신 |

## 시스템 구성도

```
                         UART (시리얼)              RS485 (온보드)
[센서1 addr:0x01] ──┐                          ┌──────────────────┐
                    ├── RS485 ── [XIAO RP2040] ── UART ── [RP2350-LCD-4] ──→ 상위장치
[센서2 addr:0x02] ──┘            + 브레이크아웃         │              │
                                                       │   4" LCD     │
                                                       │  센서값 표시  │
                                                       └──────────────┘
```

## 하드웨어 상세

### 1. XIAO RP2040 (센서 수신부)

| 항목 | 스펙 |
|------|------|
| MCU | RP2040 (듀얼코어 Cortex-M0+, 133MHz) |
| SRAM | 264KB |
| Flash | 2MB |
| 동작전압 | 3.3V |
| 입력전원 | 5V (USB-C 또는 브레이크아웃 보드 경유) |

**핀 배치:**

| 기능 | 핀 | GPIO | 비고 |
|------|-----|------|------|
| RS485 TX | D5 | GPIO7 | 브레이크아웃 보드 UART0 |
| RS485 RX | D4 | GPIO6 | 브레이크아웃 보드 UART0 |
| RS485 DE/RE | D2 | GPIO4 | HIGH=송신, LOW=수신 |
| RP2350 연결 TX | D0 | GPIO0 | UART1 → RP2350 수신 |
| RP2350 연결 RX | D1 | GPIO1 | UART1 ← RP2350 송신 |

### 2. RS485 브레이크아웃 보드 (Seeed 113991354)

| 항목 | 스펙 |
|------|------|
| 트랜시버 IC | TP8485E (Half-duplex) |
| 인터페이스 | UART (TX/RX) + DE/RE 제어 |
| 전원 | 5V IN/OUT 스위치 |
| 종단저항 | 120ohm 온보드 스위치 (ON/OFF) |
| 최대 통신 거리 | 1200m |
| 터미널 | 3핀 (A+, B-, GND 또는 VCC) |

### 3. RP2350-LCD-4 (표시 + 송신부) — Waveshare

| 항목 | 스펙 |
|------|------|
| MCU | RP2350B (듀얼코어 Cortex-M33 / Hazard3 RISC-V, 150MHz) |
| SRAM | 520KB |
| Flash | 16MB |
| LCD | 4인치 480x480 IPS, 65K 컬러 |
| 터치 | 정전식 5포인트 터치 (터치 버전, I2C 제어) |
| RS485 | 온보드 내장 (트랜시버 포함) |
| CAN | 온보드 내장 |
| I2C | 온보드 커넥터 |
| IMU | 6축 (3축 가속도 + 3축 자이로) |
| RTC | 온보드 |
| TF 카드 | SDIO 인터페이스 |
| 배터리 | 3.7V 리튬배터리 충방전 헤더 (MX1.25) |
| 동작전압 | 3.3V |
| 입력전원 | 5V (USB-C) |

> **주의**: RP2350-LCD-4의 RS485/UART 핀맵은 공식 github 레포 미공개 상태.
> 보드 수령 후 회로도 또는 실크스크린에서 확인 필요.

**구매 링크:**
- [AliExpress - Waveshare RP2350 4인치 디스플레이 개발보드](https://ko.aliexpress.com/item/1005003108463694.html)
- [Waveshare 공식 제품 페이지](https://www.waveshare.com/rp2350-lcd-4.htm)
- [Waveshare Wiki](https://www.waveshare.com/wiki/RP2350-Touch-LCD-4)

### 4. 보드 간 연결 (UART)

```
XIAO RP2040 (UART1)       RP2350-LCD-4
    TX (D0)  ──────────→  RX (GPIOxx)  ← 보드 수령 후 확인
    RX (D1)  ←──────────  TX (GPIOxx)  ← 보드 수령 후 확인
    GND      ────────────  GND
```

- 둘 다 3.3V 로직이므로 레벨 변환 불필요, 직결 가능

## 전원 구성

입력 전원: **DC 12V**

```
DC12V 입력
  │
  ├─→ 센서1 (센서 동작 전압에 맞게 공급)
  ├─→ 센서2
  │
  └─→ DC-DC 벅 컨버터 (12V → 5V)
        │
        ├─→ XIAO RP2040 (브레이크아웃 보드 5V IN 경유)
        │     └ 5V IN/OUT 스위치를 IN으로 설정
        │
        └─→ RP2350-LCD-4 (USB-C 5V 또는 VSYS 핀)
```

**벅 컨버터 추천:** LM2596 또는 MP1584 모듈 (12V→5V, 2A 이상)

> **참고**: 센서가 24V 전용이면 DC24V 어댑터로 변경하고, 벅 컨버터를 24V→5V로 교체

## 동작 흐름

### XIAO RP2040 (센서 수신부)

```
setup:
  - UART0 초기화 (RS485 센서 통신, 9600 또는 센서 보레이트)
  - UART1 초기화 (RP2350 연결, 115200)
  - DE/RE 핀 (D2) 출력 설정, 기본 LOW (수신 모드)

loop:
  1. DE/RE → HIGH (송신 모드)
  2. UART0 → 센서1 (addr 0x01) Modbus RTU 요청 전송
  3. DE/RE → LOW (수신 모드)
  4. UART0 ← 센서1 응답 수신 → 데이터 파싱/저장
  5. DE/RE → HIGH (송신 모드)
  6. UART0 → 센서2 (addr 0x02) Modbus RTU 요청 전송
  7. DE/RE → LOW (수신 모드)
  8. UART0 ← 센서2 응답 수신 → 데이터 파싱/저장
  9. UART1 → RP2350-LCD-4로 센서 데이터 패킷 전송
  10. 일정 주기 대기 후 반복
```

### RP2350-LCD-4 (표시 + 송신부)

```
setup:
  - UART 초기화 (XIAO 수신, 115200)
  - RS485 초기화 (상위장치 송신)
  - LCD 초기화 (LVGL 또는 직접 드라이버)

loop:
  1. UART ← XIAO로부터 센서 데이터 패킷 수신
  2. 데이터 파싱
  3. LCD 화면에 센서1, 센서2 데이터 표시 (갱신)
  4. 온보드 RS485 → 상위장치로 데이터 송신
  5. 반복
```

## 통신 프로토콜

### 1. 센서 ↔ XIAO (RS485 / Modbus RTU)

| 항목 | 설정 |
|------|------|
| 프로토콜 | Modbus RTU |
| 센서1 슬레이브 주소 | `0x01` |
| 센서2 슬레이브 주소 | `0x02` |
| 보레이트 | 센서 스펙에 따름 (일반적으로 9600) |
| 데이터 포맷 | 8N1 (8비트, 패리티 없음, 스톱비트 1) |
| 기능 코드 | `0x03` (Read Holding Registers) 또는 `0x04` (Read Input Registers) |

### 2. XIAO ↔ RP2350 (UART 시리얼)

자체 패킷 프로토콜 (안):

```
[STX][센서ID][데이터길이][데이터...][CRC16][ETX]

  STX     : 0x02 (패킷 시작)
  센서ID  : 0x01 또는 0x02
  데이터길이: 데이터 바이트 수
  데이터   : 센서 측정값 (float 또는 int16)
  CRC16   : CRC-16 체크섬
  ETX     : 0x03 (패킷 끝)
```

| 항목 | 설정 |
|------|------|
| 보레이트 | 115200 |
| 데이터 포맷 | 8N1 |

### 3. RP2350 → 상위장치 (RS485)

| 항목 | 설정 |
|------|------|
| 프로토콜 | Modbus RTU 슬레이브 또는 자체 프로토콜 |
| 보레이트 | 상위장치 스펙에 따름 |
| 데이터 포맷 | 8N1 |

## 부품 목록 (BOM)

| 부품 | 수량 | 비고 | 상태 |
|------|------|------|------|
| XIAO RP2040 (Seeed) | 1 | 센서 수신 전용 | |
| RS485 브레이크아웃 보드 (Seeed 113991354) | 1 | XIAO 장착용, TP8485E | |
| RP2350-LCD-4 (Waveshare) | 1 | 표시 + RS485 송신 | 주문 완료 |
| DC-DC 벅 컨버터 (12V→5V) | 1 | LM2596 또는 MP1584, 2A+ | |
| DC12V 어댑터 | 1 | | |
| 점퍼선 | 3 | XIAO↔RP2350 UART (TX, RX, GND) | |
| RS485 케이블 (2선) | 적당량 | A+, B- 연결 | |
| 120ohm 종단저항 | 필요시 | 브레이크아웃 보드 스위치로 대체 가능 | |

## 주의사항

1. **RS485 Half-duplex**: DE/RE 핀으로 송수신 전환 필수. 송신 후 수신 모드로 전환 시 약간의 딜레이 필요.
2. **같은 버스**: 센서 2개는 같은 RS485 버스에 연결하고 Modbus 주소로 구분.
3. **종단저항**: 브레이크아웃 보드의 120ohm 종단저항 스위치 → 버스 끝단이면 ON.
4. **전압 레벨**: XIAO RP2040 (3.3V) ↔ RP2350-LCD-4 (3.3V) → 직결 가능, 레벨 변환 불필요.
5. **센서 전원**: 산업용 RS485 센서는 보통 12V 또는 24V. 센서 스펙 확인 후 전원 구성.
6. **RP2350-LCD-4 핀맵**: 공식 github 레포 미공개. 보드 수령 후 회로도/실크스크린 확인 필수.

## TODO

- [ ] 센서 모델 확정 → Modbus 레지스터 맵 확인
- [ ] 상위장치 통신 프로토콜 확정 (Modbus 슬레이브 or 자체 프로토콜)
- [ ] RP2350-LCD-4 수령 후 RS485/UART 핀맵 확인 (회로도/실크스크린)
- [ ] RP2350-LCD-4 수령 후 여유 UART 핀 확인 (XIAO 연결용)
- [ ] XIAO↔RP2350 간 UART 통신 패킷 프로토콜 확정
- [ ] XIAO 펌웨어 개발 (Arduino/MicroPython)
  - [ ] Modbus RTU 마스터 구현
  - [ ] 센서 폴링 + 데이터 파싱
  - [ ] UART1 데이터 전송
- [ ] RP2350 펌웨어 개발 (C/C++ SDK / MicroPython)
  - [ ] UART 데이터 수신/파싱
  - [ ] LCD 화면 UI 설계 (LVGL 또는 직접 드라이버)
  - [ ] 온보드 RS485 상위장치 송신
- [ ] 전원부 설계 및 테스트 (12V→5V 벅 컨버터)
- [ ] 케이스/외함 설계 (필요시)

## 참고 링크

- [Seeed XIAO RP2040](https://wiki.seeedstudio.com/XIAO-RP2040/)
- [Seeed RS485 브레이크아웃 보드 Wiki](https://wiki.seeedstudio.com/XIAO-RS485-Expansion-Board/)
- [Waveshare RP2350-LCD-4 제품 페이지](https://www.waveshare.com/rp2350-lcd-4.htm)
- [Waveshare RP2350-Touch-LCD-4 Wiki](https://www.waveshare.com/wiki/RP2350-Touch-LCD-4)
- [RP2350 데이터시트 (Raspberry Pi)](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)
