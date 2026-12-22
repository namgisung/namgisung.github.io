---
layout: wiki
title: 파일 출력
wiki_name: c
parent: c/파일입출력
order: 2
---

## 파일 출력

**파일 출력**은 메인 메모리의 데이터를 하드디스크의 파일로 저장하는 작업이다.[cite: 94] 쓰기 모드(`w`, `a`)로 파일을 개방한 뒤 출력 함수를 호출하면, 데이터는 스트림 파일의 **버퍼**에 모였다가 한 번에 저장 장치로 기록된다.[cite: 100, 116]

---

### (1) 문자 단위 파일 출력 (`fputc`)

`fputc()`는 출력할 문자와 파일 포인터를 인수로 받아 파일로 문자를 출력한다.[cite: 114]

#### 예제 18-3: 문자열을 한 문자씩 파일로 출력하기

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;                    // 파일 포인터 선언
    char str[] = "banana";       // 출력할 문자열
    int i;                       // 반복 제어 변수

    fp = fopen("b.txt", "w");    // 쓰기 전용으로 개방
    if (fp == NULL)              // 파일 개방 확인
    {
        printf("파일을 만들지 못했습니다.\n");
        return 1;
    }

    i = 0;                       // 문자 배열의 첫 번째 문자부터 출력
    while (str[i] != '\0')       // 널 문자가 아니면
    {
        fputc(str[i], fp);       // 문자를 파일에 출력
        i++;                     // 다음 문자로 이동
    }
    fputc('\n', fp);
    fclose(fp);                  // 파일 닫음

    return 0;
}
```

실행 결과 (`b.txt` 파일 내용)
```text
banana
```

- 버퍼가 가득 차거나, 개행 문자(`\n`)를 출력하거나, 파일을 닫을 때(`fclose`) 버퍼의 내용이 실제 파일로 출력된다[cite: 117]
- 버퍼 데이터를 즉시 장치로 출력해야 한다면 `fflush()`를 사용한다[cite: 117]

---

### (2) `stdin`과 `stdout`을 직접 사용한 입출력

`fgetc()`와 `fputc()`에 파일 포인터 대신 `stdin`, `stdout`을 넘기면 키보드와 모니터로 입출력할 수 있다.[cite: 125]

#### 예제 18-5: `stdin`과 `stdout`을 사용한 문자 입출력

```c
#include <stdio.h>

int main(void)
{
    int ch;                      // 입력한 문자를 저장할 변수

    while (1)
    {
        ch = fgetc(stdin);       // 키보드에서 문자 입력
        if (ch == EOF)           // <Ctrl> + <Z>로 입력 종료
        {
            break;
        }
        fputc(ch, stdout);       // 화면에 문자 출력
    }

    return 0;
}
```

실행 결과
```text
rabbit
rabbit
turtle
turtle
^Z
```

---

### (3) 텍스트 파일과 바이너리 파일

- **텍스트 파일(`t`)**: 데이터를 아스키 코드 값에 따라 저장 (메모장으로 확인 가능)[cite: 127]
- **바이너리 파일(`b`)**: 데이터를 2진 비트열 그대로 저장[cite: 127, 174]

#### 예제 18-6: 파일의 형태와 개방 모드가 다른 경우

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    int ary[10] = { 13, 10, 13, 13, 10, 26, 13, 10, 13, 10 };
    int i, res;

    fp = fopen("a.txt", "wb");   // 바이너리 파일로 개방
    for (i = 0; i < 10; i++)
    {
        fputc(ary[i], fp);       // 배열 요소의 각 값에 해당하는 아스키 문자 출력
    }
    fclose(fp);                  // 파일 닫음

    fp = fopen("a.txt", "rt");   // 같은 파일을 텍스트 파일로 개방
    while (1)
    {
        res = fgetc(fp);         // 파일에서 한 문자 입력
        if (res == EOF) break;
        printf("%4d", res);      // 입력한 문자의 아스키 코드 값 출력
    }
    fclose(fp);                  // 파일 닫음

    return 0;
}
```

실행 결과
```text
10  13  10
```

- 텍스트 모드로 읽을 때 `\r\n`(13, 10)은 `\n`(10) 하나로 변환되고, `26`(`Ctrl + Z`)을 만나면 파일의 끝(`EOF`)으로 인식해 3개만 출력된다[cite: 131]
- 줄바꿈 방식: Windows는 `\r\n`, 유닉스/리눅스는 `\n`, 구형 macOS는 `\r`을 사용한다[cite: 132]

---

### (4) 읽기/쓰기 전환 (`fseek`, `rewind`, `feof`)

```c
int fseek(FILE *stream, long offset, int whence);
void rewind(FILE *stream);
int feof(FILE *stream);
```[cite: 139, 140, 141]

| 매크로명 | 값 | 기준 위치 | 오프셋(offset) |
| --- | --- | --- | --- |
| `SEEK_SET` | `0` | 파일의 처음 | 양수만 가능 |
| `SEEK_CUR` | `1` | 파일의 현재 위치 | 양수·음수 모두 가능 |
| `SEEK_END` | `2` | 파일의 끝 | 음수만 가능 |[cite: 139]

#### 예제 18-7: `a+` 모드로 파일의 내용을 확인하며 출력

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    FILE *fp;
    char str[20];

    fp = fopen("a.txt", "a+");   // 읽기 가능한 추가 모드로 개방
    if (fp == NULL)              // 파일 개방 확인
    {
        printf("파일을 만들지 못했습니다.\n");
        return 1;
    }

    while (1)
    {
        printf("과일 이름 : ");
        scanf("%s", str);        // 키보드로 과일 이름 입력
        if (strcmp(str, "end") == 0)          // end 입력 시 종료
        {
            break;
        }
        else if (strcmp(str, "list") == 0)    // list를 입력하면 파일의 내용 확인
        {
            fseek(fp, 0, SEEK_SET);           // 버퍼의 위치 지시자를 맨 처음으로 이동
            while (1)
            {
                fgets(str, sizeof(str), fp);  // 과일 이름을 읽는다
                if (feof(fp))                 // 파일의 내용을 모두 읽으면 종료
                {
                    break;
                }
                printf("%s", str);            // 읽은 과일 이름을 화면 출력
            }
        }
        else
        {
            fprintf(fp, "%s\n", str);         // 입력한 과일 이름을 파일에 출력
        }
    }
    fclose(fp);

    return 0;
}
```

실행 결과
```text
과일 이름 : apple
과일 이름 : banana
과일 이름 : list
apple
banana
과일 이름 : strawberry
과일 이름 : list
apple
banana
strawberry
과일 이름 : end
```

- `a+`, `w+`, `r+` 모드에서 **읽기와 쓰기를 전환할 때는 반드시 `fseek()`(또는 `rewind()`)를 호출**해야 입출력 순서가 꼬이지 않는다[cite: 137, 140, 141]
- `feof(fp)`는 입력 함수가 데이터 입력에 실패한 뒤에 호출해 파일의 끝인지 확인한다 (끝이면 0이 아닌 값 반환)[cite: 141]
