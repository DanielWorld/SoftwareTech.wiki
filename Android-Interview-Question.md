### Q1) 안드로이드 앱을 개발하시면서 주로 어떤 디자인 패턴들을 사용하셨나요?
- 안드로이드 모듈 개발을 하면서 여러가지 디자인 패턴들을 사용했는데, 주로 **Singleton 패턴**, **Builder 패턴**, **MVP 패턴**을 사용했습니다.

### Q1-1) Singleton 패턴에 대해서 간략히 설명해주세요. [create an anchor](#anchors-in-markdown)

a single class which is responsible to create an object while making sure that only single object gets created. This class provides a way to access its only object which can be accessed directly without need to instantiate the object of the class.

전역 변수를 사용하지 않고 객체를 하나만 생성 하도록 하며, 생성된 객체를 어디에서든지 참조할 수 있도록 하는 패턴
하나의 인스턴스만을 생성하는 책임이 있으며 getInstance 메서드를 통해 모든 클라이언트에게 동일한 인스턴스를 반환하는 작업을 수행한다.

### Q1-2) Singleton 패턴의 장단점에 대해서 간략히 설명해주세요.

장점 : 
1. 객체의 생성과 조합을 캡슐화해 특정 객체가 생성되거나 변경되어도 프로그램 구조에 영향을 크게 받지 않도록 유연성을 제공한다.
2. 매번 특정 객체를 생성할 필요 없이 하나만 생성된 객체를 어디에서든지 참초할 수 있다. 실생활에 적용하자면 프린터 하나를 여러명이서 사용할 경우를 예로 들 수 있다.

단점 : 
1. **multithreading** 환경에서

### Q1-3) Singleton 패턴 사용시 주의할 점에 대해서 간략히 설명해주세요.

1. 반드시 객체는 하나만 생성이 되도록 보장해야함. (외부에 제공하는 getInstance() static method 이외에 다른 곳에서 객체 생성이 불가능 하도록 클래스 **생성자**(constructor)를 private 처리하면 된다.)
2. 

### Q1-4) 프로젝트에 투입되어 앱을 개발하시면서 실제 어떤 상황에서 왜 Singleton 패턴을 사용했었는지를 간략히 알려주실 수 있을까요?

