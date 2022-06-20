## 중괄호 행 처리와 탭은 다음과 같이 규정한다.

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
## 작명 규칙
### 매크로
Snake case 표기법을 사용한다.
(예: MAX_COUNT)