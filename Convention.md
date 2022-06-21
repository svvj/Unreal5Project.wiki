### 중괄호 행 처리와 탭은 다음과 같이 규정한다. 
```cpp
void function()
{
    if(condition)
    {
         //if
    }
    else
    {
         //else
    }

    if(condition)    printf("test"); // (ㅇ) 코드가 한 줄일 경우 한 줄로 작성

    if(condition)
        printf("test"); // (X) 다음 줄에 작성할 경우 중괄호 사용
}
```
### 매크로
Snake case 표기법을 사용한다.<br/>
(예: MAX_COUNT)
### 구조체
구조체 이름은 Pascal case 표기법을 사용한다. (대부분의 구조체 앞에 DC키워드를 붙여준다.)<br/>
구조체 이름은 동사형 단어보다는 명사형 단어로 명명한다.
```cpp
typedef struct
{
   float variable; // 변수 표기
   void Function(); // 함수 표기
} DCStruct
```
멤버변수 명은 Camel case 표기법을 사용한다. (예: makeFile)<br/>
멤버 함수는 Pascal 표기법을 사용한다.<br/>
구조체의 컴파일 메모리 정렬을 위해 사이즈나 알파벳 순으로 정렬한다.
### 클래스
클래스 이름은 Pascal case 표기법을 사용한다. (클래스 이름은 언리얼에서 사용하는 키워드 + DC를 붙여준다.)
```cpp
class ADCAct
{
public:
    void Function();
private:
    int _member;
}
```
클래스 멤버변수의 경우 Camel case 표기법을 따르되 앞에 '_'를 붙여준다. (예: _makeFile)<br/>
멤버 함수는 Pascal 표기법을 사용한다.<br/>
public > protected > private 순으로 작성하고, 함수 > 변수 순으로 작성한다.
### Enum
enum보단 enum class를 사용하도록 한다.
```cpp
enum class BoxType
{
    TYPE1,
    TYPE2
};
```
enum class 명의 경우 Pascal case를 내부 값의 경우 모두 대문자로 작성한다.
### 변수 이름
모든 변수는 Camel case 표기법을 따른다.<br/>
함수 내부의 변수는 scope 문제로 제일 상단에 정의 한다.<br/>
cpp 파일 내의 전역 변수는 's_'를 붙여서 만든다. (예: s_globalMember)<br/>
상수의 경우 매크로와 마찬가지로 모두 대문자로 만든다. (예: static const PI = 3.14;)
### 전방 선언
각 헤더에 불필요한 헤더들까지 모두 include 하게 되면 circular header include 가 생길 수 있다.<br/> 
따라서 반드시 필요한 경우에만 헤더를 포함해야 되며 pointer나 reference type만을 사용하는 경우에는 전방 선언을 통해 불필요한 헤더 포함을 막을 수 있다.<br/>
전방 선언을 통해 헤더에서 포함되는 다른 헤더들의 개수가 최소한이 되게 유지한다.<br/>
필요하다면 cpp파일에서 헤더를 포함해 circular header include가 최대한 일어나지 않게 해야 한다.<br/>
전방 선언의 경우 포함해야 되는 헤더를 앞에 주석으로 서술하고 그 뒤에 한 줄로 선언하도록 한다.
```cpp
/*#include "DCComponent.h" */ class DCComponent;
```
### 네임스페이스
추후에 library화가 진행 된다면 팀장 주도 하에 회의를 통해 진행한다.
### 함수 주석
|keyword|내용|
|------|---|
|@brief|간단한 설명|
|@details|추가 설명|
|@param|해당 parameter 설명|
|@see|참고 자료|
|@throws|발생 예외 설명|
|@todo|todo list 생성|
|@bug|버그 리포트|
|@author|코드 작성자|
|@date|코드 작성일|
```cpp
class ADCTest
{
public:
    /**
     * @brief 간단한 설명
     * @param parameter1 설명
     * @param parameter2 설명
     * @details 추가 설명
     * @throws 발생 예외 설명
     * @todo todo list 생성
     * @bug 버그 리포트
     * @author 코드 작성자
     * @date 코드 작성일
     */
     void SampleMethod(int param1, int param2);
}
```
### 추가 사항
class 객체 생성 시 getter, setter의 경우 get, set은 소문자로 작성 후 해당 변수를 Pascal case로 작성 (예: getMember, setMember) <br/>
class 객체 생성 시 웬만하면 GetHash 함수를 정의 하도록 한다.<br/>
callback 함수의 경우 'on' 키워드를 붙인다.
### LOG 관련
Issues의 [Logging macro 사용법] 확인