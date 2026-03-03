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

<!-- images & url -->

[JAVA_CONVENTION]: https://naver.github.io/hackday-conventions-java
[edit-check]: images/edit-check.png
[edit-success]: images/edit-success.png
[git-newline-config]: images/git-newline-config.png
[git-newline-check]: images/git-newline-check.png
[git-newline-reference]: https://creampuffy.tistory.com/128
[REQUEST_PARAM]: https://www.geeksforgeeks.org/springboot/spring-mvc-requestparam-annotation/
