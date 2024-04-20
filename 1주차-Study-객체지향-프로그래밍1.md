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

## static 변수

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
