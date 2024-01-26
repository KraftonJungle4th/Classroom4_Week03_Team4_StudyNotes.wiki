# 들어가며

* 코딩 테스트에서 자주 출제되는 문제 유형이자 알고리즘 설계 기법인 동적 프로그래밍에 대한 핵심 개념들을 다룸
* 복잡한 문제를 효율적으로 해결하기 위해 작은 하위 문제로 나누고, 이들의 해결 결과를 저장하여 재사용

# 동적 프로그래밍이란?

* 큰 문제를 작은 하위 문제로 나누고, 각 하위 문제의 결과를 저장하여 재사용하여 반복 계산을 줄이고 시간 복잡도를 감소
* '메모이제이션'이라는 기술을 사용해 이미 계산된 결과를 저장하며, 주로 최적화 문제나 카운팅 문제에서 유용
* ex: 최장 공통 부분 수열, 0-1 배낭 문제

# 핵심 개념

1. **Overlapping Subproblems(중복되는 하위 문제)**

* 문제가 겹치는 하위 문제들로 나누어질 수 있는지 확인
* 이는 다이나믹 프로그래밍의 핵심 요소로, 같은 작은 문제들이 반복적으로 해결되어야 함

2. **Optimal Substructure(최적 부분 구조)**

* 큰 문제의 최적 해결책이 그 문제의 하위 문제들의 최적 해결책으로부터 구성될 수 있어야 함

3. **Memoization(메모이제이션, Top-Down Approach)**

* 이미 계산된 하위 문제의 결과를 저장하고 재사용하는 기법. 재귀적 구조로 구현 가능

4. **Tabulation(테이블화, Bottom-Up Approach)**

* 하위 문제를 순차적으로 해결하고, 그 결과를 테이블에 저장하는 방식. 보통 반복문을 사용하여 구현

5. **State Transition(상태 전이)**

* 문제를 해결하기 위해 상태를 어떻게 정의하고 전환할 것인지 결정

6. **Choice Diagram(선택 다이어그램)**

* 각 단계에서 가능한 선택들과 그 결과를 시각적으로 나타내는 다이어그램을 작성하여 문제 분석


# Overlapping Subproblems

* 큰 문제를 해결하기 위해 작은 하위 문제들로 나누었을 때, 이 하위 문제들이 반복적으로 발생하고 겹친다는 것을 의미
* 즉, 같은 작은 문제가 여러 번 발생하여 각각을 별도로 해결하는 것보다 한 번 해결한 후 그 결과를 재사용하는 것이 더 효율적

## 대표 예시

### 피보나치 수열

* 피보나치 수열에서 특정 항을 계산하기 위해 이전 두 항의 합을 구해야 하는데, 이러한 이전 항들의 계산이 여러 번 중복됨
* 이런 경우, 한 번 계산한 항의 값을 저장해 두고 필요할 때마다 재사용함으로써 계산 효율성을 크게 향상시킬 수 있음

#### 예시 코드

```
def fibonacci(n):
    if n <= 1:
        return n
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


# 예제: 첫 번째부터 열 번째까지의 피보나치 수를 출력
for i in range(10):
    print(fibonacci(i))
```

#### 출력 결과

```
0
1
1
2
3
5
8
13
21
34
```


### 0-1 Knapsack Problem(0-1 배낭 문제)

* 주어진 무게 제한 내에서 가장 가치 있는 물건들을 배낭에 담음
* 각 단계에서 특정 물건을 배낭에 넣거나 넣지 않는 선택을 함
* 이러한 선택은 하위 문제들로 나누어질 수 있으며, 같은 하위 문제들이 여러 번 발생할 수 있음

#### 예시 코드

```
def knapsack(W, wt, val, n):
    # 각 단계에서의 최대 가치를 저장
    # 이 배열을 이용해 각 물건을 넣거나 넣지 않은 경우를 고려하며 최대 가치 계산
    K = [[0 for _ in range(W + 1)] for _ in range(n + 1)]

    for i in range(n + 1):
        for w in range(W + 1):
            if i == 0 or w == 0:
                K[i][w] = 0
            elif wt[i - 1] <= w:
                K[i][w] = max(val[i - 1] + K[i - 1][w - wt[i - 1]], K[i - 1][w])
            else:
                K[i][w] = K[i - 1][w]

    return K[n][W]  # 최대 가치 반환


# 예제
val = [60, 100, 120]  # 가치
wt = [10, 20, 30]  # 무게
W = 50  # 배낭의 무게 제한
n = len(val)  # 물건의 개수

print(knapsack(W, wt, val, n))
```

#### 출력 결과

```
220
```


### Coin Change Problem(동전 거스름돈 문제)

* 주어진 동전들과 특정 금액에 대해, 그 금액을 만들 수 있는 동전의 조합의 수를 계산
* 각 단계에서 특정 금액에 도달하기 위한 여러 방법이 있으며, 이러한 방법들은 중복되는 하위 문제들로 구성

#### 예시 코드

```
# coins: 사용할 수 있는 동전들, amount: 목표 금액
def coinChange(coins, amount):
    # dp 리스트는 각 금액을 만들기 위한 최소 동전 개수를 저장
    # amount + 1로 설정하여 불가능한 경우를 고려
    dp = [amount + 1] * (amount + 1)
    dp[0] = 0

    for a in range(1, amount + 1):
        for c in coins:
            if a >= c:
                dp[a] = min(dp[a], dp[a - c] + 1)

    return dp[amount] if dp[amount] != amount + 1 else -1


# 예제
coins = [1, 2, 5]  # 사용할 수 있는 동전들
amount = 11  # 만들어야 하는 금액

print(coinChange(coins, amount))  # 결과 출력
```

#### 출력 결과
```
220
```


### Longest Common Subsequence(최장 공통 부분 수열, LCS)

* 두 문자열이 주어졌을 때, 두 문자열의 가장 긴 공통 부분 문자열을 찾음
* 이 문제도 중복되는 하위 문제들로 나누어 해결

#### 예시 코드

```
def lcs(X, Y):  # 두 문자열 `X`, `Y`를 받아 LCS 길이 반환
    m = len(X)
    n = len(Y)
    L = [[0] * (n + 1) for i in range(m + 1)]  # 각 문자열의 부분 문자열 간의 LCS 길이 저장

    # 두 문자열을 순회하면서 LCS 길이 계산
    for i in range(m + 1):
        for j in range(n + 1):
            if i == 0 or j == 0:
                L[i][j] = 0
            elif X[i - 1] == Y[j - 1]:  # 문자가 일치하는 경우 이전 문자까지의 LCS 길이에 1을 더함
                L[i][j] = L[i - 1][j - 1] + 1
            else:  # 그렇지 않다면 이전 상태의 최대 LCS 길이를 선택
                L[i][j] = max(L[i - 1][j], L[i][j - 1])

    return L[m][n]


# 예제
X = "AGGTAB"
Y = "GXTXAYB"

print("Length of LCS is ", lcs(X, Y))
```

#### 출력 결과

```
Length of LCS is  4
```


### Rod Cutting Problem(막대기 자르기 문제)
* 일정 길이의 막대기와 각 길이 별 막대기의 가격이 주어졌을 때, 막대기를 잘라서 얻을 수 있는 최대 가치를 구하는 문제
* 이를 해결하기 위해 각 길이 별로 최대 가치를 구하고, 이를 바탕으로 전체 막대기의 최대 가치를 도출하는 방식으로 접근

#### 예시 코드

```
# prices는 각 길이별 가격, n은 막대기의 길이
def rodCutting(prices, n):
    dp = [0 for _ in range(n + 1)]  # `dp` 배열은 각 길이에 대한 최대 이익을 저장

    # 각 길이에 대한 최대 이익 계산
    for i in range(1, n + 1):
        max_val = -1

        for j in range(i):
            max_val = max(max_val, prices[j] + dp[i - j - 1])

        dp[i] = max_val

    return dp[n]  # 최대 길이 반환


# 예제
prices = [0, 1, 5, 8, 9, 10, 17, 17, 20, 24, 30]  # 각 길이별 가격
n = 4  # 막대기의 전체 길이

print("Maximum Obtainable Value is", rodCutting(prices, n))
```

#### 출력 결과

```
Maximum Obtainable Value is 8
```

# Optimal Substructure

## 대표 예시

### 피보나치 수열

### 최단 경로

#### 예시 코드

```
import sys


def dijkstra(graph, start):
    distances = {vertex: float("infinity") for vertex in graph}
    distances[start] = 0
    visited = set()

    while visited != set(graph.keys()):
        current_vertex = min((set(distances.keys()) - visited), key=distances.get)
        visited.add(current_vertex)

        for neighbor, weight in graph[current_vertex].items():
            new_distance = distances[current_vertex] + weight
            if new_distance < distances[neighbor]:
                distances[neighbor] = new_distance

    return distances


# 예제 그래프
graph = {
    "A": {"B": 1, "C": 4},
    "B": {"A": 1, "C": 2, "D": 5},
    "C": {"A": 4, "B": 2, "D": 1},
    "D": {"B": 5, "C": 1},
}

print(dijkstra(graph, "A"))
```

#### 실행 결과

``

### 최장 공통 부분 수열 (LCS)


### Matrix Chain Multiplication

* 여러 행렬들을 곱할 때 발생하는 곱셈 연산의 횟수를 최소화하는 방법을 찾는 문제이며 행렬의 크기와 곱셈 순서를 고려하여 최적의 순서를 찾는 것이 핵심
* 주어진 행렬들의 순서가 고정되어 있을 때, 행렬을 곱하는 순서를 어떻게 정하느냐에 따라 필요한 연산의 수가 크게 달라짐
* 목표는 모든 행렬을 곱하는 데 필요한 총 연산 횟수를 최소화하는 것. 이를 위해 다이나믹 프로그래밍을 사용하여 각 부분 문제의 최적 해를 찾고 이를 조합하여 전체 문제의 최적 해결책을 도출

#### 예시 코드

```
# Matrix Ai의 크기는 p[i-1] x p[i]이다.
def MatrixChainOrder(p, n):
    # m[i][j]는 Ai부터 Aj까지 최소 곱셈 회수를 저장한다.
    m = [[0 for x in range(n)] for x in range(n)]

    # 행렬이 하나만 있을 때는 곱셈이 필요 없으므로 m[i][i]는 0이다.
    for i in range(1, n):
        m[i][i] = 0

    # L은 행렬 곱셈의 체인 길이.
    for L in range(2, n):
        for i in range(1, n - L + 1):
            j = i + L - 1
            m[i][j] = float("inf")
            for k in range(i, j):
                # q는 Ai부터 Ak까지 곱한 것과 Ak+1부터 Aj까지 곱한 것의 곱셈 회수
                q = m[i][k] + m[k + 1][j] + p[i - 1] * p[k] * p[j]
                if q < m[i][j]:
                    m[i][j] = q

    return m[1][n - 1]


# 예제
arr = [1, 2, 3, 4]
size = len(arr)

print("Minimum number of multiplications is", MatrixChainOrder(arr, size))
```

#### 출력 결과

```
Minimum number of multiplications is 18
```

### Longest Increasing Subsequence (LIS)

* 주어진 숫자의 시퀀스에서 가장 긴 증가하는 부분 순열을 찾는 문제이며 각 단계에서 현재 원소를 포함하는 가장 긴 증가하는 부분 순열의 길이를 계산하여 해결
* 이 순열은 연속적이지 않아도 되며, 오직 순서만 유지하면 됨
    * ex) 숫자 시퀀스 [10, 22, 9, 33, 21, 50, 41, 60, 80]의 경우, LIS는 [10, 22, 33, 50, 60, 80]

#### 예시 코드

```
def lis(arr):
    n = len(arr)
    lis = [1] * n

    for i in range(1, n):
        for j in range(0, i):
            if arr[i] > arr[j] and lis[i] < lis[j] + 1:
                lis[i] = lis[j] + 1

    return max(lis)


# 예제
arr = [10, 22, 9, 33, 21, 50, 41, 60, 80]
print("Length of LIS is", lis(arr))
```

#### 출력 결과

```
Length of LIS is 6
```

# Memoization

```

```

# Tabulation

```

```

# State Transition

```

```

# Choice Diagram

```

```