---
layout: wiki
title: 구조체 활용, 공용체, 열거형, typedef
wiki_name: c
parent: c/구조체
order: 5
---

## 구조체 활용, 공용체, 열거형, typedef

구조체 포인터와 배열을 활용해 데이터를 효율적으로 다루는 방법과, 메모리 공간을 공유하는 **공용체(`union`)**, 기호화된 정수를 쓰는 **열거형(`enum`)**, 자료형 이름을 줄여 쓰는 **`typedef`**를 정리한다.

---

### (1) 구조체 포인터와 `->` 연산자

구조체 변수에 주소 연산자(`&`)를 사용하면 구조체 변수 전체의 주소가 구해지며, 이를 저장할 때는 **구조체 포인터**를 사용한다.

#### 예제 17-6: 구조체 포인터의 사용

```c
#include <stdio.h>

struct score         // 구조체 선언
{
    int kor;         // 국어 점수를 저장할 멤버
    int eng;         // 영어 점수
    int math;        // 수학 점수
};

int main(void)
{
    struct score yuni = { 90, 80, 70 };   // 구조체 변수 선언과 초기화
    struct score *ps = &yuni;             // 구조체 포인터에 주소 저장

    printf("국어 : %d\n", (*ps).kor);     // 구조체 포인터로 멤버 접근
    printf("영어 : %d\n", ps->eng);       // -> 연산자 사용
    printf("수학 : %d\n", ps->math);

    return 0;
}

```

실행 결과

```
국어 : 90
영어 : 80
수학 : 70

```

* 멤버 접근 연산자(`.`)가 간접 참조 연산자(`*`)보다 우선순위가 높으므로, 반드시 `(*ps).kor`처럼 **괄호로 묶어야** 한다
* 매번 괄호를 쓰기 번거롭다면 간접 멤버 접근 연산자(`->`)를 사용한다 (`ps->eng`)

---

### (2) 구조체 배열

여러 명의 데이터를 다룰 때는 구조체 변수를 배열로 선언한다. 배열 요소 하나가 구조체 변수 하나가 되며, 메모리에 연속으로 할당된다.

#### 예제 17-7: 구조체 배열을 초기화하고 출력

```c
#include <stdio.h>

struct address       // 주소록을 만들 구조체 선언
{
    char name[20];   // 이름을 저장할 멤버
    int age;         // 나이를 저장할 멤버
    char tel[20];    // 전화번호를 저장할 멤버
    char addr[80];   // 주소를 저장할 멤버
};

int main(void)
{
    struct address list[5] = {
        { "홍길동", 23, "111-1111", "울릉도 독도" },
        { "이순신", 35, "222-2222", "서울 건천동" },
        { "장보고", 19, "333-3333", "완도 청해진" },
        { "유관순", 15, "444-4444", "충남 천안" },
        { "안중근", 45, "555-5555", "황해도 해주" }
    };
    int i;

    for (i = 0; i < 5; i++)
    {
        printf("%10s%5d%15s%20s\n",
               list[i].name, list[i].age, list[i].tel, list[i].addr);
    }

    return 0;
}

```

실행 결과

```
    홍길동   23       111-1111         울릉도 독도
    이순신   35       222-2222         서울 건천동
    장보고   19       333-3333         완도 청해진
    유관순   15       444-4444           충남 천안
    안중근   45       555-5555         황해도 해주

```

---

### (3) 구조체 배열을 처리하는 함수

구조체 배열의 이름은 첫 번째 요소의 주소이므로, 함수의 매개변수로 **구조체 포인터**를 선언해 받는다.

#### 예제 17-8: 함수에서 `->` 연산자를 사용해 구조체 배열 출력

```c
#include <stdio.h>

struct address
{
    char name[20];
    int age;
    char tel[20];
    char addr[80];
};

void print_list(struct address *lp);

int main(void)
{
    struct address list[5] = {
        { "홍길동", 23, "111-1111", "울릉도 독도" },
        { "이순신", 35, "222-2222", "서울 건천동" },
        { "장보고", 19, "333-3333", "완도 청해진" },
        { "유관순", 15, "444-4444", "충남 천안" },
        { "안중근", 45, "555-5555", "황해도 해주" }
    };

    print_list(list);

    return 0;
}

void print_list(struct address *lp)
{
    int i;

    for (i = 0; i < 5; i++)
    {
        printf("%10s%5d%15s%20s\n",
               (lp + i)->name, (lp + i)->age, (lp + i)->tel, (lp + i)->addr);
    }
}

```

* 다음 3가지 표현은 모두 같은 의미이다: `lp[i].name`, `(*(lp + i)).name`, `(lp + i)->name`

---

### (4) 자기 참조 구조체와 연결 리스트

자신의 구조체를 가리키는 포인터 멤버를 포함하는 구조체를 **자기 참조 구조체**라 하며, 이를 포인터로 연결한 자료구조를 연결 리스트(linked list)라고 한다.

#### 예제 17-9: 자기 참조 구조체로 list 만들기

```c
#include <stdio.h>

struct list                  // 자기 참조 구조체
{
    int num;                 // 데이터를 저장하는 멤버
    struct list *next;       // 구조체 자신을 가리키는 포인터 멤버
};

int main(void)
{
    struct list a = { 10, 0 }, b = { 20, 0 }, c = { 30, 0 };
    struct list *head = &a, *current;   // 헤드 포인터 초기화

    a.next = &b;             // a의 포인터 멤버가 b를 가리킴
    b.next = &c;             // b의 포인터 멤버가 c를 가리킴

    printf("head->num : %d\n", head->num);               // a의 num
    printf("head->next->num : %d\n", head->next->num);   // b의 num

    printf("list all : ");
    current = head;          // 최초 current 포인터가 a를 가리킴
    while (current != NULL)  // 마지막 구조체 변수까지 출력하면 반복 종료
    {
        printf("%d ", current->num);
        current = current->next;        // 다음 구조체 변수를 가리키도록 이동
    }
    printf("\n");

    return 0;
}

```

실행 결과

```
head->num : 10
head->next->num : 20
list all : 10 20 30

```

* `head` 포인터의 값을 직접 바꾸면 처음 위치를 잃어버리므로, 순회할 때는 별도의 `current` 포인터를 사용한다

---

### (5) 공용체 (`union`)

공용체(`union`)는 구조체와 선언 형식이 같지만, **모든 멤버가 하나의 저장 공간을 공유**한다는 점이 다르다.

#### 예제 17-10: 공용체를 사용한 학번과 학점 데이터 처리

```c
#include <stdio.h>

union student        // 공용체 선언
{
    int num;         // 학번을 저장할 멤버
    double grade;    // 학점을 저장할 멤버
};

int main(void)
{
    union student s1 = { 315 };          // 첫 번째 멤버만 초기화 가능

    printf("학번 : %d\n", s1.num);
    s1.grade = 4.4;                      // 학점 멤버에 값 대입 (기존 num 공간 덮어씀)
    printf("학점 : %.1lf\n", s1.grade);
    printf("학번 : %d\n", s1.num);       // 값이 바뀐 상태 출력

    return 0;
}

```

실행 결과

```
학번 : 315
학점 : 4.4
학번 : -1717986918

```

* **크기 규칙**: 멤버 중 **크기가 가장 큰 멤버의 크기**로 결정된다 (`double` 기준 8바이트)
* **초기화 규칙**: 중괄호로 초기화할 때는 **첫 번째 멤버만 초기화**된다 (다른 멤버를 초기화하려면 `union student s1 = { .grade = 4.4 };`처럼 지정)
* **장단점**: 메모리를 절약할 수 있지만, 다른 멤버에 값을 대입하면 기존 멤버 값이 덮어씌워지므로 주의해야 한다

---

### (6) 열거형 (`enum`)

열거형(`enum`)은 변수에 저장할 수 있는 정수 값들을 기호화(이름 부여)해 가독성을 높이는 자료형이다.

#### 예제 17-11: 열거형을 사용한 프로그램

```c
#include <stdio.h>

enum season { SPRING, SUMMER, FALL, WINTER };   // 열거형 선언 (0, 1, 2, 3)

int main(void)
{
    enum season ss;          // 열거형 변수 선언
    char *pc = NULL;

    ss = SPRING;
    switch (ss)
    {
    case SPRING:
        pc = "inline"; break;
    case SUMMER:
        pc = "swimming"; break;
    case FALL:
        pc = "trip"; break;
    case WINTER:
        pc = "skiing"; break;
    }
    printf("나의 레저 활동 => %s\n", pc);

    return 0;
}

```

실행 결과

```
나의 레저 활동 => inline

```

* 기본적으로 첫 번째 멤버부터 `0, 1, 2, ...` 순서로 정수가 부여된다
* 중간에 값을 직접 지정하면 그 뒤 멤버는 이전 값보다 **1씩 큰 정수**가 된다 (예: `enum season { SPRING = 5, SUMMER, FALL = 10, WINTER };` → `SUMMER`는 6, `WINTER`는 11)

---

### (7) `typedef`를 사용한 형 재정의

`typedef`를 사용하면 `struct student` 같은 긴 자료형 이름을 간단하게 줄여 쓸 수 있다.

#### 예제 17-12: `typedef`를 사용한 자료형 재정의

```c
#include <stdio.h>

struct student
{
    int num;
    double grade;
};

typedef struct student Student;   // Student형으로 재정의
void print_data(Student *ps);

int main(void)
{
    Student s1 = { 315, 4.2 };    // Student형의 변수 선언과 초기화

    print_data(&s1);

    return 0;
}

void print_data(Student *ps)
{
    printf("학번 : %d\n", ps->num);
    printf("학점 : %.1lf\n", ps->grade);
}

```

실행 결과

```
학번 : 315
학점 : 4.2

```

* 형 선언과 동시에 재정의할 수도 있다 (구조체 이름 생략 가능):

```c
typedef struct
{
    int num;
    double grade;
} Student;

```

---

### 핵심 요약

| 구분 | 기능 | 사용 예 |
| --- | --- | --- |
| 구조체 포인터 | 포인터로 멤버 접근 | `struct student *ps = &s1; ps->num;` |
| 구조체 배열 | 같은 구조체 여러 개 묶음 | `struct address list[5]; list[0].age = 23;` |
| 자기 참조 구조체 | 연결 리스트 구현 | `struct list { int num; struct list *next; };` |
| 공용체 | 하나의 메모리 공간 공유 | `union student { int num; double grade; };` |
| 열거형 | 기호화된 정수 상수 나열 | `enum season { SPRING, SUMMER, FALL, WINTER };` |
| `typedef` | 자료형 이름 재정의 | `typedef struct student Student;` |



```
