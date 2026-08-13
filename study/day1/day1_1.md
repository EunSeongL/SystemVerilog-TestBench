# [Synopsys] VCS를 활용한 SystemVerilog Testbench 및 검증 방법론 

## SystemVerilog Testbench Environment

### 검증 목표
- RTL 설계 코드가 스펙에 부합하는지 확인
- RTL 코드에는 Bad(버그)가 존재하는데 테스트벤치에는 Pass 로 나오는 치명적인 상황이 있다.

#### Test Environment
- 디버깅이 용이한 구조여야 하고 False Positives를 피해야 한다.

#### Test Requirement
- 기능 커버리지 달성 (Achieve Functional Coverage)
  - 검증되지 않은 영역이 남지 않도록 하는 것
- 코너 케이스 도달 (Reach Corner Cases)
  - 예상된 케이스 (Anticipated Cases)
  - 에러 주입 (Error Injection) : 일부러 에러를 발생하여 예외 처리 검증하는 것
  - 예상치 못한 케이스 (Unanticipated Cases) : 무작위 테스트를 통해 사람이 놓칠 수 있는 조건 탐색
- 견고성, 재사용성, 확장성 확보 (Be robust, reusable, scalable)
  - 검증 환경은 다른 프로젝트나 향후 IP 개작 시에도 재사용 및 확장 가능해야 한다!

### SystemVerilog Testbench 주요 특징 
1. **program block (프로그램 블록)**
- TestBench 작성 공간 : 검증용 프로그램이 실행되는 시작점 
- Race Condition 방지 : RTL, TB간 데이터 갱신 시점 분리하여, 시뮬레이션 타이밍 이슈 오류 예방
   
**program block 핵심 규칙**
- automatic 키워드 사용: 변수 메모리를 동적으로 할당하여 재귀 함수 호출 및 멀티스레드 동작을 안전하게 지원 
- initial 블록만 허용: program 블록 내부에는 always 블록을 사용할 수 없으며, initial 블록만 사용 가능
  - 테스트 실행은 일정한 시퀀스를 따라 시작되고 끝나야 하기 때문이다.
- Interface 포트 전달: Interface 포트를 인자로 받아 DUT와 신호를 주고받는다.

```sv
program automatic test(router_io.TB rtr_io);
```

2. **interface (인터페이스)**
- TB와 DUT 간 신호의 묶음, 포트 전달 용이하다.
- DUT와 Testbench 사이의 신호를 하나로 묶어 관리

- 연결성 (Connectivity) : 모듈과 테스트 프로그램을 연결하는 신호들의 집합
- 방향 정보 (Directional information) : modports
  - 신호의 입출력 방향을 모듈/테스트벤치 관점에 맞게 각각 지정 
- 타이밍 정보 (Timing):
  - 클럭 기준 데이터 입력/출력 타이밍(setup/hold time)을 맞추고 Race Condition 방지
- 기능성 (Functionality)
  - Interface 내부에 함수/태스크, initial, always 블럭 포함 가능

**장점**
- 인터페이스 이름 하나만 선언하면 된다.
- 누락된 신호 없음
- 신호 추가 용이하다

3. **객체 지향 프로그래밍 (OOP) 활용**
   - Class 기반 모듈화된 검증 환경 구축 가능

### Clocking Block
- clocking block은 TB와 DUT 사이에서 데이터를 내보내는 타이밍(Drive/Launch)과 샘플링하는 타이밍(Sample/Capture)을 명확히 정의하여, 신호 경쟁 상태(Race Condition)를 방지하는 동기화 구문이다.

- Are just for testbench (테스트벤치 전용 구문)
  - DUT의 I/O 핀에서 실행되는 런치(Launch) 및 캡처(Capture) 플립플롭의 동작을 에뮬레이션
- Create explicit synchronous timing domains (명확한 동기식 타이밍 도메인 생성)
  - 기본 상태(Default): 인터페이스 내의 모든 신호는 기본적으로 비동기 (asynchronous)
  - Clocking Block 적용 시: 테스트벤치와 DUT 사이의 신호 교환이 클록 에지(Clock Edge) 기준으로 사이클 기반(cycle-based) 수행
- Specify signal direction (신호 방향 지정)
  - Testbench 기준으로 방향을 정함.
    - output: 테스트벤치가 드라이브(Drive)하는 신호 -> DUT의 입력 신호
    - input: 테스트벤치가 샘플링(Sample)하는 신호 -> DUT의 출력 신호
- Typically three per interface (인터페이스 당 보통 3개 구성)
  - 목적에 따라 3가지 형태의 clocking block을 둔다.
  1. Active Driver : 자극(Stimulus)을 주도적으로 구동하는 드라이버용
  2. Reactive Driver : DUT의 응답에 반응하여 데이터를 구동하는 드라이버용
  3. Monitor : 신호 상태만 관찰/캡처하는 모니터용

#### Example

```sv
clocking cb @(posedge clk);
    default input #1ns output #1ns; // Setup / Hold (Skew) 설정
    output reset_n;
    output din;
    output frame_n;
    output valid_n;
    input  dout;
    input  busy_n;
    input  valido_n;
    input  frameo_n;
endclocking: cb
// TB 입장에서 output 신호들은 DUT로 Drive (Input)하기 위함
// TB 입장에서 input 신호들은 DUT에서 Sample (Output) 받기 위함
```

### Modport와 Clocking Block의 연결 관계
- modport는 인터페이스 내에 있는 신호들 및 clocking block에 대해 (누가 어떤 방향으로 접근할 수 있는지) 규칙을 정의하는 필터 역할한다.
- DUT 또는 Testbench가 인터페이스 신호에 접근할 때 입력(input), 출력(output), 또는 클록킹 블록(clocking) 권한을 가질지 강제 지정.

#### Example

```sv
// interface
interface router_io(input bit clock);
    logic reset_n;
    
    // 1. Clocking Block 정의
    clocking cb @(posedge clock);
        default input #1ns output #1ns;
        output reset_n;
    endclocking

    // 2. Testbench용 Modport 정의
    modport TB(clocking cb, output reset_n);

    // 3. DUT용 Modport 정의
    modport DUT(input reset_n, input din, output dout, ...);
endinterface: router_io
```

```sv
program automatic test(router_io.TB rtr_io);
    initial begin
        rtr_io.reset_n = 1'b0;           // 비동기 직접 구동 blocking 사용
        rtr_io.cb.reset_n <= 1'b1;       // Clocking block을 통한 동기 구동
    end
endprogram: test
```


