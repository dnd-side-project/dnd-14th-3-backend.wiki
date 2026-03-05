<a id="top"></a>

# ☕ Java 코딩 컨벤션

우리 프로젝트는 코드의 일관성과 유지보수성을 위해 Naver Campus Hackday Java Convention을 기반으로 합니다.

## 기본 원칙

- 표준 가이드: [캠퍼스 핵데이 Java 코딩 컨벤션][JAVA_CONVENTION]을 준수합니다.
- 자동화: 모든 개발자는 IDE 설정 대신 프로젝트 루트의 `.editorconfig` 설정을 통해 포맷팅을 통일합니다.

## 공통

- `editorconfig` 파일 추가
  - 해당 파일을 root에 추가하면, 별도 설정 없이도 IDE에서 해당 파일을 인식하여 포멧팅을 적용한다.
  - 코드 스타일 관리하는 표준 도구이다.

```# top-most EditorConfig file
root = true
[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true

[*.bat]
end_of_line = crlf

[*.java]
indent_style = tab
indent_size = 4
tab_width = 4
trim_trailing_whitespace = true
max_line_length = 120
```

- `.editorconfig`가 올바르게 적용되었는지 확인. 우측 하단에 `4 space` 버튼 클릭했을 때 아래와 같은 창이 뜨면 성공
  ![edit-config][edit-check]
- [자바 핵데이 컨벤션][JAVA_CONVENTION] 문서의 Appendix D: 편집기 설정 중 D.2.1.Formatter 적용 섹션에 있는 내용을 적용. 이렇게 나온다면 성공.
  ![edit-success][edit-success]
- [자바 핵데이 컨벤션][JAVA_CONVENTION] 문서의 Appendix D:편집기 설정 중 D.2.4. 파일을 저장할 때마다 포메터 자동 적용 섹션에 있는 내용을 적용.
  - 파일 마지막에 있는 newline을 지우고 저장 시 자동으로 다시 newline이 추가되면 성공.
  - ⚠️반드시 D.2.4 안내에 따라 적용해주세요.

### Window, Mac 특이사항

협업 시 다른 운영체제 사용 시 `new-line` 적용 관련해 git 설정이 필요하다.

- 아래와 같이 설정해 운영체제 차이에 따른 문제를 해결한다.

  ![git-newline-config][git-newline-config]
  ![git-newline-check][git-newline-check]

- 참고 :
  [git-newline-reference][git-newline-reference]

### 정적 팩토리 메소드 네이밍

- from : 인자가 한 개일 때
- of : 인자가 여러 개일 때

### RESTful API에서 연관관계 표현

- REST 리소스 간에는 연관 관계가 있을 수 있고, 이런 경우 다음과 같은 표현 방법으로 사용한다.

```http
/리소스명/리소스 ID/관계가 있는 다른 리소스명

ex)    GET : /users/{userid}/devices (일반적으로 소유 ‘has’의 관계를 표현할 때)
```

- 만약 관계명이 복잡하다면 이를 서브 리소스에 명시적으로 표현하는 방법이 있다. - 예를 들어 사용자가 '좋아하는' 디바이스 목록을 표현해야 할 경우 다음과 같은 형태로 사용한다.

```http
GET : /users/{userid}/likes/devices (관계명이 애매하거나 구체적 표현이 필요할 때)
```

- 참고 : [NHN-REST API 제대로 알고 사용하기](https://meetup.nhncloud.com/posts/92)

### Param naming

- Request Param naming은 `camel case` 로 통일한다.
- 참고 : [Spring MVC - @RequestParam Annotation][REQUEST_PARAM]

# Git 커밋 컨벤션

## 커밋 메시지 구조

메시지 구조는 크게 `제목`, `본문`, `꼬리말`로 나뉜다.

형식은 다음과 같다.

```text
[#Issue Number] <타입> [적용 범위(선택 사항)] : <설명>

[본문(선택 사항)]

[꼬리말(선택 사항)]
```

- 커밋 타이틀에는 연관된 Jira 넘버를 표시한다.
- 커밋 타입의 첫 글자는 소문자로 통일한다.
- 설명에는 다음을 따른다.
  - **명령문/간결한 현재형**으로: “추가”, “수정”, “삭제”, “변경”
  - 마침표를 찍지 않는다.
  - 최대 50 글자를 넘지 않는다.

## 커밋 타입

| Type             | 설명                                                            |
| ---------------- | --------------------------------------------------------------- |
| Feat             | 새로운 기능을 추가한 경우                                       |
| Fix              | 버그를 수정한 경우                                              |
| Design           | CSS 등 사용자 UI 디자인을 변경한 경우                           |
| !BREAKING CHANGE | 대규모 API 변경 등 하위 호환성이 깨지는 변경이 있는 경우        |
| !HOTFIX          | 긴급하게 치명적인 버그를 수정한 경우                            |
| Style            | 코드 포맷 변경, 세미콜론 누락 수정 등 로직 변경이 없는 경우     |
| Refactor         | 프로덕션 코드 리팩토링 (기능 변화 없음)                         |
| Comment          | 필요한 주석을 추가하거나 수정한 경우                            |
| Docs             | 문서를 수정한 경우                                              |
| Test             | 테스트 추가 또는 테스트 코드 리팩토링 (프로덕션 코드 변경 없음) |
| Chore            | 빌드 설정, 패키지 매니저 설정 등 프로덕션 코드 변경이 없는 작업 |
| Rename           | 파일 또는 폴더명을 수정하거나 이동만 수행한 경우                |
| Remove           | 파일 삭제만 수행한 경우                                         |

## 커밋 템플릿

일정한 커밋 메시지 형식을 위해서 템플릿을 통일한다.

```text
# 제목은 최대 50글자까지 아래에 작성: ex) [#34] Feat: Add Key mapping

# 본문은 아래에 작성

# 꼬릿말은 아래에 작성: ex) Github issue #23

# --- COMMIT END ---
#   <타입> 리스트
#   feat        : 기능 (새로운 기능)
#   fix         : 버그 (버그 수정)
#   refactor    : 리팩토링
#   design      : CSS 등 사용자 UI 디자인 변경
#   comment     : 필요한 주석 추가 및 변경
#   style       : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   docs        : 문서 수정 (문서 추가, 수정, 삭제, README)
#   test        : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   chore       : 기타 변경사항 (빌드 스크립트 수정, assets, 패키지 매니저 등)
#   init        : 초기 생성
#   rename      : 파일 혹은 폴더명을 수정하거나 옮기는 작업만 한 경우
#   remove      : 파일을 삭제하는 작업만 수행한 경우
# ------------------
#   제목 첫 글자를 대문자로
#   제목은 명령문으로
#   제목 끝에 마침표(.) 금지
#   제목과 본문을 한 줄 띄워 분리하기
#   본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
#   본문에 여러줄의 메시지를 작성할 땐 "-"로 구분
# ------------------
#   <꼬리말>
#   필수가 아닌 optioanl
#   Fixes        :이슈 수정중 (아직 해결되지 않은 경우)
#   Resolves     : 이슈 해결했을 때 사용
#   Ref          : 참고할 이슈가 있을 때 사용
#   Related to   : 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
#   ex) Fixes: #47 Related to: #32, #21
```

**사용 방법**

1. 원하는 경로에 `gitmessage.txt` 파일을 생성한다.
2. git config에 해당 파일을 설정해준다.
   - `$ git config --global commit.template C:\.gitmessage.txt`
3. `$ git commit` 으로 템플릿 내용이 잘 나오는지 확인한다.

### 참고

- [GIT_CONVENTION][GIT_CONVENTION]
- [GIT_COMMIIT_CONVENTION][GIT_COMMIIT_CONVENTION]

<!-- images & url -->

[JAVA_CONVENTION]: https://naver.github.io/hackday-conventions-java
[edit-check]: images/edit-check.png
[edit-success]: images/edit-success.png
[git-newline-config]: images/git-newline-config.png
[git-newline-check]: images/git-newline-check.png
[git-newline-reference]: https://creampuffy.tistory.com/128
[REQUEST_PARAM]: https://www.geeksforgeeks.org/springboot/spring-mvc-requestparam-annotation/
[GIT_CONVENTION]: https://www.conventionalcommits.org/ko/v1.0.0-beta.4/
[GIT_COMMIIT_CONVENTION]: https://kdjun97.github.io/git-github/commit-convention/
