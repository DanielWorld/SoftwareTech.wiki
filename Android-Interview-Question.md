| 목차 |
| --- |
| [Design Pattern](https://github.com/DanielWorld/SoftwareTech/wiki/Android-Interview-Question#design-pattern) |
| [Thread](https://github.com/DanielWorld/SoftwareTech/wiki/Android-Interview-Question#thread) |
| [Kotlin](https://github.com/DanielWorld/SoftwareTech/wiki/Android-Interview-Question#kotlin) |
| [Network](https://github.com/DanielWorld/SoftwareTech/wiki/Android-Interview-Question#network) |
| [Media](https://github.com/DanielWorld/SoftwareTech/wiki/Android-Interview-Question#media) |


# Design Pattern

* Q1) 안드로이드 앱을 개발하시면서 주로 어떤 디자인 패턴들을 사용하셨나요?

* Q1-1) [Singleton 패턴에 대해서 아시는대로 설명해주세요.](https://github.com/DanielWorld/SoftwareTech/wiki/Singleton-Design-Pattern#what-is-singleton-pattern)

* Q1-2) [Singleton 패턴의 장단점에 대해서 아시는대로 설명해주세요.](https://github.com/DanielWorld/SoftwareTech/wiki/Singleton-Design-Pattern#singleton-pattern-pros-and-cons)

* Q1-3) [Singleton 패턴에서 multithread 환경에서 발생하는 race condition 이슈 방지하는 방법](https://github.com/DanielWorld/SoftwareTech/wiki/Singleton-Design-Pattern#avoid-race-condition-singleton-in-multithreading)

* Q1-4) 프로젝트에 투입되어 앱을 개발하시면서 실제 어떤 상황에서 왜 [Singleton 패턴](https://github.com/DanielWorld/SoftwareTech/wiki/Singleton-Design-Pattern)을 사용했었는지를 간략히 알려주실 수 있을까요?

* Q1-5) Singleton 패턴 대신에, static 선언한 메소드들을 구현해서 사용하면 안되나요? 

***

* Q2) [Builder 패턴은 무엇이며 왜 사용되는지에 대해서 아시는대로 설명해주세요.](https://github.com/DanielWorld/SoftwareTech/wiki/Builder-Pattern)

***

* Q3) [Factory 패턴에 대해서 아시는대로 설명해주세요](https://github.com/DanielWorld/SoftwareTech/wiki/Factory-Pattern)

***

* Q4) [Stragegy 패턴에 대해서 아시는대로 설명해주세요.](https://github.com/DanielWorld/SoftwareTech/wiki/Strategy-Pattern)

***

* Q5) [MVC vs MVP vs MVVM 에 대해서 각각 아시는대로 설명해주세요](https://youtu.be/bjVAVm3t5cQ)

***

* Q6) 출력물 끝에 JAVA 라는 signature 을 추가하는 Printer 가 존재한다. 만약 Kotlin 라는 signature 를 지원해달라고 요청이 올 경우, 아래의 코드를 어떻게 변경할 것인가요?

조건 1. 객체지향원칙 중 [Open-Closed Principal 개방 폐쇄 원칙](https://github.com/DanielWorld/SoftwareTech/wiki/Object-oriented-language-(%EA%B0%9D%EC%B2%B4%EC%A7%80%ED%96%A5%EC%84%A4%EA%B3%84)#2-open-closed-principle-%EA%B0%9C%EB%B0%A9-%ED%8C%A8%EC%87%84-%EC%9B%90%EC%B9%99) 을 위반하지 않아야 합니다.

```kotlin
class Printer {
    fun print(contents: String): String {
        return "$contents\n\nJAVA"
    }
}

companion object fun main(args : IntArray) {
    val printer = Printer()
    printer.print("New documents!")
}
```

# Thread

* Q1) [Thread, Looper, Handler 작동 원리에 대해서 아시는대로 설명해주세요](https://academy.realm.io/kr/posts/android-thread-looper-handler/)

# Kotlin

* Q1) [Kotlin 언어에서 중첩 클래스(Nested class) 와 내부 클래스 (Inner class) 를 제공하는데, 둘 중에 하나를 사용한다고 가정시 특별한 경우가 아니라면, 내부 클래스를 지양하고 중첩 클래스 사용이 더 나은 이유에 대해서 설명해주세요](https://shinjekim.github.io/kotlin/2019/08/29/Kotlin-%EB%82%B4%EB%B6%80-%ED%81%B4%EB%9E%98%EC%8A%A4(inner-class)%EC%99%80-%EC%A4%91%EC%B2%A9-%ED%81%B4%EB%9E%98%EC%8A%A4(nested-class)/)

# Network

* Q1) [Graphql 은 무엇이며 Restful API 과 비교했을 때 장단점은 무엇이 있을까요?](https://brownbears.tistory.com/450)

* Q2) Java 에서 제공하는 InputStream vs OutputStream 클래스 및 사용용도

# Media

* Q1) [Android 에서 제공하는 기능 중 하나인 Audio focus 대해서 아시는대로 설명해주세요](https://developer.android.com/guide/topics/media-apps/audio-focus)