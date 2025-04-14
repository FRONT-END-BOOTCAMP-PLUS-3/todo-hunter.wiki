### 브랜치명 
****prefix/#이슈번호-기능 이름**** ``예) feat/#10-login``

 prefix | 형식 
-- | --
기능 개발 | feat/#{이슈번호}-{기능 내용}
성능 개선 | perf/#{이슈번호}-{기능 내용}
버그 수정 | bugfix/#{이슈번호}-{버그 내용}
리팩토링 | refactor/#{이슈번호}-{개선_내용}
릴리스 준비 | release/#{이슈번호}-{버전}
핫픽스 | hotfix/#{이슈번호}{버그_내용}
<br/>

### 브랜치 전략
- Git-flow 전략을 기반으로 `main`, `develop` 브랜치와 `feat` 보조 브랜치 사용
- `main`, `dev`, `feat` 브랜치로 나누어 개발
    - `main` 브랜치는 배포 단계에서만 사용하는 브랜치입니다.
    - `dev` 브랜치는 개발 단계에서 git-flow의 main 역할을 하는 브랜치입니다.
    - `feat` 브랜치는 기능 단위로 독립적인 개발 환경을 위하여 사용하고 merge 후 각 브랜치를 삭제합니다.
<br/>

### 커밋 메세지 양식 

****prefix/#이슈번호 Commit message (한글)****

prefix | 의미
-- | --
add | 파일 추가
feat | 새로운 기능 추가
fix | 버그 수정
perf | 성능 개선
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
refactor | 코드 리팩토링
test | 테스트 코드, 리팩토링 테스트 코드 추가
chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design | CSS 등 사용자 UI 디자인 변경
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING_CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우

