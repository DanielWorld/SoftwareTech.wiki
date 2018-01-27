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
기존의 피보나치 수열 방식대로 구할경우 시간복잡도 O(2^N) 이라는 엄청나게 비효율적인 알고리즘이 되지만, <br />
재귀를 이용하는 순간 stack 메모리가 넘쳐서 **_stack overflow 에러_** 를 발생시킬 가능성이 높다. <br />
이럴 때 <a href="https://ko.wikipedia.org/wiki/%EB%8F%99%EC%A0%81_%EA%B3%84%ED%9A%8D%EB%B2%95">dynamic programming(동적 계획법)</a> 을 이용하면 <br />

```java
public long fibonacci(int N) {
    // 처음에 미리 해당 공간 만큼 메모리 확보
    long[] values = new long[N + 1];

    if (N <= 1) return N;

    int index = 0;

    // 0 부터 N 만큼 linear 하게 순회하므로 시간복잡도는 O(N)
    while (index <= N) {
        if (index <= 1) {
            values[index] = index;
        }
        else {
            values[index] = values[index - 1] + values[index - 2];
        }
        index++;
    }

    // 결국 원하는 값은 index 가 N 일 때 이므로..
    return values[N];   // 배열에서 get 시 걸리는 시간복잡도는 O(1)
}
```

결국 O(N) 만큼의 공간을 점유하지만 (RAM 사용량), 수행시간은 O(N) + O(1) = O(N) 으로 정의되어 최적의 성능을 보여준다. (CPU 사용량) 
<br />
<br />
RAM 도 부족해! 라고 한다면...

```java
public long fibonacci(int N) {
    long sum;
    int prev1, prev2;

    if (N <= 1) return N;

    int index = 0;

    // 0 부터 N 만큼 linear 하게 순회하므로 시간복잡도는 O(N)
    while (index <= N) {
        if (index <= 1) {
            values[index] = index;
        }
        else {
            values[index] = values[index - 1] + values[index - 2];
        }
        index++;
    }

    // 결국 원하는 값은 index 가 N 일 때 이므로..
    return values[N];   // 배열에서 get 시 걸리는 시간복잡도는 O(1)
}
```