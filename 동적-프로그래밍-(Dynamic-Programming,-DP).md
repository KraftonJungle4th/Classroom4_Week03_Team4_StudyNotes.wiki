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

2. **[Optimal Substructure](https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/Optimal-Substructure)(최적 부분 구조)(https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/Optimal-Substructure)**

* 큰 문제의 최적 해결책이 그 문제의 하위 문제들의 최적 해결책으로부터 구성될 수 있어야 함

3. **[Memoization](https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/Memoization)(메모이제이션, Top-Down Approach)**

* 이미 계산된 하위 문제의 결과를 저장하고 재사용하는 기법. 재귀적 구조로 구현 가능

4. **[Tabulation](https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/Tabulation)(테이블화, Bottom-Up Approach)**

* 하위 문제를 순차적으로 해결하고, 그 결과를 테이블에 저장하는 방식. 보통 반복문을 사용하여 구현

5. **[State Transition](https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/State-Transition)(상태 전이)**

* 문제를 해결하기 위해 상태를 어떻게 정의하고 전환할 것인지 결정

6. **[Choice Diagram](https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/wiki/Choice-Diagram)(선택 다이어그램)**

* 각 단계에서 가능한 선택들과 그 결과를 시각적으로 나타내는 다이어그램을 작성하여 문제 분석