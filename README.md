# LiveKit 스터디 가이드

## 이 문서의 역할

이 저장소 루트는 LiveKit 전체를 코드와 공식 문서를 함께 보며 이해하기 위한 스터디 가이드다.

바로 시작하려면 아래 순서로 보면 된다.

1. WebRTC 용어가 낯설면 [선수지식 메모](./prerequisites.md)부터 읽는다.
2. 이 `README.md`로 전체 로드맵을 훑는다.
3. [1주차 가이드](./week-1/README.md)로 첫 주 읽기 순서를 잡는다.
4. `livekit`, `ingress`, `egress`, `agents` 코드 읽기로 들어간다.

## 폴더 구조

- `week-1/`: LiveKit 코어 개념과 서버 진입점을 읽는 첫 주 가이드
- `livekit/`, `ingress/`, `egress/`, `agents/`: 실제 코드 읽기 대상

## 이 문서의 목표

이 저장소는 단일 코드베이스가 아니라 다음 네 축으로 나뉜다.

- `livekit/`: WebRTC SFU와 signaling, room, participant, track을 담당하는 서버 본체
- `ingress/`: RTMP, WHIP 같은 외부 입력을 LiveKit room 안으로 넣는 서비스
- `egress/`: room/track을 파일, HLS, RTMP 등으로 내보내는 서비스
- `agents/`: LiveKit room에 프로그래밍 가능한 participant로 붙는 AI/automation 런타임

따라서 LiveKit을 완전히 이해하려면 기능별로 흩어 읽기보다, 다음 순서로 층을 쌓아야 한다.

1. 코어 개념을 잡는다.
2. 서버 진입점과 room lifecycle을 읽는다.
3. publish/subscribe와 SFU 흐름을 읽는다.
4. 분산 라우팅과 운영 구성을 읽는다.
5. ingress/egress를 붙여 전체 미디어 경계를 이해한다.
6. agents를 붙여 "프로그램이 participant로 들어오는 구조"를 이해한다.

## 공부 원칙

모든 주차는 아래 루프를 반복한다.

1. 공식 문서로 개념을 잡는다.
2. 실제 코드에서 대응되는 진입점을 읽는다.
3. 읽은 내용을 10줄 이내로 자기 말로 정리한다.
4. 모호한 부분만 다시 문서나 코드를 왕복한다.

문서만 읽으면 추상적이고, 코드만 읽으면 맥락이 약하다. 둘을 항상 짝지어 읽는다.

## 추천 시작점

처음엔 아래처럼만 따라가면 된다.

1. [선수지식 메모](./prerequisites.md)로 WebRTC 용어를 최소한만 익힌다.
2. [1주차 Day 1](./week-1/01-ecosystem-and-vocabulary.md)로 전체 그림을 잡는다.
3. [1주차 Day 2](./week-1/02-server-entry-and-config.md)에서 서버 부팅과 설정을 읽는다.
4. [1주차 Day 3](./week-1/03-client-protocol-and-room-join.md)에서 join 흐름을 읽는다.
5. [1주차 Day 4](./week-1/04-room-participant-track.md)에서 핵심 객체를 읽는다.
6. [1주차 Day 5](./week-1/05-sfu-and-distributed-routing.md)에서 SFU와 멀티 노드 감각을 붙인다.

## 전체 학습 단계

### 0단계. 지도 만들기

목표:

- LiveKit이 정확히 어떤 문제를 푸는지 설명할 수 있다.
- `Room`, `Participant`, `Track`, `Signal`, `SFU`, `Ingress`, `Egress`, `Agent`를 한 문장씩 정의할 수 있다.

공식 문서:

- <https://docs.livekit.io/intro/about/>
- <https://docs.livekit.io/reference/internals/client-protocol/>
- <https://docs.livekit.io/reference/internals/livekit-sfu/>

로컬 코드:

- `livekit/README.md`
- `ingress/README.md`
- `egress/README.md`
- `agents/README.md`

### 1단계. 서버 부팅과 설정 읽기

목표:

- 서버가 어떤 설정으로 뜨는지 안다.
- HTTP, Twirp, `/rtc`, `/agent`, TURN, Prometheus가 어디서 묶이는지 안다.

핵심 코드:

- `livekit/cmd/server/main.go`
- `livekit/pkg/config/config.go`
- `livekit/config-sample.yaml`
- `livekit/pkg/service/server.go`

질문:

- config는 어디서 읽히는가?
- key, redis, rtc, room 설정은 어떤 구조로 모델링되는가?
- 서버가 시작될 때 어떤 서비스가 먼저 초기화되는가?

### 2단계. 참가자 입장과 room lifecycle 읽기

목표:

- 사용자가 토큰을 들고 join할 때 어떤 순서로 room에 들어오는지 설명할 수 있다.
- reconnect, autosubscribe, publisher/subscriber peer connection의 역할을 설명할 수 있다.

공식 문서:

- <https://docs.livekit.io/reference/internals/client-protocol/>

핵심 코드:

- `livekit/pkg/service/signal.go`
- `livekit/pkg/service/rtcservice.go`
- `livekit/pkg/rtc/room.go`
- `livekit/pkg/rtc/participant.go`

### 3단계. Track publish/subscribe와 SFU 읽기

목표:

- publisher track이 subscriber에게 전달될 때 어떤 객체들이 개입하는지 설명할 수 있다.
- simulcast, dynacast, congestion control, RTCP 피드백이 왜 필요한지 이해한다.

공식 문서:

- <https://docs.livekit.io/reference/internals/livekit-sfu/>

핵심 코드:

- `livekit/pkg/rtc/mediatrack.go`
- `livekit/pkg/rtc/roomtrackmanager.go`
- `livekit/pkg/sfu/downtrack.go`
- `livekit/pkg/sfu/forwarder.go`
- `livekit/pkg/sfu/streamallocator/`

### 4단계. 분산 라우팅과 self-hosting 읽기

목표:

- 단일 노드와 멀티 노드의 차이를 이해한다.
- Redis가 언제 필요한지, room이 왜 특정 노드에 붙는지 설명할 수 있다.

공식 문서:

- <https://docs.livekit.io/transport/self-hosting/>

핵심 코드:

- `livekit/pkg/routing/interfaces.go`
- `livekit/pkg/routing/localrouter.go`
- `livekit/pkg/routing/redisrouter.go`
- `livekit/pkg/service/roommanager.go`

### 5단계. ingress/egress 읽기

목표:

- 외부 미디어를 room 안으로 넣는 길과 room 밖으로 빼는 길을 설명할 수 있다.
- 왜 이 기능들이 `livekit` 서버 본체 밖의 별도 서비스인지 이해한다.

공식 문서:

- <https://docs.livekit.io/transport/self-hosting/>
- `ingress/README.md`에 연결된 ingress usage
- `egress/README.md`에 연결된 egress usage

핵심 코드:

- `ingress/cmd/`
- `ingress/pkg/media/`
- `ingress/pkg/service/`
- `egress/cmd/`
- `egress/pkg/pipeline/`
- `egress/pkg/gstreamer/`
- `egress/pkg/service/`

### 6단계. agents 읽기

목표:

- LiveKit Agents가 "AI 앱"이 아니라 "programmatic participant runtime"이라는 관점으로 이해된다.
- dispatch, job, worker, room join 사이의 연결을 설명할 수 있다.

공식 문서:

- <https://docs.livekit.io/agents/>
- <https://docs.livekit.io/agents/server/>

핵심 코드:

- `agents/livekit-agents/livekit/agents/job.py`
- `agents/livekit-agents/livekit/agents/worker.py`
- `agents/examples/`
- `livekit/pkg/service/agent_dispatch_service.go`
- `livekit/pkg/service/agentservice.go`

## 권장 일정

### 1주차

- [1주차 가이드](./week-1/README.md)
- LiveKit 전체 지도와 서버 진입점
- room, participant, signaling, client protocol의 뼈대

### 2주차

- track publish/subscribe
- SFU 핵심 구조

### 3주차

- 분산 라우팅
- self-hosting과 운영 설정

### 4주차

- ingress/egress
- agents
- 전체 아키텍처 다시 그리기

## 최종 완료 기준

다음 질문에 막힘 없이 답할 수 있으면 "한 바퀴" 돌았다고 볼 수 있다.

- LiveKit은 왜 두 개의 PeerConnection을 쓰는가?
- participant가 room에 join할 때 signaling과 RTC는 어떻게 나뉘는가?
- track 하나가 publish되면 room과 SFU 내부에서 어떤 객체들이 관여하는가?
- Redis는 단순 캐시가 아니라 어떤 라우팅 문제를 푸는가?
- ingress/egress/agents는 왜 별도 서비스인가?

## 산출물

공부하면서 아래 문서를 계속 갱신하는 것을 권장한다.

- 용어집 1장
- room join sequence 1장
- track forwarding sequence 1장
- 분산 배포 시 node/room 관계도 1장
- ingress/egress/agents 비교표 1장
