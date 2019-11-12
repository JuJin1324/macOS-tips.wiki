### docker에서 우분투 볼륨으로 사용할 디렉토리 생성
* 예시 디렉터리 : `/Users/jujin/Documents/dev/docker_volume`
```bash
$ cd ~/Documents/dev
$ mkdir docker_volume
```

### Dockerfile 파일 만들기
```bash
# 해당 디렉터리로 이동
$ cd ~/Documents/dev/docker_volume

# 파일 만들기
$ vi Dockerfile
```
* Dockerfile의 내용
```text
FROM ubuntu:16.04
RUN apt-get -qq update \
	&& apt-get -qq install -y g++ cmake \
	&& apt-get clean

EXPOSE 8000
VOLUME ["/Users/jujin/Documents/dev/docker_volume"] 
```

### 이미지 만들기 
* Dockerfile이 있는 디렉터리에서 실행
```bash
# docker build -t [원하는 이미지 이름]
예시) 난 arm-linux-gcc 사용을 위해서 우분투를 이용했다.
$ docker build -t arm-builder
```

### 컨테이너 실행
`$ docker run -it -p 4322:22 -v /Users/jujin/Documents/dev/docker_volume arm-builder`

### 컨테이너 내부 기본 애플리케이션 설치
```bash
$ apt-get udpate
$ apt-get install vim
$ apt-get install openssh-server
$ apt-get install net-tools
```

* 참고사이트 : [링크](https://www.slideshare.net/iFunFactory/docker-linux-linux-66590915)