# nGrinder Docker Tool

- 참고내용
- https://velog.io/@iknow/silicon-MacBook-%EC%97%90%EC%84%9C-nGrinder%EB%A5%BC-docker%EC%97%90-%EC%98%AC%EB%A0%A4%EB%B3%B4%EC%9E%90

## 사전 준비작업
1. Docker 설치
```
$ brew install docker
```
2. Docker가 켜져있는 상태

## nGrinder Docker Tool 환경세팅

1. 해당 프로젝트 git clone
2. `{프로젝트 루트경로}/ngrinder-controller` 폴더 내부에 war 파일을 다운받아서 넣어야 한다. war 파일은 [ngrinder github](https://github.com/naver/ngrinder/releases)에서 받을 수 있다. ngrinder-controller-[버전정보].war 파일을 다운받으면 된다. 다운받은 다음 ngrinder-controller 폴더에 넣는다.
3. 터미널을 열고 ngrinder-controller로 이동 후 `docker-compose up -d`를 한다. 그럼 docker GUI에서 ngrinder-controller 컨테이너가 실행된 것을 확인할 수 있다. 아래 명령어를 입력하면 ngrinder-controller가 실행된 것을 확인할 수 있다.
```
$ docker ps

CONTAINER ID   IMAGE                                COMMAND                  CREATED          STATUS          PORTS                                                                                    NAMES
b5b18346776c   ngrinderformac-ngrinder-controller   "java -jar /app.war"     2 weeks ago      Up 57 minutes   0.0.0.0:8080->8080/tcp, 0.0.0.0:12000-12009->12000-12009/tcp, 0.0.0.0:16001->16001/tcp   ngrinder-controller-arm
```
4. ngrinder-controller를 보면 8080 포트가 열려있다. 웹브라우저를 켜고 http://localhost:8080을 입력한다. id: admin, pw: admin 이다.
5. 상단 메뉴에 보면 admin 메뉴가 있고 클릭후 Download Agent를 클릭한다
6. 압축된 내용을 해제하고 내부에 있는 내용을 `{프로젝트 루트경로}/ngrinder-agent/agent` 폴더에 내용을 넣는다. 
7. 터미널에서 `{프로젝트 루트경로}/ngrinder-agent` 으로 이동 후 ngrinder-agent 이미지를 생성한다.
```
# ngrinder-agent 이미지 생성
$ docker build . -t ngrinder-agent
```
8. 터미널에서 해당 프로젝트의 루트경로에서 아래와 같이 명령을 입력하면 Agent 컨테이너가 생성과 동시에 ngrinder-controller에 연결이 된다.
```
# ngrinder-agent 컨테이너 생성
$ docker run -d --name ngrinder-agent-arm-1 \
  --network ngrinderformac_ngrinder \
  ngrinder-agent
```

## 관리자 화면 접속
[관리자](http://localhost:8080)

# Docker agent 수동실행 및 Controller 연결
## Docker 이미지 만들기
### Docker controller 이미지 생성
```
$ docker build . -t ngrinder-controller
```
### Docker agent 이미지 생성
```
$ docker build . -t ngrinder-agent
```

## Docker network 확인
```
$ docker network ls

----------
NETWORK ID     NAME                      DRIVER    SCOPE
5b669e7f3224   bridge                    bridge    local
f1410778bd24   docker_default            bridge    local
9607ecdedb55   host                      host      local
607376b4d9d1   ngrinderformac_ngrinder   bridge    local
c08759f7442a   none                      null      local

----------
```