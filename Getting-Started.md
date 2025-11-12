## 목차

- [사전 준비](#사전-준비)
- [설치 방법](#설치-방법)
- [첫 코드 작성](#첫-코드-작성)
- [기본 예제 실행](#기본-예제-실행)
- [문제 해결](#문제-해결)

---

# 사전 준비

- Node.js 20 LTS 이상
- npm 10 이상
- Git

---

# 설치 방법

1. 프로젝트 클론


   ```bash
   git clone https://github.com/mindaaaa/mint.git
   cd mint
   ```
2. 의존성 설치


   ```bash
   npm install
   ```
3. 빌드 (선택)  


   CLI 실행 전 최신 `dist`가 필요하다면
   ```bash
   npm run build
   ```

---

# 첫 코드 작성

1. 새 파일 생성 `hello.mint`


   ```mint
   sparkle "hello, mint!"
   ```
2. 실행


   ```bash
   npx mint run hello.mint
   ```
   혹은


   ```bash
   npm start -- run hello.mint
   ```
3. 예상 출력


   ```
   🌿 Result
     hello, mint!
   ```

---

# 기본 예제 실행

- `examples/conditional.mint` 제어 흐름

  ```bash
  npx mint run examples/conditional.mint
  ```

- `examples/functions.mint` 함수 사용


  ```bash
  npx mint run examples/functions.mint
  ```

- 에러 시나리오 체험

  ```bash
  npx mint run examples/errors.mint
  ```

  에러 메시지 해석은 [에러 핸들링]()를 참고하세요.

테스트 실행

```bash
npm test
```

자세한 테스트 전략은 [테스트 전략]()에서 확인할 수 있습니다.

---

# 문제 해결

| 증상                      | 해결 방법                                                                 |
| ------------------------- | ------------------------------------------------------------------------- |
| `mint: command not found` | 빌드 후 `npx mint ...` 형태로 실행하거나 `npm install -g .`로 글로벌 설치 |
| `ERR_MODULE_NOT_FOUND`    | `npm run build`로 최신 `dist` 생성 여부 확인                              |
| 파일 관련 오류            | 절대 경로 시도, 확장자가 `.mint`인지 확인                                 |
| 렉서/파서 오류            | 에러 메시지의 `line`, `column`, `near` 정보를 참고해 코드 수정            |

> [!TIP]
> 추가로, 에러 처리 흐름은 [에러 핸들링]()<br>
> 언어 키워드와 문법은 [언어 가이드]()를 참고하세요.

---

마지막 업데이트: 2025-11-12