##내부클래스에서 외부클래스의 요소를 사용할 때 왜 this가 필요한가요?

왜 Outer.변수이름을 사용하는게 아니라, Outer.this.변수이름을 입력해야만 하나요?

``
package exam10;

public class Outer {

    int num1 = 10;

    class Inner {//인스턴스 내부 클래스
        int num1 = 15;
        int num2 = 20;
        static int num3 = 10;

        public void method() {
            System.out.println("인스턴스 내부 클래스에서 호출");
            System.out.printf("num1+num2=%d%n", Outer.this.num1+num2);
        }
    }
}
``











