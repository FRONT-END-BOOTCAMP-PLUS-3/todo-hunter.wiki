### 폴더 및 변수명
- 폴더명 : kebab-case
- 파일명
  - 컴포넌트 : PascalCase
  - 컴포넌트가 아닌 경우 : camelCase 예) util 폴더 내부 store authStore.ts
(예: Zustand 스토어 파일명 user-store.tsx)
- 변수명 : camelCase
- 상수명 : UPPER_CASE
- 컴포넌트, 함수명 : PascalCase

### 코드 작성 스타일
- 모든 페이지, 컴포넌트들은 화살표함수로 작성
- 이벤트 핸들러 : event명+Handler / `onclickHandler`
- 함수 선언 위치 : 상태(예:zustand로 가져오는 상태 데이터) > 핸들러 > useEffect 순서
- 가독성을 위해 주석과 코드들은 줄 들여쓰기와 공백을 적극 활용합니다.

### PR 규칙
- 상단의 컨벤션을 잘 맞췄는지 확인
- 아무 말 없는 승인만 하지 말기
- 최소 승인 2인, 승인 이후에 conflict 확인하기
- 핫픽스는 현장에 팀원이 동행하는 경우에만 승인 없이 진행
- 이미지 첨부