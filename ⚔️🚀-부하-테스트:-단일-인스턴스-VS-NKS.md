## 서론 🌟

서비스의 확장성과 안정성을 검증하기 위해 **부하 테스트**를 진행했습니다.  
이번 테스트에서는 **단일 인스턴스 구조**와 **NKS(Naver Kubernetes Service) 구조**를 비교하여 성능 차이를 분석했습니다. 🧐  
단일 인스턴스 구조와 NKS 구조에 대한 자세한 내용은 [여기](https://github.com/boostcampwm-2024/web19-Clovapatra/wiki/%E2%98%81%EF%B8%8FNaver-Cloud-Platform%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5)를 참고해 주세요!

---

## 부하 테스트 배경 🎯

### 왜 부하 테스트를 진행했을까요? 🤔

- **확장성 검증**: 서비스가 많은 사용자를 수용할 수 있는지 확인하기 위해서입니다.
- **인프라 성능 비교**: 기존의 단일 인스턴스와 NKS 구조 간의 성능 차이를 파악하고자 했습니다.
- **개선점 도출**: 테스트 결과를 통해 코드 레벨에서의 개선 가능성을 탐색했습니다.

---

## 테스트 결과 요약 📊

### 단일 인스턴스 구조 결과

- **응답 시간은 빠르지만**, 최대 수용 가능한 동시 접속자 수가 제한적이었습니다.
- CPU 사용률이 30%를 넘지 않았음에도 불구하고, 특정 사용자 수에서 **요청 성공률이 하락**했습니다.

#### 부하 테스트 결과 📈

지표                       | 값
---------------------------|----------------
최대 동시 접속자 수 (명)    | 640
평균 게임 서버 응답시간 (ms)| 34.63
평균 시그널링 서버 응답시간 (ms)| 32.18
평균 음성 서버 응답시간 (ms)| 52.54
요청 성공률 (%)             | 99.71
에러 발생률 (%)             | 0.29
테스트 진행 시간 (분)        | 2.7
최대 응답 시간 (ms)         | 1066.81

### NKS 구조 결과

- **더 많은 동시 접속자 수**를 안정적으로 처리했습니다.
- Load Balancer와 Ingress Controller 등의 추가적인 단계로 인해 **응답 시간이 길어졌습니다**.
- CPU 사용률이 여전히 30%를 넘지 않았지만, 특정 지점에서 **서비스 장애**가 발생했습니다.

#### 부하 테스트 결과 📈

지표                       | 값
---------------------------|----------------
최대 동시 접속자 수 (명)    | 4592
평균 게임 서버 응답시간 (ms)| 410.39
평균 시그널링 서버 응답시간 (ms)| 486.85
평균 음성 서버 응답시간 (ms)| 494.01
요청 성공률 (%)             | 99.36
에러 발생률 (%)             | 0.64
테스트 진행 시간 (분)        | 27.1
최대 응답 시간 (ms)         | 1423.93

---

## 상세 분석 🔍

### 1. 응답 시간 및 성공률 비교 📊

#### 단일 인스턴스

<details>
<summary>📈 그래프 보기</summary>

![에러율_변화](https://github.com/user-attachments/assets/c486de82-e455-4a51-9207-2f08880309df)
![응답시간_밀도](https://github.com/user-attachments/assets/592510c2-3e88-45db-995c-8fb82132b06b)
![응답시간_바이올린](https://github.com/user-attachments/assets/2cdd7821-ae64-4ca6-bf9c-752a5dc67d85)
![응답시간_분포](https://github.com/user-attachments/assets/c27b9a97-2c45-485b-9c7f-c33677963da2)
![응답시간_추이](https://github.com/user-attachments/assets/75b97b6d-4cf1-409b-9368-da71cd37f988)
![접속자수_성공률](https://github.com/user-attachments/assets/40f0a296-18fb-4617-bb35-03eba01cfa0d)
![접속자수별_응답시간](https://github.com/user-attachments/assets/8fd40803-1fb6-46ea-afd8-6b7cf406822b)
<img width="899" alt="CPU" src="https://github.com/user-attachments/assets/47566972-3c6e-4623-881f-c5e4f7209113">
<img width="875" alt="Memory" src="https://github.com/user-attachments/assets/27ab690b-8ccf-400e-8808-7f06600af002">
<img width="905" alt="Network In" src="https://github.com/user-attachments/assets/b6a6c585-aed7-4d09-9df1-ee9ae1d04d79">
<img width="916" alt="Network Out" src="https://github.com/user-attachments/assets/13fa47a5-700e-4072-8caf-937ec61eecd2">

</details>

- **응답 시간이 빠르다**: 평균 30~50ms 수준으로 매우 낮은 응답 시간을 보였습니다.
- **요청 성공률 감소 지점**: 동시 접속자 수 640명에서 성공률이 하락했습니다.

#### NKS

<details>
<summary>📈 그래프 보기</summary>

![에러율_변화](https://github.com/user-attachments/assets/e92bee17-b4f4-413c-92ff-da693bcb2dee)
![응답시간_밀도](https://github.com/user-attachments/assets/e9e92a30-e0f1-4c54-b158-6bb0fc829ac0)
![응답시간_바이올린](https://github.com/user-attachments/assets/0dadcc22-798e-4f59-8101-7428de51d103)
![응답시간_분포](https://github.com/user-attachments/assets/55c0c258-a2b6-4c37-ba7b-1381a2c4cc0c)
![응답시간_추이](https://github.com/user-attachments/assets/6af856b2-5f51-4e14-b39f-4ca2f1a369a3)
![접속자수_성공률](https://github.com/user-attachments/assets/9c81d1d4-d057-4de0-b0e0-840497423355)
![접속자수별_응답시간](https://github.com/user-attachments/assets/9dac6c39-6da9-4e54-82d1-b4289878cbb2)
<img width="924" alt="CPU" src="https://github.com/user-attachments/assets/4fee2a1e-d800-42e9-bbf7-9cfe4de17293">
<img width="927" alt="Memory" src="https://github.com/user-attachments/assets/6c98fd3e-eef6-42c0-85ef-a7a071ca15ce">
<img width="928" alt="Network In" src="https://github.com/user-attachments/assets/39596fd9-c955-46bb-949e-d633452ffa19">
<img width="1011" alt="Network Out" src="https://github.com/user-attachments/assets/9220712c-cd5b-495f-9115-ab284a571318">

</details>

- **응답 시간이 길다**: 평균 400~500ms로 단일 인스턴스보다 응답 시간이 증가했습니다.
- **더 많은 사용자 수용**: 최대 동시 접속자 수가 640명(단일 인스턴스)에서 4592명으로 **비약적인 향상**이 있었습니다.

### 2. 리소스 사용률 분석 📊

- **CPU 사용률**: 두 구조 모두 CPU 사용률이 30%를 넘지 않았습니다.
- **메모리 사용률**: 큰 변화가 없었습니다.
- **네트워크 트래픽**: 단일 인스턴스의 경우 최대 2.5Mbps, NKS의 경우 33Mbps로 두 서비스 모두 사용자 대비 매우 적은 네트워크 트래픽 사용량을 보였습니다.  
NKS가 훨씬 더 많은 동시 사용자를 수용했기에 최대 트래픽 사용량이 더 높았습니다.

### 3. 문제점 및 개선 가능성 🛠️

- **요청 성공률 하락**: CPU 여유분이 있음에도 성공률이 하락하는 것은 **코드 레벨에서의 동시성 처리 로직 개선**이 필요함을 시사합니다.

---

## 결론 및 향후 계획 🎯

### 결론 📝

- **NKS 구조로의 전환**은 **확장성 측면에서 큰 이점**을 가져왔습니다.
- **응답 시간 증가**는 추가적인 네트워크 단계로 인한 것이지만, 수용 가능한 사용자 수가 크게 늘어났습니다.
- **CPU 사용률과 요청 성공률 간의 불일치**는 코드 최적화의 필요성을 보여줍니다.

---

## 마무리 🎉

이번 부하 테스트를 통해 **인프라 구조 변경**이 서비스 성능에 미치는 영향을 명확히 파악할 수 있었습니다. 앞으로도 지속적인 개선을 통해 더욱 안정적이고 빠른 서비스를 개발할 수 있는 개발자가 되고자 합니다. 😊

---