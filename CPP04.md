## [CPP04] 
### ex00 Polymorphism
Animal 클래스를 만들고 그것을 상속받아 Dog과 Cat 클래스도 만든다.</br>
makeSound 함수를 오버라이딩해서 각각의 동물들 울음소리를 출력하도록 만들고 Animal의 makeSound은 아무 소리도 내지 말아야한다.</br>
메인문에서 Animal 포인터를 생성 후 new로 각각 Animal, Dog, Cat 클래스를 할당해 준 후 각각 포인터들의 makeSound를 해서 포인터 클래스가 아닌 실제로 생성된 클래스의 makeSound 함수가 알맞게 실행되어야 한다. 이는 makeSound가 가상함수(virtual function)으로 정의되어야 한다는 것이다. WrongAnimal과 WrongCat의 경우 동일하게 실행하나 실행시 WrongCat의 makeSound가 아닌 WrongAnimal의 함수가 실행되어서 Animal, Cat 클래스와 </br>

[virtual function]
대부분의 함수를 호출하는 코드는 컴파일 타임에 고정된 메모리 주소로 변환되는데 이것을 정적 바인딩이라고 한다 C++ 에서 가상함수는 프로그램이 실행될 때 객체를 결정하기 때문에 컴파일 타임에 해당 객체를 특절할 수 없기 때문에 런타임에 올바른 함수가 실행될 수 있도록 하는 동적 바인딩을 한다. C++ 컴파일러는 각각의 개체마다 가상함수 테이블을 가리키는 포인터를 저장하기 위한 숨겨진 멤버를 하나씩 추가하며 가상함수를 하나라도 가지는 클래스에서는 컴파일러가 가상함수 테이블을 만들어서 주소를 저장한다. 가상함수가 있는 클래스는 소멸자도 반드시 가상으로 선언해야한다

### ex01 I don't want to set the world on fire
std::string 배열 100개인 idea를 가지고 있는 Brain 클래스를 만들어서 Dog과 Cat 클래스 안에 동적할당해준다. Dog과 Cat의 복사는 얕은 복사이면 안됨. </br>
[Shallow Copy & Deep Copy]
객체가 가진 멤버들의 값을 새로운 객체로 복사하는 방법. 객체가 참조타입의 멤버를 가지고 있다면 얕은 복사(Shallow copy)는 참조 값만 복사가 되며(주소값을 공유) 깊은 복사(Deep copy)는 참조값의 복사가 아닌 참조된 객체 자체가 복사된다(새로 동적할당을 받고 원본의 데이터 복사). 디폴트 복사 생성자는 기본적으로 얕은복사를 한다. 얕은 복사시 메모리 주소를 공유하기 때문에 한 객체의 소멸자가 실행시 메모리가 해제되어 복사된 객체가 해제된 메모리를 가리키는 메모리 접근 에러가 일어난다.

### ex02 Abstract class
Animal class should not be instantiable => Animal을 추상 클래스(Abstract class)로 만들기</br>
virtual function 프로토타입에 "= 0" 이 붙은 형태를 순수가상함수(pure virtual function)이라고 한다. 함수 정의는 이루어지지 않고 함수 선언만 된 것이라고 볼 수 있는데 자식 클래스에서 반드시 오버라이딩 해야하는 함수이다. 이런 순수가상함수가 하나라도 있다면 이 클래스는 추상클래스라고 한다. 이 클래스는 객체로 만들지 못하고 상속에서만 쓰일 수 있다.
