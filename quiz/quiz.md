객관식 정답: 2번 - 런타임에러가 아니라 컴파일에러라고 생각한다. 둘의 차이점은 뭐지?
주관식 정답: 
class BankAccount;
    local int balance = 1000;

    function void deposit(int amount);
        balance += amount;
    endfunction
endclass

module tb;
    initial begin
        BankAccount acc = new();
        acc.deposit(500);
        $display("Current Balance = %0d", acc.balance); // Error 
    end
endmodule

function은 void를 선언할수 없고, local로 선언한 변수는 클래스 내부에서만 접근이 가능하기 때문에 컴파일에러가 발생한다

---

객관식 정답: 2번 // 컴파일에러는 발생하지 않고 데이터 오염이 발생할 수 있다
주관식 정답:
class Packet;
    local int address = 0;

    function set_address(int address);
        if(address < 0) begin
            this.address = 0;
            return;
        end
        else begin
            this.address = address;
        end
    endfunction
endclass

module tb;
    initial begin
        Packet pkt = new();
        pkt.set_address = -10; // 직접 수정 시도
    end
endmodule

---

```
[객관식 1번] 정답: 3번
SystemVerilog에서 pkt1 = pkt2; (두 객체 핸들의 대입)를 실행했을 때의 설명으로 올바르지 않은 것은 무엇일까요?

① pkt1과 pkt2는 동일한 객체 메모리를 가리키게 된다.
② pkt1.data = 10;으로 값을 바꾸면 pkt2.data를 통해 읽어도 10이 출력된다.
③ 메모리 상에 pkt2의 내부 데이터들이 통째로 새로 복제되어 별도의 메모리가 새로 생성된다.
④ 기존에 pkt1이 가리키고 있던 원래 메모리는 가비지 컬렉터(Garbage Collector)에 의해 회수된다
```

```sv
// 다음 코드를 실행했을 때, 마지막 $display에서 출력되는 p2.val의 값은 몇일까요? 그리고 그 이유를 핸들 대입(Handle Assignment)의 관점에서 설명해 보세요.

// p1과 p2는 동일한 객체메모리를 가지므로 99가 출력된다.
class Packet;
    int val = 0;
endclass

module tb;
    initial begin
        Packet p1 = new();
        Packet p2 = new();

        p1.val = 10;
        p2.val = 20;

        p2 = p1;
        p1.val = 99;

        $display("p2.val = %0d", p2.val);
    end
endmodule
```

---

[객관식 1번] 정답: 3번
SystemVerilog의 Shallow Copy (pkt2 = new pkt1;) 및 Garbage Collection에 대한 설명으로 올바르지 않은 것은 무엇일까요?

① pkt1 = null;을 실행하면 해당 객체를 가리키는 핸들이 제거된다.
② 아무 핸들도 가리키지 않는 쓰레기 메모리는 가비지 컬렉터(Garbage Collector)에 의해 자동으로 회수된다.
③ Shallow Copy를 수행하면 클래스 내부의 멤버 변수와 중첩된 객체(Sub-object)들까지 전부 독립된 새 메모리로 복사된다.
④ 중첩된 내부 객체까지 완전히 독립시켜 복사하려면 개발자가 직접 Deep Copy 메서드를 구현해야 한다.

[주관식 2번]
```sv
// 다음 코드를 실행했을 때, 마지막 $display에서 출력되는 p1.load.data의 값은 몇일까요? 코드를 읽고 출력값과 그 이유를 Shallow Copy 관점에서 설명해 보세요.
class Payload;
    int data = 10;
endclass

class Packet;
    Payload load;
    function new();
        load = new();
    endfunction
endclass

module tb;
    initial begin
        Packet p1 = new();
        Packet p2;

        p2 = new p1;
        p2.load.data = 50;

        $display("p1.load.data = %0d", p1.load.data);
    end
endmodule
```