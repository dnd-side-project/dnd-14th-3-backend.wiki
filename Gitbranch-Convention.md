<a id="top"></a>

# 깃 브랜치 전략

## 🚀 Branch Strategy: GitHub Flow

> [!NOTE]
> ***GitHub Flow***는 GitHub에서 제안한 단순하고 유연한 브랜치 전략으로, 지속적인 배포와 협업에 중점을 둔다. `main` 브랜치를 중심으로 기능별 브랜치를 생성하여 작업하며, 모든 변경 사항은 Pull Request를 통해 코드 리뷰와 논의를 거쳐 `main`에 병합된다.

참고 : [대표적인 브랜치 전략][BRANCH_STRATEGY]

<br/>

## GitHub Flow를 선택한 이유

우리 팀은 빠른 개발과 협업 효율을 위해 복잡한 Git Flow 대신 GitHub Flow를 사용합니다.

- **단순한 구조**
  - 브랜치 구조가 단순하여 학습 비용이 낮고 운영이 쉽습니다.
- **빠른 개발 사이클**
  - 기능 개발 → PR → 리뷰 → 병합 → 배포 과정이 빠르게 반복됩니다.
- **CI/CD 친화적 구조**
  - `main` 브랜치를 항상 배포 가능한 상태로 유지하여 자동화된 테스트 및 배포에 적합합니다.
- **코드 리뷰 중심 협업**
  - Pull Request 기반 리뷰를 통해 코드 품질을 유지합니다.

<br/>

## 핵심 원칙

우리 팀은 빠른 개발 속도와 코드 품질의 균형을 위해 **GitHub Flow** 전략을 채택합니다. 모든 팀원은 아래 규칙을 숙지하고 준수해야 합니다.

1. `main` 브랜치
   - 항상 배포 가능한 상태를 유지합니다.
   - 모든 커밋은 언제 프로덕션에 배포되어도 문제가 없어야 합니다.
   - 새로운 기능 브랜치를 생성하는 기준점이며, `main`에서 생성된 브랜치는 항상 최신 상태의 코드를 보장받아야 합니다.
   - 직접적인 Push는 절대 금지합니다.

2. 기능 브랜치 (Topic Branch)
   - 새로운 기능 개발이나 버그 수정을 시작할 때 `main`에서 분기합니다.
   - 명확한 브랜치 네이밍을 사용합니다.

3. Pull Request
   - `main`으로 병합하기 전 반드시 거처야 하는 필수 과정입니다.
   - 자동화된 CI 빌드 및 테스트 통과해야 머지 가능합니다.
   - 기능 개발 중 언제든 상관없이 PR을 개설할 수 있습니다.
   - 코드의 변경이 없더라도 스크린샷, 아이디어를 공유하고 싶을 때에도 개설합니다.
   - Draft PR 작업 중이던 브랜치를 빠르게 올려 소통할 수 있습니다.

<br/>

## Workflow

GitHub Flow는 다음의 6단계 원칙을 따릅니다.

1. **브랜치 생성**

`main → feature branch`

예시

```
git checkout main
git pull origin main
git checkout -b feat/login
```

2. **기능 개발 및 커밋**

작업 단위별로 의미 있는 커밋을 작성합니다.

```
feat: 로그인 API 구현
fix: 카카오 OAuth redirect 오류 수정
```

3. **Pull Request 생성**

작업 진행 중이거나 완료되면 PR을 생성합니다.

- Draft PR로 진행 상황 공유 가능
- 코드 리뷰 요청

4. **코드 리뷰 및 수정**

- 팀원들이 코드 리뷰 진행
- 필요 시 추가 커밋 반영

5. **테스트 및 병합**

- CI 테스트 통과
- 리뷰 승인 후 main 브랜치로 병합

6. **배포**

main 브랜치에 병합된 코드는 즉시 배포 대상이 됩니다.

## 브랜치 네이밍 규칙

코드의 가독성과 팀 협업 효율을 높이기 위해, PR 제목은 다음 형식을 권장합니다.

```
Type/Description
Type/Issue-Number
Type/<Issue-Number>-<Description>
```

<br/>

## 참고

- [Git 브랜치 전략(feat. Git Flow, Github Flow)][GIT_BRANCH_STRATEGY]
- [사례로 이해하는 GitHub Flow][GIT_BRANCH_EXAMPLE]
<!-- link -->

[BRANCH_STRATEGY]: https://wikidocs.net/277135
[GIT_BRANCH_STRATEGY]: https://hudi.blog/git-branch-strategy
[GIT_BRANCH_EXAMPLE]: https://www.heropy.dev/p/6hdJi6
