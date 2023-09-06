https://www.itsupportwale.com/blog/how-to-upgrade-to-python-3-8-on-ubuntu-18-04-lts/


참고
```
update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.8 1
```

에러 발생시
```
ls -al /usr/bin/python3.8 존재하는 지 확인. 또한 priority 를 지정해 줘야 함 (위 command 에서는 1)
```