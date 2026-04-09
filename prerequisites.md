# 선수지식 메모

이 문서는 LiveKit 스터디를 시작하기 전에 "이 정도만 알고 있으면 막히지 않는다" 수준의 최소 배경지식을 정리한 문서다.

여기 적힌 내용을 완벽히 외울 필요는 없다. 읽고 나서 용어가 덜 낯설어지면 충분하다.

## 이 문서를 읽고 얻어야 하는 것

- WebRTC가 대충 어떤 문제를 푸는지 안다.
- `SDP`, `ICE`, `STUN`, `TURN`, `PeerConnection`, `Track`, `SFU`를 한 줄로 설명할 수 있다.
- LiveKit 코드를 읽을 때 무엇을 아직 몰라도 되는지 안다.

## 1. WebRTC를 한 문장으로 보면

WebRTC는 브라우저나 앱이 서버를 거쳐 또는 직접, 낮은 지연으로 오디오/비디오/데이터를 주고받게 해주는 실시간 통신 기술이다.

LiveKit에서는 이 기술을 그대로 노출하기보다, room/participant/track 개념으로 감싸서 더 다루기 쉽게 만든다.

## 2. 자주 나오는 용어를 아주 짧게

### SDP

통신 당사자가 "나는 이런 코덱, 이런 트랙, 이런 연결 방식을 지원한다"라고 설명하는 교환용 문서다.

코드에서 SDP가 보이면 보통 "연결 조건을 협상하는 단계"라고 생각하면 된다.

### ICE

서로 실제로 연결 가능한 네트워크 경로를 찾는 절차다.

로컬 IP, 공인 IP, relay 후보를 모아서 가장 되는 경로를 찾는다.

### STUN

내가 바깥에서 보이는 주소가 뭔지 알아내게 도와주는 서버다.

### TURN

직접 연결이 안 될 때 트래픽을 대신 중계해주는 서버다.

### PeerConnection

WebRTC 연결의 큰 단위다. 오디오, 비디오, 데이터 채널이 이 연결 위에 올라간다.

LiveKit은 기본적으로 subscriber용과 publisher용을 분리해서 다룬다.

### Track

오디오 한 줄기, 비디오 한 줄기 같은 미디어 스트림 단위다.

### SFU

Selective Forwarding Unit. 들어온 미디어를 섞지 않고, 필요한 참가자에게 필요한 품질로 골라 전달하는 서버다.

### MCU

여러 미디어를 합성하거나 섞어서 하나의 결과로 보내는 방식이다. LiveKit 핵심 서버는 MCU가 아니라 SFU에 가깝다.

### Redis

LiveKit에서는 단순 캐시보다, 멀티 노드 환경에서 room과 node 상태를 맞추는 coordination 저장소로 읽는 편이 정확하다.

## 3. LiveKit에서 왜 PeerConnection이 둘일까

아주 단순화하면 이유는 이것이다.

- publish와 subscribe의 협상 타이밍이 다르다.
- 한 연결에서 양방향 협상을 다 처리하면 충돌이 늘어난다.
- subscriber 연결은 방에 들어가자마자 필요하고, publisher 연결은 실제 publish할 때 필요하다.

그래서 LiveKit은 기본적으로 두 연결로 나눠 복잡도를 낮춘다.

## 4. LiveKit 최소 그림

```text
client A
  |  signaling (websocket)
  v
livekit server
  |  media publish (webrtc)
  v
SFU
  |  media forward
  v
client B
```

조금 더 실제 구조에 가깝게 그리면 다음과 같다.

```text
client
  |-- signaling --> livekit server
  |-- publisher pc --> livekit server / SFU
  \-- subscriber pc <-- livekit server / SFU
```

## 5. 코드 읽을 때 아직 몰라도 되는 것

처음 1주차에는 아래를 몰라도 괜찮다.

- RTP header 각 비트의 세부 의미
- RTCP packet 종류별 상세 차이
- codec regression 세부 정책
- 모든 config 필드
- Pion 내부 구현

처음엔 아래만 잡으면 된다.

- 누가 연결을 받고
- 누가 room을 만들고
- 누가 participant를 관리하고
- 누가 track을 관리하고
- 누가 subscriber에게 전달을 조절하는지

## 6. 막힐 때 해석하는 법

코드에서 이런 단어가 나오면 이렇게 번역해 읽으면 된다.

- `signal`: 연결 협상과 제어 메시지
- `rtc`: 실제 WebRTC 세션 처리
- `router`: 어떤 node가 이 room을 담당할지 결정
- `room manager`: room/session 생명주기 관리
- `track manager`: room 안 published track 관리
- `downtrack`: subscriber 방향 전달 상태
- `forwarder`: 어떤 품질/레이어로 보낼지 결정

## 7. 이 문서를 읽고 바로 답해보기

- WebRTC는 무엇인가?
- TURN은 왜 필요한가?
- SFU와 MCU는 어떻게 다른가?
- 왜 LiveKit은 publisher/subscriber 연결을 분리할까?
- Redis는 왜 단순 캐시가 아니라고 보는 편이 좋을까?

## 8. 예시 답안

예를 들어 이런 정도로 말할 수 있으면 충분하다.

> LiveKit은 WebRTC 위에서 room 기반 실시간 통신을 쉽게 쓰게 해주는 서버다.  
> 클라이언트는 signaling으로 연결을 협상하고, 실제 미디어는 PeerConnection으로 보낸다.  
> LiveKit은 SFU라서 미디어를 섞기보다 필요한 참가자에게 골라 전달한다.  
> 직접 연결이 안 되면 TURN이 필요할 수 있고, 멀티 노드에서는 Redis가 room 배치를 맞추는 데 쓰인다.
