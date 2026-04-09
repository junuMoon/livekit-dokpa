# 1주차 Day 4: room, participant, track 객체 읽기

## 오늘의 목표

오늘은 LiveKit의 핵심 도메인 객체를 읽는다.

오늘 공부가 끝나면 다음을 설명할 수 있어야 한다.

- room은 어떤 상태를 들고 있는가?
- participant는 어떤 책임을 가지는가?
- media track은 room 안에서 어떻게 관리되는가?

## 오늘 여기까지만 이해하면 충분함

오늘은 아래 구조만 머릿속에 남으면 성공이다.

1. `Room`은 방 전체 상태를 들고 있다.
2. `ParticipantImpl`은 개별 세션의 중심 객체다.
3. `RoomTrackManager`는 room 안의 published track 목록과 변경 알림을 담당한다.
4. `MediaTrack`은 단순 데이터가 아니라 수신/관측/품질조절이 붙은 객체다.

## 읽을 로컬 코드

아래 순서대로 읽는다.

1. `livekit/pkg/rtc/room.go`
2. `livekit/pkg/rtc/participant.go`
3. `livekit/pkg/rtc/roomtrackmanager.go`
4. `livekit/pkg/rtc/mediatrack.go`

오늘은 문서보다 코드 비중이 크다. 필요하면 Day 3의 client protocol 문서를 옆에 두고 다시 참고한다.

먼저 관계를 이렇게 단순화해서 본다.

```text
Room
  |- participants: ParticipantImpl
  |- track manager: RoomTrackManager
  \- room-wide state

ParticipantImpl
  |- signaling / transport
  |- publish / subscribe state
  \- owns or interacts with tracks

MediaTrack
  |- receiver
  |- loss / quality feedback
  \- forwarding-related callbacks
```

## 파일별로 무엇을 볼지

### `livekit/pkg/rtc/room.go`

이 파일에서는 room이 "방 하나" 이상이라는 점을 읽는다. room은 단순 컨테이너가 아니라 다음을 함께 관리한다.

- 참가자 집합
- participant request source
- published state
- track manager
- agent dispatch/job 상태
- telemetry와 room update

읽을 때는 구현 세부보다 필드 구성을 먼저 훑고, "이 room은 무엇을 책임지는 객체인가?"를 요약한다.

### `livekit/pkg/rtc/participant.go`

이 파일은 길다. 처음부터 끝까지 세부를 다 따라가려 하지 말고 다음 축으로 나눠 읽는다.

- participant identity와 grants
- signaling / transport / peer connection 관련 필드
- publish 관련 상태
- subscribe 관련 상태
- data channel 관련 상태
- reconnect, migration, timeout 관련 상태

중요한 것은 `ParticipantImpl`이 사실상 room 안의 세션 관리자 역할까지 겸한다는 점을 보는 것이다.

### `livekit/pkg/rtc/roomtrackmanager.go`

이 파일은 짧지만 매우 중요하다.

- room이 published track을 어떤 자료구조로 잡는지
- track changed / removed notifier는 왜 필요한지
- 동일한 `trackID`를 가진 여러 후보를 왜 slice로 들고 있는지

이 파일을 읽으면 room 안에서 track lookup과 change notification이 어떻게 일어나는지 감이 잡힌다.

### `livekit/pkg/rtc/mediatrack.go`

여기서는 media track이 단순 RTP stream이 아니라 여러 기능이 얹힌 객체라는 점을 본다.

- `MediaTrackReceiver`
- `MediaLossProxy`
- `dynacastManager`
- codec regression 관련 상태
- subscriber quality change callback

즉, track은 "들어온 media를 들고 있는 값"이 아니라 "관측, 품질조절, forwarding 연결점"이라고 이해하면 된다.

## 오늘의 핵심 질문

- room이 직접 participant map과 track manager를 함께 들고 있는 이유는 무엇인가?
- participant 객체가 지나치게 커 보이는 이유는 무엇이며, 그것이 realtime 시스템에서 자연스러운가?
- `roomtrackmanager`의 notifier는 어떤 타이밍 문제를 풀기 위해 존재하는가?
- `MediaTrack`과 `DownTrack`은 왜 분리되어야 하는가?

## 막혀도 괜찮은 부분

오늘은 아래가 다 안 보여도 괜찮다.

- `participant.go`의 모든 필드
- migration, reconnect, metrics 세부 정책
- codec regression의 상세 조건

핵심은 객체 경계와 책임 분리를 잡는 것이다.

## 오늘 남겨야 할 산출물

1. room 상태도 1장
2. participant 책임 분류표 1장
3. track lifecycle 요약 10줄

## 추천 메모 방법

아래처럼 세로로 정리한다.

```text
Room:
- owns
- updates
- broadcasts

Participant:
- identifies
- negotiates
- publishes
- subscribes

Track:
- receives
- observes
- forwards
```

## 예시 답안

예를 들어 세 객체를 이렇게 요약할 수 있으면 충분하다.

> `Room`은 참가자와 room-wide 상태를 관리하는 상위 객체다.  
> `ParticipantImpl`은 개별 사용자의 signaling, publish, subscribe 상태를 들고 있는 세션 중심 객체다.  
> `RoomTrackManager`는 room 안에 publish된 track 목록과 변경 알림을 관리한다.  
> `MediaTrack`은 들어온 미디어를 그냥 저장하는 값이 아니라, 수신과 품질 제어의 연결점이다.

## 체크리스트

- `Room` struct의 주요 필드를 구역별로 나눠 이해했다.
- `ParticipantParams`가 왜 큰지 설명할 수 있다.
- `RoomTrackManager`가 하는 일을 한 문장으로 설명할 수 있다.
- `MediaTrack`이 dynacast와 quality feedback의 연결점이라는 점을 이해했다.
- room, participant, track의 책임 경계를 구분해서 설명할 수 있다.
