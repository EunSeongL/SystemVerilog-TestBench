# [Synopsys] VCS를 활용한 SystemVerilog Testbench 및 검증 방법론 

## Concurrency (병렬성, 동시성)
- 하드웨어는 전기가 들어오면 모든 회로가 동시에 움직인다.
- 하드웨어가 잘 작동하는지 검증하는 테스트벤치도 순서대로 진행되는 것이 아니라, 여러 구성 요소가 Thread로 나뉘어 동시에 실행되어야 한다.

### Top level harness file (최상위 모듈)
1. DUT - 설계해서 검증하려는 실제 하드웨어 칩
2. Test Program - 테스트 소프트웨어(검증 환경)
3. Interface - DUT와 Test program 사이를 연결해 주는 통신 케이블, 시스템 전체에 클럭(Clock)을 공급

### Concurrent Components(테스트 프로그램 내부 요소)
1. Configure - DUT의 초기 모드나 환경을 세팅해 주는 역할
2. Generator - DUT에 집어넣을 랜덤 데이터나 테스트 시나리오(패킷, 명령어 등)를 끊임없이 생성
3. Driver - Generator가 만든 데이터를 받아서, 실제 인터페이스의 클럭 타이밍에 맞춰서 DUT의 핀으로 물리적인 신호를 Drive 하는 역할
4. Monitor - DUT로 어떤 신호가 들어갔고 DUT에서 어떤 결과가 나왔는지 Sampling 하는 역할
5. Self Check(Scoreboard) - 실제 DUT가 뱉어낸 결과와 원래 나와야 하는 정답을 비교하여, 이 테스트가 Pass 했는지 Fail 했는지 확인
6. Coverage - 만든 테스트가 DUT의 모든 기능(경우의 수)을 얼마나 꼼꼼하게 다 찔러봤는지 달성률(%)을 기록하고 측정

### 시뮬레이터 안에서는 마치 동시에 돌아가는 것처럼 Scheduling을 하는 것
- 시뮬레이터는 단일 코어 CPU에서 한 번에 하나의 스레드만 실행할 수 있다.
- 동일한 시뮬레이션 시간에 실행을 기다리는 여러 스레드들은, 큐(Queue, 대기열)에 스케줄링되어 한 번에 하나씩 실행되어야 한다.

---

### fork - join 개념
- fork를 만나는 순간, 그 안에 있는 코드들은 위에서 아래로 순서대로 실행되는 것이 아니라 동시에 출발한다.
- join을 만나게 되면, 동시에 실행되었던 작업들이 모두 끝날 때까지 기다렸다가, 다음 줄로 이동한다.

```sv
fork
  statement0;   // child thread1
  begin
    statement1; // child thread2
    statement2; // child thread2
  end
join
statement3;
```

- fork 종료 조건 3가지 (join, join_any, join_none)
1. join - 모두 작업이 끝날 때까지 기다렸다가 다음 동작
2. join_any - 가장 먼저 끝난 스레드가 생기면 다른 스레드 기다리지 않고, 다음 동작 
3. join_none - 스레드들을 동시에 출발만 시키고, 다음 동작

- 동시에 출발시킨 스레드들(thread 1과 thread 2) 사이에 "누가 먼저 실행될지" 순서를 예측하거나 보장할 수 없다.

- 여러 작업을 동시에 시키고 싶으면 fork...join 안에 그냥 나열, 여러 작업을 순서대로 시키고 싶으면 begin...end로 묶음.

### Thread Execution
- 완전히 작업이 끝나거나(finishes), 혹은 무언가를 기다려야 하는 차단 구문(blocking statement)을 만날 때까지 코드를 실행한다.
- Child Thread는 바로 작업이 시작되지 않고, 대기열 Queue에 순서가 될때까지 대기.
- When thread encounters a blocking statement
- Time advances when all threads are blocked

- 대표적인 차단(Blocking) 구문 : @, #, wait, join

```sv
// example
@(rtr_io.cb);
#10;
wait(var == 1);
join, join_any
```

### Thread Execution Model
1. Executing Thread
2. READY QUEUE
3. WAIT QUEUE

- 시뮬레이터는 하나의 스레드만 실행 -> (Blocking)구문을 만나면 Wait Queue -> READY Queue에 있던 스레드 동작 -> 반복 -> 모두 Wait Queue 면 다음 Simulation Time으로 이동

- 하드웨어 검증(Testbench)에서 루프와 fork...join_none을 쓸 때는 반드시 루프 변수를 로컬 변수에 백업해서 넘겨야 한다.

```sv
initial begin
  for (int i = 0; i < 16; i++) begin
    fork
      int index = i; // local fork variable
      send(index);
    join_none
  end
  wait fork;
end
```

### Watch-Dog Timer with join_any
- 시뮬레이션을 돌리다가 응답이 없을 때, 영원히 기다리지 않고 시간 내에 안 오면 타임아웃 하고 강제로 끊어버리는 기법

```sv
task recv();
  fork
    begin: frameo_n_neg
      wait (rtr_io.cb.frameo_n[7] !== 1'b0);
      @(rtr_io.cb iff (rtr_io.cb.frameo_n[7] === 1'b0));
    end
    
    begin: timer
      repeat (1000) @(rtr_io.cb);
      $display("Timed out!");
      $finish;
    end
  join_any
  
  disable fork; // kills all child threads!
  get_payload();
endtask
```

- 정상 상황 : 1000클럭 안에 frameo_n_neg가 신호를 먼저 감지하고 끝나면, join_any로 인해 타이머가 아직 다 돌지 않아도 다음 작업 실행.
- 아직 백그라운드에서 쓸데없이 돌고 있는 타이머 스레드를 그대로 방치하면 시뮬레이터에 찌꺼기가 남음.
- disable fork가 fork 블록 안에서 같이 돌고 있던 나머지 잔여 스레드(timer)는 Kill.

⚠️ disable fork가 가진 치명적인 문제점
- disable fork는 직관적으로 아주 편해 보이지만, 현재 내가 실행 중인 블록을 포함하여 그보다 더 바깥쪽(상위 계층)에서 돌고 있던 연관된 스레드까지 전부 다 무차별적으로 죽여버리는 부작용이 있음.
🛡️ 해결책: Enclosing Fork 기법
- disable fork를 쓸 때 엉뚱한 스레드가 죽는 부작용을 막고 싶다면, 작은 포크 블록을 거대한 포크 블록으로 한 겹 더 감싸서(Enclosing Fork) 영향 범위를 안전하게 가두어야 한다.

```sv
task recv();
  fork begin // enclosing fork-join
    fork: // recv_wd_timer
      begin: frameo_n_neg
        wait (rtr_io.cb.frameo_n[7] !== 1'b0);
        @(rtr_io.cb iff (rtr_io.cb.frameo_n[7] === 1'b0));
      end
      
      begin: timer
        ...;
        $finish;
      end
    join_any
    
    disable fork; // kill all child threads
    // disable recv_wd_timer; // LEGAL BUT DO NOT USE!
  end
  end join
  
  get_payload();
endtask
```