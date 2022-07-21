
## [CPP02] </br>이 과제부터 모든 클래스가 Orthodox Canonical Form을 갖추고 있어야 한다
### ex00 My First Class in Orthodox Canonical Class Form
Orthodox canonical class form(OCCF) 에 맞춰서 클래스를 만들어봄
Orthodox Canonical form 은 클래스 내에 Default constructor, Copy constructor, Copy assignment operator, Destructor을 명시적으로 선언하는 것을 말한다. 클래스 객체에 포인터 또는 참조 형식이 있을 때, 깊은 복사 또는 얕은 복사를 비롯해 여러 잠재적 버그를 해결하는데 도움이 된다고 함
### ex01 Towards a more useful fixed-point numver class
float과 int형의 수를 받으면 8비트짜리 고정소수점 형태로 만들어보기</br>
int는 bit shift로 구현 가능하나 float은 시프트 연산이 불가하기 때문에 8칸(2의 8승) 값인 256을 곱해줌</br>
부동소수점과 고정소수점에 대해 알아보았다</br>
[고정소수점]</br>
특성 숫자의 소수점 자리를 고정하는 방식. 구현하기 편하나 정밀도가 낮음</br>
[부동소수점]

<img src="https://user-images.githubusercontent.com/81025416/168531854-ca7c1082-1e65-4604-a875-d1a63d34aeec.jpeg" width="50%" height="50%">

### ex02 Now we're talking
위에서 구현한 Fixed 클래스에 >, <, >=, <=, ==, !=, +, -, \*, /, 전위증감, 후위증감 연산자 오버로딩과 min, max함수 구현</br>
전위증감연산자는 값을 증가시킨 후 클래스 자체를 리턴하면 되지만 후위증감연산자는 클래스 자체의 값은 증가되나 리턴되는 값은 증가되기 전 값을 복사해둔 클래스인 tmp를 반환한다.
