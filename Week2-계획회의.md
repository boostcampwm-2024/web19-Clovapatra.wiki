## 주간 계획

### 월

- 나현, 태원: 음성 통화 기능 구현 - 1
- 나현: GamePage 리렌더링 이슈 고치기
- 진성: SSE, 게임방 유효성 체크, 문서화, 테스트코드

### 화

- 나현, 태원: 음성 통화 기능 구현 - 2
- 진성: 게임 진행 로직 구현 - 1

### 수

- 나현: 방 나가기 UI 및 기능 구현, 참가자 게임 진행 UI 구현
- 태원: 음성 처리 서버 구현
- 진성: 게임 진행 로직 구현 - 2

### 목

- 나현, 진성, 태원: 음성 처리 서버 ↔ 게임 서버 연동하여 정상적인 게임 플레이 구현
- 나현: 발표 준비

## Day1

## **🔍** 컨디션 체크

- 나현: 리팩터링하다가 너무 늦게 자버렸다.. 매우 졸림
- 진성: 유일한 장점이 컨디션
- 태원: 나쁘지는 않지만 그래도 항상 아침은 피곤함…

## **✍️** 일일 서기

- 진성

## **📌** 오늘 할 일

- 나현: GamePage 리렌더링 이슈 고치기, WebRTC 동작하도록 하는 것이 목표..
- 진성: SSE 관련 공부, 게임방 유효성 체크, 문서화, 테스트코드, Signaling Socket 탐구
- 태원: 시그널링 서버 구현

## ⚡️ 어제 이슈 공유

- SocketService 관련 PR → #과 private 차이?
    - [[JavaScript “#” VS TypeScript “private”](https://www.notion.so/JavaScript-VS-TypeScript-private-13b90ae655ff80b1abe4ee394a1e9583?pvs=21)](https://www.notion.so/JavaScript-VS-TypeScript-private-13b90ae655ff80b1abe4ee394a1e9583?pvs=21)
- 새로고침 시 소켓이 끊어졌다가 다시 연결 됨 → players 유지가 안 됨
    - 이때 disconnect → connect
- react query 알아봐야 한다.
- SSE
    - https://developer.mozilla.org/ko/docs/Web/API/Server-sent_events/Using_server-sent_events