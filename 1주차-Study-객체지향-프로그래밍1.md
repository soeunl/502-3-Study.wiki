# 1주차 Study 객체지향 프로그래밍1

## 객체지향+변수의 유효범위  
### 객체지향

1. 객체 지향 프로그래밍  
: 객체를 정의하고 객체 간 일어나는 일을 프로그래밍  
객체(Object): 실제하는 모든 대상, 속성과 기능이 묶인 프로그램 단위  
    - 속성 : 정의, 상태, 특성 -> 변수, 필드  
    - 기능, 행위 -> 함수, 메소드
\* 절차 지향 프로그래밍: 일이 일어나는 순서대로 프로그래밍

2. 패키지: 클래스의 모음, 폴더와 동일한 개념  
   \* 같은 이름의 클래스라도 다른 패키지에 속해 있으면 서로 무관함  
   \* package 패키지명;
    
### 클래스  
- **객체를 만들기 위한 설계 명세서**, 객체를 만들기 위한 틀
  - 객체의 속성(상태)과 동작(메서드)을 정의, 이를 바탕으로 실제 객체(인스턴스)를 생성할 수 있음
  - 클래스를 정의하면 메모리에 저장됨
  - new 연산자를 통해 클래스 안에 변수들에게 실제 공간을 할당해준다.

> 클래스는 객체 아님!!!

 1. 클래스를 정의하는 문법  
        (접근제어자) class 클래스명 {    
            변수 정의→멤버 변수  
            함수 정의→메서드  
}          
   2. 클래스 이름을 짓는 규칙  
        - 하나 이상의 문자, 여러 단어가 혼합된 이름이라면 단어의 첫 글자를 대문자로 작성
        OrderInfo -> Order + Info
        - 첫번째 글자는 숫자가 올 수 없다
        - ‘$’, ‘_’ 외에 특수 문자 사용 불가
        - 자바 키워드 사용 불가
        - **반드시 클래스 이름과 파일명이 일치해야 함**

   3. 클래스의 속성을 구현하는 멤버변수
        - 클래스에 정의된 변수 -> 멤버 변수(정의)
        - 클래스에 정의된 함수 -> 메서드
            변수.속성명
            변수.함수명(....);
            
4. 클래스와 인스턴스  
* 인스턴스(instance) - 생성된 객체(실행되어 메모리를 할당받은 객체)→실행이 되어야 공간을 할당 받음
    - 정의한 코드에 불과한 클래스 명세 ->연산 실행-> 메모리에 생성된 객체(실체))  
> 인스턴스 == 객체로 봐도 무방하다!

```  
package exam01; //패키지 선언

public class Student { //클래스 정의(classname: exam01.Student)
    int id; //학번 -변수 정의
    String name; //변수 정의
    String subject; //변수 정의
    //정의만 하는 것은 의미 없음, 객체를 만들 때 이런 게 필요하다는 것만 명세해놓은 상태
    //실제 객체를 만들어야 의미를 가짐(최종 결과물=메모리 할당)

    void study() { // void: 비어있다.=반환할 값이 없다.
        System.out.printf("%s studies %s %n", name, subject);
    }

    public static void main(String[] args) {  //메인함수: JVM(Java Virtual Machine)이 프로그램을 시작하기 위해 호출하는 함수, 클래스 내부에 만들지만 클래스의 메서드는 아니다.
        Student s1 = new Student(); //Student 클래스 생성 / s1=지역변수
        s1.id = 20240101; //메모리를 할당받고 실체가 된 객체=인스턴스
    }
}  
```
### 변수의 유효범위  
\* 변수: 메모리(공간)의 이름

1. 지역변수: 메서드 내부에 정의된 변수 →스택에서 생성되고 함수 종료 시 소멸  

2. 멤버변수(인스턴스 변수): 객체가 생성되면 존재하는 변수 → 힙에서 생성, 가비지 콜렉터에 의해서 제거 

3. static 변수(클래스 변수): 애플리케이션이 실행되면 생성(데이터 영역) -> 애플리케이션이 종료 되면 제거  

|변수유형|선언 위치|사용 범위|메모리|생성과 소멸|
|---|---|---|---|---|
|지역 변수(local variable)|함수 내부에 선언|함수 내부에서만 사용|스택|함수가 호출될 때 생성되고 함수가 끝나면 소멸함|
|인스턴스 변수(instance variable)|클래스 멤버 변수로 선언|클래스 내부에서 사용하고 private이 아니면 참조 변수로 다른 클래스에서 사용 가능|힙(동적 메모리)|인스턴스가 생성될 때 힙에 생성되고, 가비지 컬렉터가 메모리를 수거할 때 소멸됨|
|static 변수(class variable)= 전역변수(global varialbe)와 비슷한 개념|static 예약어를 사용하여 클래스 내부에 선언|클래스 내부에서 사용하고 private이 아니면 참조 변수로 다른 클래스에서 사용 가능|데이터 영역|프로그램이 처음 시작할 때 상수와 함께 데이터 영역에 생성되고 프로그램이 끝나고 메모리를 해제할 때 소멸됨|
<br>


# 생성자란 무엇인가?

생성자는 설계도(설계도)를 기반으로 일꾼입니다.

생성자의 목적은 객체의 초기화이며, 객체가 만들어질 때 필요한 작업들을 처리해줍니다.<br>
예를들어, 객체가 사용될 때 초기값을 설정하거나, 필수적인 작업을 합니다.

생성자 를 만들어볼까요?

 ```package constructor;

public class Person{
String name;  
float height;  
float weight;
} 
```

이름과 몸무게, 키를 가지고 있는 설계도를 참조해서

```package constructor;

public class PersonTest {
	public static void main(String[ ] args) {
		Person personLee = new Person();
	}
}
```

personLee 라는 사람을 만듭니다. 아직 매개변수가 정해지지 않아서 어느하나 값을 가지고 있지는 않지만, 
이름과 몸무게와 키를 가질 수 있는 인스턴스가 되었습니다.


하지만 두번째 코드를 보면 new 연산자를 사용하고 있는데 new 연산자는 이미 있는 객체를 새롭게 다른 객체로 생성하는 역할을 한다는 점을 보면, 이상하지 않나요? 

사실 숨겨진 기능이 있습니다. 바로 디폴트 생성자(default)입니다.

우리가 클래스를 정의하는 이유는 뭘까요?? → 바로 객체를 만들기 위함이죠
그래서 자바컴파일러는 클래스에 따로 생성자매서드를 작성하지 않는다면 컴파일할때 자동적으로 매개변수가 없고 구현코드도 없는 디폴트 생성자를 만들어주게 됩니다.

public Person() {    } ← 이런식으로 말이죠


##여기서잠깐!
여기서 또 한가지 알 수있는점은 바로 ‘생성자’는 함수이지만 리턴 값이 정의하지 않는다는 것인데요
그 이유는 바로 함수의 리턴값이 주소값이기 때문입니다. 
객체를 만들었는데 이 객체를 이용하기 위해서는 불러야하는데 주소값이 없으면 부를 수가 없기때문에 필수적으로 주소값을 리턴해주게됩니다.
그래서 리턴값을 설정해버리면 오류가나니 주의하세요!

하지만 필요한 경우 우리가 직접 class에 생성자를 추가할 수가 있습니다.
아래의 코드는 String형 매개변수를 하나 입력받아서 이름을 지정합니다

```
package constructor;

public class Person {
	String name;
	float height;
float weight;
}

public Person(String pname){
		name=pname;
}
}
```

근데 이 만들어진 인스턴스를 기반으로 new 생성자를 사용하려 하는데 오류가 납니다!

```package constructor;

public class PersonTest {
	public static void main(String[ ] args) {
	Person personLee = new Person();
}
}
```

이유는 바로 위에 정의했던 클래스에서 이름이라는 매개변수를 가진 생성자가 디폴트 생성자이기 때문에 매개변수를 비운 상태로 만들게 된다면 
new 연산자는 자신이 보고 복사할 객체를 찾지 못하기 때문에 오류가 나게되는겁니다.

그럼 어떻게 해결할 수 있을까요? 방법은 두가지 입니다.
앞에 이름을 매개변수로 적은 기본생성자에서 매개변수를 제거합니다.
new연산자를 사용할때 ()안에 이름 매개변수를 넣어줍니다.

하지만 우리가 굳이 기본연산자를 한개만 사용해야할까요? 어떤객체에는 이름만 넣어야 될때가 있고
어떤 객체는 이름과 키를 넣어야 할 때가 있지 않을까요?

그래서 자바에선 우리가 위에서 오류로 공부해보았던 생성자들을 한번에 정리해서 클래스에 정의할 수가 있습니다.
말인 즉 클래스 자체에서 생성자의 종류 자체를 여러개로 정의해 놓는다면 우리가 매개변수를 넣던 안넣던 오류없이 생성할 수 있다는 의미입니다!

예시로 보겠습니다.

```
package constructor;

public class Person {
String name;
	float height;
float weight;
}

public Person( ) {  }

public Person(String pname) {
		name = pname;
}
}
```
이런식으로 한 클래스 안에 같은 Person이라는 이름으로 매개변수가 다른 생성자들을 정의해봤습니다.
우리는 이러한 방식을 생성자 오버로드라고 부릅니다(constructor overload)
꼭 두개만이 아니더라도 매개변수를 추가해서 사용할 수 있습니다!

마지막으로 매개변수가 있는 생성자를 작성하는 법에 2가지에 대해 알아보겠습니다.

첫번째는 한개씩 정리해주는 방식입니다.
```
package constructor;

public class PersonTest{
	public static void main(String[ ] args) {
		Person personKim = new Person();
		personKim.name = “김유신";
		personKim.weight = 85;
		personKim.height = 180;

}
}
```

두번째 방법은 한번에 정리하는 방식입니다.
```
Person personKim = new Person(“김유신", 85, 180);
```
위의 코드는 첫번째로 정의했던 코드와 똑같이 작동하지만
코드 작성이 더 간편하기때문에, 코드도 간결하고 사용하기도 편리합니다.
-----------------------

##정보은닉

객체 지향 프로그램에서는 예약어를 통해서 내부의 변수나 메서드 생성자에 대한 접근을 제한 할수 있는데 이러한 예약어를 접근제어자 라고 한다

*이거 외워야함*

-접근제어자-

public : 외부 클래스 어디에서나 접근할수 있다. 

protected : 같은 패키지 내부와 상속 관계의 클래스에서만  접근할수 있고 

                    그외 클래스에서는 접근 할수 없다. 

아무것도 없는경우 : default 이며 같은 패키지 내부에서만 접근할수 있다. 

private : 같은 클래스 내부에서만 접근 할수 있다. 




-코드 예제 

EX)  private

```
public class Student {
	int studentID;
	private String studentName; // studentName 변수를 private으로 선언
	int grade;
	String address;
}
```

이렇게 되면 접근제어자가 private 이기 때문에 외부에서 접근을 못함 

---

```
public class StudentTest {
	public static void main(String[] args) {
		Student studentLee = new Student();
		studentLee.studentName = "이상원"; // 오류발생
	}
}
```

위 코드 같은경우 studentName 변수의 접근제어자가 public일때는 외부 클래스에서  이 변수에 접근이 가능했지만 private으로 바뀌면서 접근이 제한이 됨. 
그래서 오류가 발생.

---

get(  ) , set (  )  메서드 

• private으로 선언한 studentName 변수를 외부 코드에서 사용하려면 public 메서드를 제공해야 한다.

이때 외부 코드에서 사용할수 있고 public메서드를 제공할수 있게 해주는것이 

get() , set() 메서드 이다. 



EX) 오류 해결 코드 

```
public class StudentTest {
	public static void main(String[] args) {
		Student studentLee = new Student();
		//studentLee.studentName = "이상원"; // 오류발생
		
		// setStudentName() 메서드 활용해 private 변수에 접근 가능
		studentLee.setStudentName("이상원");
		
		System.out.println(studentLee.getStudentName());
	}
}
```

*결론

클래스 내부에서 사용할 변수나 메서드는 private으로 선언해서 외부에서 접근하지 못하도록 차단! (오류도 방지할수 있음 )  이것을 정보은닉이라고 부릅니다.

하지만 변수를 사용할려면 public메서드를 제공해야 하는데 이때 외부에서도 가지고 올수 있게 하는것이 get( ) , set( ) 메서드 입니다.
-------------------------



# this 예약어
##### * 예약어? 자바에 등록되어 있어 의미가 약속되어있는 명령어


### 자바프로그램에서 많이 볼 수 있는 this, this() 는 무엇일까?

#### this? 객체가 생성되면 사용할 수 있는 지역변수로, 객체인 자기 자신을 가리키는 것
---
## this와 this()의 용도
this와 this()는 이름이 같지만 역할이 전혀 다르다!

>### 1. **this 지역변수**
*지역변수로서 this는 객체 주소를 구현한다!
지역변수와 인스턴스변수를 "구분"하는 용도로 사용된다*
예시를 보면서 이해해보자!
```
class Member {
  String id;
  String name;
  String addr; // 3개의 멤버변수(인스턴스변수)  
  Member(){} // 기본 생성자
  Member(String new_id, String new_name, String addr){
  id = new_id;
  name = new_name;
  addr = addr; }
  //왼쪽 클래스 소속 멤버변수와 오른쪽 생성자 소속 매개변수명이 같으면 값 대입이 안된다.
어느쪽이 클래스 멤버변수인지, 생성자 매개변수인지 모르기 때문이다.
```
(지역변수와 인스턴스 변수의 구분을 위해 new로 구분하였다.)
클래스와 생성자의 이름이 같아야 하는 규칙으로,
인스턴스 변수와 생성자의 매개변수가 동일하게 정의되어 있는 경우... 이름만으로는 구분하기 어렵다.
이를 구분해주기 위한 용도로 "this"를 사용한다.
✔this는 클래스 멤버변수의 주소값을 가리키며 this를 사용해 객체 주소를 구현하여, 모호성 문제를 해결한다.
즉, this 키워드는 "구분"하기 위한 용도로 사용된다.


  
>### 2. **this() 함수**
같은 클래스 내의 생성자가 다른 생성자를 "호출"할 때 this(매개변수) 키워드를 사용한다. 
생성자에 정의한 코드를 실행할 때 사용하며, 이를 통해 코드의 중복을 줄일 수 있다는 장점이 있다.
this()함수에 매개변수를 입력하면, 생성자 중에서 메소드 시그니처가 일치하는 다른 생성자를 찾아 호출해준다.
그러나 this()는 두 가지 규칙이 있다.
❕ this()는 생성자의 첫 줄에 위치해야한다!
❕ 반드시 클래스의 생성자 내부에서 사용되어야 한다!
```
class Member {
  String id;
  String name;
  String addr;  
  Member(){
 this("아이디", "내이름", "주소")
 //같은 클래스 내 생성자 호출
 }
  Member(String new_id, String new_name, String addr){
  id = new_id;
  name = new_name;
  addr = addr; } 
```


#### ✨this와 this()는 이름이 같지만, 역할이 다르다는 것을 기억하자! "구분"과 "호출" ✨

## 스터디 Q&A
❓ this()는 왜 첫 줄에 위치해야 하나요?
객체의 다른 속성이나 상태가 설정되기 전에 this()를 호출해야 하기 때문! 그렇지 않으면 객체가 일관성 없는 상태에 빠질 수 있다. 즉, 오류가 발생할 수 있다.

❓ this는 클래스 안에서만 정의해야 하나요?
일반적으로 this는 클래스 내부에서만 사용된다!
this는 현재 객체를 가리키는 참조로서, 주로 클래스 내부의 멤버 변수와 메서드를 참조할 때 사용된다는 점을 참고하면 됩니다!


# static 변수

* static 변수란?
>- 클래스 내부에 선언하여 클래스에서 공통으로 사용하는 변수
>- static 변수, 정적변수, 클래스 변수 모두 같은 말이다!

>★ 정적변수라고 하는 이유?
>: 프로그램이 실행되면 끝날때까지 남아있기 때문. 생성되고 없어지고를 반복하는 것이 아니라 고정적으로 있다가 프로그램이 끝나면 사라짐<br>
>★ 클래스변수라고 하는 이유?
>: 인스턴스마다 생성되는 변수가 아닌 (new를 통해 생성되는 것이 아닌) 클래스에 속해 프로그램이 실행되면 처음 한번만 생성되는 변수이고, 
이를 여러 인스턴스가 공유하기 때문임

* static 변수의 사용?
>- 자료형 앞에 static 예약어를 붙여서 사용함
>- static int 변수이름;

* static 변수의 가장 큰 특징?
>- ★ static 변수는 프로그램이 실행되어 메모리에 올라갔을 때 딱 한번만 메모리 공간이 할당됨. 그 값은 모든 인스턴스가 공유할 수 있음 ★

* static 변수의 또다른 특징?
>- static 변수는 인스턴스 생성과는 별개이므로 인스턴스보다 먼저 생성됨. 그러므로 인스턴스가 아닌 클래스 이름으로 참조하여 사용할 수 있음

* 일반 멤버변수와 static 변수의 차이점?
>- 일반 멤버변수는 인스턴스가 생성될때마다 새로 생성됨 (함수가 끝나면 사라져버림)
>- static 변수는 인스턴스 생성(객체 생성)과 상관 없이 프로그램이 실행될 때 먼저 생성됨

* static 변수의 장점?
>- static 변수는 여러 인스턴스간에 공통으로 사용할 값이 필요한 경우 유용함 (매번 새로 생성하는 것은 노력이 많이 들고 메모리를 불필요하게 소비하게 되므로)
>- static 변수가 클래스 전반에서 공통으로 사용할 수 있는 기준 변수가 되어줌

* static 변수의 살짝 불편한점?
>- 동일한 메모리에 있는 하나의 주소값을 가지고 공유하기 때문에 변수 값을 바꾸어 버리면 바뀐 값으로 출력이 됨

* static 메서드 또는 클래스 메서드 (같은 이름임)
>- static 메서드를 사용할때는 외부 클래스에서 static변수를 직접 참조하지 못하도록 일단 private로 선언함 (외부 클래스에서 static메서드를 건드려버리면 내부 클래스에서 사용하기 어려우니까)
>- 그리고 이 변수에 대한 get() 메서드와 set() 메서드를 생성함(클래스 내부에서 사용하기 위해)

* static 메서드(클래스 메서드)와 인스턴스 변수
>- static 메서드 내부에서는 인스턴스 변수를 사용할 수 없음
>- static 변수, static 메서드 (클래스 변수, 클래스 매서드)는 인스턴스가 생성되지 않아도 사용할 수 있는 것과 관련이 있음
>- static 메서드는 인스턴스 생성과 전혀 관련이 없고, 인스턴스 생성 이전에 생성됨. 그러므로 인스턴스 변수가 생성되었는지, 생성되지 않았는지 여부를 모르기 때문에 사용이 불가함 (인스턴스 변수는 인스턴스가 생성되어야 사용할 수 있는데, static 메서드는 생성되어 있어도 인스턴스와 인스턴스 변수는 생성되어 있지 않을 수도 있기 때문에 사용이 어려움)
>- 반대로 일반 메서드에서 static 변수를 사용하는 것은 전혀 문제되는 것 없이 가능함(일반 메서드는 인스턴스가 생성될 때 호출되는 메서드이고, static 변수는 그 전에 이미 만들어진 변수이기 때문에 사용이 가능) 

# 싱글톤 패턴

* 싱글톤 패턴이란?
>- 객체지향 프로그램에서 인스턴스를 단 하나만 생성하는 디자인 패턴 (프로그램 전반에서 사용하는 인스턴스를 하나만 구현하는 방식)
>- 메모리를 절약하는 방법의 패턴(한개를 가지고 공유하는 방식이므로)
>- 기능 모음 클래스의 경우는 객체를 여러개 생성할 필요가 없음. 하나만 만들어 놓고 공유하면 되니깐

* 싱글톤 패턴으로 클래스 구현하는 방법
1. 생성자를 private로 만들기 <br>

``` 
public class Company { 
   private Company(){} // private으로 생성자 만들기
}
``` 
    : 컴파일러가 자동으로 디폴트 생성자를 public으로 만들어버리는 것을 방지하기 위함
    : 생성자가 public이면 외부 클래스에서 인스턴스를 여러개 만들어 버릴 수도 있으므로 pirvate로 미리 선언
    : 인스턴스를 단 하나만 생성하는 디자인 패턴인데, 외부에서 여러개를 만들어 버리면 안되니까! 내부에서만 이 클래스를 제어해야 함
    : 그래서 싱글톤 패턴에서는 생성자를 반드시 명시적으로 private로 지정해야 함

2. 클래스 내부에 static으로 유일한 인스턴스(객체) 생성하기 <br>
    
``` 
 public class Company {
    private static Company instance = new Company(); // 유일한 인스턴스 생성
    private Company(){} // private으로 생성자 만들기
 }
```
    : 외부에서 인스턴스를 여러개 만들어버리지 못하도록 private로 막은 뒤 클래스 내부에서 사용할 유일한 인스턴스를 생성함
    : 이 인스턴스가 바로 프로그램 전체에서 사용할 유일한 인스턴스가 됨
    : 이 인스턴스 또한 private으로 선언해야지 외부에서 접근해 오류를 발생시키는 것을 방지할 수 있음

3. 외부에서 참조할 수 있는 public 메서드 만들기 <br>

``` 
 public class Company {
    private static Company instance = new Company();
    private Company(){}

    public static Company getInstance() {
      if (instance == null) {
      instance = new Company();
      }
      return instance; // 유일하게 생성한 인스턴스 반환
    }
 }
``` 
    : private으로 선언한 유일한 인스턴스를 외부에서도 사용할 수 있도록 설정함(만들었으니 이제 외부에서 사용할 수 있도록 해주어야 함)
    : 외부에서 사용할 수 있도록 public 메서드 생성
    : 생성한 public 메서드에 유일하게 생성한 인스턴스를 반환
    : 이때 인스턴스를 반환하는 메서드는 반드시 static으로 선언! (인스턴스 생성과 상관없이 호출할 수 있도록 해야 하므로)

    ** 싱글톤 패턴은 필요할때 그 시기에 객체를 생성하여 공유할 수도 있음(처음부터 생성해 놓았는데 쓰지 않으면 메모리 낭비이므로)

# 메서드
- 메서드란, ‘어떤 기능을 수행하기 위한 코드들을 묶어놓은 것’이며, 
여기에서 ‘어떤 기능을 수행한다’는 것은 데이터를 입력받아 입력 받은 데이터에 일련의 처리를 가한 후, 그 결과값을 반환하는 것을 의미한다.

### 함수 : 
- 특정 기능을 수행하는 코드들을 묶은 것. 
클래스 외부에 정의
```
    // 함수
    public static int add(int a, int b) {
        return a + b;
    }
```
### 메서드 : 
- 클래스 내에 포함되어 있는 함수.
클래스나 객체 안에 정의
```
    // 메서드
    public void printMessage() {
        System.out.println("이것은 메서드입니다.");
    }
```
> 메서드와 함수의 각기 다른 호출 방법
```
public class Ex04 { // 편의를 위하여 함수라 적었으나 'Example' 클래스 안에 정의하기에 메서드가 맞음
    // 함수
    public static int add(int a, int b) {
        return a + b;
    }

    // 메서드
    public void printMessage() {
        System.out.println("메서드");
    }

    public static void main(String[] args) {
        // 함수 호출
        int result = add(5, 3);
        System.out.println("5 더하기 3 = " + result);

        // 메서드 호출
      Ex04 example = new Ex04(); // 클래스 참조하여 인스턴스 생성
      example.printMessage(); // dot notation(점 표기법)을 사용하여 메서드 호출
    }
}
```
> 다만 우리가 배우고 있는 JAVA의 모든 코드는 클래스 내부에 존재하며, 이러한 코드 블록은 메서드로 정의함, 고로 구분하지 않고 모두 메서드라고 부름

>> ps. 함수는 보통 절차 지향 프로그래밍 언어에서 사용됌



### 반환형과 리턴값 
- 형식이 다르면 오류가 날 수 있음

```
public class Ex06 {
    // 잘못된 예시: 반환형과 리턴값의 형식이 다름
    public static int add(int a, int b) {
        //return "결과: " + (a + b); // 정수 타입이 아닌 문자열을 반환하려 함
        return (a+b);
    }

    public static void main(String[] args) {
        int result = add(3, 5);
        System.out.println(result);
    }
}
```


### 메서드는 경우에 따라서 매개변수가 필요 없을 수 있음
- 외부 정보나 입력값 없이 내부에서 정의된 작업을 수행할때.

현재 날짜 출력 
```
import java.util.Date;

public class Ex07 {// 매개변수가 없는 메서드
    public void printDateTime() {
        Date now = new Date(); // 현재 날짜와 시간을 얻어오는 객체 생성
        System.out.println("현재 날짜와 시간: " + now);
    }

    public static void main(String[] args) {
        Ex07 example = new Ex07(); // Ex07 클래스의 객체 생성

        // 매개변수가 없는 메서드 호출
        example.printDateTime();
    }
}
```

> 특정 횟수만큼 반복되는 메서드 (반복문)
```
public void sayMyName() {
        for (int i = 0; i < 5; i++) {
            System.out.println("허경영");
        }
    }

    public static void main(String[] args) {
        Ex08 example = new Ex08(); // Example 클래스의 객체 생성

        // 매개변수가 없는 메서드 호출
        example.sayMyName();
    }
```


### return과 void의 차이점

#### return
- void를 사용하지 않을땐, 반드시 return 값을 반환해야한다
- reuturn이 실행되면 메서드는 즉시 종료
- 실행한 메서드를 종료하고, 호출 한 곳으로 반환된다.

```
public class Ex11 {
    public static int add(int a, int b) {
        return a + b; // 두 정수를 더한 결과 반환
    }

    public static void main(String[] args) {
        int result = add(3, 5); // add 메서드 호출하고 반환된 값을 result 변수에 저장
        System.out.println("결과: " + result); // 변수에 저장된 값을 출력
    }
}
```
#### void
- return 필수 X
- Java에서 메서드는 리턴값이 어떤 형태인지 표시해야한다.
- 리턴값이 없을 때 void를 사용하는 것

```
public class Ex12 {

    public void printMessage(){
        System.out.println("안녕하세요");
    }

    public static void main(String[] args) {
        Ex12 print = new Ex12();
        print.printMessage();
    }
}
```

