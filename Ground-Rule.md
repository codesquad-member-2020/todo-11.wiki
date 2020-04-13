# Ground Rule

## 문서 담당
- API 문서 관리 : Dan
- 이슈 정리 : jinie 
- README : Sally
- Scrum, Wiki : 미슈

## Scrum 시간, 공동 작업 시간

매일 12시 이전 미슈가 날짜를 기재한 Issue 작성
각자 코멘트로 내용 작성
코멘트가 4개 달리면 샐리가 wiki 로 이동후 close

매일 12-16시는 공동 작업시간 (오프라인, 또는 즉답 가능한 상태로 컴퓨터 앞에 있어야됨)

- Scrum 항목
어제 한일
오늘 계획
본인 컨디션
공유되어야 할 이슈

## git branch rule

* `master`: 배포용 브랜치
* `dev`: 개발 브랜치
    * 작업 브랜치
        ```
        fe/feature/login 
        be/feature/login 
        ios/feature/login 
        ios/feature/add-card
        ```

* 이슈 단위로 개발한다.

* 작업을 완료할 때: 작업하던 브랜치에서 개발 브랜치(dev)로 Pull Request를 생성한다.
* 반드시 마스터를 리뷰어로 선정한다, 리뷰받는다.
 머지를 완료했으면 기능(feature)브랜치는 github과 local git에 모두 삭제한다.

## Commit Guide
```
[FE] Feat: 새로운 기능 추가시 사용
[FE] Refactor: 전면 수정이 있을 때 사용
[FE] Setup: 환경 설정
```


## 프로젝트는 써야 될까?
마일스톤으로 대체
```
[FE] Week1
[FE] Week2
```
## 이슈 관리는 어떻게 할 것인가?
이슈 관리와 산출물 (보여주기 위한) 엑셀은 따로 관리

### 이슈 작성 규칙
- 기능 구현
```
[FE] 기능 구현

회원가입 기능 구현
- [ ] 회원가입 페이지의 HTML 작업
- [ ] 회원가입 페이지의 CSS 작업
- [ ] 회원가입 페이지의 JS 작업
```

- 의견 제시
```
[WIKI] 커밋 메세지 가이드 추가를 요청합니다

커밋 메세지 가이드가 없어서 많이 불편합니다.
- HEADER의 경우 feat,refactor 기능 외에 bug, hotfix 등 다른것도 
추가했으면 좋겠어요.
- 기타 등등 하고 싶은 말들 
- 요구사항을 자세히 적어주시면 좋을 것 같습니다.
```

## 폴더 구성
FE 폴더, iOS 폴더로 프로젝트를 구성한다.


## 요구사항 분석 스프레드시트를 작성할 것인가?
스프레드시트를 기반으로 각각의 이슈 작성

## 이슈에 label과 milestone을 사용할 것인가?

Label

BE, FE , iOS

## 배포 관리
- web 배포. 해본적이 없습니다.
    - 공부해서 공유하겠습니다.
- Rest API 배포 수요일