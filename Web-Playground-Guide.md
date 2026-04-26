<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:90EE90,50:98FB98,100:ADFF2F&width=1280&height=220&section=header&text=Web%20Playground%20Guide&fontSize=64&fontColor=ffffff&desc=온라인에서%20MINT를%20체험하세요&descColor=ffffff&animation=twinkling&fontAlignY=40&descAlignY=70&descAlign=60">

</div>

> [!IMPORTANT]
> ⚠️ 이 가이드는 v1.0(웹 터미널 컨셉 플레이그라운드) 기준이며 최신 버전과 차이가 있습니다.  

## 목차

- [시작하기](#시작하기)
- [이스케이프 문자 주의사항](#이스케이프-문자-주의사항)
- [명령어 가이드](#명령어-가이드)
  - [MINT 명령어](#mint-명령어)
  - [시스템 명령어](#시스템-명령어)
  - [파일시스템 명령어](#파일시스템-명령어)
- [MINT 예제 모음](#mint-예제-모음)
- [다음 단계](#다음-단계)

---

## 시작하기

웹 플레이그라운드에서 MINT를 시작하는 방법

1. [웹 플레이그라운드](https://mint-woad.vercel.app/) 접속
2. 터미널 아이콘을 **더블클릭**하여 터미널 창 열기
3. 명령어 입력 후 Enter로 실행

> [!TIP]
> `help` 명령어로 사용 가능한 모든 명령어를 확인할 수 있습니다.

---

## 이스케이프 문자 주의사항

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS7p4lP68N-ogOyXVxD3jYzR2VWHqRq-Qs7rg&s" alt="모두 주목" width=400>

> [!IMPORTANT]
> 웹 플레이그라운드에서 `mint` 명령어를 사용할 때는 <br>**문자열 내부의 따옴표를 백슬래시(`\`)로 이스케이프**해야 합니다.

### 올바른 사용법

```bash
# 올바른 예시
mint "sparkle \"hello, mint!\""

# 여러 줄 코드
mint "plant x = 10\nbreeze (x > 5) softly {\n  sparkle x\n}"
```

### 잘못된 사용법

```bash
# 잘못된 예시 - 따옴표가 닫혀버림
mint "sparkle "hello, mint!""

# 잘못된 예시 - 따옴표 이스케이프 없음
mint "sparkle 'hello, mint!'"
```

### 이스케이프 규칙

| 문자 | 이스케이프 | 설명 |
|------|-----------|------|
| `"` | `\"` | 문자열 내부의 큰따옴표 |
| `'` | `\'` | 문자열 내부의 작은따옴표 |
| `\n` | `\\n` | 줄바꿈 (문자열 내부) |
| `\t` | `\\t` | 탭 (문자열 내부) |

> [!WARNING]
> 문자열 내부에 따옴표가 있을 때는 반드시 백슬래시로 이스케이프하세요!
> 그렇지 않으면 파서 에러가 발생합니다.

---

## 명령어 가이드

### MINT 명령어

#### 1. `mint` - MINT 코드 실행

MINT 코드를 실행합니다.

**사용법**
```bash
mint "코드"
```

**예시**
```bash
mint "sparkle \"hello, mint!\""
mint "plant x = 10\nsparkle x"
```

**주의사항**
- 코드는 큰따옴표로 감싸야 합니다
- 문자열 내부의 따옴표는 `\"`로 이스케이프하세요
- 여러 줄 코드는 `\n`으로 구분하세요

#### 2. `whisper` - 메시지 속삭이기

부드러운 메시지를 속삭입니다.

**사용법**
```bash
whisper "메시지"
```

**예시**
```bash
whisper "peace and calm"
whisper "코드는 자연처럼 흐른다"
```

#### 3. `example` - 예제 보기

랜덤으로 MINT 예제를 보여줍니다.

**사용법**
```bash
example
```

#### 4. `about` - MINT 소개

MINT 언어에 대한 소개를 보여줍니다.

**사용법**
```bash
about
```

---

### 시스템 명령어

#### 1. `help` - 도움말 표시

사용 가능한 모든 명령어를 보여줍니다.

**사용법:**
```bash
help
```

#### 2. `clear` - 화면 지우기

터미널 화면을 지웁니다.

**사용법**
```bash
clear
```

또는 단축키: `Ctrl + L`

#### 3. `echo` - 텍스트 출력

텍스트를 그대로 출력합니다.

**사용법**
```bash
echo 텍스트
```

**예시**
```bash
echo hello world
echo "여러 단어도 가능합니다"
```

#### 4. `date` - 현재 날짜와 시간

현재 날짜와 시간을 표시합니다.

**사용법**
```bash
date
```

#### 5. `history` - 명령어 기록

이전에 입력한 명령어 목록을 보여줍니다.

**사용법**
```bash
history
```

> [!TIP]
> - `Arrow Up` 키로 이전 명령어를 불러올 수 있습니다
> - `Arrow Down` 키로 다음 명령어로 이동할 수 있습니다

#### 6. `version` - 버전 정보

MINT 버전 정보를 표시합니다.

**사용법:**
```bash
version
```

---

### 파일시스템 명령어

#### 1. `cat` - 파일 읽기

파일 내용을 출력합니다.

**사용법**
```bash
cat 파일명
```

**예시**
```bash
cat hello.mint
cat examples/conditional.mint
```

#### 2. `ls` - 파일 목록

디렉토리의 파일 목록을 보여줍니다.

**사용법**
```bash
ls [디렉토리명]
```

**예시**
```bash
ls
ls examples
```

---

## MINT 예제 모음

### 1. 기본 출력

```bash
mint "sparkle \"hello, mint!\""
```

**출력**
```
hello, mint!
```



### 2. 변수 선언과 사용

```bash
mint "plant name = \"mint whisperer\"\nplant age = 1\nsparkle name\nsparkle age"
```

**출력:**
```
mint whisperer
1
```


### 3. 조건문 (breeze)

```bash
mint "plant mood = \"sunny\"\nbreeze (mood == \"sunny\") softly {\n  sparkle \"time to bask in the sunlight\"\n}"
```

**출력:**
```
time to bask in the sunlight
```



### 4. 반복문 (bloom)

```bash
mint "plant count = 0\nbloom (count < 3) softly {\n  sparkle count\n  plant count = count + 1\n}"
```

**출력:**
```
0
1
2
```



### 5. 함수 선언과 호출

```bash
mint "petal greet(name) {\n  sparkle \"hello, \" + name\n  gift \"🌼\"\n}\nsparkle greet(\"mint whisperer\")"
```

**출력:**
```
hello, mint whisperer
🌼
```



### 6. 문자열 결합

```bash
mint "plant day = \"day \"\nplant count = 0\nsparkle day + count"
```

**출력:**
```
day 0
```



### 7. 중첩 반복문

```bash
mint "plant i = 0\nbloom (i < 2) softly {\n  plant j = 0\n  bloom (j < 2) softly {\n    sparkle i + \"-\" + j\n    plant j = j + 1\n  }\n  plant i = i + 1\n}"
```

**출력:**
```
0-0
0-1
1-0
1-1
```



### 8. 중첩 조건문

```bash
mint "plant x = 10\nbreeze (x > 5) softly {\n  breeze (x < 20) softly {\n    sparkle \"between 5 and 20\"\n  }\n}"
```

**출력:**
```
between 5 and 20
```



### 9. 복잡한 조건과 반복

```bash
mint "plant mood = \"sunny\"\nplant count = 0\nbreeze (mood == \"sunny\") softly {\n  bloom (count < 3) softly {\n    sparkle \"day \" + count\n    plant count = count + 1\n  }\n}"
```

**출력:**
```
day 0
day 1
day 2
```



### 10. 함수로 계산하기

```bash
mint "petal add(a, b) {\n  gift a + b\n}\npetal multiply(a, b) {\n  gift a * b\n}\nsparkle add(5, 3)\nsparkle multiply(4, 2)"
```

**출력:**
```
8
8
```



### 11. 여러 변수와 연산

```bash
mint "plant width = 10\nplant height = 5\nplant area = width * height\nplant perimeter = (width + height) * 2\nsparkle \"area: \" + area\nsparkle \"perimeter: \" + perimeter"
```

**출력:**
```
area: 50
perimeter: 30
```



### 12. 실용적인 예제 - 카운터

```bash
mint "plant limit = 5\nplant current = 0\nbloom (current < limit) softly {\n  breeze (current == 0) softly {\n    sparkle \"starting...\"\n  }\n  sparkle \"count: \" + current\n  plant current = current + 1\n}\nsparkle \"finished!\""
```

**출력:**
```
starting...
count: 0
count: 1
count: 2
count: 3
count: 4
finished!
```



### 13. 비교 연산자 활용

```bash
mint "plant age = 20\nbreeze (age >= 18) softly {\n  sparkle \"adult\"\n}\nbreeze (age < 18) softly {\n  sparkle \"minor\"\n}"
```

**출력:**
```
adult
```



### 14. 문자열과 숫자 혼합

```bash
mint "plant name = \"mint\"\nplant version = 1\nplant year = 2025\nsparkle name + \" v\" + version + \" released in \" + year"
```

**출력:**
```
mint v1 released in 2025
```

---

## 다음 단계

웹 플레이그라운드에서 MINT를 충분히 체험했다면,

1. **CLI 환경으로 전환**
   - 로컬에 설치하여 파일로 코드를 작성하고 실행해보세요!
   - [Getting Started 가이드](https://github.com/mindaaaa/mint/wiki/Getting-Started) 참고

2. **더 많은 예제 탐색**
   - `example` 명령어로 랜덤 예제를 확인하세요
   - 프로젝트의 `examples/` 폴더에 또 다른 예제가 있습니다!

3. **문법 가이드 학습**
   - [언어 가이드](https://github.com/mindaaaa/mint/wiki/%EC%96%B8%EC%96%B4-%EA%B0%80%EC%9D%B4%EB%93%9C)에서 상세한 문법을 확인하세요

4. **에러 이해하기**
   - [에러 이해하기](https://github.com/mindaaaa/mint/wiki/%EC%97%90%EB%9F%AC-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)에서 에러 메시지 해석 방법을 배우세요

---

## 🧙‍♂️ 팁과 트릭

### 명령어 히스토리 활용
| 단축키/명령어 | 설명 |
|--------------|------|
| `Arrow Up` | 이전 명령어 불러오기 |
| `Arrow Down` | 다음 명령어로 이동 |
| `history` | 전체 히스토리 확인 |

### 빠른 화면 정리
- `clear` 또는 `Ctrl + L`로 화면을 즉시 정리하세요

### 복잡한 코드 작성
- 여러 줄 코드는 `\n`으로 구분하세요
- 문자열 내부의 따옴표는 반드시 `\"`로 이스케이프하세요

### 도움말 확인
- `help` 명령어로 언제든지 사용 가능한 명령어를 확인할 수 있습니다

---

_마지막 업데이트: 2025-11-24_