<a id="top"></a>

# 📑 API 문서

> [!NOTE]
> 본 문서는 프론트엔드와 백엔드가 협업하는 과정에서  
> **Swagger(OpenAPI)를 어떻게 활용해 API 명세를 공유하고 조율했는지**를 정리한 문서입니다.  
> 향후 API 문서 운영 방식과 개선 방향을 논의하기 위한 기준 문서로 사용합니다.

---

## 협업 방법

우리 팀은 **Swagger(OpenAPI) 기반 API 명세 파일을 공유하는 방식**으로  
프론트엔드와 백엔드 협업을 진행했습니다.

백엔드는 API 스펙을 **yaml 파일 형태로 export**하여 공유하고,  
프론트엔드는 Swagger Editor를 통해 해당 파일을 import하여 API 명세를 확인했습니다.

---

## 사용 방법

### 1. Swagger Editor 접속

[SwaggerEditor](https://editor.swagger.io) 사이트에 접속합니다.

### 2. API 명세 파일 import

백엔드에서 공유한 `api-docs.yaml` 파일을 import 합니다.

![Api-Import][Api-Import]

### 3. API 스펙 확인

import 된 yaml 파일을 통해 다음 정보를 확인할 수 있습니다.

- API endpoint
- HTTP Method
- request body 구조
- response DTO 구조
- query parameter
- path variable

![Api-Spec][Api-Spec]

## API 문서 공유 방식

백엔드에서 Swagger(OpenAPI) 문서를 yaml 파일로 export 하여 프론트엔드와 공유하는 방식으로 API 스펙을 전달했습니다.

## 버전 관리

Swagger 문서는 기능 개발 과정에서 지속적으로 변경되었으며  
변경된 명세는 yaml 파일 기준으로 공유되었습니다.

### `02-26`

**swagger 변경사항**

- match-request response DTO 스펙 변경

api-docs.yaml
(20:47 기준 업데이트)

### `02-27`

**swagger 변경사항**

- match-session 조회 API 추가
- session DTO에 나이대 필드 추가
- 동행 예약 서버 배포 API 추가
- 동행 예약 전체 API 추가
- 내가 올린 예약 / 지원한 예약 조회 API 추가

api-docs.yaml
(20:47 기준 업데이트)

---

### 실시간 이벤트 명세 (SSE)

실시간 기능은 Swagger 문서에 포함되지 않기 때문에 별도 문서 형태로 이벤트 스크마를 정의했습니다.

초기에는 Slack 메시지로 전달했으며 이후 협업 문서로 관리하기 위해 Notion에 정리했습니다.

### `Match-request-count (근처 유저 수)`

```bash
event: match.request.waiting-count
data: {"nearbyWaitingCount":12}
```

### `Match-Proposal (매칭 제안)`

```bash
event: match.proposal.created
data: {
  "id": 12,
  "userAId": 3,
  "userBId": 4,
  "status": "PENDING",
  "userADecision": "PENDING",
  "userBDecision": "PENDING"
}
```

### `Match-Expire (매칭 만료)`

```bash
event: match.request.expired
data: {
	"userId": 12,
	"matchRequestId": 33,
	"expiresAt": 2026-02-17T09:10:00
}
```

### `Match-Accept (매칭 수락)`

```bash
event: match.proposal.accepted
data: {
  "id": 12,
  "userAId": 3,
  "userBId": 4,
  "status": "PENDING",
  "userADecision": "PENDING",
  "userBDecision": "PENDING"
}
```

### `Match-Reject (매칭 거절)`

```bash
event: match.proposal.rejected
data: {
  "id": 12,
  "userAId": 3,
  "userBId": 4,
  "status": "PENDING",
  "userADecision": "PENDING",
  "userBDecision": "PENDING"
}
```

### `Match-Session (매칭 세션)`

```bash
event: match.session
data: {
  "id": 12,
  "userAId": 3,
  "userBId": 4
}
```

---

## Websocket

실시간 위치 공유와 세션 상태 이벤트는 WebSocket을 통해 전달됩니다.

### 실시간 위치 정보

`LOCATION`

```json
{
  "type": "LOCATION",
  "sessionId": 12,
  "senderId": 1,
  "timestamp": "2026-02-27T17:45:00.123456",
  "data": {
    "latitude": 37.5665,
    "longitude": 126.978
  }
}
```

### 특정 유저 도착 알림

`USER_ARRIVED`

```json
{
  "type": "USER_ARRIVED",
  "sessionId": 12,
  "senderId": 1,
  "timestamp": "2026-02-27T17:50:10.456789",
  "data": {
    "isArrived": true
  }
}
```

### 세션 준비 완료

`SESSION_READY`

```json
{
  "type": "SESSION_READY",
  "sessionId": 12,
  "senderId": null,
  "timestamp": "2026-02-27T17:50:15.987654",
  "data": {
    "status": "ARRIVED"
  }
}
```

## 향후 개선 방향

현재 API 문서는 Swagger 파일을 export하여 공유하는 방식으로 관리하고 있습니다.

향후에는 다음과 같은 방식으로 개선하는 것을 고려하고 있습니다.

- Swagger UI를 서버에 배포하여 항상 최신 문서를 확인할 수 있도록 구성
- SSE / WebSocket 이벤트 명세를 별도 문서로 통합 관리
- API 변경 이력 관리 방식 정리

[API 명세 문서 자동화 개선][OpenAPI-Docs]

<!-- Image & Link -->

[Api-Import]: images/api/api-import.png
[Api-Spec]: images/api/api-spec.png
[OpenAPI-Docs]: https://github.com/dnd-side-project/dnd-14th-3-backend/wiki/OpenApi
