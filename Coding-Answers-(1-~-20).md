**Answer 3** <br />

```java
// 피보나치 수는 0과 1로 시작하며, 다음 피보나치 수는 바로 앞의 두 피보나치 수의 합이 된다. 
int fibonacci(int n) {
   if (n <= 1)
      return n;
   else
      return fibonacci(n-1) + fibonacci(n-2);
}
```
기존의 피보나치 수열 방식대로 구할경우 시간복잡도 O(N^N) 이라는 엄청나게 비효율적인 알고리즘이 되지만, <br />
재귀를 이용하는 순간 stack 메모리가 넘쳐서 **_stack overflow 에러_** 를 발생시킬 가능성이 높은 방법. <br />
이럴 때 <a href="https://ko.wikipedia.org/wiki/%EB%8F%99%EC%A0%81_%EA%B3%84%ED%9A%8D%EB%B2%95">dynamic programming(동적 계획법)</a> 을 이용하면 <br />

```java
Map<Integer, Integer> value = new HashMap<>();
int fibonacci(int n) {
   int start = 0;
   while (start < n) {
      if (start <= 1) {
         value.put(start, start);
      } else {
         value.put(start, value.get(start-1) + value.get(start-2));
      }
      start++;
   }
   return value.get(start);
}
```
HashMap 은 배열을 사용해 인덱스를 접근하므로 시간복잡도는 O(1)로 아주 빠르다. 