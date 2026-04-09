# 1주차 Day 5: SFU, 분산 라우팅, 주간 복습

## 오늘의 목표

오늘은 1주차를 마무리하면서 "media forwarding"과 "room placement" 두 축을 함께 본다.

오늘 공부가 끝나면 다음을 설명할 수 있어야 한다.

- SFU는 어떤 기준으로 track 품질과 forwarding을 조절하는가?
- room은 왜 특정 node에 배치되는가?
- Redis는 LiveKit에서 단순 저장소가 아니라 어떤 coordination 역할을 하는가?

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

## 1주차 복습 과제

이번 주가 끝나면 아래 문서를 새로 쓰지 말고, 지금까지의 노트를 바탕으로 정리한다.

1. "LiveKit 한 줄 정의"를 다시 쓴다.
2. room join sequence를 다시 그린다.
3. room / participant / track / downtrack / forwarder 관계도를 그린다.
4. single-node와 multi-node 차이를 표로 정리한다.

## 1주차 종료 기준

아래를 말로 설명할 수 있으면 1주차 목표를 달성한 것이다.

- 클라이언트가 room에 들어오는 전체 흐름
- room 안에서 participant와 track이 관리되는 방식
- subscriber마다 전달 상태가 달라질 수 있는 이유
- Redis가 room placement에 쓰이는 방식

## 체크리스트

- `VideoAllocation`이 무엇을 나타내는지 설명할 수 있다.
- `DownTrack`이 subscriber delivery abstraction임을 이해했다.
- `redisrouter`가 room과 node를 어떻게 연결하는지 설명할 수 있다.
- 1주차 전체 내용을 10분짜리 설명으로 묶을 수 있다.
