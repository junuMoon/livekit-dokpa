# 1주차 Day 1: 생태계와 핵심 용어 잡기

## 오늘의 목표

오늘은 세부 구현으로 들어가지 않는다. 대신 LiveKit을 구성하는 큰 조각들과 핵심 용어를 정확히 구분하는 데 집중한다.

오늘 공부가 끝나면 다음 질문에 바로 답할 수 있어야 한다.

- LiveKit은 어떤 문제를 푸는가?
- `livekit`, `ingress`, `egress`, `agents`는 각각 무슨 역할인가?
- `Room`, `Participant`, `Track`, `Signal`, `SFU`는 서로 어떻게 연결되는가?

## 시작 전에

아래 용어가 낯설면 먼저 [선수지식 메모](../prerequisites.md)를 읽는다.

- WebRTC
- PeerConnection
- Track
- SFU

## 오늘 여기까지만 이해하면 충분함

오늘은 세부 구현을 몰라도 된다. 아래 네 가지만 확실하면 성공이다.

1. LiveKit은 room 기반 실시간 플랫폼이다.
2. `livekit` 서버와 `ingress`/`egress`/`agents`는 역할이 다르다.
3. signaling과 media forwarding은 다른 층이다.
4. agent도 결국 room에 들어오는 participant로 볼 수 있다.

## 먼저 읽을 공식 문서

읽는 순서는 아래 그대로 추천한다.

1. <https://docs.livekit.io/intro/about/>
2. <https://docs.livekit.io/reference/internals/client-protocol/>
3. <https://docs.livekit.io/reference/internals/livekit-sfu/>

읽을 때의 포인트:

- LiveKit이 "SDK 모음"이 아니라 room 기반 realtime platform이라는 점
- signaling과 media forwarding이 분리되어 있다는 점
- publish와 subscribe가 대칭이 아니라는 점
- SFU가 media를 mix하지 않고 forward한다는 점

## 같이 읽을 로컬 문서

아래 네 README를 위에서 아래 순서로 읽는다.

1. `livekit/README.md`
2. `ingress/README.md`
3. `egress/README.md`
4. `agents/README.md`

각 README에서 확인할 포인트:

- 이 프로젝트가 LiveKit 전체 시스템에서 맡는 책임은 무엇인가?
- 서버 본체와 붙는 인터페이스는 무엇인가?
- 왜 독립 서비스로 분리되어 있는가?

## 추천 진행 순서

### 1. 전체 그림을 먼저 그린다

종이에 아래 네 박스를 그린다.

- client SDK
- livekit server
- ingress/egress
- agents

그 다음 화살표를 넣는다.

- client -> livekit: signaling + WebRTC
- publisher -> room -> subscriber
- external media source -> ingress -> room
- room -> egress -> file/stream destination
- agent runtime -> room participant

아래 ASCII 그림을 먼저 보고 시작해도 좋다.

```text
client sdk
   |
   | signaling + webrtc
   v
livekit server
  |      \
  |       \__ agents (programmatic participant)
  |
  +--> ingress: external media -> room
  \--> egress: room -> file/stream output
```

### 2. 용어집을 만든다

오늘은 최소한 아래 용어를 자기 말로 한 줄씩 적는다.

- Room
- Participant
- Track
- Signaling
- Subscriber PeerConnection
- Publisher PeerConnection
- SFU
- Ingress
- Egress
- Programmatic participant

### 3. "왜 분리됐는가?"를 중심으로 읽는다

README를 읽을 때 구현 세부보다는 서비스 경계를 본다.

- 왜 ingress는 별도 서비스인가?
- 왜 egress는 별도 서비스인가?
- 왜 agents는 서버 안 기능이 아니라 room에 접속하는 런타임인가?

## 오늘 답해야 할 질문

- LiveKit에서 media plane과 control plane은 어떤 식으로 나뉘는가?
- `livekit` 서버만으로 해결되는 문제와 `ingress`/`egress`/`agents`가 추가로 해결하는 문제는 무엇인가?
- "participant"라는 개념으로 사람과 프로그램을 함께 모델링하는 장점은 무엇인가?

## 막혀도 괜찮은 부분

오늘은 아래가 잘 안 보여도 괜찮다.

- client protocol 문서의 모든 단계
- SFU 내부 bandwidth 조절 방식
- 각 서비스의 세부 API

오늘은 전체 박스와 책임 분리만 잡는 것이 목적이다.

## 남겨야 할 산출물

오늘 끝나면 아래 세 가지를 반드시 남긴다.

1. 용어집 10개
2. 전체 아키텍처 박스 그림 1장
3. "LiveKit은 무엇인가" 5문장 요약

## 예시 답안

예를 들어 "LiveKit은 무엇인가?"에 대해 이 정도로 적을 수 있으면 충분하다.

> LiveKit은 WebRTC 기반의 room 중심 실시간 통신 플랫폼이다.  
> `livekit` 서버는 room, participant, track, signaling, media forwarding을 담당한다.  
> `ingress`는 외부 미디어를 room 안으로 넣고, `egress`는 room의 미디어를 바깥으로 내보낸다.  
> `agents`는 AI나 자동화 로직이 participant처럼 room에 들어오게 해주는 런타임이다.  
> 그래서 LiveKit은 단순 화상회의 서버라기보다 실시간 미디어 플랫폼에 가깝다.

## 체크리스트

- README 네 개를 모두 읽었다.
- 공식 문서 세 개를 모두 읽었다.
- `SFU`와 `MCU`의 차이를 설명할 수 있다.
- `agents`를 "AI 기능"이 아니라 "participant runtime"으로 설명할 수 있다.
- 내 말로 LiveKit 전체 구조를 3분 안에 설명할 수 있다.
