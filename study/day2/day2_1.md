# [Synopsys] VCS를 활용한 SystemVerilog Testbench 및 검증 방법론 

## Alternatives to disable fork
- 여러 작업을 동시에 실행할 때, 필요 없어진 작업들을 종료할 때, disable fork를 주로 사용한다.

### disable fork의 문제점
- 해당 블록의 내부에 생성된 모든 쓰레드를 한꺼번에 종료시킨다.

### Solution
- 여러 쓰레드 중 특정 쓰레드만 종료하고 싶다면 쓰레드의 손잡이(Handle)을 잡고 kill()메서드를 사용해야 한다.

## Get Save and Thread Process Handle

```sv
// process dataType - 쓰레드의 정보를 담을 수 있는 변수 타입
// process::self() - 현재 코드가 실행되고 있는 그 실행 쓰레드의 핸들을 가져오는 함수
// p.kill() - 가져온 핸들 p을 이용해 해당 쓰레드만 강제 종료
task recv();
  process thread_q[$];
  fork
    begin
      thread_q.push_back(process::self());
      wait (rtr_io.cb.frameo_n[7] !== 1'b0);
      @(rtr_io.cb iff(rtr_io.cb.frameo_n[7] === 1'b0));
    end

    begin
      thread_q.push_back(process::self());
      repeat(1000) @(rtr_io.cb);
      $display("Timed Out!");
      $finish;
    end
  join_any

  foreach (thread_q[i])
    if(thread_q[i].status != process::FINISHED)
      thread_q[i].kill();
  thread_q.delete();
endtask: recv
```

## Abstraction Enhances Re-Usability of Code
- SystemVerilog의 OOP개념을 적용하면 재사용 가능 장점이 있다. => 검증 코드를 새로 작성할 필요가 없다.

## SystemVerilog OOP Program Constructs

| :---: | :---: | :---: |
| - | RTL | OOP |
| Block definition | module | class |
| Block instance | instance | object |
| Block name | instance name | object handle |
| Data types | registers and wires | variables |
| Functionality | tasks, functions behavioral blocks(always, initial) | subroutines(tasks, functions) |

- object 내부에서는 어떤 것도 자동으로 실행되지 않는다. 실행하려면 object 내부의 서브루틴을 반드시 직접 호출해야한다.

## OOP Encapsulation (OOP Class)

```sv
// Member : 클래스 안에 속한 변수와 메서드 전체를 통틀어 부르는 말
class Packet;
  string name;       // properties : 클래스가 들고 있는 데이터 
  bit [3:0] sa, da; 
  bit [7:0] payload;
  
  task send();        // Methods/Subroutines : 변수를 가지고 동작하는 function or task
    send_addr();      
    send_pad();       
    send_payload();   
  endtask: send
```

## Module vs Class
- Why Use Class?
1. Class(Dynamic) - 시뮬레이션이 동작하는 중간에 필요할 때, 만들어 낸다. => new() 다쓰면 메모리에서 삭제 가능
  Module(Static) - 시뮬레이션 시작과 끝까지 메모리에 정적으로 고정
2. 객체 핸들 조작의 자유도 - Class객체는 Handle 주소를 가리키는 방식이다. -> function/Task 인자를 넘겨주거나, 복사하거나 비교하는 작업이 자유로움.
3. 상속과 유지보수성 - Class 기존 클래스 바탕으로 새로운 기능을 추가한 클래스를 만들 때, 기존 코드를 건드리지 않고 확장 가능!
  
- 클래스 정의만으로 메모리가 잡히지 않는다! -> new()메서드를 호출해서 사용해야 한다.

## Constructing OOP Class
- 클래스 변수를 선언하는 것은 객체를 가리킬 핸들(주소값)만 만드는 과정이다. ex) Packet pkt1;
- 실제 메모리는 new() 메서드를 호출해야 할당된다.

## Accessing Object Members
- new()를 통해 메모리에 생성된 객체 내부의 변수나 함수/태스크에 접근할 때는 Object Handle, Member Name 구조를 사용한다.
- 주의사항: 반드시 new() 선언 이후에만 도트 연산자를 사용!

## Initialization of Object Properties
- function new()는 객체가 생성되는 순간 자동으로 동작하는 초기화 함수
- 일반 함수와 달리 Return Type이 없다.

```sv
// Error Code
function void new(bit[3:0] init_sa);
```

- 외부에서 도트 연산자로 직접 다시 호출할 수 없다.

```sv
pkt1.new(5, 8, 3); // // syntax error!
```

- 클래스에 function new()를 직접 만들지 않으면 인자가 없는 기본 생성자(function new(); endfunction)가 자동으로 적용

```sv
class Packet;
        bit[3:0] sa, da;     // 4비트 주소 변수
        bit[7:0] payload[];  // dynamic Array
        function new(bit[3:0] init_sa, init_da, int init_payload_size);
            sa = init_sa;                          
            da = init_da;                          
            payload = new[init_payload_size];      
        endfunction : new
    endclass : Packet
```

## Initialization of Object Properties : this
- **this**는 현재 코드가 실행되고 있는 객체 자신을 가리키는 자기 참조 핸들이다.(Self-reference Handle)
- 클래스의 변수 이름과 생성자/메서드의 매개변수 이름이 서로 같을 때, 이름의 모호함을 없애기 위해 사용.

```sv
class Packet;
    bit [3:0] sa, da;     // 1. 클래스의 멤버 변수 (Properties)
    bit [7:0] payload[];  // 1. 클래스의 멤버 변수

    // 2. 생성자 매개변수의 이름을 멤버 변수 이름과 완벽히 동일하게 (sa, da) 지음
    function new(bit [3:0] sa, da, int payload_size);
        this.sa = sa;  
        //  ▲     ▲
        //  │     └─ 전달받은 매개변수 (sa)
        //  └─────── 내 객체의 진짜 멤버 변수 (this.sa)
        this.da = da;  // 내 객체의 멤버 변수 da에 전달받은 da 저장
        this.payload = new[payload_size]; // 내 객체의 payload 동적 배열 할당
    endfunction : new
endclass : Packet
```
