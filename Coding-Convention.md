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

<!-- images -->

[JAVA_CONVENTION]: https://naver.github.io/hackday-conventions-java
[edit-check]: images/edit-check.png
[edit-success]: images/edit-success.png
