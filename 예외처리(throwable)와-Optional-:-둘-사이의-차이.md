## 예외처리(throwable) 예시:

```
public class Example {
    public static void main(String[] args) {
        try {
            int result = 나누기(10, 0);
            System.out.println("나눈 결과: " + result);
        } catch (ArithmeticException e) { //ArithmeticException는 나누기 0 을 하면 발생하는 에러
            System.out.println("0으로 나눌 수 없습니다.");
        }
    }
    
    public static int 나누기(int num1, int num2) {
        return num1 / num2;
    }
}
```

예외처리는 실행중에 문제가 발생하면 처리하는 방법
<br>
위 예시를 기준으로는 10과 0을 값으로 넣었지만 나눌 수 없기 때문에 
**'나누려고 계산하는 시점에'** 예외처리를 함


## Optional 예시:
```
public class Example {
    public static void main(String[] args) {
        Optional<String> name = Optional.of("윤다은");
        System.out.println("이름: " + name.orElse("이름이 없습니다."));
        
        Optional<String> nullName = Optional.ofNullable(null);
        System.out.println("이름: " + nullName.orElse("이름이 없습니다."));
    }
}
```

위 예시를 기준으로는
<br> 
애초에 입력창에 '이진표', '윤다은' 같이 값을 넣는 게 아니라
**아무것도 입력하지 않았을때** 문제를 처리함

### of와 ofNullable : 둘 사이의 차이
* **Optional.of**
```
        public static void main(String[] args) {
            Scanner scanner = new Scanner(System.in);

            // java.util.Scanner - 데이터 타입에 구애 받지않고 입력하고싶을때

            System.out.print("숫자를 입력하세요: ");
            Integer userInput = scanner.nextInt();

            // Scanner.nextInt = 정수, next() or nextLine() = 문자열

            Optional<Integer> optionalNumber = Optional.ofNullable(userInput);

            System.out.println("입력한 숫자: " + optionalNumber.orElse(0));
        }
```

위 예시를 보면
**사용자가 원하는 숫자가 없을 수 있기에**
<br>
ofNullable을 사용하고 값이 없을 때도 반환할 수 있도록 orElse을 사용했다.


* **Optional.ofNullable**
```
public class Example {
    public static void main(String[] args) {
        int userAge = 30;
        Optional<Integer> optionalAge = Optional.of(userAge);
        
        System.out.println("사용자의 나이: " + optionalAge.get());
    }
}
```

**나이가 없는 사람은 없다.**
<br>
그렇기에 of를 사용하여 객체 생성완료 후 get으로 나이를 출력