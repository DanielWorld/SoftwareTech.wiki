1. ssh 원격 접속
- ssh `{ip_address}@username` 

2. docker 및 nvidia 관련 drive 설치 (이미 설치되어 있으면 x)

3. docker 가 잘 동작하는 지 확인
```
docker -run --help
```

4. onnxruntime 에서 dockerfile 을 통해서 빌드 및 컨테이너 생성
: https://github.com/microsoft/onnxruntime/tree/main/dockerfiles#cudad
