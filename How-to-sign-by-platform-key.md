- https://m.blog.naver.com/PostView.nhn?blogId=kymappeal&logNo=221169638938&proxyReferer=https:%2F%2Fwww.google.com%2F
- https://source.android.google.cn/devices/tech/ota/sign_builds?hl=ko
- https://codechacha.com/ko/android-sign-app-with-platform-key/


간략설명

# Platform Signed Key 만들기
platform signing key를 만들기 위해서는 임의의 폴더(temp)를 만들고
platform.pk8 그리고 platform.x509.pem 복사한다.
 - AOSP소스루트\build\target\product\security\platform.pk8 
 - AOSP소스루트\build\target\product\security\platform.x509.pem

(21.01.28 : [현재 AOSP build 소스루트](https://android.googlesource.com/platform/build/))

임의의 폴더로 이동 후 아래 명령을 순서대로 실행하면 배포용
platform.jks을 얻을 수 있다.

키 설정정보 (예시) -> 다른 값으로 적용가능
```java
key store password: android
key alias: platform
key password: android
```

- PK8 유형의 키 파일을 PEM 유형 키로 변환
- 키와 인증서를 포함하는 PKCS#12 포맷의 저장소 생성
- PKCS312 포맷 저장소 파일을 자바 키 저장소 포맷으로 변환

```java
$ openssl pkcs8 -inform DER -nocrypt -in platform.pk8 -out platform.pem
$ openssl pkcs12 -export -in platform.x509.pem -inkey platform.pem -out platform.p12 -password pass:android -name platform
$ keytool -importkeystore -deststorepass android -destkeystore platform.jks -srcstoretype PKCS12 -srcstorepass android -srckeystore platform.p12
```