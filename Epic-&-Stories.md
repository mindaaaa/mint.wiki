<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:FFB84D,50:FF9933,100:CC6600&width=1280&height=200&section=header&text=MINT%20Sprint%20Plan&fontSize=80&fontColor=ffffff&animation=twinkling&fontAlignY=40&desc=Season%200.1%20Sprint%20Planning&descAlignY=70&descAlign=60)

</div>

## 목차

- [Epic1# CLS MVP](#epic1-cls-mvp)
  - [Story Backlog](#story1-cls-mvp-story-backlog)
  - [Task Breakdown](#cls-mvp-task-breakdown)
- [Epic2# Dev Experience](#epic2-dev-experience)
  - [Story Backlog](#dev-experience-story-backlog)
  - [Task Breakdown](#dev-experience-task-breakdown)
- [Epic3# Web Prep](#peic3-web-prep)
  - [Story Backlog](#web-prep-story-backlog)
  - [Task Breakdown](#web-prep-task-breakdown)

---

## Epic1 CLS MVP

### Story1 CLS MVP Story Backlog

| 스토리                                                                                    | 요약                                                                                      | Priority | Status |
| :---------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- | :------: | :----: |
| **Story 1**<br/>사용자는 CLI에서 MINT 스크립트를 실행해 언어의 기본 흐름을 경험할 수 있다 | CLI에서 단일 스크립트를 실행하면 토큰화→파싱→평가가 완주하고 예제 출력이 기대와 일치한다. |    p0    | ready  |
| **Story 2**<br/>사용자는 문법/실행 오류가 발생하면 위치와 원인을 명확히 파악할 수 있다    | 오류 시 라인·컬럼이 포함된 메시지를 제공하고 에러 타입을 구분한다.                        |    p0    | ready  |
| **Story 3**<br/>사용자는 기본 내장 기능을 통해 출력과 값을 다룰 수 있다                   | `sparkle` 출력과 기본 내장 스코프로 결과를 확인할 수 있다.                                |    p0    | ready  |

### Day1: CLS MVP Task Breakdown

#### Story 1 – 사용자는 CLI에서 MINT 스크립트를 실행해 언어의 기본 흐름을 경험할 수 있다

| 태스크                              | 주요 하위 작업                                                           | Priority | Status |
| :---------------------------------- | :----------------------------------------------------------------------- | :------: | :----: |
| 토큰 정의 및 렉서 구현              | 토큰 타입 정의·키워드 맵 구성; 문자열·숫자 리터럴 스캐닝; 렉서 에러 처리 |    p0    | ready  |
| AST 구조 설계 및 파서 구현          | AST 인터페이스 정의; 재귀 하향식 파서; 오류 복구 전략 메모               |    p0    | ready  |
| 평가기에서 핵심 키워드 처리         | 환경 구조 설계; 문/표현식 평가 함수; 런타임 에러 처리                    |    p0    | ready  |
| 문자열·숫자 리터럴과 기본 연산 지원 | 연산자 우선순위 로직; 타입 체크 및 에러 메시지; 리터럴 평가 로직         |    p0    | ready  |

#### Story 2 – 사용자는 문법/실행 오류가 발생하면 위치와 원인을 명확히 파악할 수 있다

| 태스크                                      | 주요 하위 작업                                              | Priority | Status |
| :------------------------------------------ | :---------------------------------------------------------- | :------: | :----: |
| MintError 추상 클래스와 세부 에러 타입 정의 | 에러 클래스·테스트; 에러 헬퍼 함수; 기존 코드 적용(필요 시) |    p0    | ready  |
| 토큰·AST에 위치 정보(line/column) 포함      | 토큰/AST 타입 업데이트; 렉서 위치 계산; 파서 위치 전파      |    p0    | ready  |
| CLI 에러 핸들링 및 메시지 포맷 함수 구성    | 에러 포맷터 작성; CLI 예외 처리; 컬러 출력/하이라이트       |    p0    | ready  |

#### Story 3 – 사용자는 기본 내장 기능을 통해 출력과 값을 다룰 수 있다

| 태스크                               | 주요 하위 작업                                           | Priority | Status |
| :----------------------------------- | :------------------------------------------------------- | :------: | :----: |
| sparkle 출력 기능 구현               | 런타임 `sparkle` 함수; stdout 연결 검증; 출력 포맷 결정  |    p0    | ready  |
| 기본 내장 함수 및 런타임 스코프 정의 | 런타임 스코프 설계; 내장 함수 등록; 목(Mock) 런타임 작성 |    p0    | ready  |

---

## Day1: Dev Experience

### Day1: Dev Experience Story Backlog

| 스토리                                                                            | 요약                                                                                    | Priority | Status |
| :-------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------- | :------: | :----: |
| **Story 1**<br/>사용자는 CLI 명령으로 결과/에러 메시지를 일관되게 확인할 수 있다  | `mint run <file>` 명령이 실행과 에러를 일관된 포맷으로 출력하고 Quick Start가 통과한다. |    p0    | ready  |
| **Story 2**<br/>사용자는 테스트로 핵심 기능의 안정성을 신뢰할 수 있다             | 핵심 모듈 유닛 테스트와 단일 스크립트 E2E 테스트가 준비된다.                            |    p0    | ready  |
| **Story 3**<br/>사용자는 문서와 가이드를 통해 MINT 개념과 사용법을 이해할 수 있다 | README·Wiki에 최신 개념·문법·테스트/에러 전략이 정리된다.                               |    p0    | ready  |

### Day1: Dev Experience Task Breakdown

#### Story 1 – 사용자는 CLI 명령으로 결과/에러 메시지를 일관되게 확인할 수 있다

| 태스크                                    | 주요 하위 작업                                                    | Priority | Status |
| :---------------------------------------- | :---------------------------------------------------------------- | :------: | :----: |
| 파일 실행 및 결과 출력 플로우 구성        | CLI 명령 파싱·파일 로딩; core 호출 래퍼; 종료 코드·출력 포맷 결정 |    p0    | ready  |
| 에러 발생 시 친절한 메시지 노출 로직 연결 | 에러 핸들링 헬퍼; 출력 포맷(색상/이모지); 테스트 케이스 추가      |    p0    | ready  |
| README Quick Start 예제 실행 검증         | 예제 스크립트 준비; 실행 결과 캡처·문서 반영; CI 검증 여부 검토   |    p0    | ready  |

#### Story 2 – 사용자는 테스트로 핵심 기능의 안정성을 신뢰할 수 있다

| 태스크                               | 주요 하위 작업                                      | Priority | Status |
| :----------------------------------- | :-------------------------------------------------- | :------: | :----: |
| 렉서·파서·평가 유닛 테스트 작성      | 테스트 스캐폴드 구성; 성공 케이스; 실패·에러 케이스 |    p0    | ready  |
| 단일 스크립트 end-to-end 테스트 추가 | 통합 테스트 스크립트; 샘플 스크립트; CI 실행 설정   |    p0    | ready  |

#### Story 3 – 사용자는 문서와 가이드를 통해 MINT 개념과 사용법을 이해할 수 있다

| 태스크                                        | 주요 하위 작업                                               | Priority | Status |
| :-------------------------------------------- | :----------------------------------------------------------- | :------: | :----: |
| README/위키에 언어 컨셉 및 핵심 문법 업데이트 | 문서 구조 점검; 문법·키워드 갱신; PR·이슈 링크 업데이트      |    p0    | ready  |
| 에러 처리·테스트 전략 문서화                  | 에러 처리 문서 초안; 테스트 전략 정리; Wiki/README 링크 연결 |    p0    | ready  |

---

## Post-Day1: Web Prep

### Post-Day1: Web Prep Story Backlog

| 스토리                                                                          | 요약                                                                        | Priority | Status |
| :------------------------------------------------------------------------------ | :-------------------------------------------------------------------------- | :------: | :----: |
| **Story 1**<br/>사용자는 향후 웹 터미널에서도 동일한 언어 경험을 기대할 수 있다 | core를 프레임워크 비의존 API로 분리하고 웹 터미널 요구사항 초안을 마련한다. |    p1    | ready  |

### Post-Day1: Web Prep Task Breakdown

#### Story 1 – 사용자는 향후 웹 터미널에서도 동일한 언어 경험을 기대할 수 있다

| 태스크                                             | 주요 하위 작업                                                          | Priority | Status |
| :------------------------------------------------- | :---------------------------------------------------------------------- | :------: | :----: |
| core 모듈을 프레임워크 비의존 API로 노출           | 폴더 구조·엔트리포인트 정비; 빌드 설정 업데이트; CLI/테스트 리팩터링    |    p1    | ready  |
| CLI·향후 웹 앱에서 공용으로 쓸 빌드 출력 구조 정의 | 빌드 스크립트·출력 경로 설계; package.json exports 조정; 배포 전략 초안 |    p1    | ready  |
| React 기반 웹 터미널 아이디어·요구사항 초안 작성   | 사용자 페르소나·시나리오; 기술 스택 조사; Vercel 배포 전략 초안         |    p1    | ready  |

---

_마지막 업데이트: 2025-11-08_
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F1F1F,50:4A4A4A,100:D9D9D9&width=1280&height=200&section=header&text=MINT%20Sprint%20Plan&fontSize=80&fontColor=ffffff&animation=twinkling&fontAlignY=40&desc=Season%200.1%20Sprint%20Planning&descAlignY=70&descAlign=60" alt="배너" width=1280>

## 목차

- [프로젝트 개요](#프로젝트-개요)
- [Initiative 구조](#initiative-구조)
  - [Initiative 1: 언어 코어 구현](#initiative-1-언어-코어-구현)
  - [Initiative 2: 개발 환경 및 도구화](#initiative-2-개발-환경-및-도구화)
  - [Initiative 3: 경험 & 커뮤니티 강화](#initiative-3-경험--커뮤니티-강화)
- [Season 0.1 스프린트 플랜](#season-01-스프린트-플랜)
  - [Week 1 — Lexer & Token 정의](#week-1--lexer--token-정의)
    - [Sprint Backlog](#sprint-backlog)
    - [태스크 관리 & 플래닝 포커](#태스크-관리--플래닝-포커)
      - [Story#1 토큰 스펙 정의](#story1-토큰-스펙-정의)
      - [Story#2 Lexer MVP 구현](#story2-lexer-mvp-구현)
      - [Story#3 진단 및 테스트 환경](#story3-진단-및-테스트-환경)
    - [Sprint 총합](#sprint-총합)
  - [Week 2 — Parser & AST 구축](#week-2--parser--ast-구축)
    - [Story & Task 정의](#story--task-정의-1)
    - [플래닝포커](#플래닝포커-1)
  - [Week 3 — Interpreter & Runtime](#week-3--interpreter--runtime)
    - [Story & Task 정의](#story--task-정의-2)
    - [플래닝포커](#플래닝포커-2)

---

# 프로젝트 개요

> [!NOTE]
> MINT = **Minda's Interpreted Natural Tongue**<br>
> Season 0.1 `Sunlight Drift`는 언어 핵심 기능을 빠르게 탐색하고, 감성적인 개발 경험을 실험하는 것을 목표로 합니다.

```mermaid
graph LR
    A[Week 1<br/>Lexer MVP] --> B[Week 2<br/>Parser & AST]
    B --> C[Week 3<br/>Interpreter & Runtime]

    A --> A1[Token 사전]
    A --> A2[하이라이터 PoC]
    A --> A3[기초 테스트]

    B --> B1[Grammar 설계]
    B --> B2[AST 구조화]
    B --> B3[에러 리커버리]

    C --> C1[Eval Loop]
    C --> C2[표현식/명령 실행]
    C --> C3[디버깅 도구]
```

---

# Initiative

> [!NOTE]
> Season 0.1은 세 가지 Initiative로 구성되며,<br>
> 각 Initiative는 Epic과 Story로 세분화합니다.

## Initiative 1: 언어 코어 구현

- 언어의 문법, 해석, 실행을 위한 코어 로직 정립

| Epic      | 설명                          |
| --------- | ----------------------------- |
| **Epic1** | Lexer 토큰 사전 및 파이프라인 |
| **Epic2** | Parser 및 AST 구조 설계       |
| **Epic3** | Interpreter 및 Runtime        |

## Initiative 2: 개발 환경 및 도구화

- 프로토타이핑, 테스트, 문서화를 위한 개발 도구 구축

| Epic      | 설명                               |
| --------- | ---------------------------------- |
| **Epic1** | CLI & Playground 환경              |
| **Epic2** | Visual Debugger & REPL             |
| **Epic3** | 테스트/빌드 자동화 & 릴리즈 플로우 |

## Initiative 3: 경험 & 커뮤니티 강화

- 사용자 경험을 강화하고 프로젝트 철학을 전달

| Epic      | 설명                      |
| --------- | ------------------------- |
| **Epic1** | 감성적 에러 메시지 가이드 |
| **Epic2** | 문서/위키 개선            |
| **Epic3** | 커뮤니티 활용 콘텐츠      |

---

# Season 0.1 스프린트 플랜

> [!IMPORTANT]
> Season 0.1은 총 3주 스프린트로 진행되며,<br>
> 매주 핵심 기능 완성과 경험 검증을 목표로 합니다.

## Week 1 — Lexer & Token 정의

> [!NOTE] > **목표**: 모든 키워드/토큰을 정의하고 Lexer MVP를 완성한다.

### Sprint Backlog

| 스토리 | 설명                                           | 예상시간 |   담당   |    상태    |
| :----- | :--------------------------------------------- | :------: | :------: | :--------: |
| **#1** | 언어 전용 토큰 스펙을 정리하고 사전을 확정한다 |  3시간   | Language | ⏳ 준비 중 |
| **#2** | Lexer MVP를 구현하고 기본 하이라이터를 만든다  |  6시간   | Language | ⏳ 준비 중 |
| **#3** | 테스트 및 디버깅 도구를 구성한다               |  3시간   | Tooling  | ⏳ 준비 중 |

---

### 태스크 관리 & 플래닝 포커

#### Story#1 토큰 스펙 정의

> [!NOTE] > **디자이너-개발자**는 언어 키워드를 정리하고, 감성적 표현을 위한 토큰 체계를 만든다.

##### 🌱 Language Tasks

| ID           | 내용                                | 예상시간 |
| :----------- | :---------------------------------- | :------: |
| `[Task 1-1]` | 언어 키워드/심볼 수집 및 정리       |   45분   |
| `[Task 1-2]` | Token Category 설계 (Literal, Flow) |  1시간   |
| `[Task 1-3]` | 스타일 가이드 및 Naming 확정        |  1시간   |

##### 🧭 Experience Tasks

| ID           | 내용                         | 예상시간 |
| :----------- | :--------------------------- | :------: |
| `[Task 1-A]` | 감성적 에러 메시지 초안 작성 |   30분   |
| `[Task 1-B]` | 키워드별 설명 템플릿 정의    |   30분   |

- **총 예상 시간:** 3시간
- **완료 기준:** 핵심 토큰 목록이 확정되고, 위키 문서화 초안이 작성된다.

---

#### Story#2 Lexer MVP 구현

> [!NOTE] > **개발자**는 스트림 기반 Lexer를 구현하고, 하이라이팅 PoC를 수행한다.

##### 🧑‍💻 Core Tasks

| ID           | 내용                             | 예상시간 |
| :----------- | :------------------------------- | :------: |
| `[Task 2-1]` | 스트림 리더 & 버퍼 구조 설계     |  1시간   |
| `[Task 2-2]` | Tokenization 로직 구현           |  2시간   |
| `[Task 2-3]` | 에러 핸들링 & 리커버리 플랜 작성 |  1시간   |

##### 🎨 Experience Tasks

| ID           | 내용                           | 예상시간 |
| :----------- | :----------------------------- | :------: |
| `[Task 2-A]` | VSCode Syntax Highlighting PoC |  1시간   |
| `[Task 2-B]` | CLI 색상 출력 스타일 정의      |  1시간   |

- **총 예상 시간:** 6시간
- **완료 기준:** 기본 Lexer가 동작하고, 테스트 명령에 대한 하이라이트 결과를 확인할 수 있다.

---

#### Story#3 진단 및 테스트 환경

> [!NOTE] > **개발자**는 Lexer 기능을 진단할 수 있는 테스트 도구를 구성한다.

##### 🛠️ Tooling Tasks

| ID           | 내용                                     | 예상시간 |
| :----------- | :--------------------------------------- | :------: |
| `[Task 3-1]` | 테스트 케이스 작성 (정상/에러/경계 상황) |  1시간   |
| `[Task 3-2]` | Snapshot 기반 리그레션 테스트 셋업       |  1시간   |
| `[Task 3-3]` | CLI용 Quick Check 스크립트 작성          |   45분   |

##### 📓 Documentation Tasks

| ID           | 내용                               | 예상시간 |
| :----------- | :--------------------------------- | :------: |
| `[Task 3-A]` | 테스트 전략 문서화                 |   30분   |
| `[Task 3-B]` | 개발자 온보딩용 테스트 실행 가이드 |   30분   |

- **총 예상 시간:** 3시간
- **완료 기준:** 기본 테스트 자동화가 구축되고, 위키에 가이드가 게시된다.

---

### Sprint 총합

| 구분              | Language | Tooling |  경험 |       합계 |
| :---------------- | -------: | ------: | ----: | ---------: |
| **예상 작업시간** |    9시간 |   3시간 | 2시간 | **14시간** |

---

#### Lexer 파이프라인 흐름

```mermaid
flowchart TD
    A[Source Input] --> B[Char Reader]
    B --> C{Token Rule}
    C -->|Keyword| D[Keyword Token]
    C -->|Literal| E[Literal Token]
    C -->|Symbol| F[Symbol Token]
    C -->|Whitespace| G[Whitespace Handler]
    D --> H[Token Stream]
    E --> H
    F --> H
    G --> H
    H --> I[Syntax Highlighter]
    H --> J[Test Harness]
```

---

## Week 2 — Parser & AST 구축

> [!NOTE]
> Week 2는 Grammar 정의와 AST 구조화를 중심으로 상세 백로그를 도출합니다.<br>
> Week 1 결과를 반영하여 Story 및 Task를 확정합니다.

### Story & Task 정의

> (Week 1 완료 후 업데이트 예정)

---

### 플래닝포커

> (Week 1 완료 후 업데이트 예정)

---

## Week 3 — Interpreter & Runtime

> [!NOTE]
> Week 3는 Eval Loop, 런타임 스택, 감성적 메시지 출력을 목표로 합니다.<br>
> Parser 완료 후 신규 Story를 정의합니다.

### Story & Task 정의

> (Week 2 완료 후 업데이트 예정)

---

### 플래닝포커

> (Week 2 완료 후 업데이트 예정)

---

_마지막 업데이트: 2025-11-08_