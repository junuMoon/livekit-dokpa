# 1주차 Day 2: 서버 진입점과 설정 읽기

## 오늘의 목표

오늘은 LiveKit 서버가 어떻게 시작되고 어떤 설정을 품은 채 동작하는지 읽는다.

오늘 공부가 끝나면 다음 질문에 답할 수 있어야 한다.

- `livekit-server` 프로세스는 어디서 시작되는가?
- config는 어떤 구조체로 들어오고, 어떤 서비스들로 전달되는가?
- `/rtc`, Twirp API, `/agent`, TURN, metrics는 어디서 묶이는가?

## 오늘 여기까지만 이해하면 충분함

오늘은 모든 config 필드를 다 알 필요가 없다. 아래 세 가지만 명확하면 성공이다.

1. 서버 entrypoint는 `cmd/server/main.go`다.
2. 설정은 `pkg/config/config.go` 구조체로 읽힌다.
3. 실제 서비스 조립은 `pkg/service/server.go`에서 일어난다.

## 먼저 읽을 공식 문서

1. <https://docs.livekit.io/transport/self-hosting/>
2. 필요하면 다시 <https://docs.livekit.io/intro/about/>

읽을 때 포인트:

- self-hosted LiveKit에서 서버가 담당하는 책임
- Redis, TURN, firewall, port range가 왜 중요한지
- "설정"이 기능 옵션이 아니라 아키텍처 제약이라는 점

## 같이 읽을 로컬 코드

아래 순서를 그대로 추천한다.

1. `livekit/cmd/server/main.go`
2. `livekit/pkg/config/config.go`
3. `livekit/config-sample.yaml`
4. `livekit/pkg/service/server.go`

먼저 아래 그림을 머리에 넣고 읽으면 파일 역할이 잘 보인다.

```text
main.go
  -> config load
  -> service wiring
  -> http/twirp/rtc routes
  -> router/io/turn start
```

## 파일별로 무엇을 볼지

### `livekit/cmd/server/main.go`

여기서는 다음만 추적한다.

- CLI flag가 어떻게 정의되는가
- `startServer`로 어떻게 넘어가는가
- config가 어디서 읽히는가
- development mode가 어떤 의미를 가지는가

세세한 구현보다 "서버 부팅의 entrypoint"라는 관점으로 읽는다.

### `livekit/pkg/config/config.go`

여기서는 구조체 맵을 만든다.

- `Config`
- `RTCConfig`
- `RoomConfig`
- `TURNConfig`
- `IngressConfig`
- `SIPConfig`
- `SignalRelayConfig`

중요한 것은 모든 필드를 외우는 게 아니라 "LiveKit이 무엇을 설정 가능한 시스템으로 보고 있는가"를 파악하는 것이다.

### `livekit/config-sample.yaml`

이 파일은 단순 샘플이 아니라 운영 개념 사전으로 읽는다.

특히 아래 블록을 눈여겨본다.

- `redis`
- `rtc`
- `keys`
- `room`
- `webhook`
- `signal_relay`

각 블록 옆에 "이 설정이 없는 경우 어떤 문제가 생길까?"를 메모한다.

### `livekit/pkg/service/server.go`

여기서는 "서비스 조립"을 본다.

- 어떤 서버들이 mux에 등록되는가
- API key auth가 어디에 붙는가
- Twirp 서비스가 무엇이 있는가
- `RTCService`와 `WHIPService`는 어떻게 route를 등록하는가
- `router`, `ioService`, `turnServer`는 어떤 순서로 시작되는가

## 오늘의 핵심 질문

- `main.go`는 왜 가볍고, 실제 조립은 왜 `pkg/service`에서 일어나는가?
- config 구조를 보면 LiveKit 팀이 어떤 운영 문제를 중요하게 보는지 드러나는가?
- 하나의 HTTP 서버 안에 realtime endpoint, Twirp APIs, metrics가 공존하는 구조는 어떤 장단점이 있는가?

## 막혀도 괜찮은 부분

아래는 오늘 다 이해하지 못해도 괜찮다.

- 모든 `Config` 하위 필드
- prometheus나 webhook 세부 설정
- TURN 서버의 상세 동작

핵심은 "어디서 시작되고 어디서 묶이는가"다.

## 오늘 남겨야 할 산출물

1. `Config` 구조도 1장
2. 서버 부팅 순서 8단계 요약
3. "LiveKit server boot flow" 10줄 정리

## 추천 메모 형식

다음 템플릿으로 메모하면 좋다.

```text
entrypoint:
config load:
service wiring:
network endpoints:
runtime dependencies:
```

## 예시 답안

예를 들어 server boot flow를 이렇게 요약할 수 있으면 충분하다.

> `main.go`가 CLI와 config 로딩을 맡고, 실제 서버 조립은 `pkg/service/server.go`에서 일어난다.  
> config는 `Config` 구조체로 읽혀 Redis, RTC, Room, TURN 같은 서브시스템에 전달된다.  
> HTTP 서버에는 Twirp API와 `/rtc` 같은 realtime route가 함께 붙는다.  
> 서버 시작 시 router, io service, TURN 같은 런타임 컴포넌트가 순서대로 올라간다.

## 체크리스트

- `main.go`에서 config 로딩 흐름을 설명할 수 있다.
- `Config` 구조체의 상위 섹션들을 설명할 수 있다.
- `/rtc`가 `RTCService`에 의해 등록된다는 점을 찾았다.
- Twirp 기반 room/ingress/egress/agent dispatch API 등록 위치를 찾았다.
- Redis, TURN, UDP port range가 왜 서버 설정의 핵심인지 설명할 수 있다.
