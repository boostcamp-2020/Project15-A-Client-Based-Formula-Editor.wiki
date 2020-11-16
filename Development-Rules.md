## 📌 개발 규칙

#### Git 커밋 메세지 스타일 가이드

 - `feat` : 새로운 기능 추가
 - `fix` : 버그 수정
 - `docs` : 문서의 수정
 - `style` : (코드의 수정 없이) 스타일(style)만 변경(들여쓰기 같은 포맷이나 세미콜론을 빼먹은 경우)
 - `refactor` : 코드를 리펙토링
 - `test` : Test 관련한 코드의 추가, 수정
 - `chore` : (코드의 수정 없이) 설정을 변경
 - `modify` : 코드 변경
 - `build` : 새로운 라이브러리 혹은 패키지 설치 

```
ex) feat: 제목 

- 상세 내용1
- 상세 내용2
```

#### Project 단위

- Week1, Week2, Week3, Week4, 
- Week5(리팩토링, 버그 수정, 데모 준비)

#### Milestone 단위

- Week1, Week2, Week3, Week4, 
- Week5(리팩토링, 버그 수정, 데모 준비)

#### Issue 단위

- issue 단위로 feature branch 생성 후 push, PR 진행
- PR merge 후 issue 닫기

#### PR 규칙
- `Assignees` 에 작성자 등록
- `Reviewers` 에 작성자를 제외한 팀원 등록
    - Web : zlrlo(지은), thdwlsgus0(진현), LeeSuKyeong(수경)
- `Label` 선택
- `Milestone` 선택
- `작업 내용` 작성 (commit 내용 바탕으로)
- 팀원들의 `리뷰` 진행
- Develop Branch 또는 Master Branch에 `Merge`
    - `develop` branch : 개발
    - `master` branch : 일주일에 한번 배포시 merge


#### Labels 전략

- 💩 Bad code : 리팩토링이 필요한 코드(굉장히 지저분한 코드)
- 🌸 Style : 스타일(style)만 변경
- 🏑 Fix : 버그 수정
- 🔨 Refactor : 코드 리팩토링
- 📥 Build : 새로운 라이브러리 혹은 패키지 설치
- 🔷 Feature : 기능 추가
- 📝 Documents : 문서 관리
- 🌴 Test : 테스트 코드 작성
- ❓ Question : 질문 사항
- 🔹 Chore : (코드의 수정 없이) 설정을 변경
- ☀️ Frontend : 프론트엔드 코드
- 🌔 Backend : 백엔드 코드
- ☔  Modify : 코드 변경

#### Branch 전략

- [우아한 형제들 기술 블로그](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)
- `master` :  제품으로 출시될 수 있는 브랜치
- `develop` : 다음 출시 버전을 개발하는 브랜치
- `feature` : 기능을 개발하는 브랜치
