저희팀원 둘다 저번 팀프로젝트(이슈트래커)에서 인프라 관련 학습과 경험을 주도적으로 해보지 못하여서 이번 프로젝트에서는 저희 둘 모두 ec2 인스턴스 생성부터  깃헙액션 스크립트 작성, 도커 등에 대해 학습하고 경험해보며 진행하였습니다.

<br></br>

## 깃 브랜치 전략

- main : 순수하게 유지
- feat/XXX : 기능별 작업 브랜치
- dev-be : 각 기능별 브랜치를 합쳐서 배포하는 브랜치
	- ⚡️ 해당 브랜치에 push / pull request 가 발생하면  github-action을 통해 자동배포 되도록 설정

<br></br>

## 도커 컨테이너
현재 저희는
ec2 인스턴스 내에서 docker-compose.yaml 을 통해 SpringBoot, Mysql, Nginx 를 각각의 컨테이너에 띄워 사용하도록 했습니다.  
현재는 80포트를 열어두었고, 추후에 443 포트로 접근 가능하도록 할 계획입니다.  
컨테이너에 띄운 MySql도 개발 과정에서만 사용하고 RDS로 바꾸려고 합니다.


<details>
<summary>docker-compose.yml</summary>

```
version: '3.8'

services:
  springboot:
    container_name: backend-container
    image: keon77/airdnb:latest
    restart: always
    volumes:
      - ./application.yml:/config/application.yml
    command: [ "--spring.config.location=/config/application.yml", "--spring.profiles.active=server" ]
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/air_dnb
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=1234
      - SPRING_PROFILES_ACTIVE=server
    depends_on:
      - db

  db:
    container_name: mysql
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: 1234
      MYSQL_DATABASE: air_dnb
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql

  nginx:
    container_name: nginx
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - springboot

volumes:
  db_data:
```

</details>

<details>
<summary>nginx.conf</summary>

```
events {
    worker_connections 1024;
}

http {
    server {
        listen 80;
        server_name 43.202.52.42;

        location / {
            proxy_pass http://backend-container:8080/;  # Docker Compose 서비스 이름 사용
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

</details>

<br></br>

## 깃헙 액션

### jobs
- build
	- dev-be브랜치에 반영된 내용으로 이미지를 빌드하여 springboot 컨테이너에 push 합니다. 
- deploy
	- ssh키를 통해 ec2에 접속하고 docker 컨테이너의 최신 상태를 반영합니다

<details>
<summary>dev.yml</summary>

```name: CI

on:
  push:
    branches: [ "dev-be" ]
  pull_request:
    branches: [ "dev-be" ]

permissions:
  contents: read  # 이 설정은 워크플로우가 리포지토리의 콘텐츠를 읽을 수 있도록 허용합니다.


jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2

    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: "corretto"
     
    - name: Build with Gradle
      run: |
            chmod +x ./airdnb/gradlew
            cd ./airdnb
            ./gradlew clean build -x test
    - name: Docker build & push to docker repo
      run: |
            echo ${{ secrets.CORI_DOCKER_TOKEN }} | docker login -u ${{ secrets.CORI_DOCKER_USERNAME }} --password-stdin
            cd ./airdnb
            docker build -f ./Dockerfile -t ${{ secrets.CORI_DOCKER_REPO }} .
            docker push ${{ secrets.CORI_DOCKER_REPO }}

  deploy:
    runs-on: ubuntu-latest
    needs: build

    steps:
    - name: Deploy to server
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.EC2_HOST }}
        username: ubuntu
        key: ${{ secrets.CORI_PRIVATE_KEY }}
        script: |
          sudo docker rm -f $(sudo docker ps -qa)
          sudo docker pull ${{ secrets.CORI_DOCKER_REPO }}
          sudo docker-compose up -d
          sudo docker image prune -f
```
</details>


<br></br>

## DB 다이어그램
[숙소 예약 서비스 DB 다이어그램](https://dbdiagram.io/d/숙소-예약-서비스-66630ddf9713410b05077562)
![image](https://github.com/codesquad-masters2024-airdnb-team02/be-airdnb/assets/110909423/d7139643-2b33-4929-a85a-d233810e153b)

<br></br>

## 질문사항
1. 프로젝트 요구사항에 가능하면 BDD로 하라고 나와있는데, BDD 방식으로 프로젝트 진행하는 경험이 도움이 될지 궁금합니다!!
2. 프로젝트 패키지 구조를 어떤 식으로 하시는지 궁금합니다! 예를 들어 User 패키지에 서비스, 컨트롤러, 레포지토리를 묶어두는지, 아니면 Service, Controller, Repository 계층 별로 패키지 구조를 나누시나요?