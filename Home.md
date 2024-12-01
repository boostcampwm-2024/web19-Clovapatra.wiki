<div align="center">
  <h1>안녕! 클로바파트라</h1>

![image](https://github.com/user-attachments/assets/8001fa14-a691-4693-bd02-9aebd811f548)

</div>

<br/>

<p align=center>
    <a href="https://github.com/orgs/boostcampwm-2024/projects/115/views/1">백로그 </a>
    &nbsp; | &nbsp;
    <!-- <a href="#">기획서</a>
    &nbsp; | &nbsp;
    <a href="#">Figma</a> 
    &nbsp; | &nbsp; -->
    <a href="https://github.com/boostcampwm-2024/web19-boostproject/wiki/%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C-%EB%A3%B0">그라운드 룰</a>
    &nbsp; | &nbsp;
    <a href="https://clovapatra.com">서비스 바로가기(https://clovapatra.com)</a>
    
</p>

<br>

<div align=center>
    <a href="https://hits.seeyoufarm.com"><img src="https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fboostcampwm-2024%2Fweb19-boostproject&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=hits&edge_flat=false" width="150px"/></a>
</div>

<br />

<div align="center">

## 🧡 팀원 소개

|                                       김태원                                        |                                        정진성                                        |                                                 박나현                                                  |
| :---------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| <img src="https://avatars.githubusercontent.com/u/85913822?s=64&v=4" width="120" /> | <img src="https://avatars.githubusercontent.com/u/102852555?s=64&v=4" width="120" /> | <img src="https://github.com/user-attachments/assets/ff790b81-8520-4658-aeb4-c4cc9a4d4474" width="120"> |
|                                       **BE**                                        |                                        **BE**                                        |                                                 **FE**                                                  |
|                [@dev-taewon-kim](https://github.com/dev-taewon-kim)                 |                     [@student079](https://github.com/student079)                     |                              [@studioOwol](https://github.com/studioOwol)                               |

</div>

## 📄 목차

- [✍🏻 프로젝트 개요](#-프로젝트-개요)
- [🚀 핵심 기능](#-핵심-기능)
- [📄 게임 규칙](#-게임-규칙)
- [⚙️ 기술 스택](#️-기술-스택)
- [🏛️ 시스템 아키텍처](#️-시스템-아키텍처)
- [🔎 개발 문서](#-개발-문서)

<br />

## ✍🏻 프로젝트 개요

**안녕! 클로바파트라**는 참가자들이 음성을 기반으로 도전을 수행하며, 게임을 즐기는 실시간 소셜 플랫폼입니다.

- 사용자들은 자신의 목소리로 게임을 플레이하며, 발음, 음정 등의 도전을 통해 경쟁합니다.
- WebRTC와 음성 분석 기술을 활용하여 음성 데이터를 실시간으로 처리하며, Clova Speech Recognition API를 통해 발음의 정확도를 측정합니다.

---

## 🚀 핵심 기능

### 🎮 멀티 플레이

#### 방 개설 기능으로 손쉽게 게임을 시작하세요

> 사용자들은 직접 방을 개설하고, 링크 공유로 다른 사람들을 초대해 실시간으로 소통할 수 있습니다.
> 닉네임을 지정하여 방에 참여하고, 참가자 목록을 통해 현재 방에 있는 모든 사람을 확인할 수 있습니다.

- 방 개설 및 링크 공유
- 방 제목으로 검색
- 참가자 닉네임 지정 및 실시간 참가자 조회
- 강퇴 기능
- 준비 상태 토글

#### 음성으로 친구들과 소통하세요

> 사용자는 마이크, 스피커를 이용해 높은 음질로 음성 기반의 실시간 통화를 경험할 수 있습니다.

- 음성 기반의 실시간 통화 지원
- 볼륨 조절
- 마이크 음소거

### 🎤 안녕! 클레오파트라! 세상에서 제일가는 포테이토 칩!

#### 다른 친구들보다 높은 음을 내세요

> 이전 사용자 음정의 높낮이를 비교해 성공 or 실패를 판별합니다

- 음정 분석
- 음정 비교

<!-- - **클로바파트라 게임**:
  - 서버 소켓을 통해 사용자별 음성 데이터를 수집하고, 이를 텍스트와 음정으로 변환
- **게임 로직**:

  - 사용자 순서를 랜덤으로 설정하고 발음 도전 게임을 무작위로 제공
  - 클레오파트라 및 발음 게임에서 성공/실패 여부를 판단하고 게임 탈락 여부 결정
  - 모든 게임이 종료되면 최종 순위를 결정하여 보여줍니다. -->

#### 화내는 개구리 페페

> 목소리 크기가 클수록 페페가 커지고, 음정이 높아질수록 페페가 빨개집니다

- 볼륨 분석
- 음정 분석

### 👨‍🎤 내가그린기린그림은긴기린그림이고...

#### 주어지는 지문을 정확하게 발음하세요

> 사용자의 음성을 분석해 주어진 지문과 정확도를 비교합니다.

- 발음 분석
- 발음 점수

<!-- > 게임은 '클로바파트라'로, 음성을 기반으로 한 독특한 발음 게임입니다. 음성을 텍스트와 음정으로 분석하여 도전 성공/실패 여부를 판별합니다. 다양한 게임 로직을 통해 사용자에게 흥미를 더합니다.

- **클로바파트라 게임**:
  - 서버 소켓을 통해 사용자별 음성 데이터를 수집하고, 이를 텍스트와 음정으로 변환
- **게임 로직**:
  - 사용자 순서를 랜덤으로 설정하고 발음 도전 게임을 무작위로 제공
  - 클레오파트라 및 발음 게임에서 성공/실패 여부를 판단하고 게임 탈락 여부 결정
  - 모든 게임이 종료되면 최종 순위를 결정하여 보여줍니다. -->
---

## 📄 게임 규칙

### 1. **게임 시작**

- 방장은 게임 시작 버튼을 눌러 게임을 시작합니다.
- 참가자는 각자 닉네임을 설정하여 방에 입장하며, 방장은 모든 참가자의 준비 상태를 확인할 수 있습니다.

### 2. **게임 모드**

게임은 두 가지 주요 모드로 구성되어 있으며, 각 라운드마다 모드가 랜덤으로 선택됩니다.

#### **(1) 클레오파트라 모드**

- **목표**: 이전 참가자보다 더 높은 음정을 내야 합니다.
- **방법**:
  1. 참가자는 "안녕! 클레오파트라! 세상에서 제일 가는 포테이토 칩!"을 외칩니다.
  2. 시스템은 사용자의 음정을 분석하여 이전 사용자보다 높으면 성공, 낮거나 같으면 실패로 판정합니다.
- **패배 조건**:
  - 음정을 이전 참가자보다 높게 내지 못한 경우 해당 라운드에서 탈락합니다.

#### **(2) 발음 도전 모드**

- **목표**: 주어진 지문을 정확하게 발음합니다.
- **방법**:
  1. 시스템이 랜덤으로 주어진 발음 도전 문장을 화면에 표시합니다.
  2. 참가자는 제한시간 동안 문장을 읽습니다.
  3. 시스템은 Clova Speech Recognition API를 이용해 음성과 텍스트의 정확도를 비교하여 점수를 매깁니다.
- **패배 조건**:
  - 합격 기준인 90점을 넘지 못하면 탈락합니다.

### 3. **게임 진행**

- **순서 결정**:

  - 참가자 순서는 랜덤으로 결정됩니다.
  - 연속으로 세 번 라운드를 진행한 참가자는 다음 참가자에서 면제됩니다.

- **라운드**:
  - 라운드의 게임 모드는 랜덤으로 결정됩니다.

### 4. **게임 종료**

- 마지막까지 살아남은 최종 1인이 우승자로 선정됩니다.
- 모든 라운드가 종료되면 최종 순위가 표시되며, 로비로 돌아가거나 방에서 나갈 수 있습니다.

### 5. **추가 기능**

- 참가자는 도중에 **마이크 음소거**나 **볼륨 조절**을 할 수 있습니다.
- 방장은 참가자를 **강퇴**할 수 있습니다.

위 규칙에 따라 진행되는 **안녕! 클로바파트라**는 음성 기반의 독창적인 규칙과 실시간 소통을 통해 참가자들에게 흥미진진한 경험을 제공합니다. 🎤

---

## 🏛️ 시스템 아키텍처

![시스템 아키텍처](https://github.com/user-attachments/assets/25683f10-1daa-41d8-a82f-5fe7f2b3f55f)

```mermaid
flowchart TB
    %% ===========================================
    %% 클라이언트 그룹 정의
    %% ===========================================
    subgraph ClientGroup["클라이언트 그룹(Mesh)"]
        direction LR
        Client1["클라이언트 1"]
        Client2["클라이언트 2"]
        Client3["클라이언트 3"]
        Client4["클라이언트 4"]

        %% P2P 연결
        Client1 <--> |P2P WebRTC| Client2
        Client1 <--> |P2P WebRTC| Client3
        Client1 <--> |P2P WebRTC| Client4
        Client2 <--> |P2P WebRTC| Client3
        Client2 <--> |P2P WebRTC| Client4
        Client3 <--> |P2P WebRTC| Client4
    end

    %% ===========================================
    %% 시스템 컴포넌트 정의
    %% ===========================================

    %% 로드 밸런서
    subgraph LoadBalancer["라우팅"]
        direction TB
        NGINXMain["NGINX"]
    end

    %% 게임 서버
    subgraph GameServer["게임 서버 (NestJS)"]
        direction TB
        GameLogic["게임 로직"]
        WebSocket["WebSocket 핸들러"]
        GameState["게임 상태 관리"]
    end

    %% 시그널링 서버
    subgraph SignalingServer["시그널링 서버 (Express)"]
        direction TB
        SignalingLogic["시그널링 로직"]
        WebRTCHandler["WebRTC 핸들러"]
    end

    %% 음성 처리 서버 클러스터
    subgraph VoiceProcessing["음성 처리 서버 (Express)<br/>클러스터"]
        direction TB
        VoiceServer1["음성 처리 서버 1"]
        VoiceServer2["음성 처리 서버 2"]
        VoiceServer3["음성 처리 서버 3"]
    end

    %% 외부 API
    ClovaAPI["Clova Speech Recognition API"]

    %% 저장소
    subgraph Storage["저장소"]
        direction TB
        Redis[(Redis)]
        MySQL[(MySQL)]
    end

    %% ===========================================
    %% 시스템 연결 정의
    %% ===========================================

    %% 1. 프론트엔드 연결
    ClientGroup <--> |HTTPS| NGINXMain

    %% 2. 로드 밸런서 연결
    NGINXMain <--> |게임 트래픽| GameServer
    NGINXMain <--> |시그널링 트래픽| SignalingServer
    NGINXMain <--> |음성 트래픽| VoiceProcessing

    %% 3. 데이터 저장소 연결
    GameServer <--> Redis
    GameServer <--> MySQL

    %% 4. 서비스 간 연결
    VoiceProcessing <--> |음성 데이터 처리 요청 & 결과 반환| GameServer
    GameServer <--> |게임 데이터| ClientGroup

    %% 5. 외부 API 연결
    VoiceServer1 <--> |음성 인식 요청| ClovaAPI
    VoiceServer2 <--> |음성 인식 요청| ClovaAPI
    VoiceServer3 <--> |음성 인식 요청| ClovaAPI
```


### 주요 컴포넌트

1. **클라이언트 그룹**:
   - WebRTC 기반의 P2P MESH 연결로 음성 데이터 전송.
   - React로 구성된 사용자 인터페이스.
   - Zustand를 통한 전역 상태 관리.
2. **게임 서버**:
   - Socket.IO와 NestJS를 통해 실시간 게임 로직을 관리.
3. **시그널링 서버**:
   - WebRTC 연결 초기화를 위한 시그널링 처리.
4. **음성 처리 서버**:
   - Express 기반 음성 데이터 분석 처리.
   - 병목 현상 방지를 위한 다중화
5. **저장소**:
   - Redis: Pub/Sub 및 게임 상태 캐싱.
   - MySQL: 데이터 영구 저장.

---

## 🔎 개발 문서

🛠️ [AGT - Automatic Git & Github Tool](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%9B%A0%EF%B8%8F-AGT-%E2%80%90-Automatic-Git-&-Github-Tool)  
📊 [WebRTC Mesh ‐ 트래픽 계산](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%93%8A-WebRTC-Mesh-%E2%80%90-%ED%8A%B8%EB%9E%98%ED%94%BD-%EA%B3%84%EC%82%B0)  
🎢 [WebRTC Mesh - 험난한 여정](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%8E%A2-WebRTC-Mesh-%E2%80%90-%ED%97%98%EB%82%9C%ED%95%9C-%EC%97%AC%EC%A0%95)  
💬 [WebRTC를 알아보자](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%92%AC-WebRTC%EB%A5%BC-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)  
📮 [SSE(Server Sent Events)](<https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%93%AE-SSE(Server-Sent-Events)>)  
📖 [SSE Pagination](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%93%96-SSE-Pagination)  
⏳ [Socket 통신에서 비동기 작업 순서 보장 방법](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%E2%8F%B3-Socket-%ED%86%B5%EC%8B%A0%EC%97%90%EC%84%9C-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%9E%91%EC%97%85-%EC%88%9C%EC%84%9C%EB%A5%BC-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%B3%B4%EC%9E%A5%ED%95%A0-%EC%88%98-%EC%9E%88%EC%9D%84%EA%B9%8C%3F)  
📡 [Redis pub/sub를 활용한 SSE 적용기](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%93%A1-Redis-pubsub%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-SSE-%EC%A0%81%EC%9A%A9%EA%B8%B0)  
🏗️ [Naver Cloud Platform을 활용한 배포 전략](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%E2%98%81%EF%B8%8FNaver-Cloud-Platform%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5)   
🚴‍♀️ [Redis로 게임방 관리 최적화: 효율적인 데이터 처리와 성능 개선](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%F0%9F%9A%B4%E2%80%8D%E2%99%80%EF%B8%8FRedis%EB%A1%9C-%EA%B2%8C%EC%9E%84%EB%B0%A9-%EA%B4%80%EB%A6%AC-%EC%B5%9C%EC%A0%81%ED%99%94:-%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9D%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B2%98%EB%A6%AC%EC%99%80-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)

<br />
