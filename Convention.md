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

    if(condition)    printf("test"); // 코드가 한 줄일 경우 한 줄로 작성

    if(condition)
        printf("test"); // 잘 못된 예시 >> 다음 줄에 작성할 경우 중괄호 사용해야함
}
```
