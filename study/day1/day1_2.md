# [Synopsys] VCS를 활용한 SystemVerilog Testbench 및 검증 방법론 

## SystemVerilog Testbench Environment

### Output Skew & Input Skew

#### Output Skew (출력 스큐 - TB에서 DUT로 Drive)
- DUT의 입력 핀에 데이터를 전달할 때 사용하는 Launch 플립플롭의 clk2q 지연 시간(Clock-to-Q delay)
- default 값은 #0
- 동작 : 클록 에지가 발생한 후 Output Skew 시간만큼 지난 시점에 데이터를 출력(Drive).

#### Input Skew (입력 스큐 - DUT에서 TB로 Capture)
- DUT의 출력 핀에서 데이터를 읽어올(Sample) 때, 데이터를 동기화하여 안전하게 캡처하기 위한 Setup Time
- default 값은 #1
  - #1 이란? 시뮬레이션의 현재 클록 에지 직전의 신호 상태를 샘플링한다는 의미
- 동작 : 클록 에지가 치기 직전의 안정된 값을 가져오기 때문에, 신호가 변화하는 시점과 샘플링 시점이 겹쳐서 발생하는 Race Condition을 완전히 방지

### SystemVerilog Scheduling (5 major regions)
- RTL 실행과 테스트벤치 실행의 타임 슬롯 영역을 분리해 두었기 때문에, SystemVerilog에서는 기존 Verilog에서 빈번히 발생하던 TB-RTL 간 Race Condition이 발생하지 않는다!<br>

- Preponed Region : 신호 변화가 일어나기 바로 전의 값을 샘플링
- Active Region : RTL 코드 시뮬레이션 수행 단계
- Observed Region : 
- Reactive Region : SystemVerilog 테스트벤치 코드(program 블록)를 실행 단계
- Postponed Region : 타임 슬롯의 모든 실행이 끝난 후 값을 출력하거나 읽어오는 단계

### Synchronous Drive 동작 및 타이밍
- Clocking block을 통한 신호 구동은 일반 대입문과 달리 클록 에지 및 Output Skew에 맞추어 실제 신호 변경이 일어난다.

#### Synchronous Drive 2가지 규칙
1. Drive must be non-blocking (<=)
2. Driving of input signal is not allowed (Input 신호 드라이브 불가)

### Sampling Synchronous 동작
- Clocking Block에서 신호를 읽어올 때는 "가장 최근 클록 이벤트에서 이미 샘플링된 값"을 가져온다.

#### Sampling Synchronous 3가지 규칙
1. variable = interface.cb.signal; 형태 사용
2. Avoid non-blocking assignment (Non-blocking 연산자 사용 금지)
3. Sampling of output signal is not allowed (Output 신호 샘플링 불가)


### Clocking Block 변수의 레벨 민감(Level Sensitive) 동기화 시 주의해야 할 점
- SystemVerilog 표준 명세(LRM)에서는 Clocking Block 신호에 대해 레벨 민감 이벤트(예: wait 구문)를 사용할 때의 시뮬레이션 스케줄링 영역을 명확히 정의해 두지 않았다.
- program과 module 사이에서 신호 감지 타이밍이 어긋날 수 있다.
- 시뮬레이터 종류(VCS, Vivado, ModelSim)에 따라 동작 방식이 달라져 예상치 못한 버그가 발생한다.
- **신호의 상태(Level)를 보기 전에 반드시 (클록(Clock) 이벤트에 먼저 동기화)시킨 후 (조건 검사)를 수행!!!**

```sv
// 올바른 방식
if (rtr_io.cb.frameo_n[7] !== 1'b0)
    @(rtr_io.cb iff (rtr_io.cb.frameo_n[7] === 1'b0));
```

```sv
// 잘못된 방식
wait (rtr_io.cb.frameo_n[7] === 1'b0); 
```

- Clocking Block 신호(cb.frameo_n)에 wait를 직접 사용하면, 클록 에지와 상관없이 아무 시점에나 트리거될 수 있어 시뮬레이터마다 동작이 달라지는 스케줄링 오류를 일으킨다.

### SystemVerilog 문법 정리
- @() : Event Control - 이벤트가 발생할 때까지 대기
- ===, !== : 4-state 값을 비교하는 연산자
- iff : 이벤트 제어문 뒤에 붙고 (클럭 엣지 발생 & 조건문 참)일 때, 대기 상태 해제
