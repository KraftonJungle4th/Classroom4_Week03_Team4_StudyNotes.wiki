## input() vs readline()/readlines()

Python3에서 input()
- 이 내장함수는 parameter로 promt message를 받을 수 있다. 따라서 입력받기 전 prompt message를 출력해야 한다.
- rstrip()을 적용해서 리턴하기 때문에, 입력받은 값의 개행문자가 없어진다.
- 입력이 없는데도 수행될 경우 EOFerror에러 출력한다.
- 모든 변수가 객체(object)로 처리됨에 따라서 결과 값도 type에서 class로 바뀌게 된다. (파이썬은 기본 데이터 형도 객체로 취급 ex) class 'int')

sys.stdin.readline
- prompt message를 인수로 받지 않는다.
- 개행문자를 포함한다.

<img width="504" alt="image" src="https://github.com/KraftonJungle4th/Classroom4_Week03_Team4_StudyNotes/assets/79294133/4cf336a6-d4a9-481f-9b92-1e97112ee969">

https://fubabaz.tistory.com/38

??? 제목앞에 _붙이면 페이지가 사라짐

## 백준의 다양한 입출력 관리하는 법
https://paris-in-the-rain.tistory.com/72

## feedback
- for문 줄이는 쪽으로 코드짜기
- 주석 달기
- time() 함수로 시간 체크가능
https://blockdmask.tistory.com/549