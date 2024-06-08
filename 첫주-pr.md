저희팀원 둘다 저번 팀프로젝트(이슈트래커)에서 인프라 관련 학습과 경험을 주도적으로 해보지 못하여서 이번 프로젝트에서는 저희 둘 모두 ec2 인스턴스 생성,  깃헙액션 스크립트 작성, 도커 등에 대해 학습하고 경험해보며 진행하였습니다.


### 깃 브랜치 전략

- main : 순수하게 유지
- feat/XXX : 기능별 작업 브랜치
- dev-be : 각 기능별 브랜치를 합쳐서 배포하는 브랜치
	- ⚡️ 해당 브랜치에 push / pull request 가 발생하면  github-action을 통해 자동배포 되도록 설정

### 도커 컨테이너
현재 저희는
ec2 인스턴스 내에서 docker-compose.yaml 을 통해
SpringBoot, Mysql, Nginx 를 각각의 컨테이너에 띄워 사용하도록 했습니다.


## 깃헙 액션

### jobs
- build
	- dev-be브랜치에 반영된 내용으로 이미지를 빌드하여 springboot 컨테이너에 push 합니다. 
- deploy
	- ssh키를 통해 ec2에 접속하고 docker 컨테이너의 최신 상태를 반영합니다


<details>
  <summary>Click to expand</summary>
  
  ### Hidden Content

  This is the content that will be revealed when you click on the summary.
</details>