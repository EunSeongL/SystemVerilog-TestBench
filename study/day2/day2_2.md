# [Synopsys] VCS를 활용한 SystemVerilog Testbench 및 검증 방법론 

## OOP Data Hiding (Integrity of Data)
- 클래스 변수에 제한 없이 접근할 수 있을 때, 데이터 오염이 발생하는 문제점
- 클래스 변수에 키워드를 붙이지 않으면 기본적으로 Public외부 공개 상태이다.
- 외부 코드에서 아무런 제약 없이 클래스 변수 값을 직접 변경할 수 있다면, 실수로 비정상적인 값, 의외의 값이 입력되어 데이터가 오염될 수 있다.

- 데이터 오염 문제를 해결하기 위해서는 local키워드를 도입해서 외부 접근을 막는다.
- 변수 앞에 local키워드를 붙이면, 해당 클래스 내부에서만 접근 가능
- 외부에서 local멤버를 직접 읽거나, 수정하려고 하면 컴파일 에러가 발생한다.

```sv
// 💥 컴파일 에러 예시
// local로 선언된 변수는 값의 수정뿐만 아니라 읽기조차 불가능하다.
$display("Max error: %0d", drv.max_err_cnt);
```

- local로 지정된 변수에는 외부에서 직접 접근이 불가능하므로, 접근을 허용할 메서드 function_set_err_cnt를 클래스 내부에 제공
- 메서드 내부에서 if 조건문으로 입력값을 검증하여 잘못된 값이 들어오는 것은 방지!

```sv
// 검증 조건 누락 버그 (Pass-through Setter Issue)
// 💥 잘못 설계된 Setter (검증 없이 그냥 대입)
function void set_max_err_cnt(int val);
    this.max_err_cnt = val; // 음수가 들어와도 그대로 대입되어 데이터 오염 발생!
endfunction
```

### local 변수는 **공개 메서드(Setter)**를 통해서만 변경하도록 설계하고, 메서드 내부에서 입력값을 검사하여 **데이터 무결성(Data Integrity)**을 보장한다.

## Working with Objects - Handle Assignment
- pkt1 = pkt2는 객체 내부 데이터 전체를 복사하는 것이 아니라, 객체를 가리키는 핸들(주소)만 복사하는 것이다.
- pkt1과 pkt2는 메모리 상 동일한 하나의 객체를 동시에 가리키게 된다.
- pkt1을 통해 내부 값을 변경하면, pkt2가 가리키는 값도 똑같이 변경된다.

```sv
// 💥 의도치 않은 버그 발생 상황
pkt1 = pkt2; // 핸들 복사
pkt1.payload_size = 100; // pkt1만 바꾸려 했음!
// 하지만 pkt2.payload_size도 100으로 바뀌어 버림!
```

- 두 변수가 완전히 독립된 별개의 객체 메모리를 가지면서 내용만 똑같이 복사하고 싶다면, 핸들 대입(=)이 아니라 Shallow Copy (pkt1 = new pkt2;)나 Deep Copy를 사용해야 한다.

## Working with Objects - Garbage Collection
- Garbage Collector: 아무런 핸들도 가리키지 않는 객체 메모리는 시뮬레이터가 자동으로 메모리를 해제한다.
- Shallow Copy(new복사): 최고 상위 객체의 껍데기만 복사하고, 내부에 포함된 캡슐화된 객체는 핸들만 복사
- Deep Copy: 클래스 내부의 중첩된 객체들까지 new()로 새로 메모리를 할당하여 알맹이 전체를 독립적으로 복사

```sv
class Payload;
    int data;
endclass

class Packet;
    int count;
    Payload p; // ⚠️ 클래스 내부의 또 다른 객체 (캡슐화된 객체)

    function new();
        p = new();
    endfunction
endclass

program automatic test;
    Packet pkt1 = new();
    Packet pkt1_copy;

    initial begin
        // 1. [Shallow Copy] new 키워드로 복사
        pkt1_copy = new pkt1; 
        // -> count 변수 값은 복사되지만, 내부 객체 p는 핸들만 복사됨!
        // -> pkt1.p와 pkt1_copy.p는 '동일한 Payload 메모리'를 가리킴!

        // 2. [Garbage Collection] 수동 메모리 해제
        pkt1 = null; // pkt1 핸들을 끊어버림
        // -> 더 이상 아무도 안 가리키면 VCS Garbage Collector가 메모리 자동 회수!
    end
endprogram
```

### Shallow Copy 후 내부 객체 공유 버그 (Side-Effect Issue)

```sv
pkt1_copy = new pkt1; // Shallow Copy 진행
pkt1_copy.p.data = 99; // 복사본의 내부 객체 값을 바꿈!
// 💥 버그 발생: 원본 pkt1.p.data 값도 99로 같이 바뀌어 버림!
```

## Deep Copy

```sv
class Payload;
    int data = 100;

    // Payload 클래스 자체의 Deep Copy 메서드
    function Payload copy();
        copy = new();
        copy.data = this.data;
    endfunction
endclass: Payload

class Packet;
    int count = 1;
    Payload p; // 캡슐화된 내부 객체

    function new();
        p = new();
    endfunction

    // Packet 클래스의 Deep Copy 메서드
    function Packet copy();
        copy = new();                 // 1. 자기 자신(Packet) 메모리 신규 할당
        copy.count = this.count;       // 2. 기본 변수 값 복사
        copy.p = this.p.copy();        // 3. 내부 객체(Payload)도 copy()를 불러 완전히 독립된 새 메모리로 복사!
    endfunction
endclass: Packet

program automatic test;
    Packet pkt1 = new();
    Packet pkt1_copy;

    initial begin
        // 💡 [Deep Copy 실행]
        pkt1_copy = pkt1.copy(); // copy() 메서드를 통해 알맹이까지 완전 독립 복사!

        // [독립성 검증] 복사본의 내부 값을 변경해도 원본에 영향이 없는지 확인
        pkt1_copy.p.data = 999;

        $display("pkt1.p.data      = %0d", pkt1.p.data);      // 출력: 100 (원본 유지!)
        $display("pkt1_copy.p.data = %0d", pkt1_copy.p.data); // 출력: 999 (복사본만 변경됨!)
    end
endprogram: test
```

- SystemVerilog 기반의 Constrained Random Verification 환경 구축 능력을 학습하였습니다.<br> - 16x16 Router 모델을 검증 대상(DUT)으로 삼아, 시뮬레이션 레이스 컨디션을 방지하는 구조적 검증 환경 구축법을 다뤘습니다.<br> - 데이터 타입 제어, 동적 배열 처리, 객체지향 프로그래밍(OOP) 기반 캡슐화, Functional Coverage 구조 설계 및 UVM 프레임워크의 기초 개념을 포함하여, 실무 검증 방법론을 체계적으로 습득하는 것을 목표로 하였습니다.