# 1주차 가이드

[상위 가이드로 돌아가기](../README.md)
[선수지식 메모 먼저 보기](../prerequisites.md)

## 이번 주의 목표

1주차의 목적은 LiveKit 코어를 읽기 위한 뼈대를 만드는 것이다.

이번 주가 끝나면 아래를 설명할 수 있어야 한다.

- LiveKit 전체 생태계의 역할 분담
- 서버 부팅과 설정 구조
- client join과 signaling 흐름
- room, participant, track의 책임 분리
- SFU와 분산 라우팅의 기본 개념

## 읽는 순서

0. WebRTC가 낯설면 [선수지식 메모](../prerequisites.md)
1. [Day 1: 생태계와 핵심 용어](./01-ecosystem-and-vocabulary.md)
2. [Day 2: 서버 진입점과 설정](./02-server-entry-and-config.md)
3. [Day 3: Client Protocol과 room join](./03-client-protocol-and-room-join.md)
4. [Day 4: room, participant, track 객체 읽기](./04-room-participant-track.md)
5. [Day 5: SFU와 분산 라우팅](./05-sfu-and-distributed-routing.md)

## 먼저 알고 가면 좋은 것

1주차는 LiveKit 코어 구조를 잡는 주라서, 아래만 알고 있으면 충분하다.

- WebRTC는 실시간 오디오/비디오/데이터 전송 기술이다.
- `PeerConnection`은 연결 단위다.
- `Track`은 오디오/비디오 한 줄기다.
- `SFU`는 미디어를 섞지 않고 전달한다.
- Redis는 멀티 노드 coordination에 쓰인다.

## 추천 시간 배분

- Day 1: 90~120분
- Day 2: 120분
- Day 3: 120분
- Day 4: 120~150분
- Day 5: 120분

## 이번 주 산출물

이번 주에는 새 문서를 많이 만들기보다, 아래 핵심 메모를 남기는 데 집중한다.

1. 용어집 1장
2. server boot flow 요약 1장
3. client join sequence 1장
4. room / participant / track 관계도 1장
5. SFU / Redis routing 핵심 메모 1장

## 주간 복습 과제

주말이나 마지막 세션 끝에서 아래 네 개를 다시 정리한다.

1. "LiveKit은 무엇인가?"를 5문장으로 다시 쓴다.
2. room join sequence를 빈 종이에 다시 그린다.
3. room / participant / track / downtrack / forwarder 관계도를 다시 그린다.
4. single-node와 multi-node의 차이를 표로 정리한다.

## 1주차 종료 기준

아래를 설명할 수 있으면 1주차 목표를 달성한 것이다.

- 클라이언트가 room에 들어오는 전체 흐름
- room 안에서 participant와 track이 관리되는 방식
- subscriber마다 전달 상태가 달라질 수 있는 이유
- Redis가 room placement에 쓰이는 방식

## 다음 주로 넘어가기 전에

아래가 막히면 2주차로 넘어가기 전에 다시 읽는다.

- `ParticipantInit`가 왜 필요한가?
- 왜 두 개의 PeerConnection이 기본 설계인가?
- `MediaTrack`과 `DownTrack`의 역할 차이는 무엇인가?
- room이 특정 node에 귀속되는 이유는 무엇인가?
