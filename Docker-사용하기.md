1. ssh 원격 접속
- ssh `username@{ip_address}` 

2. docker 및 nvidia 관련 drive 설치 (이미 설치되어 있으면 x)

3. docker 가 잘 동작하는 지 확인
```
$ docker run --help
```

4. docker hub 에서 onnxruntime-cuda 확인
: https://hub.docker.com/_/microsoft-azureml-onnxruntimefamily/
```
$ docker pull mcr.microsoft.com/azureml/onnxruntime:latest-cuda
```

5. 다운받은 image 확인
```
docker images 
```
<img width="737" alt="스크린샷 2023-09-05 오후 6 38 53" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/8272d930-73f5-4df2-85fe-d07a59abfdc3">

5-1. 현재 동작중인 docker 확인
```
docker ps -a
```

6. 기타 명령어
<img width="544" alt="스크린샷 2023-09-05 오후 6 39 17" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/09b93e3b-8632-4589-82d0-8b99a0ee3c60">

7. docker container 생성 & 실행
```
docker run -it --name onnx_int8_gpu mcr.microsoft.com/azureml/onnxruntime:latest-cuda
```


<img width="1071" alt="스크린샷 2023-09-05 오후 6 40 09" src="https://github.com/DanielWorld/SoftwareTech/assets/9348174/8599861e-f505-4379-9eb1-82bd52a64ede">


# 참고자료
- https://fliedcat.tistory.com/111