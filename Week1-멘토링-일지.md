# 개별 멘토링 일지

---

# J071

**<241104 - 2주차 월요일 개별 멘토링>**

- 시스템 아키텍처 구조 관련 고민

```mermaid
flowchart TB
    %% 클라이언트 그룹 정의
    subgraph ClientGroup["클라이언트 그룹(Mesh)"]
        direction LR
        Client1["클라이언트 1"]
        Client2["클라이언트 2"]
        Client3["클라이언트 3"]
        Client4["클라이언트 4"]

        %% 클라이언트 간 P2P WebRTC 양방향 연결
        Client1 <--> |P2P WebRTC| Client2
        Client1 <--> |P2P WebRTC| Client3
        Client1 <--> |P2P WebRTC| Client4
        Client2 <--> |P2P WebRTC| Client3
        Client2 <--> |P2P WebRTC| Client4
        Client3 <--> |P2P WebRTC| Client4
    end

    %% 로드 밸런서 정의
    subgraph LoadBalancer["로드 밸런서"]
        direction TB
        NGINXMain["NGINX"]
    end

    %% 게임 서버 정의
    subgraph GameServer["게임 서버 (NestJS)"]
        direction TB
        GameLogic["게임 로직"]
        WebSocket["WebSocket 핸들러"]
        GameState["게임 상태 관리"]
    end

    %% 시그널링 서버 정의
    subgraph SignalingServer["시그널링 서버 (Express)"]
        direction TB
        SignalingLogic["시그널링 로직"]
        WebRTCHandler["WebRTC 핸들러"]
    end

    %% 음성 처리 서버 클러스터 정의
    subgraph VoiceProcessing["음성 처리 서버 (Express)      클러스터"]
        direction TB
        VoiceServer1["음성 처리 서버 1"]
        VoiceServer2["음성 처리 서버 2"]
        VoiceServer3["음성 처리 서버 3"]
    end

    %% 외부 API 정의
    ClovaAPI["Clova Speech Recognition API"]

    %% 저장소 정의
    subgraph Storage["저장소"]
        direction TB
        Redis[(Redis)]
        MySQL[(MySQL)]
    end

    %% 주요 연결
    %% 클라이언트 그룹과 로드 밸런서 간 연결
    ClientGroup <--> |HTTPS| NGINXMain

    %% 로드 밸런서와 서버 간 연결
    NGINXMain <--> |게임 트래픽| GameServer
    NGINXMain <--> |시그널링 트래픽| SignalingServer
    NGINXMain <--> |음성 트래픽| VoiceProcessing

    %% 게임 서버와 저장소 간 연결
    GameServer <--> Redis
    GameServer <--> MySQL

    %% 음성 처리 서버와 게임 서버 간 데이터 흐름
    VoiceProcessing --> |음성 데이터 처리 결과| GameServer

    %% 음성 처리 서버와 외부 API 간 연결
    VoiceServer1 <--> |음성 인식 요청| ClovaAPI
    VoiceServer2 <--> |음성 인식 요청| ClovaAPI
    VoiceServer3 <--> |음성 인식 요청| ClovaAPI

    %% 게임 서버와 클라이언트 간 데이터 전송
    GameServer <--> |게임 데이터| ClientGroup

```

- 현재의 구조는 전체적으로 잘 설계되었다고 판단됨
- 클린 코드의 기본은 코드의 분리(SRP)인데 현재 분리가 잘 되어있음
- Nest.JS가 기능이 많은 대신 무거워지는 단점이 존재함.
    - 현재 Type이 필요없는 기능은 Express 서버로 잘 분리되어 있음
- 다만, 걱정되는 부분은 Clova Speech Recognition API의 정확성임
    - API의 정확성이 부족하다면 우리가 할 수 있는 작업은 무엇이 있을까?
- 음성 데이터를 어떻게 전달할 지 고민해야 함
    - 음성 데이터 전송 최적화(압축, 분할)가 필요할 수 있음
    - 추가로, 테스트를 어떻게 진행할지도 고민할 필요가 있음

---


# J101

## 팀에서 프론트엔드가 혼자일 때

### 팀 단위의 코드 리뷰는 어떻게 하면 좋을까요?

- 협업을 잘 하고 있는지, 혼자 FE 담당, 어떻게 개발해 나가야 하는지
    - 백엔드와 커뮤니케이션을 많이 해야 한다.
    - response, 상태 값을 맞추는 것
    - 통신 에러가 발생했을 때 누가 할 것이냐
- 코드 리뷰 → 화면 리뷰
    - 팀 단위 코드 리뷰: 언어가 아닌 알고리즘(구조)을 본다.
- 백엔드 코드 리뷰를 같이 할 수 있음
    - 컨벤션 맞추기
- 규모가 작으면 코드 리뷰를 다 같이 하는 게 좋을 것 같다.

### 유지보수, 확장성을 고려한 코드 작성에 대한 고민

프론트에서 협업하는 게 없다 보니 어떻게 작성하면 다른 사람이 프로젝트를 맡게 되었을 때에도 이어서 해나갈 수 있을지 궁금합니다.

- **key point: 가독성**
    - 변수명, 함수명을 정확하게 기입한다.
    - 주석을 달아라. JSDoc, TSDoc
        - 변수명, 함수명을 아무리 정확하게 정해도 이해하기 어려울 수 있다.
        - 어디서 문제가 되는지 찾기가 쉽다.
    - 컴포넌트 개발에서 가독성?
        - 쪼갤 여지가 있으면 쪼개는데 판단이 어렵긴 하다.
        - 조건부 렌더링의 경우 쪼개거나?
- 유지보수: 남이 내 코드를 봤을 때 잘 보여야 한다. 클린 코드. 한 함수가 한 기능을 한다.

---

# J231

### 오픈 소스 기여 or 주도

멘토님의 깃허브를 보다가 

[typescript-express-starter](https://github.com/ljlm0402/typescript-express-starter) 저장소가 가장 눈에 띄었습니다.

- starter 프로젝트를 시작하시게 된 계기
    
    
- 오픈 소스로 만드신 이유
- 후회되는 점
- 오픈 소스로 만들만한 프로젝트는 무엇이 있을지 or 기여할 만한 부분은 무엇이 있을지
    
    저도 멘토님처럼 “해보고 싶다” 보다 “하고 싶기 때문입니다.”
    

### WebSocket 이벤트 API 명세

nestjs를 이용해 REST API 서버를 구현하면 swagger를 이용해 API 명세서를 자동 생성 및 테스트 할 수 있습니다.

그러나 webSocket 이벤트 같은 경우는 swagger에서 지원해주지 않습니다.

이에 따라 API 명세서처럼 이벤트 명세서를 만들어야할 것 같은데 관련한 자동화 도구를 찾아도 없어서 손수 만들어야하는데 혹시나 팁이 있는지 궁금합니다.

** 현재는 

가상의 controller를 만들어서 websocket 이벤트를 명세하는 용도로 사용하고 있습니다…

공식문서에서도 나와있듯이 HTTP에만 지원한다

swagger를 사용하는 궁극적 이유

- API를 어떻게 보여줄 것인가
- try out을 활용해서 테스트할 수 있게

HTTP로 감싸서 할 수는 있지만 응답이 없으니 고민해야한다.

여러가지 문제점이 있을 때

구글검색
검색할 때 이슈 항목에서 검색을 주로해라
깃헙같은 사이트에서 관련 프로젝트가 있는지
생성형 AI
개발자 커뮤니티
-> 없다고 판단해도 충분하다.

개발자의 자세 : 왜안되는지 찾아봐라 → 어떻게 찾아봤고 결과가 어떻고

https://github.com/OAI/OpenAPI-Specification/issues/55

연차별팁
주니어 때는 이론적
시니어 때는 실무적, 실전 관련 서적을 많이 읽어라
시니어 때는 마인드가 중요 보고형식으로 깔끔하게

어떻게 이야기하는지


