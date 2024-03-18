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
.
.
.
0.2.4/3.3/PMS    
0.2.4/3.3/LSH
---->
0.2.5/3.4/AWY
0.2.5/3.4/JSM
---->
0.3.0/4.1.1/LSH
0.3.0/4.1.1/JSM
.
.
.
```

# 커밋 메세지 규칙
커밋 당시 날짜, 시간, 수정 파트 wbs 넘버, 담당자 이니셜 

```bash
$ git commit -m "03-18 PM 05:24 3.4 LSH"

``` 