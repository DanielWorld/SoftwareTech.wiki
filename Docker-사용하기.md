1. ssh 원격 접속
- ssh `{ip_address}@username` 

2. docker 및 nvidia 관련 drive 설치 (이미 설치되어 있으면 x)

3. docker 가 잘 동작하는 지 확인
```
docker -run --help
```

4. 필요한 image 를 docker hub 에서 가져오기 
예시) onnxruntime cuda 가져오기
```
docker pull mcr.microsoft.com/azureml/onnxruntime:latest-cuda
```

5. docker container 실행
