1. ssh 원격 접속
- ssh `username@{ip_address}` 

2. docker 및 nvidia 관련 drive 설치 (이미 설치되어 있으면 x)

3. docker 가 잘 동작하는 지 확인
```
$ docker run --help
```

4. DockerFile 을 이용해서 image 빌드하기
```
$ git clone --recursive https://github.com/microsoft/onnxruntime
$ cd onnxruntime
$ git checkout rel-1.13.0

# ~/onnxruntime/dockerfiles/README.md 를 보고 이하 명령어들 실행
$ git submodule update --init
$ cd dockerfiles
$ docker build -t onnxruntime-cuda -f Dockerfile.cuda ..
$ docker run --gpus all -it --name onnx_int8_gpu onnxruntime-cuda
or
nvidia-docker run -it --name onnx_int8_gpu onnxruntime-cuda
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

7. nvidia 그래픽 정보 확인
```
$ nvidia-smi
```

7. docker container 생성 & 실행
```
$ docker run --gpus all -it --name onnx_int8_gpu mcr.microsoft.com/azureml/onnxruntime:latest-cuda
```
<img width="874" alt="스크린샷 2023-09-06 오후 3 13 19" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/9bf500ce-8e63-4b0e-bb7d-9c8d6364d1c0">


8. 이전에 생성한 docker container 사용할 시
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

10. ssh 파일 전송
<img width="595" alt="스크린샷 2023-09-06 오후 3 10 04" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/571c1356-ca28-4687-ae3c-0ad11114e57a">

11. docker 파일 전송
<img width="742" alt="스크린샷 2023-09-06 오후 3 10 51" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/be62cd11-635c-4b0b-aa24-7597efb1d316">


# 참고자료
- https://fliedcat.tistory.com/111