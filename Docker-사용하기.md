1. ssh 원격 접속
- ssh `username@{ip_address}` 

2. docker 및 nvidia 관련 drive 설치 (이미 설치되어 있으면 x)

3. docker 가 잘 동작하는 지 확인
```
$ docker run --help
```

4. docker image 다운받기 (Ubuntu 22.04.2 LTS CUDA Version: 12.2)
```
$ docker pull nvidia/cuda:12.2.0-base-ubuntu22.04
```

5. 아니면 docker file 직접 생성한 후 build
: [DockerFile 문법 설명](https://watch-n-learn.tistory.com/37#:~:text=Dockerfile%EC%9D%80%20%ED%85%8D%EC%8A%A4%ED%8A%B8%20%ED%98%95%EC%8B%9D%EC%9D%B4%EB%A9%B0,%EC%96%B4%EB%96%A4%20%EC%97%90%EB%94%94%ED%84%B0%EB%8F%84%20%EC%83%81%EA%B4%80%EC%97%86%EB%8B%A4.)
```
$ docker build -t nvidia/cuda:12.2.0-base-ubuntu22.04 -f Dockerfile.cuda.dockerfile .
```
<details>
<summary>Docker file 예시</summary>

```
FROM nvidia/cuda:11.8.0-cudnn8-devel-ubuntu20.04

# apt 업데이트
RUN apt update -y && apt upgrade -y && apt-get update -y

# python 설치
RUN apt install -y python3.8 && update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.8 1 && apt install -y python3-pip

# git 설치 && vim 설치
RUN apt install -y git && apt install -y vim

# onnxruntime 설치
RUN pip install onnxruntime-gpu==1.15.1
```

</details>

<br>
5-1. 백그라운드에서 실행방법

```
1) docker build 실행 후, `ctrl + z` 실행 <br>
2) `bg` 입력후 Enter <br><br><br>
```


5. docker image 확인
```
$ docker images 
```
<img width="737" alt="스크린샷 2023-09-05 오후 6 38 53" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/8272d930-73f5-4df2-85fe-d07a59abfdc3">
<img width="544" alt="스크린샷 2023-09-06 오후 3 41 36" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/39c5e093-274b-427b-9320-0231e5187d3d">


6. 현재 동작 중 & 동작했던 docker 확인
```
$ docker ps -a
```
7. docker container 생성 및 실행
```
$ docker run --gpus all --name onnx_int8_gpu -it nvidia/cuda:12.2.0-base-ubuntu22.04

$ docker run --gpus all -it --rm -w /llama.cpp -v {source directory}:/llama.cpp {docker_image_name}

```

7. 이전에 생성한 docker container 사용할 시
```
$ docker stop onnx_int8_gpu
$ docker start onnx_int8_gpu
$ docker ps -a
$ docker exec -it onnx_int8_gpu bash   # bash 의 경우 COMMAND 값
```

9. docker container 삭제
```
$ docker rm onnx_int8_gpu
```

10. Docker container 로 image 만들기
- https://yoo11052.tistory.com/144

11. Docker image commit 하기
- https://tttsss77.tistory.com/230

12. ssh 파일 전송
<img width="595" alt="스크린샷 2023-09-06 오후 3 10 04" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/571c1356-ca28-4687-ae3c-0ad11114e57a">

13. docker 파일 전송
<img width="742" alt="스크린샷 2023-09-06 오후 3 10 51" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/be62cd11-635c-4b0b-aa24-7597efb1d316">

14. ssh 파일 다운로드
```
$ scp 사용자명@서버주소:서버 file 경로  로컬저장경로
$ scp -r 사용자명@서버주소:서버 directory 경로  로컬저장경로
$ scp -P 포트넘버 -o 추가옵션 사용자명@서버주소:서버 directory 경로  로컬저장경로 

```

# 참고자료
- https://fliedcat.tistory.com/111