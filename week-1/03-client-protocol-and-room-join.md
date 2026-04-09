# 1주차 Day 3: Client Protocol과 room join 흐름 읽기

## 오늘의 목표

오늘은 사용자가 LiveKit room에 들어올 때 어떤 요청이 오가고, 서버 안에서 어떤 객체가 세션을 이어받는지 이해한다.

오늘 공부가 끝나면 다음을 설명할 수 있어야 한다.

- 왜 LiveKit은 signaling과 media를 분리하는가?
- 왜 기본적으로 publish/subscriber peer connection을 나누는가?
- join 요청이 들어와서 room session이 시작될 때 어떤 코드가 개입하는가?

## 오늘 여기까지만 이해하면 충분함

오늘은 아래 네 단계만 코드와 연결되면 성공이다.

1. 클라이언트가 `/rtc`로 들어온다.
2. request가 validate되고 `ParticipantInit`로 바뀐다.
3. router가 어떤 RTC node가 room을 맡는지 찾는다.
4. signal/session 흐름이 시작되고 subscriber connection이 준비된다.

## 먼저 읽을 공식 문서

1. <https://docs.livekit.io/reference/internals/client-protocol/>

특히 아래 섹션을 집중해서 읽는다.

- Basics
- Dedicated PeerConnections
- Joining a room
- Publishing
- Receiving tracks
- Server events

## 같이 읽을 로컬 코드

아래 순서대로 읽는다.

1. `livekit/pkg/service/rtcservice.go`
2. `livekit/pkg/routing/interfaces.go`
3. `livekit/pkg/service/signal.go`
4. 필요하면 다시 `livekit/pkg/service/server.go`

먼저 이 흐름도만 기억하고 코드를 읽는다.

```text
client
  -> /rtc websocket
  -> validate
  -> ParticipantInit
  -> router finds rtc node
  -> signal session starts
  -> room session starts
  -> subscriber pc established
```

## 읽는 포인트

### `livekit/pkg/service/rtcservice.go`

다음 흐름만 추적한다.

1. `/rtc` route는 어디서 등록되는가?
2. request validation은 어디서 일어나는가?
3. join request는 어떤 형태로 해석되는가?
4. `routing.ParticipantInit`는 어떤 정보 묶음인가?

핵심은 "HTTP/WebSocket 요청이 내부 participant initialization으로 바뀌는 지점"을 찾는 것이다.

### `livekit/pkg/routing/interfaces.go`

여기서는 인터페이스 설계를 본다.

- `Router`
- `MessageRouter`
- `MessageSink`
- `MessageSource`
- `StartParticipantSignalResults`
- `ParticipantInit`

이 파일을 읽으면 LiveKit이 "네트워크 연결"을 곧바로 room logic에 넘기지 않고, 메시지 source/sink 추상화로 감싼다는 사실이 보인다.

### `livekit/pkg/service/signal.go`

여기서는 relay signal 서버와 room session 시작을 연결하는 부분을 본다.

특히 아래 질문을 들고 읽는다.

- signal relay는 왜 필요한가?
- session handler는 왜 인터페이스로 분리되어 있는가?
- 현재 노드가 RTC node가 아닌 경우 왜 에러가 나는가?

## 오늘의 핵심 질문

- `ParticipantInit` 안에 들어가는 정보는 왜 이렇게 많을까?
- join 단계에서 이미 room placement와 node routing이 개입되는 이유는 무엇일까?
- message source/sink 추상화는 멀티 노드 환경에서 어떤 이점을 줄까?

## 막혀도 괜찮은 부분

아래는 오늘 완전히 이해하지 못해도 된다.

- protobuf 메시지 타입 전부
- gzip/base64로 감싸진 join request 처리 세부
- signal relay 내부 구현 디테일

오늘은 join 흐름의 큰 단계만 잡으면 된다.

## 오늘 남겨야 할 산출물

1. "client join sequence" 8~12단계 메모
2. `ParticipantInit` 필드 분류표
3. signaling 경로와 media 경로를 나눈 이유 5문장 정리

## 추천 요약 형식

아래 템플릿으로 정리하면 좋다.

```text
1. client opens websocket
2. request validated
3. participant init created
4. router selects/locates rtc node
5. signal session starts
6. room manager starts session
7. subscriber pc established
8. publish path opens when needed
```

## 예시 답안

예를 들어 signaling과 media 분리를 이렇게 적을 수 있으면 충분하다.

> signaling은 연결을 협상하고 제어 메시지를 주고받는 경로다.  
> media는 실제 오디오/비디오가 흐르는 경로다.  
> LiveKit은 두 경로를 나눠서 join과 publish 타이밍을 더 안정적으로 관리한다.  
> 그래서 client는 먼저 room에 들어오고, 실제 publish connection은 필요할 때 별도로 열 수 있다.

## 꼭 확인할 포인트

- client protocol 문서의 단계와 코드의 함수 경로가 대략 대응되는지 확인한다.
- `/rtc`와 signal relay가 같은 개념이 아니라는 점을 분명히 구분한다.
- "join"은 단순 인증이 아니라 room/node/session을 모두 준비하는 과정이라는 점을 메모한다.

## 체크리스트

- `/rtc` route 등록 위치를 찾았다.
- join request validation 흐름을 한 번 따라갔다.
- `ParticipantInit` 구조가 어떤 책임을 갖는지 이해했다.
- signal relay와 RTC node의 관계를 설명할 수 있다.
- 왜 두 개의 PeerConnection이 기본 설계인지 설명할 수 있다.
