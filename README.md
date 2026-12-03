# 신성오 202630112


## 12월 3일

### 1. 선택 정렬(Selection Sort)
배열에서 가장 작은 값을 찾아 앞쪽부터 차례대로 정렬하는 방법이다.

- `min_index` : 가장 작은 값의 위치를 저장
- `i` : 정렬할 위치
- `j` : 최솟값을 찾기 위한 비교 위치

```python
def min_index(arr):
    n = len(arr)
    for i in range(0, n-1):
        min_index = i
        for j in range(i+1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        arr[i], arr[min_index] = arr[min_index], arr[i]
    return arr

test_arr = [5, 2, 9, 1, 15, 6]

print("정렬 결과:", min_index(test_arr))
```

- `len(arr)` : 배열의 길이 확인
- `min_index = i` : 현재 위치를 최솟값 위치로 설정
- `arr[j] < arr[min_index]` : 더 작은 값이 있는지 비교
- `min_index = j` : 최솟값의 위치 갱신
- `arr[i], arr[min_index]` : 최솟값과 현재 위치의 값 교환
- `return arr` : 정렬된 배열 반환

### 2. 삽입 정렬(Insertion Sort)
배열의 앞부분을 정렬된 상태로 만들면서 새로운 값을 알맞은 위치에 삽입하는 방법이다.

```python
def insertion_sort(arr):
    for i in range(0, len(arr)):
        for j in range(i, 0, -1):
            if arr[j-1] > arr[j]:
                arr[j-1], arr[j] = arr[j], arr[j-1]
    return arr

before = [31, 5, 9, 12, 15]

print("before: ", before)
after = insertion_sort(before)
print("after: ", after)
```

- `i` : 정렬할 다음 위치
- `j` : 현재 값과 앞쪽 값을 비교하는 위치
- `arr[j-1] > arr[j]` : 앞의 값이 더 크면 위치 교환
- `range(i, 0, -1)` : 뒤에서 앞으로 이동하며 비교
- `return arr` : 정렬된 배열 반환

### 3. 정렬 알고리즘 비교

| 구분 | 선택 정렬 | 삽입 정렬 |
|---|---|---|
| 정렬 방법 | 최솟값 선택 | 알맞은 위치에 삽입 |
| 비교 방향 | 앞에서 뒤로 | 뒤에서 앞으로 |
| 주요 변수 | `min_index` | `i`, `j` |
| 교환 방식 | 최솟값과 교환 | 앞뒤 값 교환 |

### 핵심 정리
- 선택 정렬은 가장 작은 값을 찾아 앞에서부터 정렬한다.
- 삽입 정렬은 정렬된 부분에 새로운 값을 알맞게 삽입한다.
- 선택 정렬은 한 바퀴 비교한 뒤 한 번 교환한다.
- 두 정렬 모두 오름차순으로 정렬할 수 있다.




## 11월 26일

### 1. 재귀 함수(Recursive Function)
재귀 함수는 함수 내부에서 자기 자신을 다시 호출하는 함수이다.
반복 작업을 함수 호출로 처리할 수 있다.

- 재귀 호출 : 함수가 자기 자신을 호출하는 것
- 종료 조건 : 재귀 호출을 멈추는 조건
- 종료 조건이 없으면 무한 호출이 발생할 수 있다.

### 2. Callback 함수
자기 자신을 다시 호출하여 숫자를 하나씩 감소시키는 재귀 함수이다.

```python
def callback(num):
    num -= 1
    if num == 0:
        print("Count reached zero. Stopping execution.")
        return
    print("Callback function executed. count", num)
    callback(num)
    print("Callback function executed. count", num)

callback(3)
```

- `num -= 1` : 숫자를 1 감소
- `num == 0` : 재귀 호출 종료 조건
- `callback(num)` : 자기 자신을 다시 호출
- 마지막 `print()` : 재귀 호출이 끝난 후 실행

### 3. 재귀 함수를 이용한 합계 계산
1부터 10까지 숫자를 재귀 호출로 더하는 함수이다.

```python
def add_numbers(start, end):
    if end <= start:
        return -1
    return end + add_numbers(start, end-1)

print(add_numbers(1, 10))
```

- `end <= start` : 재귀 호출 종료 조건
- `end + add_numbers()` : 현재 숫자와 이전 숫자의 합
- `end-1` : 끝 숫자를 하나씩 감소

### 4. 반복문을 이용한 합계 계산
등차수열의 합 공식으로 합계를 계산한다.

```python
def add_numbers(start, end):
    foo = ((start + end) * end) / 2
    print("woo:", foo)

add_numbers(1, 100000)
```

- `(start + end) * end / 2` : 등차수열의 합 공식
- 반복 호출 없이 공식으로 합계 계산

### 5. 팩토리얼(Factorial)
팩토리얼은 1부터 특정 숫자까지 모두 곱하는 계산이다.
재귀 함수를 이용해 숫자를 하나씩 감소시키며 계산한다.

```python
def factorial(n):
    if n == 1:
        print("n:", n)
        return 1
    print("n:", n)
    foo = factorial(n-1)
    print("n:", n)
    return n * foo

print(factorial(5))
```

- `n == 1` : 재귀 호출 종료 조건
- `factorial(n-1)` : 이전 숫자의 팩토리얼 호출
- `n * foo` : 현재 숫자와 이전 결과를 곱함

### 6. 카운트다운
재귀 함수와 반복문으로 숫자를 감소시키며 출력할 수 있다.

**재귀 함수 방식**

```python
def countdown(n):
    if n == 0:
        print("발사!!!")
        return
    print(n)
    countdown(n-1)
```

- `n == 0` : 카운트다운 종료 조건
- `countdown(n-1)` : 숫자를 하나씩 감소

**반복문 방식**

```python
def countdown(n):
    for i in range(n, 0, -1):
        print(i)
    print("발사!!!")

countdown(5)
```

- `range(n, 0, -1)` : n부터 1까지 1씩 감소
- 반복문을 이용해 카운트다운 실행

### 7. 별 출력하기
재귀 호출이 끝난 후 별을 출력하여 줄마다 별의 개수를 증가시킨다.

```python
def print_start(n):
    if n == 0:
        return
    print_start(n-1)
    print("*" * n)

print_start(5)
```

- `n == 0` : 재귀 호출 종료 조건
- `print_start(n-1)` : 이전 단계 먼저 실행
- `"*" * n` : 숫자만큼 별 출력

### 8. 구구단 출력
반복문을 중첩하여 1단부터 9단까지 출력한다.

```python
def multiplication_table():
    for i in range(1, 10):
        for j in range(1, 10):
            print(f"{i} * {j} = {i * j:2}")
    print()

multiplication_table()
```

- 바깥쪽 `for` : 구구단의 단을 결정
- 안쪽 `for` : 각 단의 곱하는 숫자 결정
- `i * j` : 곱셈 결과 계산
- `:2` : 결과를 두 칸 너비로 출력

### 9. 거듭제곱 계산
재귀 함수를 이용해 밑의 숫자를 지수만큼 곱한다.

```python
def power(base, exponent):
    if exponent == 0:
        return 1
    return base * power(base, exponent - 1)

print(power(2, 4))
```

- `exponent == 0` : 재귀 호출 종료 조건
- `base * power()` : 밑의 숫자를 반복해서 곱함
- `exponent - 1` : 지수를 하나씩 감소

### 10. 배열의 합계 계산
재귀 함수를 이용해 배열의 마지막 요소부터 차례대로 더한다.

```python
def arr_sum(arr, n):
    if n <= 0:
        return 0
    return arr[n - 1] + arr_sum(arr, n - 1)

arr = [1, 2, 3, 4, 5]
print(arr_sum(arr, 5))
```

- `n <= 0` : 재귀 호출 종료 조건
- `arr[n - 1]` : 배열의 마지막 요소
- `arr_sum(arr, n - 1)` : 이전 요소들의 합 계산

### 핵심 정리
- 재귀 함수는 자기 자신을 다시 호출하는 함수이다.
- 종료 조건이 있어야 재귀 호출이 멈춘다.
- 재귀 호출 후에는 호출한 위치로 돌아와 남은 코드를 실행한다.
- 반복문으로도 구현할 수 있는 작업을 재귀 함수로 표현할 수 있다.
- 팩토리얼, 거듭제곱, 배열 합계 등에 활용할 수 있다.



## 11월 19일

### 1. 그래프(Graph)의 기본 개념
그래프는 정점(Vertex)과 간선(Edge)으로 구성된 자료구조이다.
정점 사이의 연결 관계를 표현할 때 사용한다.

- 정점(Vertex) : 데이터를 나타내는 요소
- 간선(Edge) : 정점 사이의 연결 관계

### 2. 그래프 클래스 선언
그래프의 크기를 지정하고, 인접 행렬을 생성한다.

```python
class graph():
    def __init__(self, size):
        self.SIZE = size
        self.graph = [[0 for _ in range(size)] for _ in range(size)]
```

- `SIZE` : 그래프의 정점 개수
- `graph` : 정점 사이의 연결 정보를 저장하는 2차원 리스트
- `0` : 연결되지 않은 상태
- `1` : 연결된 상태

### 3. 그래프 정보 출력
2차원 리스트에 저장된 연결 정보를 행과 열로 출력한다.

```python
def print_graph(graph):
    print("=== " + graph + " 그래프 정보 출력===")
    for row in range(graph.SIZE):
        for col in range(graph.SIZE):
            print(graph.graph[row][col], end=" ")
        print()
```

- `row` : 행 번호
- `col` : 열 번호
- `end=" "` : 같은 줄에 이어서 출력
- `print()` : 한 행 출력 후 줄 바꿈

### 4. G1 그래프 생성
크기가 4인 그래프를 만들고, 각 정점의 연결 관계를 1로 표시한다.

```python
G1, G3 = None, None

G1 = graph(4)
G1.graph[0][1] = 1
G1.graph[0][2] = 1
G1.graph[0][3] = 1
G1.graph[1][0] = 1
G1.graph[1][2] = 1
G1.graph[2][0] = 1
G1.graph[2][1] = 1
G1.graph[2][3] = 1
G1.graph[3][0] = 1
G1.graph[3][2] = 1

print_graph(G1)
```

- `graph(4)` : 정점 4개를 가진 그래프 생성
- `G1.graph[행][열] = 1` : 해당 정점 사이의 연결 표시
- `G1`은 양쪽 방향의 연결이 모두 표시되어 있다.

### 5. G3 그래프 생성
G3도 크기가 4인 그래프이며, 지정한 방향으로 연결 정보를 저장한다.

```python
G3 = graph(4)
G3.graph[0][1] = 1
G3.graph[0][2] = 1
G3.graph[3][0] = 1
G3.graph[3][2] = 1

print("=== G3 무방향 그래프 ===")
for row in range(G3.SIZE):
    for col in range(G3.SIZE):
        print(G3.graph[row][col], end=" ")
    print()
```

- `G3` : 새로운 그래프 객체 생성
- 지정한 위치에 `1`을 넣어 연결 관계 표현
- 행과 열을 반복하여 인접 행렬 출력

### 6. 인접 행렬(Adjacency Matrix)
인접 행렬은 정점 사이의 연결 관계를 2차원 배열로 표현하는 방법이다.

- `1` : 두 정점이 연결됨
- `0` : 두 정점이 연결되지 않음
- 행과 열을 이용해 정점 사이의 관계 확인

### 핵심 정리
- 그래프는 정점(Vertex)과 간선(Edge)으로 구성된다.
- 인접 행렬은 2차원 리스트로 연결 관계를 표현한다.
- `0`은 연결되지 않음, `1`은 연결됨을 의미한다.
- 무방향 그래프는 연결 관계가 양쪽 방향으로 표시된다.

## 11월 12일

### 1. 이진 트리(Binary Tree)의 개념

이진 트리는 하나의 노드가 최대 두 개의 자식 노드를 가질 수 있는 자료구조이다.

각 노드는 왼쪽과 오른쪽으로 연결되며, 계층적인 구조를 가진다.

- `data`: 노드에 저장되는 데이터
- `left`: 왼쪽 자식 노드를 가리키는 변수
- `right`: 오른쪽 자식 노드를 가리키는 변수
- `root`: 트리의 가장 위에 있는 첫 번째 노드

### 2. 트리 노드 클래스 만들기

노드에 데이터를 저장하고 왼쪽과 오른쪽 자식 노드를 연결하기 위해 클래스를 만든다.

```python
class tree_node:
    def __init__(self):
        self.data = None
        self.left = None
        self.right = None
```

- `__init__()`: 객체 생성 시 실행되는 초기화 메서드
- `self.data`: 노드에 저장할 데이터
- `self.left`: 왼쪽 자식 노드
- `self.right`: 오른쪽 자식 노드
- `None`: 아직 연결된 노드가 없는 상태

### 3. 루트 노드 생성하기

트리의 가장 위에 있는 노드를 생성하고 데이터를 저장한다.
이 노드를 기준으로 다른 노드들을 연결한다.

```python
node1 = tree_node()
node1.data = "커피"
```

- `node1 = tree_node()`: 새로운 노드 생성
- `node1.data = "커피"`: 노드에 데이터 저장
- `node1`: 트리의 루트 노드

### 4. 왼쪽과 오른쪽 자식 노드 연결하기

루트 노드에 왼쪽과 오른쪽 자식 노드를 각각 연결한다.

```python
node2 = tree_node()
node2.data = "우유"
node1.left = node2

node3 = tree_node()
node3.data = "주스"
node1.right = node3
```

- `node1.left = node2`: 루트 노드의 왼쪽에 우유 연결
- `node1.right = node3`: 루트 노드의 오른쪽에 주스 연결
- `left`와 `right`를 이용해 자식 노드를 구분한다.

### 5. 하위 노드 추가하기

기존 자식 노드에도 왼쪽과 오른쪽 자식 노드를 연결할 수 있다.
이 과정을 반복하여 트리 구조를 확장한다.

```python
node4 = tree_node()
node4.data = "물"
node2.left = node4

node5 = tree_node()
node5.data = "콜라"
node2.right = node5

node6 = tree_node()
node6.data = "사이다"
node3.left = node6
```

- `node2.left = node4`: 우유 노드의 왼쪽에 물 연결
- `node2.right = node5`: 우유 노드의 오른쪽에 콜라 연결
- `node3.left = node6`: 주스 노드의 왼쪽에 사이다 연결

### 6. 이진 트리 구조 출력하기

각 노드의 `data`, `left`, `right`를 이용해 연결된 데이터를 확인한다.

```python
print("=== 이진 트리 구조 ===")
print(node1.data, end=" ")
print()

print(node1.left.data, node1.right.data, end=" ")
print()

print(node1.left.left.data, node1.left.right.data, node1.right.left.data)
```

- `node1.data`: 루트 노드의 데이터
- `node1.left.data`: 왼쪽 자식 노드의 데이터
- `node1.right.data`: 오른쪽 자식 노드의 데이터
- `node1.left.left.data`: 왼쪽 자식의 왼쪽 노드 데이터
- `node1.left.right.data`: 왼쪽 자식의 오른쪽 노드 데이터
- `node1.right.left.data`: 오른쪽 자식의 왼쪽 노드 데이터

### 7. 이진 트리 핵심 정리

- 이진 트리는 하나의 노드가 최대 두 개의 자식 노드를 가진다.
- `root`는 트리의 가장 위에 있는 노드이다.
- `left`는 왼쪽 자식 노드를 가리킨다.
- `right`는 오른쪽 자식 노드를 가리킨다.
- `data`에는 각 노드의 데이터가 저장된다.
- 노드를 연결하여 계층적인 트리 구조를 만든다.






## 11월 5일

### 1. 큐(Queue)의 개념

큐(Queue)는 데이터를 순서대로 저장하고 꺼내는 자료구조이다.
**FIFO(First In, First Out)** 구조로, 먼저 들어온 데이터가 먼저 나간다.

- `Enqueue`: 데이터를 큐에 추가
- `Dequeue`: 큐의 가장 앞에 있는 데이터 삭제
- `Peek`: 삭제하지 않고 가장 앞에 있는 데이터 확인
- `front`: 데이터를 꺼낼 위치를 나타내는 변수
- `rear`: 마지막으로 데이터가 들어간 위치를 나타내는 변수

### 2. 큐 초기화 함수

큐의 크기를 지정하고 데이터를 저장할 공간을 만든다.
`front`와 `rear`를 `-1`로 설정하여 큐가 비어 있는 상태로 초기화한다.

```python
def init_queue(size):
    global print_q, front, rear
    print_q = [None] * size
    front = -1
    rear = -1
    return print("큐 초기화 완료! 큐의 크기: " + str(size))
```

- `global print_q, front, rear`: 함수 밖의 변수 사용
- `[None] * size`: 지정한 크기만큼 큐 생성
- `front = -1`: 데이터를 꺼낼 위치 초기화
- `rear = -1`: 데이터가 들어갈 위치 초기화

### 3. Enqueue 함수

큐의 뒤쪽에 새로운 데이터를 추가한다.
큐가 가득 찼는지 확인한 뒤 `rear`를 증가시키고 데이터를 저장한다.

```python
def enqueue(data):
    global rear
    if is_queue_full():
        return print("큐가 가득 찼습니다")
    else:
        rear += 1
        print_q[rear] = data
        return print("현재 rear:" + str(rear))
```

- `is_queue_full()`: 큐가 가득 찼는지 확인
- `rear += 1`: 데이터가 들어갈 다음 위치로 이동
- `print_q[rear] = data`: 해당 위치에 데이터 저장

### 4. Dequeue 함수

큐의 앞쪽에 있는 데이터를 꺼낸다.
`front`를 증가시키고 해당 위치의 데이터를 가져온 다음 공간을 비운다.

```python
def dequeue():
    global front, temp
    if is_queue_empty():
        return print("큐가 비어 있습니다! 삭제할 데이터가 없습니다")
    front += 1
    temp = print_q[front]
    print_q[front] = None
    return temp
```

- `is_queue_empty()`: 큐가 비어 있는지 확인
- `front += 1`: 데이터를 꺼낼 위치로 이동
- `temp = print_q[front]`: 삭제할 데이터 저장
- `print_q[front] = None`: 해당 위치 비우기
- `return temp`: 꺼낸 데이터 반환

### 5. Peek 함수

큐에서 데이터를 삭제하지 않고 가장 앞에 있는 데이터를 확인한다.

```python
def peek():
    global front
    if is_queue_empty():
        return print("큐가 비어 있습니다! peek 불가")
    else:
        temp = print_q[front + 1]
        return temp
```

- `is_queue_empty()`: 큐가 비어 있는지 확인
- `print_q[front + 1]`: 가장 앞에 있는 데이터 확인
- `return temp`: 확인한 데이터 반환

`Peek`는 데이터를 삭제하지 않으므로 `front`의 위치가 변경되지 않는다.

### 6. 큐 비어 있음 확인 함수

`front`와 `rear`의 값이 같으면 큐가 비어 있는 상태이다.

```python
def is_queue_empty():
    global front, rear
    if front == rear:
        return True
    else:
        return False
```

- `front == rear`: 큐가 비어 있는지 확인
- `return True`: 큐가 비어 있음
- `return False`: 큐에 데이터가 있음

### 7. 큐 가득 참 확인 함수

`rear`가 큐의 마지막 인덱스와 같으면 큐가 가득 찬 상태이다.

```python
def is_queue_full():
    global rear
    if rear == len(print_q) - 1:
        return True
    else:
        return False
```

- `len(print_q)`: 큐의 전체 크기
- `len(print_q) - 1`: 마지막 인덱스
- `return True`: 큐가 가득 참
- `return False`: 큐에 공간이 남아 있음

### 8. 큐 상태 출력 함수

큐에 저장된 데이터와 `front`, `rear`의 위치를 확인한다.

```python
def print_queue():
    print("=== 큐 상태 ===")
    print("큐의 크기: " + str(len(print_q)))
    for i in range(len(print_q)):
        print(print_q[i])
    print("현재 front: " + str(front))
    print("현재 rear: " + str(rear))
    print("=================")
```

- `len(print_q)`: 큐의 전체 크기 확인
- `range(len(print_q))`: 처음부터 마지막 위치까지 반복
- `print_q[i]`: 각 위치의 데이터 출력
- `front`, `rear`: 현재 데이터의 앞과 뒤 위치 확인

### 9. 큐 초기화 및 데이터 추가하기

`init_queue()` 함수로 큐의 크기를 지정한 뒤 `enqueue()`를 이용해 데이터를 추가한다.

```python
init_queue(5)

enqueue("커피")
enqueue("녹차")
enqueue("꿀물")
enqueue("물")
enqueue("주스")
```

- `init_queue(5)`: 크기가 5인 큐 생성
- `enqueue()`: 큐의 뒤쪽에 데이터 추가
- 데이터가 추가될 때마다 `rear`가 1씩 증가한다.

### 10. Peek 함수와 큐 상태 확인하기

`peek()`를 사용해 가장 앞에 있는 데이터를 확인한다.
데이터를 삭제하지 않기 때문에 큐의 위치는 그대로 유지된다.

```python
print("==========peek() 함수 호출 전==========")
print(peek())
print("==========peek() 함수 호출 후==========")

print_queue()
```

- `peek()`: 가장 앞에 있는 데이터 확인
- `print_queue()`: 현재 큐의 데이터와 위치 출력
- `Peek`는 데이터 삭제 없이 확인만 수행한다.

### 핵심 정리

- 큐는 FIFO 구조로, 먼저 들어온 데이터가 먼저 나간다.
- `Enqueue`는 데이터를 뒤쪽에 추가한다.
- `Dequeue`는 앞쪽의 데이터를 꺼낸다.
- `Peek`는 데이터를 삭제하지 않고 확인한다.
- `front == rear`이면 큐가 비어 있는 상태이다.
- `rear == len(print_q) - 1`이면 큐가 가득 찬 상태이다.
- 현재 코드는 앞에서부터 순서대로 사용하는 선형 큐 구조이다.










## 10월 29일

### 1. 스택(Stack)의 개념

스택은 데이터를 차곡차곡 쌓는 자료구조이다.
**LIFO(Last In, First Out)** 구조로, 마지막에 넣은 데이터가 가장 먼저 나온다.

- `Push`: 데이터를 스택에 추가
- `Pop`: 스택의 가장 위에 있는 데이터 삭제
- `Peek`: 가장 위에 있는 데이터 확인
- `top`: 스택의 가장 위에 있는 데이터 위치

### 2. 스택 초기화 함수

스택의 크기를 지정하고 데이터를 저장할 공간을 만든다.
`top`을 `-1`로 설정하여 스택이 비어 있음을 나타낸다.

```python
def init_stack(size):
    global stack, top
    stack = [None] * size
    top = -1
```

- `global stack, top`: 함수 밖의 변수를 사용
- `[None] * size`: 지정한 크기만큼 스택 생성
- `top = -1`: 스택이 비어 있는 상태

### 3. Push 함수

스택에 새로운 데이터를 추가한다.
스택이 가득 찼는지 확인한 뒤 `top`을 증가시키고 데이터를 저장한다.

```python
def push(data):
    global top
    if is_stack_full():
        return print("스택이 가득 찼습니다")
    else:
        top += 1
        stack[top] = data
        return print("Push된 데이터: " + str(data) + ", 현재 top: " + str(top))
```

- `is_stack_full()`: 스택이 가득 찼는지 확인
- `top += 1`: 데이터가 들어갈 위치로 이동
- `stack[top] = data`: 해당 위치에 데이터 저장

### 4. Pop 함수

스택의 가장 위에 있는 데이터를 삭제한다.
데이터를 변수에 저장하고 해당 위치를 비운 뒤 `top`을 감소시킨다.

```python
def pop():
    global top
    if is_stack_empty():
        return print("스택이 비어 있습니다")
    else:
        data = stack[top]
        stack[top] = None
        top -= 1
        return print("Pop된 데이터: " + str(data) + ", 현재 top: " + str(top))
```

- `is_stack_empty()`: 스택이 비어 있는지 확인
- `data = stack[top]`: 가장 위의 데이터 저장
- `stack[top] = None`: 해당 위치 비우기
- `top -= 1`: 이전 위치로 이동

### 5. 스택 가득 참 확인 함수

`top`이 스택의 마지막 인덱스와 같으면 스택이 가득 찬 상태이다.

```python
def is_stack_full():
    global top
    if top == len(stack) - 1:
        return True
    else:
        return False
```

- `len(stack)`: 스택의 전체 크기
- `len(stack) - 1`: 마지막 인덱스
- `return True`: 스택이 가득 찬 상태
- `return False`: 아직 공간이 남은 상태

### 6. 스택 비어 있음 확인 함수

`top`이 `-1`이면 스택에 데이터가 없는 상태이다.

```python
def is_stack_empty():
    global top
    if top == -1:
        return True
    else:
        return False
```

- `top == -1`: 스택이 비어 있는지 확인
- `return True`: 비어 있음
- `return False`: 데이터가 있음

### 7. Peek 함수

스택에서 데이터를 삭제하지 않고 가장 위에 있는 데이터를 확인한다.

```python
def peek():
    global top
    if is_stack_empty():
        return print("스택이 비어 있습니다. peek 불가")
    else:
        data = stack[top]
        return print("Peek된 데이터: " + str(data) + ", 현재 top: " + str(top))
```

- `data = stack[top]`: 가장 위에 있는 데이터 확인
- `Pop`과 달리 `top`을 변경하거나 데이터를 삭제하지 않는다.
- 스택이 비어 있으면 데이터를 확인할 수 없다.

### 8. 스택 상태 출력 함수

스택의 데이터를 위에서 아래 방향으로 출력한다.
`range()`의 시작값과 증가 방향을 조절해 마지막 인덱스부터 반복한다.

```python
def print_stack():
    print("=== 스택 상태 ===")
    for i in range(len(stack) - 1, -1, -1):
        print(stack[i])
    print("=================")
```

- `len(stack) - 1`: 마지막 인덱스부터 시작
- `-1`: 반복이 끝나는 기준값으로, 실제 반복에는 포함되지 않음
- `-1`의 간격: 인덱스를 1씩 감소
- `stack[i]`: 해당 위치의 데이터 출력

### 9. 스택 초기화하기

`init_stack()` 함수를 호출해 스택의 크기를 지정한다.

```python
init_stack(7)

print_stack()
```

- `init_stack(7)`: 크기가 7인 스택 생성
- `print_stack()`: 현재 스택 상태 확인

### 10. 데이터 Push 하기

`push()` 함수를 이용해 스택에 데이터를 차례대로 추가한다.
스택의 크기를 초과해 데이터를 추가하면 가득 찼다는 메시지를 표시한다.

```python
push("커피")
push("녹차")
push("꿀물")
push("레몬차")
push("밀크티")
push("오렌지주스")
push("아이스티")

push("콜라")

print_stack()
```

- 데이터를 추가할 때마다 `top`이 1씩 증가한다.
- 스택의 크기가 7이면 최대 7개의 데이터를 저장할 수 있다.
- 가득 찬 상태에서 추가하면 `Push`가 실행되지 않는다.

### 11. 데이터 Pop 하기

`pop()` 함수를 호출해 가장 위에 있는 데이터를 차례대로 삭제한다.
스택이 비어 있으면 더 이상 데이터를 삭제할 수 없다.

```python
pop()
pop()
pop()
pop()
pop()
pop()
pop()

pop()

peek()

print_stack()
```

- `pop()`: 가장 위에 있는 데이터 삭제
- 스택이 비어 있을 때 `pop()`을 호출하면 삭제하지 않는다.
- `peek()`: 데이터 삭제 없이 가장 위의 데이터 확인
- `print_stack()`: 현재 스택 상태 출력

### 핵심 정리

- 스택은 LIFO 구조로, 마지막에 들어온 데이터가 먼저 나간다.
- `Push`는 데이터를 추가하고 `Pop`은 데이터를 삭제한다.
- `Peek`는 데이터를 삭제하지 않고 확인한다.
- `top = -1`이면 스택이 비어 있다.
- `top == len(stack) - 1`이면 스택이 가득 찬 상태이다.
- 스택의 크기를 초과하거나 비어 있는 상태에서 작업하지 않도록 확인 함수가 필요하다.


## 10월 15일

### 1. 원형 연결 리스트의 개념

원형 연결 리스트(Circular Linked List)는 마지막 노드가 첫 번째 노드와 다시 연결되는 구조이다.

단순 연결 리스트는 마지막 노드의 `link`가 `None`으로 끝나지만, 원형 연결 리스트는 `head`를 가리킨다.

#### 원형 연결 리스트 구조

```text
        ┌──────────────────────────────┐
        ↓                              │
다현 → 정연 → 쯔위 → 사나 → 지효 ──────┘
```

- `data`: 노드에 저장되는 값
- `link`: 다음 노드를 가리키는 참조
- `head`: 첫 번째 노드를 가리키는 변수
- `current`: 현재 확인하는 노드
- `pre`: 현재 노드의 이전 노드

#### 단순 연결 리스트와 차이

| 구분 | 단순 연결 리스트 | 원형 연결 리스트 |
|---|---|---|
| 마지막 노드 | `None`을 가리킴 | 첫 노드를 가리킴 |
| 형태 | 일직선 구조 | 원형 구조 |
| 순회 종료 | `None`에 도달하면 종료 | 처음 노드로 돌아오면 종료 |

### 2. Node 클래스 만들기

노드는 데이터와 다음 노드의 연결 정보를 저장한다.
`Node` 클래스로 각 노드 객체를 생성할 수 있다.

```python
class Node:
    def __init__(self):
        self.data = None
        self.link = None
```

- `__init__()`: 객체가 만들어질 때 실행되는 초기화 메서드
- `self.data`: 노드에 담을 데이터
- `self.link`: 다음 노드의 위치
- `None`: 아직 값이나 연결이 지정되지 않은 상태

### 3. 노드 하나로 원형 만들기

노드가 하나뿐이면 해당 노드가 자기 자신을 가리키도록 연결한다.

```python
node1 = Node()
node1.data = "다현"
node1.link = node1
```

- `node1 = Node()`: 새 노드 생성
- `node1.data = "다현"`: 데이터 저장
- `node1.link = node1`: 자기 자신과 연결하여 원형 구조 생성

### 4. 노드 두 개 연결하기

두 번째 노드를 추가할 때는 첫 번째 노드가 두 번째 노드를 가리키고, 두 번째 노드는 다시 첫 번째 노드를 가리키게 한다.

```python
node1 = Node()
node1.data = "다현"
node1.link = node1

node2 = Node()
node2.data = "정연"

node1.link = node2
node2.link = node1
```

- `node1.link = node2`: 첫 번째 노드와 두 번째 노드 연결
- `node2.link = node1`: 두 번째 노드에서 첫 번째 노드로 연결

### 5. 여러 노드 연결하기

데이터가 여러 개일 때도 노드를 순서대로 연결하고, 마지막 노드가 첫 번째 노드를 가리키도록 설정한다.

```python
class Node:
    def __init__(self):
        self.data = None
        self.link = None

node1 = Node()
node1.data = "다현"
node1.link = node1

node2 = Node()
node2.data = "정연"
node1.link = node2
node2.link = node1

node3 = Node()
node3.data = "쯔위"
node2.link = node3
node3.link = node1

node4 = Node()
node4.data = "사나"
node3.link = node4
node4.link = node1

node5 = Node()
node5.data = "지효"
node4.link = node5
node5.link = node1
```

각 노드는 다음 노드를 가리키며, 마지막 노드의 `link`는 첫 번째 노드인 `node1`을 가리킨다.

#### 원형 연결 리스트 순회

```python
current = node1

while True:
    print(current.data, end=" ")
    current = current.link

    if current == node1:
        break
```

- `current = node1`: 첫 번째 노드부터 시작
- `current = current.link`: 다음 노드로 이동
- `current == node1`: 처음 노드로 돌아왔는지 확인
- `break`: 한 바퀴를 돌면 반복 종료

원형 구조에서는 `current is None`을 종료 조건으로 사용하면 안 된다. 마지막 노드가 `None`이 아닌 첫 번째 노드를 가리키기 때문이다.

### 6. 중간에 노드 삽입하기

정연과 쯔위 사이에 새 노드를 넣으려면 새 노드가 기존 다음 노드를 먼저 가리키게 한 뒤, 정연의 연결을 새 노드로 바꾼다.

```python
newNode = Node()
newNode.data = "재남"

newNode.link = node2.link
node2.link = newNode
```

- `newNode.link = node2.link`: 새 노드를 기존 다음 노드와 연결
- `node2.link = newNode`: 정연 노드가 새 노드를 가리키도록 변경

새 노드의 연결을 먼저 설정해야 기존 노드와의 연결이 끊어지는 것을 막을 수 있다.

### 7. 노드 삭제하기

쯔위 노드를 삭제할 때는 이전 노드가 삭제할 노드의 다음 노드를 바로 가리키게 한다.

```python
node2.link = node3.link
del(node3)
```

- `node2.link = node3.link`: 정연이 쯔위를 건너뛰고 다음 노드를 가리킴
- `del(node3)`: `node3` 변수의 참조를 삭제

다른 곳에서 해당 객체를 참조하지 않는다면 메모리 정리 대상이 될 수 있다.

### 8. 원형 연결 리스트에 사용하는 변수

| 변수 | 역할 |
|---|---|
| `memory` | 생성한 노드 객체를 보관하는 리스트 |
| `head` | 첫 번째 노드 |
| `current` | 현재 처리하는 노드 |
| `pre` | 이전 노드 |

```python
memory = []
head, current, pre = None, None, None
```

여러 변수에 같은 값을 한 번에 대입할 수 있다. `pre`는 이전 노드를 자동으로 찾는 변수가 아니므로 코드에서 직접 지정해야 한다.

### 9. 첫 번째 노드 생성하기

배열의 첫 번째 데이터를 노드에 저장한 다음, `head`로 지정하고 자기 자신과 연결한다.

```python
class Node:
    def __init__(self):
        self.data = None
        self.link = None

memory = []
head, current, pre = None, None, None

dataArray = ["다현", "정연", "쯔위", "사나", "지효"]

node = Node()
node.data = dataArray[0]
head = node
node.link = head
memory.append(node)
```

- `dataArray[0]`: 배열의 첫 번째 데이터
- `head = node`: 첫 번째 노드 지정
- `node.link = head`: 노드가 첫 번째 노드를 가리키도록 연결
- `memory.append(node)`: 노드 객체를 관리용 리스트에 저장

### 10. 두 번째 이후 노드 추가하기

첫 번째 노드가 만들어진 뒤에는 기존 노드를 `pre`에 저장하고, 새 노드를 생성해 연결한다.

```python
pre = node
node = Node()
node.data = data
pre.link = node
node.link = head
memory.append(node)
```

1. `pre = node`: 기존 노드를 이전 노드로 저장
2. `node = Node()`: 새 노드 생성
3. `node.data = data`: 데이터 저장
4. `pre.link = node`: 이전 노드와 새 노드 연결
5. `node.link = head`: 새 노드를 첫 번째 노드와 연결
6. `memory.append(node)`: 노드 객체 저장

첫 번째 노드는 `head`로 지정하고, 이후 노드는 이전 노드의 `link`를 이용해 이어 붙인다.

### 11. 원형 연결 리스트 생성 코드

배열의 데이터를 이용해 노드를 차례대로 만들고 연결하는 코드이다.

```python
class Node:
    def __init__(self):
        self.data = None
        self.link = None


def printNodes(start):
    if start is None:
        return

    current = start

    while True:
        print(current.data, end=" ")
        current = current.link

        if current == start:
            break

    print()


memory = []
head, current, pre = None, None, None

dataArray = ["다현", "정연", "쯔위", "사나", "지효"]

if __name__ == "__main__":
    node = Node()
    node.data = dataArray[0]
    head = node
    node.link = head
    memory.append(node)

    for data in dataArray[1:]:
        pre = node
        node = Node()
        node.data = data
        pre.link = node
        node.link = head
        memory.append(node)

    printNodes(head)
```

- `dataArray[1:]`: 첫 번째 데이터를 제외한 나머지 데이터
- `pre.link = node`: 이전 노드와 새 노드 연결
- `node.link = head`: 새 노드가 첫 번째 노드를 가리키도록 설정
- `printNodes(head)`: 첫 노드부터 원형 리스트 순회

### 12. 원형 연결 리스트 순회 함수

원형 연결 리스트는 처음 노드로 돌아왔을 때 반복을 끝내도록 조건을 설정한다.

```python
def printNodes(head):
    if head is None:
        return

    current = head

    while True:
        print(current.data, end=" ")
        current = current.link

        if current == head:
            break

    print()
```

- `head is None`: 리스트가 비어 있는지 확인
- `current = head`: 첫 노드에서 순회 시작
- `current = current.link`: 다음 노드로 이동
- `current == head`: 처음 노드로 돌아왔는지 확인
- `break`: 반복문 종료

### 13. 노드 삽입과 삭제

삽입은 새 노드를 앞뒤 노드 사이에 연결하고, 삭제는 이전 노드가 삭제할 노드의 다음 노드를 가리키도록 수정한다.

#### 삽입 코드

```python
newNode.link = pre.link
pre.link = newNode
```

새 노드가 기존 다음 노드를 가리키게 한 다음, 이전 노드가 새 노드를 가리키도록 연결한다.

#### 삭제 코드

```python
pre.link = current.link
```

이전 노드가 삭제할 노드를 건너뛰고 다음 노드로 연결되게 한다.

첫 번째 노드나 마지막 노드를 삽입·삭제할 때는 `head`와 마지막 노드의 연결도 함께 확인해야 한다.

### 핵심 정리

- 원형 연결 리스트는 마지막 노드가 첫 번째 노드를 가리킨다.
- 노드는 `data`와 `link`로 구성된다.
- `head`는 첫 번째 노드를 가리킨다.
- 삽입과 삭제는 데이터 이동이 아니라 링크 변경으로 처리한다.
- 원형 구조는 처음 노드로 돌아왔는지 확인해 반복을 종료한다.



# 10 08일(5주차)
## 단순 연결 리스트의 일반 구현,응용
### 노드(Node) 클래스 정의
class Node:
    def __init__(self):
        self.data = None
        self.link = None
### 연결 리스트 순회 및 출력 함수 (printNodes)
### is not None = != None
def printNodes(start_node):
    current = start_node

    if current == None:
        return

    print(current.data, end=' ')

    while current.link != None: # is not Node = ! = Node
        current = current.link
        print(current.data, end=' ')

    print()
### 노드 삽입 함수 (inserNone)
def inserNone(findData, inserData):
    global memory, head, current, pre
    current = head
    
### 첫 번째 노드(head) 데이터가 찾는 데이터와 일치할 경우 (맨 앞 삽입)
    if current.data == findData:
        node = Node()
        node.data = inserData
        node.link = head
        head = node
        return

### 전역 변수 선언 및 메인 실행부 (__main__)
# 전역 변수 선언
memory = []
head, current, pre = None, None, None
dataArray = ['다현', '정연', '쯔위', '사나', '지효']


if __name__ == "__main__":

### 첫 번째 노드 생성 및 head 지정
    node = Node()
    node.data = dataArray[0]
    head = node
    memory.append(node)

### 반복문과 배열을 이용한 전체 노드 생성 및 연결
    for data in dataArray[1:]:
        pre = node
        node = Node()

        node.data = data
        pre.link = node
        memory.append(node)

### 전체 리스트 출력
    printNodes(head)

### 노드 삽입 테스트
    inserNone("다현", "화사")
    printNodes(head)
    inserNone("사나", "다현")
    printNodes(head)
    inserNone("재남", "문별")
    printNodes(head)

### 리스트를 순회하며 중간 노드 탐색
    while current.link != None:
        pre = current
        current = current.link
        if current.data == findData:
            # (학습 참고: 원본 코드의 node = None() 오타 및 중간 삽입 로직 디버깅 필요 영역)
            node = Node() 
            node.data = inserData
            node.link = head 
            head = node
            return

### 리스트 끝까지 탐색했으나 찾는 데이터가 없는 경우 (맨 뒤에 추가)
    node = Node()
    node.data = inserData
    current.link = node


# 10월 01일(4주차)
## 선형 리스트 활용
9월 24일 (4주차)
### 데이터 Swap temp를 이용해 리스트의 두 데이터 위치 교환

### 리스트 생성과 출력 append(), for, len(), range()를 이용해 리스트 생성 및 전체 출력
kakao = ["가나", "다라", "마바", "사아","자차"]
temp = kakao[4]
print(kakao)
kakao.append("삽입")
print(kakao)
kakao[4] = kakao[5]
kakao[5] = temp
temp = kakao[3]
print(kakao)
kakao[3] = kakao[4]
kakao[4] = temp
print(kakao)

### append(), for, len(), range()를 이용해 리스트 생성 및 전체 출력
kakao = []
kakao_len = len(kakao)
kakao.append("다현")
kakao.append("정연")
kakao.append("쯔위")
kakao.append("사나")
kakao.append("지효")


### 연결 리스트의 기본 구조와 삽입·삭제

for i in range(len(kakao)):
    print(kakao[i],end=', ')

# None 클래스 정의
class Node:
    def __init__(self):
        self.data = None
        self.link = None
        

# 노드 생성, 첫 번째 노드라서 ilnk는 None으로 설정
node1 = Node()
node1.data = "다현"

node2 = Node()
node2.data = "쯔위"
node1.link = node2

node3 = Node()
node3.data = "정연"
node2.link = node3

node4 = Node()
node4.data = "사나"
node3.link = node4

node5 = Node()
node5.data = "지효"
node4.link = node5

print(node1.data, end=', ')
print(node1.link.data, end=', ')
print(node1.link.link.data, end=', ')
print(node1.link.link.link.data, end=', ')
print(node1.link.link.link.link.data, end=', ')

print("\n\n연결리스트 출력")
current = node1
print(current.data, end=', ')
while current.link is not None: # is not Node > != None
    current = current.link
    print(current.data, end=', ')

new_node = Node()
new_node.data = "제남"
new_node.link = node3 # 쯔위 노드
node2.link = new_node

print("\n\n연결리스트 출력")
current = node1
print(current.data, end=', ')
while current.link is not None: # is not Node > != None
    current = current.link
    print(current.data, end=', ')

node2.link = node3 # 쯔위 노드
del(new_node)
print("\n\n연결리스트 출력")
current = node1
print(current.data, end=', ')
while current.link is not None: # is not Node > != None
    current = current.link
    print(current.data, end=', ')





## 9월 17일 (3주차)
### 파이썬 기본 출력과 리스트 인덱싱,임시 변수를 활용한 데이터 삽입 및 스왑 살습
---
kakao = ["가나", "다라", "마바", "사아","자차"]
print(kakao)
kakao.append(None)
print(kakao)
kakao[5] = kakao[4]
kakao[4] = None
print(kakao)
kakao[4] = kakao[3]
kakao[3] = None
print(kakao)
kakao[3] = "삽입"
print(kakao)
kakao[3] = None
print(kakao)
kakao[3] = kakao[4]
kakao[4] = None
print(kakao)
kakao[4] = kakao[5]
kakao[5] = None
print(kakao)
---

kakao = ["가나", "다라", "마바", "사아","자차"]
temp = kakap[4]
print(kakao)
kakao.append("삽입")
print(kakao)
kakao[4] = kakao[5]
kakao[5] = temp
temp = kakao[3]
print(kakao)
kakao[3] = kakao[4]
kakao[4] = temp
print(kakao)

# 9월10일 (2주차)
# h1 태그
## h2 태그
### h3 태그
...
###### h6 태그
밑줄
---
*이텔리체*
**볼드**
***이텔릭+볼드***
~~취소선~~

1. 감자
1. 옥수수
500. 배추

* 감자
* 옥수수
* 배추
    * 배추 김치
        * 신김치
```java
public class HelloWorld {
    public static void main(String[] args) {
        // 화면에 문장을 출력합니다
        System.out.println("Hello, Java!");
        
        int age = 20;
        String name = "홍길동";
        
        System.out.println(name + "의 나이는 " + age + "살입니다.");
    }
}
```py
score = 85

if score >= 80:
    print("A등급입니다.")
else:
    print("B등급 이하입니다.")
```


### 링크
[youtube 바로가기](https://www.youtube.com "youtube 바로가기")


[코드 블럭](#코드-블럭 "코드블럭 예제")

![깃 로고](./image.png "git logo")