# API 문서 외부 노출

## 문제 정의

팀 협업 과정에서 Swagger 기반 API 문서를 공유하는 과정이 번거러웠다.

협업 방식은 다음과 같다.
`Swagger export -> 노션에 공유 -> 변경 알림 -> 협업자가 import`

- API 변경 시 문서를 수동으로 공유해야 한다.
- 최신 명세가 팀원에게 즉시 반영되기 힘들다.
- 문서 버전 관리가 어렵다.

따라서 배포된 서버 기준으로 항상 최신 API 문서를 자동으로 공유하는 방법이 있으면 좋겠다고 생각했다.

가장 간단한 방법은 운영 서버에 Swagger UI를 공개하는 것이다.

그러나 운영 환경에서 Swagger를 외부에 공개하는 것은 보안 위험이 될 수 있다고 들어서 검토가 필요하다.

실무적인 관점에서 생각해볼 필요가 있다. 왜 API 명세가 외부에 노출되면 안되는지?

---

## Swagger를 외부에 공개할 때 보안 문제

- `Swagger는`
  - Dos 공격을 받을 수 있는 추가적인 진입점이 된다.
  - API 엔드포인트, request, response, data models에 대한 상세한 문서를 제공한다.
  - SQL 인젝션, XSS 공격을 받는다.
  - 인증되지 않은 접근으로 이어질 수 있다.

- 공개적으로 접근 가능한 API 문서 페이지는
  - 고객 데이터부터 결제 처리까지 모든 것을 처리한다.
  - 외부에서 접근할 수 없어야 하는 API가 존재한다.
  - API 조작을 통해 데이터 유출, 서비스 중단, 무단 거래로 이어질 수 있다.

협업을 위해서는 Swagger 문서를 자동으로 공유하는 방법이 필요하다. 하지만 운영 환경에서 Swagger UI를 공개하면 보안 위험이 존재한다.

## 해결 방법

Swagger 문서를 협업에 활용하면서도 운영 환경의 보안을 유지하는 방법은?

1. 기존처럼 운영 환경에서는 Swagger를 비활성화 한다.

`application-prod.yaml`

```yaml
springdoc:
  swagger-ui:
    enabled: false
  api-docs:
    enabled: false
```

2. Try-it 기능 비활성화

Swagger UI를 문서용으로만 사용하도록 제한한다.

- CORS 제한
- API 호출 차단

현재는 배포 서버를 통해서 API 명세 문서를 확인할 수 없기 때문에, 수동으로 공유하고 있기 때문에 여기까지 적용이 되었다.

지금 나에게 필요한 것은, 외부에서는 확인할 수 없고, 자동 생성된 API 명세 문서가 최신화되어 내부적으로만 항상 최신 문서를 볼 수 있도록 하는 것이다.

이를 위해서, 정적 HTML 배포를 선택한다.

### Cloudflare Pages + Access

워크플로우: GitHub Actions가 Swagger HTML을 빌드하여 Cloudflare Pages에 배포합니다.

보안 (Cloudflare Access): Cloudflare에서 제공하는 무료 Zero Trust 기능을 사용하여, 특정 **이메일(팀원들)**로 인증한 사람만 해당 페이지에 접속할 수 있도록 화이트리스트를 걸 수 있습니다.

장점: 개발 서버 없이도 기업 수준의 보안(SSO 인증 등)이 적용된 전용 API 문서 사이트를 가질 수 있습니다.

## 참고

- [Stack Overflow - Best practies for Swagger UI in production](https://stackoverflow.com/questions/62201695/best-practices-for-swagger-ui-in-production)
- [Medium - The Hidden Risk of Swagger UI](https://r0x5r.medium.com/the-hidden-risk-of-swagger-ui-a-real-world-case-of-unauthorized-access-790ea9bdb033)
