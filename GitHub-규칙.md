# 커밋 메세지 규칙

- Type: Message - 콜론을 이용해 타입과 메세지를 분리해서 작성한다.

Type|설명
-- | --
Feat|새로운 기능 추가
Fix|[수정한 파일] - [수정 내용]
Refactor|코드 리팩토링에 대한 커밋
Design|CSS 등 사용자 디자인 변경
Comment|필요한 주석 추가 및 변경
Style|코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
Test|테스트(테스트 코드 추가, 수정, 삭제, 비즈니스 로직에 변경이 없는 경우)
Chore|위에 걸리지 않는 기타 변경사항(빌드 스크립트 수정, assets image, 패키지 매니저 등)
Init|프로젝트 초기 생성
Rename|파일 혹은 폴더명 수정하거나 옮기는 경우
Remove|파일을 삭제하는 작업만 수행하는 경우

# 이슈 템플릿

### 개요

### 할 일
- [ ] todo
- [ ] todo

### 참고 사항

# PR 템플릿

### 개요

### 작업 사항

### 관련 이슈

# 브랜치 컨벤션
- develop 브랜치가 default
- 이슈 label => 깃 커밋 컨벤션 대로 Feat, Fix, Text 등등

### 브랜치 이름
- {label}/#{issue-number}-{label-name}
- ex) feat/#2-schedule-results : 일정 및 결과