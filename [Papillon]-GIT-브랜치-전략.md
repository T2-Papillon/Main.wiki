<br>

# 1. GIT 브랜치 전략

* `main` : 운영환경에 배포될 수 있는 코드를 모아둔다.
* `develop` : 다음 버전 기능이 담긴 코드로, 기능을 운영환경에 업데이트 할 때 main으로 merge한다.
* `feature` : 새로운 기능을 개발하기 위한 브랜치로, develop 브랜치에서 생성하고, 기능 개발이 완료되면 develop으로 merge한다. 
> 기능별 팀원 브랜치 생성 ex) login_v0.1.0/dana
* `release` : 새로운 버전의 배포를 위한 브랜치로, develop 브랜치에서 생성하고, 배포 전 버전 이름 등 사소한 데이터 수정 및 버그를 수정하기 위해 사용된다. 배포 준비가 완료되면 main, develop에 둘 다 merge한다.
* `hotfix` : 운영환경에 빠르게 수정해야할 버그가 있을 때 main을 빠르게 변경하기 위해 사용한다. main 브랜치에서 생성하고 버그 수정이 끝나면 main, develop에 merge한다. 
<br>

### 📝 브랜치 작성법
1. 기능과 이름은 영어로 작성
2. 브랜치는 `push`하고 `pull requests` 생성한 뒤, `merge`하여 `dev`에 올리고 **브랜치 삭제**
> **[기능]_[버전]/[이름]**

_ex) login_v0.1.0/dana_

<br>

### 🔗 브랜치 버전 관리
v 0.0.0   >>  '주.부.패치' 형식
```
v 1.0.0: 배포 시점 (주 버전을 올려 버전업)
v 0.1.0: 기능 추가 또는 수정 시 (부 버전을 올려 버전업)
v 0.1.1: 오타 수정 등 간단한 변경 (패치 버전을 올려 버전업)
```
<br>
<br>

# 2. PR 작성법

PR 제목 : '어떤 작업이 이루어졌는지?'

PR 내용 :
```
## PR 유형
어떤 변경 사항이 있나요?

- [ ] 새로운 기능 추가
- [ ] 버그 수정
- [ ] CSS 등 사용자 UI 디자인 변경
- [ ] 코드에 영향을 주지 않는 변경사항(오타 수정, 탭 사이즈 변경, 변수명 변경)
- [ ] 코드 리팩토링
- [ ] 주석 추가 및 수정
- [ ] 문서 수정
- [ ] 테스트 추가, 테스트 리팩토링
- [ ] 빌드 부분 혹은 패키지 매니저 수정
- [ ] 파일 혹은 폴더명 수정
- [ ] 파일 혹은 폴더 삭제

## PR 설명
체크한 사항 설명 적는 공간
```

### 🔎 예시
PR 제목 : `entity_v0.1.0/dana`

PR 내용 :
![image](https://github.com/T2-Papillon/Main/assets/145534055/5478581b-06f9-408e-874a-95a65ebeb420)

<br>
<br>

# 3. GIT 브랜치 보호규칙
<img width="1227" alt="image" src="https://github.com/T2-Papillon/Main/assets/145534055/ea5f1846-4736-47d1-9ea1-bed92a6aee6c">

### ✅ main
* `Require a pull request before merging` : PR을 통해서만 코드 병합
* `Require status checks to pass before merging` : 테스트 코드를 통과한 코드만 병합

### ✅ develop
* `Require a pull request before merging - Require approvals(1)` : 1 명 이상의 승인이 있어야 병합 가능
* `Require status checks to pass before merging`
* `Require conversation resolution before merging` : PR 코드 리뷰를 통해 생성된 conversation이 모두 solve되어야 병합 가능
<br>

