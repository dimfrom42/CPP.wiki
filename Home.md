## [CPP00]
### ex00 Megaphone
실행시 받은 인자중 소문자를 대문자로 바꿔서 출력하는 프로그램을 만들어라</br>
=> toupper 함수 이용</br>
string을 처음으로 사용. 멤버 함수인 begin, end, size, length 등을 이용해서 쉽게 정보를 얻을 수 있다</br>

### ex01 My Awesome PhoneBook
PhoneBook과 Contact 클래스를 이용해 ADD, SEARCH, EXIT 기능이 있는 전화번호부 프로그램 만들기</br>
implement two classes :
* PhoneBook
    1. it has array of contacts
    2. it can store a maximum of 8 contacts. if you add 9th contact, replace the oldest one by the new one
    3. dynamic allocation is forbidden
* Contcat
    * stands for a phonebook contact
The program only accepts ADD, SEARCH, EXIT
* ADD
    * contact fields ar : first name, last name, nickname, phone number, darkest secret
* SEARCH
    * display the saved contacts as a list of 4 columns: index, first name, last name and nickname
    * Each column must be 10 characters wide, separated by '|' and right-aligned. is the text is longer than the column, turncate it and last displayable character will be replaced by dot('.')
    * then put an index number for more imformation
* EXIT
    * the program quits and the contact are lost forever!

인풋값을 std::getline으로 받을지 std::cin으로 받을지에 대해 많이 고민함 </br>

[ std::cin ]
입력값을 띄어쓰기, 엔터등으로 나누기 때문에 공백을 무시함</br>
* ERROR : " ADD SEARCH " 이런식으로 공백을 사이에 두고 두 문자를 입력했을 때 ADD부분만 인풋으로 들어와서 사용되고 버퍼에 SEARCH가 남아 있어서 다음 입력값을 받는 부분에서 자동으로 SEARCH값이 들어와서 실행됨
    => 우선 값을 받아서 변수에 저장 후, cin.get()를 사용해 뒤에 남은 버퍼가 개행인지 여부를 확인함

[ std::getline ]
개행을 기준으로 입력값을 받음</br>
contact 정보를 저장할 때 띄어쓰기가 있어도 전체 인풋 값이 잘 저장되어야 하기 때문에 getline이용</br>
* ERROR : 공백이 모두 저장됨
    => 첫번째 파라미터에 std::cin >> std::ws로 앞의 공백을 모두 스킵해줌
