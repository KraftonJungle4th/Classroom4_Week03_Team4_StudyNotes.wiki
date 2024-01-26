# 개요

* 동적 프로그래밍의 중요한 개념으로, 큰 문제의 최적 해결책이 그 문제의 하위 문제들의 최적 해결책으로부터 구성될 수 있음을 의미
* 이 개념은 특히 최단 경로 문제나 최장 공통 부분 수열(LCS) 문제와 같은 최적화 문제에서 중요한 역할을 함
* ex) 최단 경로 문제에서 한 지점에서 다른 지점까지의 최단 경로는 그 사이의 지점들까지의 최단 경로를 조합하여 구할 수 있음

## 대표 예시

### 피보나치 수열

* 피보나치 수열에서 각 수는 이전 두 수의 합이므로, `fibonacci(n-1) + fibonacci(n-2)`를 통해 계산
* `fibonacci(n-1)`과 `fibonacci(n-2)`는 각각 n-1번째와 n-2번째 피보나치 수를 계산하는 하위 문제들
* 이들의 해결책을 조합하여 전체 문제의 해결책을 구하는 Optimal Substructure를 보여줌

```
def fibonacci(n):
    if n <= 1:
        return n
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


# 예제: 10번째 피보나치 수를 계산
print(fibonacci(10))
```

### 출력 결과

```
55
```

### 최단 경로

* 최단 경로를 구하는 문제는 Optimal Substructure의 개념이 강조되며 예시로 Dijkstra 알고리즘을 사용할 수 있음
* 이 알고리즘은 그래프 내의 한 점에서 다른 모든 점까지의 최단 경로 문제를 해결
* 현재 정점에서 이웃하는 정점까지의 최단 경로를 계속 업데이트하는 과정에서 Optimal Substructure이 드러남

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

```
{'A': 0, 'B': 1, 'C': 3, 'D': 4}
```

### 최장 공통 부분 수열 (LCS)

* 두 문자열의 공통 부분 수열 중 가장 긴 것을 찾는 문제로, 작은 부분 문제들의 해결책을 결합하여 전체 문제를 해결
* `lcs` 함수는 두 문자열 X와 Y를 인자로 받고, 2차원 배열 L을 사용하여 두 문자열의 각 부분에 대한 LCS 길이를 계산
* 문자가 일치하면 이전 문자까지의 LCS 길이에 1을 더하고, 일치하지 않으면 이전 상태의 최대 LCS 길이를 선택합니다.

#### 예시 코드

```
def lcs(X, Y):
    m = len(X)
    n = len(Y)
    L = [[0 for x in range(n + 1)] for x in range(m + 1)]

    for i in range(m + 1):
        for j in range(n + 1):
            if i == 0 or j == 0:
                L[i][j] = 0
            elif X[i - 1] == Y[j - 1]:
                L[i][j] = L[i - 1][j - 1] + 1
            else:
                L[i][j] = max(L[i - 1][j], L[i][j - 1])

    return L[m][n]


# 예제
X = "AGGTAB"
Y = "GXTXAYB"
print("Length of LCS is", lcs(X, Y))
```

#### 실행 결과

```
No match at X[0] and Y[0]: L[1][1] is 0
No match at X[0] and Y[1]: L[1][2] is 0
No match at X[0] and Y[2]: L[1][3] is 0
Match found at X[0] and Y[3]: 'A', L[1][4] updated to 1
No match at X[0] and Y[4]: L[1][5] is 1
Match found at X[1] and Y[0]: 'B', L[2][1] updated to 1
No match at X[1] and Y[1]: L[2][2] is 1
No match at X[1] and Y[2]: L[2][3] is 1
No match at X[1] and Y[3]: L[2][4] is 1
Match found at X[1] and Y[4]: 'B', L[2][5] updated to 2
No match at X[2] and Y[0]: L[3][1] is 1
No match at X[2] and Y[1]: L[3][2] is 1
Match found at X[2] and Y[2]: 'C', L[3][3] updated to 2
No match at X[2] and Y[3]: L[3][4] is 2
No match at X[2] and Y[4]: L[3][5] is 2
Match found at X[3] and Y[0]: 'B', L[4][1] updated to 1
No match at X[3] and Y[1]: L[4][2] is 1
No match at X[3] and Y[2]: L[4][3] is 2
No match at X[3] and Y[3]: L[4][4] is 2
Match found at X[3] and Y[4]: 'B', L[4][5] updated to 3
No match at X[4] and Y[0]: L[5][1] is 1
Match found at X[4] and Y[1]: 'D', L[5][2] updated to 2
No match at X[4] and Y[2]: L[5][3] is 2
No match at X[4] and Y[3]: L[5][4] is 2
No match at X[4] and Y[4]: L[5][5] is 3
No match at X[5] and Y[0]: L[6][1] is 1
No match at X[5] and Y[1]: L[6][2] is 2
No match at X[5] and Y[2]: L[6][3] is 2
Match found at X[5] and Y[3]: 'A', L[6][4] updated to 3
No match at X[5] and Y[4]: L[6][5] is 3
Match found at X[6] and Y[0]: 'B', L[7][1] updated to 1
No match at X[6] and Y[1]: L[7][2] is 2
No match at X[6] and Y[2]: L[7][3] is 2
No match at X[6] and Y[3]: L[7][4] is 3
Match found at X[6] and Y[4]: 'B', L[7][5] updated to 4
Length of LCS is 4

```

### Matrix Chain Multiplication (행렬 연쇄 곱셈 문제, 행렬 곱셈 순서 결정 문제)

* 여러 행렬들을 곱할 때 발생하는 곱셈 연산의 횟수를 최소화하는 방법을 찾는 문제이며 행렬의 크기와 곱셈 순서를 고려하여 최적의 순서를 찾는 것이 핵심
* 주어진 행렬들의 순서가 고정되어 있을 때, 행렬을 곱하는 순서를 어떻게 정하느냐에 따라 필요한 연산의 수가 크게 달라짐
* 목표는 모든 행렬을 곱하는 데 필요한 총 연산 횟수를 최소화하는 것. 이를 위해 다이나믹 프로그래밍을 사용하여 각 부분 문제의 최적 해를 찾고 이를 조합하여 전체 문제의 최적 해결책을 도출

#### 예시 코드

```
# Matrix Ai의 크기는 p[i-1] x p[i]
def MatrixChainOrder(p, n):
    # m[i][j]는 Ai부터 Aj까지 최소 곱셈 회수를 저장
    m = [[0 for x in range(n)] for x in range(n)]

    # 행렬이 하나만 있을 때는 곱셈이 필요 없으므로 m[i][i]는 0
    for i in range(1, n):
        m[i][i] = 0

    # L은 행렬 곱셈의 체인 길이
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

### Longest Increasing Subsequence (최장 증가 부분 수열, LIS)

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

#### LCS와 LIS의 차이

* LCS는 "최장 **공통** 부분 수열"로, 두 문자열이 주어졌을 때 두 문자열 모두에 존재하는 가장 긴 부분 문자열을 찾는 문제
    * 예를 들어, "ABCD"와 "AEBD"의 LCS는 "ABD"
* LIS는 "최장 **증가** 부분 수열"로, 주어진 숫자 시퀀스에서 가장 긴 증가하는 부분 순열을 찾는 문제로, 이 순열은 연속적일 필요는 없으며 순서만 유지하면 됨
    * 예를 들어, [10, 22, 9, 33, 21, 50, 41, 60, 80]의 LIS는 [10, 22, 33, 50, 60, 80]
* LCS는 두 시퀀스 간의 관계를 찾는 반면, LIS는 단일 시퀀스 내의 증가하는 패턴을 찾음