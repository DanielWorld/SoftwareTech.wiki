**Answer 3** <br />

```java
// 피보나치 수는 0과 1로 시작하며, 다음 피보나치 수는 바로 앞의 두 피보나치 수의 합이 된다. 
// n = 0, 1,...에 해당하는 피보나치 수는 (OEIS의 수열 A000045)
// 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765, 10946...
int fibonacci(int n) {
    if (n <= 1)
        return n;
    else
        return fibonacci(n-1) + fibonacci(n-2);
}
```
기존의 피보나치 수열 방식대로 구할경우 시간복잡도 O(N^N) 이라는 엄청나게 비효율적인 알고리즘이 되지만, <br />
재귀를 이용하는 순간 stack 메모리가 넘쳐서 **_stack overflow 에러_** 를 발생시킬 가능성이 높다. <br />
이럴 때 <a href="https://ko.wikipedia.org/wiki/%EB%8F%99%EC%A0%81_%EA%B3%84%ED%9A%8D%EB%B2%95">dynamic programming(동적 계획법)</a> 을 이용하면 <br />

```java
public long fibonacci(int num) {
    Map<Long, Integer> values = new HashMap<>();
    if (num <= 0) return 0;
    int index = 0;

    while (index <= num) {
        if (index <= 1) {
            values.put(index, (long) index);
        }
        else {
            values.put(index, values.get(index-1) + values.get(index-2));
        }
        index++;
    }

    // 맨 마지막에 index++ 를 해줬으므로..
    return values.get(index - 1);
}
```
HashMap 은 배열을 사용해 인덱스를 접근하므로 get(key) 에 대한 시간복잡도는 **O(1)** 로 아주 빠르다. <a href="http://d2.naver.com/helloworld/831311">(관련자료 보기)</a> <br /><br />
주어진 N 만큼 linear 로 검색하며 (시간복잡도 **O(N)**), 해당 결과값을 Map 에 저장하여 