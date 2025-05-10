## **🤝개발 규칙**

**branch 규칙**

- branch 전략
    - feat : 기능 단위 개발을 위한 branch
    - main : feat 를 여기에 merge하면 자동 배포
- branch 네임은 다음과 같은 방식으로 작성한다 :
    - `feat(fe)/some-feature`
    - `fix(be)/some-error`

**commit 규칙**

- 영어로 작성한다.
- 형식: `<타입>: <변경 요약>`
    - 예시:
        - `feat`(새로운 기능),
        - `fix`(버그 수정),
        - `docs`(문서 변경),
        - `style`(포맷, 세미콜론 누락 등 코드 변경이 없는 경우),
        - `refactor`(코드 리팩토링, 성능 개선 등),
        - `test`(테스트 추가 또는 수정),
        - `chore`(빌드 테스크 업데이트, 패키지 매니저 설정 등)

**issue 규칙**

- 한글로 작성 (제목과 내용)
- 형식: `[<타입>]: <요약>` (타입의 경우 첫 글자만 대문자로)
    - 예시: [Feat]: 어떤 기능
- issue template을 사용하여 작성한다.
- github project와 연동한다.

**pull request 규칙**

- 기능 단위로 최대한 자주 올린다.
- 영어로 작성 (제목만 영어로), 내용은 한글로 기재
- 형식: `<타입>(<도메인>): <요약>`
    - 예시: feat(fe): some feature
- PR 내부에 `close`, `fix`, `resolve` 와 같은 키워드와 함께 이슈 번호를 작성.
- github project와 연동하지 않는다. (github project에는 issue만 들어가도록 한다.)

**merge 규칙**

- merge 종류
    - feature → main : squash merge