# Optimal Substructure

## 대표 예시

### 피보나치 수열

```

```

### 최단 경로

* Optimal Substructure의 개념이 강조되는 Python 코드 예제로 Dijkstra 알고리즘을 사용할 수 있음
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

```

```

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