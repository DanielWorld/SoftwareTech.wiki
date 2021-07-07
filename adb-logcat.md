adb 로 logcat 불러올 때 패키지명

```
adb shell ps | grep 패키지명

>> 2번째 필드 값 ex. 17809

adb logcat --pid=패키지 PID
```

[참고](https://velog.io/@jungti1234/adb-logcat%EC%97%90%EC%84%9C-%ED%8A%B9%EC%A0%95-%EC%95%B1-%EB%A1%9C%EA%B7%B8%EB%A7%8C-%EB%B3%B4%EA%B8%B0)