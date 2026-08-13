# [Synopsys] VCS를 활용한 SystemVerilog Testbench 및 검증 방법론 

## Working with Objects – static Members (클래스의 정적 멤버)
- static Variable: 클래스 전체에 단 1개만 메모리에 생성되어 모든 객체가 함께 공유하는 변수다.
- static Method: 객체를 새로 생성하지 않고, class name::method name() 형태로 바로 호출 가능하다. 단, static method 내부에서는 오직 static 변수/메서드만 접근 가능하다.
- scope operator(::): 객체 핸들(pkt.count)이 아닌 클래스 이름 자체(Packet::count)를 통해 접근할 때, 사용가능하다.

### static 메서드 내부에서 일반(Non-static) 멤버 접근 에러

```sv
class Packet;
    static int count;
    int id;

    static function void print_info();
        $display("id = %0d", id); // 💥 컴파일 에러 발생!
    endfunction
endclass
```

- static 멤버는 객체별로 따로 생기지 않고 클래스 전체가 1개의 메모리를 공유하며, **Packet::count**처럼 스코프 연산자(::)를 통해 바로 접근할 수 있다.

3번 15, 20, 25