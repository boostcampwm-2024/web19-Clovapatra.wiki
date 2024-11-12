## **🔍** 컨디션 체크

- 나현: 졸리다?
- 진성: 좀 바보 같은데 그냥 기분 좋음
- 태원: 별로 안좋아요

## **✍️** 일일 서기

- 진성

## **📌** 오늘 할 일

- 나현: WebRTC 어떻게든 마무리하기
- 진성: 방 목록 SSE , 입장 시 유효성 체크, 문서화, 테스트코드, Signaling Socket 탐구, room 조인 했을 때 roomId 같은 것도 같이 넘겨주기?
- 태원: 방장 재접속 이슈, 방장 아닌 사람들 통신 안되는 이슈 해결

## ⚡️ 어제 이슈 공유

- 시그널링 소켓 이벤트 처리를 이해 못했음😭
- SSE

```jsx
const eventSource = new EventSource("https://example.com/sse-endpoint");

//'message' 이벤트 리스너
eventSource.onmessage = function(event) {
  console.log("New message:", event.data); // 수신한 데이터 처리
};

// 'open' 이벤트: 연결이 열릴 때 실행
eventSource.onopen = function() {
  console.log("SSE 연결이 열렸습니다.");
};

// 'error' 이벤트: 오류 발생 시 실행
eventSource.onerror = function(error) {
  console.error("SSE 오류:", error); // 연결 재시도를 할지, 오류를 처리할지 등을 결정 가능 };
```