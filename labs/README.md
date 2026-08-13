# SystemVerilog Testbench & Verification Labs (Vivado Adaptation)
- "VCS를 활용한 SystemVerilog Testbench 및 검증 방법론"의 실습 과정입니다.
- 기존 VCS 기반의 실습 환경을 Xilinx Vivado 시뮬레이터 환경으로 마이그레이션하여 테스트벤치 아키텍처 및 OOP 기반 검증 방법론을 학습하고 동작을 확인했습니다.

## 🛠️ 개발 및 검증 환경 (Environment)
- Simulator: Xilinx Vivado (2020.2)
- Language: SystemVerilog 

## 🔌 검증 대상 (DUT)
![router](../image/router.png)

## 📂 실습 목차 및 코드 구조 (Lab Directory)

| **Lab** | **요약** | **주요 구현 및 검증 내용** |
| :--- | :--- | :--- |
| **lab01** | SV 검증 기초 | 16x16 Router Interface 정의 및 Vivado 시뮬레이션 환경(xvlog/xelab) 세팅 |
| **lab02** | OOP 기초 및 멀티스레드 제어 | Driver/Transactor 구현 |
| **lab03** | 객체 무작위화(Randomization) | Packet 클래스 설계 |

## 💡이슈
- [내부 파이프라인 지연(Latency)과 패딩 찌꺼기](https://github.com/EunSeongL/SystemVerilog-TestBench/blob/main/labs/lab1/issue.md)

## 💡VCS vs Vivado 차이점