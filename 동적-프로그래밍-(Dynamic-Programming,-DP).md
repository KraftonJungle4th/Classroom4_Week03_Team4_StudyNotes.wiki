# 들어가며

* 코딩 테스트에서 자주 출제되는 문제 유형이자 알고리즘 설계 기법인 동적 프로그래밍에 대한 핵심 개념들을 다룸
* 복잡한 문제를 효율적으로 해결하기 위해 작은 하위 문제로 나누고, 이들의 해결 결과를 저장하여 재사용

# 동적 프로그래밍이란?

* 큰 문제를 작은 하위 문제로 나누고, 각 하위 문제의 결과를 저장하여 재사용하여 반복 계산을 줄이고 시간 복잡도를 감소
* '메모이제이션'이라는 기술을 사용해 이미 계산된 결과를 저장하며, 주로 최적화 문제나 카운팅 문제에서 유용
* ex: 최장 공통 부분 수열, 0-1 배낭 문제

# 핵심 개념

1. **[Overlapping Subproblems](https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/Overlapping-Subproblems)(중복되는 하위 문제)**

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