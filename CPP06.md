

## [CPP06]
### ex00 Conversion of scalar types
파라미터를 c++ 리터럴의 가장 일반적인 형태인 string 표현으로 받는 프로그램을 만들어라.</br>
그 리터럴은 scalar값인 char, int, float, double중 하나에 속해있어야 한다. char를 제외하고는 십진법만 사용됨</br></br>

char literals : 'c', 'a', ...
  undisplayable characters는 인풋으로 사용되지 않는다. 변환한 char가 undisplayable이면 알림 메시지 표현

int literals : 0, -42, 42...

float literals : 0.0f, -4.2f, 4.2f...
  nan, -inff, +inff도 처리해야 함

double literals : 0..0, -4.2, 4.2...
  nan, -inf, +inf도 처리해야 함

먼저 
1) 파라미터로 패스된 타입을 가려내고,
2) string형태에서 원래 타입으로 변환시킨 후,
3) 나머지 세개의 다른 데이터 타입으로 변환해야한다.
4) 마지막으로 아래와 같이 결과를 출력해야 한다

```
./convert 0
char: Non displayable
int: 0
float: 0.0f
double: 0.0
./convert nan
char: impossible
int: impossible
float: nanf
double: nan
./convert 42.0f
char: '*'
int: 42
float: 42.0f
double: 42.0
```
변환이 말이 되지 않거나 오버플로우가 발생할 때, 그 타입의 변환이 불가능하다는 정보의 메세지를 띄워야 한다. numeric limits나 special value의 헤더는 허용됨</br>
\* 상수와 리터럴 => 상수는 변하지 않는 변수(메모리 위치), 리터럴은 변수의 값이 변하지 않는 데이터(메모리 위치 안의 값)을 뜻한다.</br>
둘 다 변하지 않는 값을 의미하지만 상수는 변하지 않는 변수를 뜻하기 때문에 참조변수를 상수로 지정하면 참조변수 메모리의 주소값이 변하지 않는다는 의미지 그 주소가 가리키는 데이터들까지 상수라는 의미가 아니라 값은 수정이 가능하다. 그러나 리터럴은 데이터 그 자체이기 때문에 변수에 넣는 변하지 않는 데이터를 뜻한다. 대게 인스턴스는 리터럴이 아니나 string같은 불변 클래스를 객체 리터럴이라고 칭한다.</br>

[구현] `static_cast`를 사용해보는 과제. 인자를 string으로 받아 그 원래 타입을 가려내고 변환하는 과정을 stod같은 함수를 사용해서 변환하면 손쉬우나 과제는 c++98버전만 허용하기 때문에 string을 각 타입으로 변환하는 함수들을 사용하지 못했다. 그래서 인자들을 쪼개서 파싱해서 타입을 밝힌 뒤 std::stringstream으로 받아서 각 타입에 넣어주고 static_cast로 다른 타입으로 변환해줌

### ex01 Serialization
reinterpret_cast를 사용해보는 과제. 임의의 포인터 타입끼리의 변환과 정수형을 포인터로 바꾸는 것을 허용하는 캐스트 연산자이다. 포인터를 정수 표현으로 변환할 때 유용하게 사용. 다른 형태의 포인터로 변경이 가능하기 때문에 잘못 사용하는 경우 결과 값이 컴파일러에 따라 다르거나 예상치 못한 값이 나올 수도 있음</br>
Data 클래스 포인터를 uintptret_t타입 변수에 담고 그걸 다시 Data 클래스 포인터로 변환해보며 그 과정에서 주소값이 똑같이 담기는지, 클래스 안에 있는 값은 변함 없이 잘 보존되어 있는지를 확인</br>
serialization (직렬화) : 객체가 어떤 특정 메모리상 사용되는데 그 상태 그대로는 저장이나 네트워크 전송이 어려울 때 다른 환경에서 사용할 수 있게 바꾸는것</br>
desericalization (역직렬화) : 직렬화 반대. 스트림에서 객체를 재구성</br>
intptr_t, uintptr_t 포인터의 주소를 저장하는데 사용됨. 시스템 내부에서 사용하는 포인터와 같은 크기.</br>

### ex02 Identify real type
dynamic_cast를 이용해보는 과제. 안전한 다운캐스팅용. 부모 클래스의 포인터에서 자식 클래스의 포인터로 다운캐스팅해주는 연산자. 실제로 부모클래스 포인터가 무엇을 가리키고있는지를 보고 같은 타입으로 다운캐스팅 할 경우에만 변환이 성공적으로 이루어짐. 성공시 new_type의 value를 리턴한다. 포인터로의 변환 실패시 NULL을 리턴하며 참조자로의 변환이 실패할 경우 exception을 throw한다(참조자에는 NULL이 들어갈 수 없기 때문에).
