---
layout: wiki
title: 파일 입출력 함수
wiki_name: c
parent: c/파일입출력
order: 3
---

## 파일 입출력 함수

파일 입출력은 다루는 데이터 단위에 따라 **문자(`fgetc`/`fputc`)**, **한 줄(`fgets`/`fputs`)**, **형식 지정(`fscanf`/`fprintf`)**, **바이너리 블록(`fread`/`fwrite`)** 함수로 나뉜다.[cite: 108, 114, 148, 159, 172]

| 구분 | 입력 함수 | 출력 함수 | 파일 끝(실패) 반환값 |
| --- | --- | --- | --- |
| 문자 단위 | `fgetc()` | `fputc()` | `EOF` |
| 한 줄(문자열) | `fgets()` | `fputs()` | `NULL` / `EOF` |
| 형식 지정 | `fscanf()` | `fprintf()` | `EOF` / 음수 |
| 바이너리 블록 | `fread()` | `fwrite()` | 읽은·쓴 데이터 수 |[cite: 143, 175, 179]

---

### (1) 한 줄 단위 입출력 (`fgets`, `fputs`)

`fgets()`는 공백을 포함해 한 줄씩 읽어 **배열 크기 - 1**만큼만 저장하고 끝에 `\0`을 붙인다.[cite: 153] 줄 끝의 개행 문자(`\n`)도 함께 저장한다.[cite: 154]

#### 예제 18-8: 여러 줄의 문장을 입력해 한 줄로 출력

> 실행 전 `a.txt`에 `monkey likes` (엔터), `banana` (엔터)를 입력해 둔다.[cite: 152]

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    FILE *ifp, *ofp;             // 파일 포인터 선언
    char str[80];                // 입력한 문자열을 저장할 배열
    char *res;                   // fgets 함수의 반환값을 저장할 변수

    ifp = fopen("a.txt", "r");   // 입력 파일을 읽기 전용으로 개방
    if (ifp == NULL)
    {
        printf("입력 파일을 열지 못했습니다.\n");
        return 1;
    }

    ofp = fopen("b.txt", "w");   // 출력 파일을 쓰기 전용으로 개방
    if (ofp == NULL)
    {
        printf("출력 파일을 열지 못했습니다.\n");
        return 1;
    }

    while (1)
    {
        res = fgets(str, sizeof(str), ifp);   // 한 줄 입력
        if (res == NULL)                      // 반환값이 널 포인터면 반복 종료
        {
            break;
        }
        str[strlen(str) - 1] = '\0';          // 개행 문자 제거
        fputs(str, ofp);
        fputs(" ", ofp);
    }

    fclose(ifp);                 // 입력 파일 닫기
    fclose(ofp);                 // 출력 파일 닫기

    return 0;
}
```

실행 결과 (`b.txt` 파일 내용)
```text
monkey likes banana
```

- `fgets()`는 파일의 끝에서 `EOF`가 아니라 **`NULL`을 반환**한다[cite: 156]
- `gets()`는 버퍼 크기를 제한하지 않아 위험하므로 `fgets(str, sizeof(str), stdin)`을 쓰는 것이 안전하다[cite: 157, 158]

---

### (2) 형식 지정 입출력 (`fscanf`, `fprintf`)

`fscanf()`는 파일의 숫자 형태 문자열을 변수 자료형에 맞게 자동 변환해 입력하고, `fprintf()`는 변수 값을 문자열로 변환해 파일에 출력한다.[cite: 162, 164]

#### 예제 18-9: 다양한 자료형을 형식에 맞게 입출력

> 실행 전 `a.txt`에 아래 내용을 저장한다.
> ```
> 소원 95 99 96
> 유주 80 85 94
> 신비 92 76 93
> ```[cite: 159]

```c
#include <stdio.h>

int main(void)
{
    FILE *ifp, *ofp;             // 파일 포인터 선언
    char name[20];               // 이름
    int kor, eng, math;          // 세 과목 점수
    int total;                   // 총점
    double avg;                  // 평균
    int res;                     // fscanf 함수의 반환값 저장

    ifp = fopen("a.txt", "r");   // 입력 파일을 읽기 전용으로 개방
    if (ifp == NULL)
    {
        printf("입력 파일을 열지 못했습니다.\n");
        return 1;
    }

    ofp = fopen("b.txt", "w");   // 출력 파일을 쓰기 전용으로 개방
    if (ofp == NULL)
    {
        printf("출력 파일을 열지 못했습니다.\n");
        return 1;
    }

    while (1)
    {
        res = fscanf(ifp, "%s%d%d%d", name, &kor, &eng, &math); // 데이터 입력
        if (res == EOF)          // 파일의 데이터를 모두 읽으면 EOF 반환
        {
            break;
        }
        total = kor + eng + math;                // 총점 계산
        avg = total / 3.0;                       // 평균 계산
        fprintf(ofp, "%s%5d%7.1lf\n", name, total, avg); // 이름, 총점, 평균 출력
    }

    fclose(ifp);
    fclose(ofp);

    return 0;
}
```

실행 결과 (`b.txt` 파일 내용)
```text
소원  290   96.7
유주  259   86.3
신비  261   87.0
```

---

### (3) 바이너리 블록 입출력 (`fread`, `fwrite`)

`fread()`와 `fwrite()`는 변환 과정 없이 **메모리에 있는 비트열 그대로**를 지정한 크기와 개수만큼 입출력한다.[cite: 175, 176]

```c
fwrite(출력할_데이터_주소, 크기, 개수, 파일_포인터);
fread(저장할_데이터_주소, 크기, 개수, 파일_포인터);
```[cite: 173, 175]

#### 예제 18-11: `fprintf`와 `fwrite` 함수의 차이

```c
#include <stdio.h>

int main(void)
{
    FILE *afp, *bfp;
    int num = 10;
    int res;

    afp = fopen("a.txt", "wt");              // 텍스트 모드로 출력 파일 개방
    fprintf(afp, "%d", num);                 // num의 값을 문자로 변환해 출력

    bfp = fopen("b.txt", "wb");              // 바이너리 모드로 출력 파일 개방
    fwrite(&num, sizeof(num), 1, bfp);       // num의 값을 그대로 파일에 출력

    fclose(afp);
    fclose(bfp);

    bfp = fopen("b.txt", "rb");              // 바이너리 모드로 입력 파일 개방
    fread(&res, sizeof(res), 1, bfp);        // 파일의 데이터를 그대로 변수에 입력
    printf("%d", res);                       // 입력한 데이터 확인

    fclose(bfp);

    return 0;
}
```

실행 결과
```text
10
```

- `a.txt`(텍스트): `'1'`, `'0'` 아스키 코드 **2바이트**로 저장됨[cite: 174, 176]
- `b.txt`(바이너리): 정수 `10`의 2진수 값 **4바이트** 그대로 저장됨[cite: 174, 176]
- 대량의 데이터를 저장·복원할 때 유용하며, 개행 문자 변환을 막기 위해 반드시 **바이너리 모드(`rb`, `wb`)**로 개방한다
