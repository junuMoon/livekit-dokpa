# 1주차 Day 5: SFU와 분산 라우팅 읽기

## 오늘의 목표

오늘은 1주차를 마무리하면서 "media forwarding"과 "room placement" 두 축을 함께 본다.

오늘 공부가 끝나면 다음을 설명할 수 있어야 한다.

- SFU는 어떤 기준으로 track 품질과 forwarding을 조절하는가?
- room은 왜 특정 node에 배치되는가?
- Redis는 LiveKit에서 단순 저장소가 아니라 어떤 coordination 역할을 하는가?

## 오늘 여기까지만 이해하면 충분함

오늘은 아래 네 가지가 남으면 성공이다.

1. `Forwarder`는 무엇을 보낼지 결정한다.
2. `DownTrack`은 subscriber 방향 전달 상태를 들고 있다.
3. room은 멀티 노드에서 특정 RTC node에 붙는다.
4. Redis는 node/room 매핑을 맞추는 데 쓰인다.

## 먼저 읽을 공식 문서

1. <https://docs.livekit.io/reference/internals/livekit-sfu/>
2. <https://docs.livekit.io/transport/self-hosting/>

읽을 때의 포인트:

- SFU가 media를 어떻게 선택/전달하는가
- self-hosted 멀티 노드에서 room/node 관계가 왜 중요한가
- edge connectivity와 room affinity가 어떤 trade-off를 만드는가

## 같이 읽을 로컬 코드

아래 순서로 읽는다.

1. `livekit/pkg/sfu/forwarder.go`
2. `livekit/pkg/sfu/downtrack.go`
3. `livekit/pkg/routing/redisrouter.go`
4. `livekit/pkg/routing/interfaces.go`

아래 두 그림을 먼저 보고 읽으면 훨씬 덜 막힌다.

```text
published track
   |
   v
Forwarder ---- decides layer / bitrate / pause
   |
   v
DownTrack ---- sends to one subscriber
```

```text
room "alpha"
   |
   v
redis: room_name -> node_id
   |
   v
rtc node A handles the room
```

## 파일별로 무엇을 볼지

### `livekit/pkg/sfu/forwarder.go`

이 파일은 처음 보면 무겁다. 전부 이해하려 하기보다 아래 키워드만 붙잡는다.

- `VideoAllocation`
- pause reason
- layer switch
- bandwidth requested / needed
- target layer

즉, forwarding이 "그냥 전달"이 아니라 네트워크 상태와 subscribed quality를 바탕으로 계속 의사결정하는 과정임을 읽는다.

### `livekit/pkg/sfu/downtrack.go`

여기서는 subscriber 방향으로 내려가는 track이 어떤 책임을 가지는지 본다.

- RTP/RTCP handling
- padding
- blank frame / silence frame
- sender report handling
- quality and pacing

핵심은 `MediaTrack`이 source 쪽 개념이라면 `DownTrack`은 subscriber delivery 쪽 개념이라는 점이다.

### `livekit/pkg/routing/redisrouter.go`

여기서는 room이 특정 node에 귀속되는 방식만 본다.

- node registry
- room name -> node id 매핑
- node liveness
- `StartParticipantSignal`이 room의 RTC node를 찾는 흐름

이 파일을 읽으면 Redis가 캐시가 아니라 "room placement truth"에 가깝다는 점이 보인다.

## 오늘의 핵심 질문

- 왜 forwarding 의사결정은 `Forwarder` 같은 별도 객체에 들어가야 할까?
- 왜 subscriber별 전달 상태를 `DownTrack`으로 따로 들고 있어야 할까?
- 멀티 노드 환경에서 room이 node 사이를 자유롭게 떠다니지 않고, 특정 node에 붙는 이유는 무엇일까?

## 막혀도 괜찮은 부분

아래는 오늘 다 이해하지 못해도 괜찮다.

- `Forwarder` 내부의 모든 수치 상수
- padding이나 RTX 세부 처리
- keepalive worker의 모든 운영 디테일

핵심은 "누가 결정을 내리고, 누가 상태를 들고, room이 어디에 붙는가"다.

## 오늘 남겨야 할 산출물

1. `Forwarder`와 `DownTrack` 역할 비교 메모 1장
2. room placement와 Redis routing 요약 1장
3. SFU가 subscriber별로 다른 결정을 해야 하는 이유 5문장 정리

## 예시 답안

예를 들어 이렇게 요약할 수 있으면 충분하다.

> `Forwarder`는 네트워크 상태와 구독 품질에 따라 어떤 레이어를 보낼지 결정하는 쪽이다.  
> `DownTrack`은 특정 subscriber에게 실제로 내려가는 전달 상태를 들고 있다.  
> 그래서 subscriber마다 서로 다른 `DownTrack`과 전달 정책이 필요하다.  
> 멀티 노드에서는 room이 특정 RTC node에 붙어야 하므로, Redis가 room과 node 매핑을 맞추는 기준점이 된다.

## 체크리스트

- `VideoAllocation`이 무엇을 나타내는지 설명할 수 있다.
- `DownTrack`이 subscriber delivery abstraction임을 이해했다.
- `redisrouter`가 room과 node를 어떻게 연결하는지 설명할 수 있다.
- 1주차 전체 내용을 10분짜리 설명으로 묶을 수 있다.
