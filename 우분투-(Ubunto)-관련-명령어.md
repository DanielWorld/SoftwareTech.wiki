- OS 확인
```shell
cat /etc/issue
```

- CPU 아키텍처 확인
```shell
lscpu
```

- NVIDIA 그래픽카드 확인
```shell
nvidia-smi --query | fgrep 'Product Name'
```

- CUDA 버전 확인법
```shell
nvcc --version
```