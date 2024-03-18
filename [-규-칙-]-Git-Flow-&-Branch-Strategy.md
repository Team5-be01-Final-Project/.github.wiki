# Git Flow
<img src="https://github.com/Team5-be01-Final-Project/Main/assets/150888333/870fe34b-4c32-4bc2-9d9a-69a07fd787c1" width="400">

0.x.x : 정식 배포 버전
0.0.x : 기능 추가 버전
0.0.0 : 에러 및 간단한 수정 사항

릴리즈 : Change.log 관리

```
버전명
- [ ] 기능1
- [ ] 기능2
```

<img src="https://github.com/Team5-be01-Final-Project/Main/assets/150888333/8147a8de-9d3a-434f-bc95-6080ca72240f" width="600">

#### Main 브랜치
- 릴리즈가 끝난 최종 상태의 브랜치

#### Release 브랜치 ( 2024-03-18 추가 )
- Develop에서 Feature의 코드를 합치고 에러가 없을 시 배포 후 QA를 위한 브랜치

#### Develop 브랜치
- 다음 배포(릴리즈)를 대비하여 개발한 코드를 모아두는 브랜치
- 개발 및 테스트가 완료되면, Main 브랜치로 merge

#### Feature 브랜치
- 기능 단위 개발 브랜치
- feature에서 개발 완료 후, develop 브랜치로 merge

---
# 브랜치 최종 규칙
0.0.0 / WBS NUMBER / 담당자이니셜

- 예시

![image](https://github.com/Team5-be01-Final-Project/.github/assets/149128094/b7c6dc48-6f86-41a5-b1de-a8fca555f7fa)

```bash

main 
-->
0.1.0/develop
---->
0.1.0/1.1/PMS 
0.1.0/1.2/AWY
0.1.0/1.3/LSH   0.1.1/1.3/LSH
0.1.0/1.4/JSM
-------->
0.2.0/develop   0.2.1/develop (bug fix)  0.2.2/develop (error fix)
-------->
0.2.0/2.1/PMS/AWY  0.2.1/2.1/PMS/AWY
0.2.0/2.2/LSH/JSM
-------->
0.3.0/develop
.
.
.
```

---

# 커밋 메세지 규칙
 태그(tag) + 제목(subject) " 으로 구성
 태그는 영어로, 첫 문자는 대문자로 작성
"[태그] 제목" 의 형태로 제목에 한글로 작업한 wbs의 타이틀이나 작업한 내용을 작성

### 태그 리스트
- Feat : 새로운 기능을 추가한 경우
- Fix : 버그나 에러를 고친 경우
- Docs : 기타 문서를 수정한 경우, 코드X (ex : README.MD, changelog.md, package.json)
- Test : 테스트 코드
- Chore : 빌드 업무 수정, 패키지 매니저 수정
- Design : CSS 등 사용자가 UI 디자인을 변경했을 때
- Rename : 파일명(or 폴더명) 을 수정한 경우
- Remove : 코드(파일) 의 삭제가 있을 때. "Clean", "Eliminate" 를 사용하기도 함
- Add : 코드나 테스트, 예제, 문서등의 추가 생성이 있는경우
- Move : 코드의 이동이 있는경우

```bash
예시문
$ git commit -a 

[Feat] 백엔드 초기화면(로그인) 개발    // [타입] 제목

로그인 API 개발                // 본문 내용
 
[Resolves] #123                // 꼬리말 => 이슈 123을 해결했으며,
[Ref] #456                                 이슈 456 를 참고했습니다.
```

```bash
$ git commit -m "[Feat] 백엔드 이상온도알림 코드 추가"
$ git commit -m "[Fix] 백엔드 이상온도알림 에러 수정"
``` 
