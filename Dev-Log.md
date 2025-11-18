### 회의 내용

### 회의가 필요한 안건(완료)

1. 코드 리팩토링 필요. 현재 id, userName을 전달하는 FE 로직이 구현되어 있지 않음(완료)
2. 백엔드에서도 syscall부분은  id, userName을 전달하는 로직이 구현되어 있지 않음 (후순위)
3. 터미널 명령어도 실시간 동기화가 필요한가? (후순위)
4. 브로드 캐스팅 방법을 J209가 정하고, 전달해줘야 됨(완료)

### api 호출 방식(완료)

1. 로딩창 
    
    → 접속 전에 userID 입력하는 란 
    
    → userID 전역상태관리에서 관리, 세션,로컬스토리지 
    
    → api 호출시 해당값을 같이 전달
    
2. 접속시부터 userID 고정으로 박아두고 (root)  
    
    → api 호출 시에 같이 전달
    

> 2번 방법으로 선택 완료
> 

### 브로드 캐스트 방식 선정

## 의문사항 및 결론

### 1. WebSocket vs SSE?

**결론: SSE 선택**

- 기존 HTTP POST 유지 가능 (최소 리팩토링)
- 서버→클라이언트 단방향 브로드캐스트만 필요
- 자동 재연결 지원

### 2. 동작 흐름 예시

```mermaid
sequenceDiagram
    participant ClientA as 클라이언트A
    participant Server as 서버
    participant ClientB as 클라이언트B

    ClientA ->> Server: POST event
    Server -->> ClientA: 200 OK  ← 기존 HTTP 응답 그대로
    Server -->> ClientB: SSE update  ← 추가되는 부분
    Server -->> ClientA: SSE update  ← 추가되는 부분
```

- HTTP 응답: 요청자만 받음 (성공/실패 확인)
- SSE 브로드캐스트: 모든 클라이언트가 받음 (상태 동기화)

### 3. SSE 연결 시점

**결론: 앱 최상위에서 1회만 연결**

- 각 API 호출마다 연결 X
- `useEffect(..., [])`로 초기 연결 후 자동 수신

### 4. 응답 구별 방법

- HTTP 응답: `await fetch().json()` - 내 요청 결과 (status, message, timestamp)
- SSE 이벤트: `eventSource.onmessage` - type 필드로 구별

### 5. userId 포함 여부

**결론: SSE 연결시만 사용, 이벤트 데이터엔 불필요**

- 연결: `GET /stream?userId=user123`
- 서버가 userId별 스트림 관리 → 서버측 해쉬맵 내에서 로직 처리 가능
- 이벤트엔 windowId만 포함

### 백엔드 예시 코드

```jsx
// 백엔드
@Post('event')
async handleGuiEvent(@Body() body) {
  const result = { windowId: 'win-1', x: 100, y: 200 };
  
  // 이 return은 HTTP 응답으로 요청자에게만 감
  // 동시에 아래 broadcast는 모든 구독자에게 감
  this.eventService.broadcast(body.userId, {
    type: 'window_update',
    data: result
  });
  
  return result; // HTTP 응답 (POST 요청자에게만)
}
```

### 요청에 대한 응답값

```json
{
  "staus": "number",
  "message": "string",
  "timestamp": "number"
  "data": {} // optional
}
```

## FE 연동 방법

### 1. 기본 fetch 사용 (추가 라이브러리 불필요)

```jsx
// GUI 이벤트 전송
const response = await fetch('/system/gui/event', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ userId, eventType, windowId, data })
});
const result = await response.json();
```

### 2. EventSource 사용 (브라우저 내장 API)

```jsx
// SSE 구독 (App.tsx 최상위에서 1회만)
const eventSource = new EventSource(`/system/gui/stream?userId=${userId}`);
eventSource.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // type별 처리 (window_update, window_focus 등)
};
```

> swagger는 개발 과정에서 계속 연동할 예정
> 

---

## 백엔드 A - API 명세서

### GUI 이벤트 처리 API 명세서

1. **GUI 이벤트 전송(fetch) 
`POST /system/gui/event`**
    
    > **Request Body:**
    > 
    
    ```json
    {
      "userId": "string",
      "eventType": "mouseDown" | "mouseMove" | "mouseUp" | "keyDown" | "keyUp" | "click" | "drag" | "upda",
      "windowId": "string (optional)",
      "data": {
        "x": "number (optional)",
        "y": "number (optional)",
        "key": "string (optional)",
        "deltaX": "number (optional)",
        "deltaY": "number (optional)"
      }
    }
    
    ```
    
    > **Response:**
    > 
    
    ```json
    {
      "staus": "number",
      "message": "string",
      "timestamp": "number"
    }
    ```
    

1. **SSE 이벤트 구독(EventSource)  
`GET /system/gui/stream?userId={userId}`**
    
    **Query Parameters:**
    
    - `userId`: string (required)
    
    **SSE Event Types:**
    
    ```tsx
    // 윈도우 위치/크기 변경
    {
      "status": "number",
      "type": "window_update",
      "data": {
        "windowId": "string",
        "x": "number",
        "y": "number",
        "width": "number",
        "height": "number",
        "zIndex": "number"
      }
    }
    
    // 윈도우 포커스 변경
    {
      "status": "number",
      "type": "window_focus",
      "data": {
        "windowId": "string",
        "zIndex": "number"
      }
    }
    
    // 윈도우 생성
    {
      "status": "number",
      "type": "window_create",
      "data": {
        "windowId": "string",
        "title": "string",
        "x": "number",
        "y": "number",
        "width": "number",
        "height": "number"
        "zIndex": "number"
      }
    }
    
    // 윈도우 닫기
    {
      "status": "number",
      "type": "window_close",
      "data": {
        "windowId": "string"
      }
    }
    
    // 시스템 종료
    {
      "status": "number",
      "type": "system_shutdown",
      "data": {
        "username": "string",
        "timestamp": "number"
      }
    }
    ```
    
2. **이벤트 단위 로그(fetch)**  
`GET /system/logs?userId={userId}&eventType={eventType}limit={limit}`
    
    
    ****이벤트 단위 로깅 → B가 조회, 저장
    **Query Parameters:**
    
    - `userId`: string (required)
    - `eventType`: string (required)
    - `limit`: number (default: 100)
    
    > **Response:**
    > 
    
    ```json
    {
      "status": "string",
      "logs": [
        {
          "timestamp": "number",
          "eventType": "string",
          "windowId": "string | null",
          "details": {
            "x": "number",
            "y": "number",
            "width": "number",
            "height": "number"
            // eventType별 필수 데이터만
          }
        }
      ],
      "total": "number"
    }
    ```
    
    **이벤트 타입별 처리 로직 분리**
    

---

## 백엔드 B - API 명세서

### Window 상태 관리 API

1. 전체 윈도우 상태 조회
    
    ```jsx
    GET /system/window?id=1&username=jay
    
    Response: {
      userId: number;
      username: string;
      windows: [
        {
          id: number;
          type: 'terminal' | 'notepad' | 'settings';
          position: { x: number; y: number };
          size: { width: number; height: number };
          zIndex: number;
          isMinimized: boolean;
          isMaximized: boolean;
          content?: any;
        }
      ]
    }
    ```
    
2. 윈도우 객체 저장
    
    ```jsx
    POST /system/window
    
    Request: {
      id: number;
      username: string;
      windows: Window[]
    }
    
    Response: {
      status: 'ok';
      message: 'Window 저장 성공';
      savedAt: string;
      userId: number;
      username: string;
      openedWindowId: number;
    }
    
    ```
    
3. 특정 id 윈도우 상태 업데이트

```jsx
PUT /system/window/:windowId // 업데이트에 해당하는 windowId

Request: {
  id: number;
  username: string;
  position?: { x: number; y: number };
  size?: { width: number; height: number };
  zIndex?: number;
  isMinimized?: boolean;
  isMaximized?: boolean;
}

Response: {
  status: 'ok';
  message: 'Window 업데이트 성공';
  window: Window;
  updatedWindowId: number;
  username: string;
}

```

1. 특정 윈도우 객체 제거

```jsx
DELETE /system/window/:windowId?userId=123&username=jay

Response: {
  status: 'ok';
  message: 'Window 제거 성공';
  userId: number;
  username: string;
  deletedWindowId: number;
}
```

### Notepad 관련 API

1. 메모장 입력 키보드 이벤트 처리

```jsx
POST /system/memo/input

Request: {
  id: string;          // 사용자 ID
  username: string;    // 사용자 이름
  windowId: string;    // 윈도우 ID (어떤 윈도우인지)
  memoId: string;      // 메모 파일 ID (어떤 파일을 편집 중인지)
  action: 'keydown' | 'keyup';
  key: string;
  modifiers?: {
    ctrl: boolean;
    shift: boolean;
    alt: boolean;
    meta: boolean;
  };
}

Response: {
  status: 'oK';
  message: '메모 입력 성공';
  windowId: string;
  memoId: string;
  content: string;
  hasChanges: boolean;
}
```

1. 메모장 불러오기

```jsx
POST /system/memo/open

Request: {
  id: string;          // 사용자 ID
  username: string;    // 사용자 이름
  windowId: string;    // 윈도우 ID
  memoId?: string;     // 메모 ID (없으면 새 메모, 있으면 기존 메모 열기)
}

Response: {
  status: 'ok';
  message: '메모장 열기 성공';
  windowId: string;
  memo: {
    memoId: string;
    title: string;
    content: string;
    path: string;
    cursorPosition: number;
    createdAt: string;
    updatedAt: string;
  }
}
```

1. 메모 저장

```jsx
POST /system/memo/save

Request: {
  id: string;
  username: string;
  windowId: string;    // 어떤 윈도우에서 저장하는지
  memoId: string;
  title?: string; // 파일 시스템에 저장될 파일명?
}

Response: {
  status: 'ok';
  message: '메모 저장 성공';
  windowId: string;
  memo: {
    id: string;
    title: string;
    path: string;
    savedAt: string;
  }
}
```

### 시스템 로그  관련 API

1. 시스템 로그 생성
- 특정 API가 호출될 때마다 해당 결과를 로그로 저장하는 기능 구현?
    - ex) 터미널 @@ 명령어 입력 / id=6 메모장 저장 / username=jay 파일 시스템 마운트
1. GET /system/logs?id=1&username=jay 를 요청하면 본인으로 인해 발생한 액션 및 상태에 관한 로그들을 전부 응답?

---