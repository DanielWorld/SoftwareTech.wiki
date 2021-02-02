adb 로 logcat 불러올 때 패키지명

```
adb logcat --pid=`adb shell pidof -s com.danielworld.android`
```