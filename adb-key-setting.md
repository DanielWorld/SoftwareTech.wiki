1. 특정 디바이스의 경우 (팝업 안뜨는 기기) 고유 adb key (파일)가 있어야. adb shell 접근이 가능하다. 안그러면 unauthorized 가 뜸
2. 해당 adb key 파일을 Users/user/.android 디렉토리에 이동 (Users/user 의 경우 OS 환경 및 설정에 따라서 달라질 수 있다.)
3. command line tool 로 아래 명령어 실행 (adbkey_xxxxxxx 의 경우 고유 adb key 파일이름)
```
export ADB_VENDOR_KEYS=~/.android/adbkey_xxxxxxx
```
4. 
```
$adb kill-server
```
5. adb 실행