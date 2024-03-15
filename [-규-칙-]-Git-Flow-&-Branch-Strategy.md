# Git Flow
<img src="https://github.com/Team5-be01-Final-Project/Main/assets/150888333/870fe34b-4c32-4bc2-9d9a-69a07fd787c1" width="400">

0.x.x : 정식 배포 버전
0.0.x : 기능 추가 버전
0.0.0 : 에러 및 간단한 수정 사항

릴리즈: Change.log 관리

```
버전명
- [ ] 기능1
- [ ] 기능2
```


<img src="https://github.com/Team5-be01-Final-Project/Main/assets/150888333/8147a8de-9d3a-434f-bc95-6080ca72240f" width="600">



Main 브랜치
- 배포가능한 상태의 코드가 있는 브랜치

Develop 브랜치
- 다음 배포(릴리즈)를 대비하여 개발한 코드를 모아두는 브랜치
- 개발 및 테스트가 완료되면, Main 브랜치로 merge

Feature 브랜치
- 기능 단위 개발 브랜치
- feature에서 개발 완료 후, develop 브랜치로 merge

- - - - -
# 브랜치 최종 규칙
0.1.0 / 산출물v버전 / 담당파트_담당자이니셜
```bash
$ git branch 0.1.0/WBS_v3/상품판매_lsh
```