## [CPP08]
### 반복자(iterator)<br>
반복자는 컨테이너의 한 지점을 가리키는 객체이다. 컨테이너의 종류와 내부 구조에 상관없이 한 요소를 가리키는 행동을 동일하게 반복자를 통해 사용할 수 있다.<br>
반복자의 처음 begin() 은 데이터 집합의 첫번째 인덱스, 끝 end()는 마지막 요소의 다음을 가르키기 때문에 반 열린 구간이라 표현함. 표기법은 [begin:end) <br>
1. 반복자는 시퀀스의 요소를 가리킨다. (시퀀스 : 시작과 끝이 있는 데이터 집합, 시퀀스의 시작과 끝은 한 쌍의 반복자로 나타낸다.)
2. ‘==’와 ‘!=’를 이용해서 두 반복자를 비교할 수 있다.
3. 단항 연산자 *(역참조나 ~의 내용)를 이용해서 반복자가 가리키는 요소의 값을 참조할 수 있다.
4. ‘++’을 이용해서 다음 요소를 가리키는 반복자를 얻을 수 있다.
### 시퀀스 컨테이너
동일한 타입의 자료 집합 컨테이너
* 벡터 Vector : 동적배열
* 리스트 List : 이중연결 리스트로 구현된 컨테이너
* 덱 Deque: 벡터와 비슷하나 양 끝에서 자료삽입, 삭제가 가능함
### 연관 컨테이너
연관 컨테이너(Associative Container)는 키와 값처럼 관련이 있는 데이터를 하나의 쌍으로 저장하는 컨테이너이다<br>
* 셋 : 데이터가 정렬된 위치에 삽입, 셋은 키의 중복을 허용하지 않으나 멀티셋은 중복을 허용한다.
* 맵 : 셋이 키의 집합만을 관리하는데 비해 맵은 키(key)와 값(value)을 쌍으로 관리함. 정렬 기준은 키가 된다.
#### 컨테이너 어댑터
기존 컨테이너의 기능 중 일부만을 공개하여 기능이 제한되거나 변형된 컨테이너를 만든 것
* 스택 Stack : 스텍에 들어갈 데이터 타입과 스텍이 자료 저장을 위해 사용할 컨테이너를 인수로 받음<br>
넣은 순서의 역순으로 값이 빼짐(LIFO),<br>
push, pop, top 세가지 기능 제공
* 큐 Queue : 디폴트 컨테이너 타입은 덱, 리스트로 변경 가능하나 벡터로 못받음(배열 앞에서 추가나 삭제를 못하기 때문에)<br>
먼저 들어간 값이 먼저 나옴(FIFO)<br>
push, pop, front, back, size, empty, 생성자 제공
* 우선순위 큐 : 디폴트는 벡터, 데크로 변형 가능, 리스트는 사용 불가(임의의 접근이 안돼서)<br>
벡터와 비슷하되, 값을 빼낼 때 가장 큰 값을 리턴<br>
push, pop, top 제공

참고 : http://soen.kr <br>
https://en.cppreference.com/w/ <br>
https://cplusplus.com/ <br>

### ex00 Easy find
찾고자 하는 값의 iterator를 리턴하는 easyfind 함수 구현하기 <br>
반복자를 파라미터로 받는 find 함수를 사용해서 위치 찾고 범위 벗어날 경우 error throw<br>
`InputIterator find (InputIterator first, InputIterator last, const T& val)`
### ex01 Span
unsigned int 값을 가지고 있는 int 범위 N개의 원소들을 가지고 있는 Span class를 만들어라 <br>
Span 클래스에 원소를 추가하는 addNumber() 함수, 원소들사이에 가장 작은 값의 차이를 리턴하는 shortestSpan(), 가장 큰 값의 차이를 리턴하는 longestSpan() 함수들을 클래스에 추가해야 하며 iterator 범위를 받아서 그 원소들을 한번에 추가하는 addNumber()함수도 오버로딩해야한다.
### ex02 Mutated abomination
stack 컨테이너에는 iterable하지 않기 때문에 기존 stack 기능은 있으며 iterator까지 이용 가능한 stack인 MutantStack 클래스를 만들어보기<br>
![image](https://user-images.githubusercontent.com/81025416/178742738-f4ed59ab-8988-4c05-88f9-116a1328fa82.png, width: 100)<br>
stack에는 stack이 구성되는 container가 멤버변수로 들어있기 때문에 그 멤버변수의 iterator를 이용해서 mutantStack에서 begin(), end(), rbegin(), rend()를 구현했다.
