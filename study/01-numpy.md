[⬅ 목차](./00-overview.md)

---

# 1. NumPy 배열과 행렬곱
> - 파이썬 함수·클래스와 NumPy 배열의 차원·shape
> - 원소별 연산, 브로드캐스트, 축별 집계와 행렬곱
> - Matplotlib으로 배열 데이터 시각화

---

## 파이썬과 클래스
- 학습 이유 : `Affine`, `ReLU` 같은 계층이 모두 파이썬 클래스로 구성됨
- **클래스** : 데이터(상태)와 그 데이터를 다루는 함수(메서드)를 하나로 묶은 틀
  - `__init__` : 객체를 만들 때 한 번 실행되는 준비 함수
  ``` python
  class Multiply:
      def __init__(self, w):      # 객체를 만들 때 한 번 실행됨
          self.w = w              # self.w: 이 객체가 기억하는 값(상태)

      def forward(self, x):       # 메서드: 객체가 가진 값을 쓰는 함수
          return x * self.w

  layer = Multiply(3)             # __init__(self, 3) 실행 → layer.w == 3
  print(layer.forward(5))         # 15
  print(layer.forward(10))        # 30  ← 같은 layer가 w=3을 기억하고 있음
  ```
  - `self` : 지금 이 객체 자신
  - 일반 함수는 호출이 끝나면 안에서 쓴 값이 사라지지만, 객체는 `self.w`를 계속 들고 있음
  - 이 프로젝트의 `Affine`은 구조가 똑같음. `__init__`에서 가중치 `W`와 편향 `b`를 받아 저장하고 사용

---

## 배열이란
#### NumPy와 `ndarray`
- **NumPy** : 숫자 배열을 빠르고 간단하게 계산하게 해주는 라이브러리
- `ndarray` : n-dimensional array. NumPy에서 사용하는 배열의 타입 이름
  - `np.array(리스트)`로 파이썬 리스트를 `ndarray`로 바꿀 수 있음
- 리스트와의 비교
  - 리스트 방식
    ``` python
    a = [1, 2, 3]
    b = [10, 20, 30]
    print(a + b)                          # [1, 2, 3, 10, 20, 30]  ← 합이 아니라 이어 붙이기

    print([x + y for x, y in zip(a, b)])  # [11, 22, 33]  ← 직접 순회해야 함
    ``` 
  - NumPy 방식
    ``` python
    import numpy as np                    # np라는 이름으로 불러오는 것이 관례

    a = np.array([1, 2, 3])
    b = np.array([10, 20, 30])
    print(a + b)                          # [11 22 33]  ← 반복문 없이 원소별 덧셈
    print(type(a))                        # <class 'numpy.ndarray'>
    ```
#### `dtype`
- `dtype` : 배열의 모든 원소가 공유하는 자료형 (정수인지 실수인지, 몇 비트인지)
  ``` python
  a = np.array([1, 2, 3])
  b = np.array([1.5, 2, 3])
  print(a.dtype, b.dtype)      # int64 float64
  ```
  - `a`의 원소는 모두 정수라 `int64`
  - `b`에는 실수 `1.5`가 하나 섞여 있어서 배열 전체가 `float64`로 통일됨. (2, 3도 2.0, 3.0으로 저장)
- 배열 하나에는 `dtype`이 **하나 뿐**이다
  - 정수 배열은 실수를 받아도 소수점이 버려짐
    ``` python
    c = np.array([1, 2, 3])      # int64
    c[0] = 9.7
    print(c)                     # [9 2 3]  ← 9.7이 9로 잘림
    ```
  - 정수 배열은 나누면 실수 배열이 됨
    ``` python
    print(a / 2, (a / 2).dtype)  # [0.5 1.  1.5] float64  
    ```
  - `dtype` 지정 가능
    ``` python
    np.array([1, 2, 3], dtype=np.float32).dtype   # float32
    ```
- 중요성
  - 가중치와 기울기는 소수점이 있는 값 → 실수 `dtype`이어야 함.
  - 이미지 같은 입력 데이터는 보통 정수(0~255)로 저장됨. → 계산에 쓰기 전에 실수로 바꿔야 함
  - `float32`와 `float64`는 정밀도와 메모리의 절충임. 
  - 문자열이 섞이면 전무 문자열로 바뀜. `np.array([1, 'a', 3.5])` → `['1' 'a' '3.5']`

#### 차원(`ndim`)과 `shape`
- `shape` : 배열이 각 방향으로 몇 칸씩인지 튜플로 적은 것
- `ndim` : 그 튜플의 길이(방향 수 = 차원 수)
- 예시
  ``` python
  v = np.array([1, 2, 3])
  m = np.array([[1, 2, 3],
                [4, 5, 6]])

  print(v.ndim, v.shape)   # 1 (3,)
  print(m.ndim, m.shape)   # 2 (2, 3)
  ```
  - shape의 요소들은 바깥 대괄호부터 한 겹씩 들어가면서 셈
  - 1차원의 경우, 하나의 요소만 괄호 안에 담게될 경우 "튜플" 성립이 안 됨 (튜플의 정체성은 콤마임) → (n,)로 표기

#### 원소 접근과 슬라이싱
- **인덱스** : 대괄호 안의 위치, 배열에서 값을 꺼낼 때 사용
  - 음수는 뒤에서부터
  - N차원에서는 쉼표로 구분함 (`m[0, 1]`)
- **슬라이싱** : 배열의 일부를 잘라냄. 범위(`시작:끝`)를 쓰면 됨.
  - 좌측 생략 : 처음부터
  - 우측 생략 : 끝까지
  - 끝은 exclude
  - N차원에서는 쉼표로 구분함 (`m[1:, :2]`)
- **중요** : 슬라이싱은 복사가 아니라, 같은 데이터의 뷰임. 진짜 복사본이 필요하면 copy 함수 사용
  ``` python
  v = np.array([10, 20, 30, 40, 50])
  s = v[1:4]
  s[0] = 999
  print(v)            # [10 999 30 40 50] ← 원본 v가 바뀜!

  c = v[1:4].copy()   # 진짜 복사본이 필요하면 .copy()
  c[0] = 0
  print(v)            # [10 999 30 40 50] ← 원본 그대로
  ```
- `m[:, 1]` : 모든 행의 1열로 해석됨
  - 대괄호에서는 쉼표를 기준으로 다 나눠서 생각할 수 있음.
  - 2차원 배열에서 대괄호 앞 `:`는 "모든 행"으로 해석됨
  - 2차원 배열에서 대괄호 뒤 `1`은 열이 됨

---

## 배열 연산
#### 원소별 연산
- 모양이 같은 두 배열에 사칙연산 기호를 쓰면 **같은 위치의 원소**끼리 계산함
- 두 배열 `a`, `b`에 대해 `a * b`는 *행렬곱이 아님*. (행렬곱은  `@`기호)
- 모양이 다르다면? → 오류 발생 
  ``` python
  np.array([1, 2, 3]) + np.array([1, 2])
  # ValueError: operands could not be broadcast together with shapes (3,) (2,)
  ```
- 장점 : 원소별 연산을 반복문 없이 가능하게 해줌 (신경망 계산에서 유리)

#### 브로드캐스트
- 모양이 다른 두 배열을 연산할 때, 작은 쪽을 자동으로 복제해서 큰 쪽의 모양에 맞춰주는 규칙
  ``` python
  X = np.array([[1, 2, 3],
                [4, 5, 6]])      # shape (2, 3)
  b = np.array([10, 20, 30])     # shape (3,)

  X + b
  # [[11 22 33]
  #  [14 25 36]]                 # shape (2, 3)
  ```
- 규칙 : 모양을 오른쪽 끝부터 맞춰서 봄
  - 예시 : (2, 3)과 (3,)을 오른쪽 끝에 정렬
  - 마지막 축이 3과 3으로 같음
  - 맞으면 그대로 맞고, 한 쪽이 1이거나 아예 없으면 그 쪽이 다른쪽 크기로 늘어남
  - 같지도 않고 **1도 아니면 오류**임
- 필요성 : 신경망의 한 층은 `x @ W + b`인데, `x @ W`는 2차원, `b`는 1차원 → 브로드캐스트로 모든 행에 같은 편향 적용

#### 행렬곱 : `@`와 shape 규칙
- 행렬곱 `A @ B` : `A`의 각 행과 `B`의 각 열을 짝지어, 대응하는 원소끼리 모두 곱한 뒤 더한 값
  ``` python
  A = np.array([[1, 2, 3],
                [4, 5, 6]])        # shape (2, 3)
  B = np.array([[1, 0],
                [0, 1],
                [1, 1]])           # shape (3, 2)

  A @ B
  # [[ 4  5]
  #  [10 11]]                      # shape (2, 2)
  ```
- shape 규칙 : 앞 배열의 마지막 축과 뒤 배열의 첫 축이 같아야 함
  ``` text
  (2, 3)   @   (3, 2)  →  (2, 2)
      └ 같아야 함 ┘
  ```
  - 행렬곱의 결과는 맞춘 축을 제외한 앞의 첫 축과 뒤의 마지막 축이 남아 (2, 2)가 됨
  - 일반화하면 `(N, A) @ (A, M) → (N, M)`
- **중요** : `A @ B`와 `B @ A`는 다른 결과

#### `axis`별 집계
- sum, max, argmax같은 집계 함수에 axis를 주면, 그 축 방향으로 값들을 합치거나 하나로 골라서 그 축이 사라진 배열을 돌려줌
  ``` python
  M = np.array([[1, 5, 3],
                [4, 2, 6]])          # shape (2, 3)

  M.sum()          # 21              ← axis 없음: 전체를 하나로
  M.sum(axis=0)    # [5 7 9]   shape (3,)
  M.sum(axis=1)    # [ 9 12]   shape (2,)

  M.max(axis=0)       # [4 5 6]    ← 각 열의 최댓값
  M.max(axis=1)       # [5 6]      ← 각 행의 최댓값
  M.argmax(axis=0)    # [1 0 1]    ← 각 열에서 최댓값이 있는 위치(행 번호)
  M.argmax(axis=1)    # [1 2]      ← 각 행에서 최댓값이 있는 위치(열 번호)
  M.argmax()          # 5          ← axis 없음: 펼쳤을 때의 위치
  ```
- `TIP` : 결과는 shape에서 해당 axis의 숫자를 지운 것과 같음 (이걸 확인하는 습관이 실수를 줄여줌)
- 필요성 : MNIST 예측에서 직접 쓰임. 점수 판별에서 사용

---

## 시각화
- Matplotlib : 배열의 값을 그래프나 이미지로 그려주는 라이브러리 (숫자를 눈으로 확인하는 도구)
- 선 그래프 : x와 y가 같은 길이의 배열이면 점들을 이어줌
  ``` python
  import numpy as np
  import matplotlib.pyplot as plt

  x = np.arange(0, 6, 0.1)    # 0부터 6 전까지 0.1 간격 → shape (60,)
  y = np.sin(x)               # 원소별로 sin 적용 → shape (60,)

  plt.plot(x, y, label="sin")
  plt.plot(x, np.cos(x), linestyle="--", label="cos")
  plt.xlabel("x")
  plt.ylabel("y")
  plt.title("sin & cos")
  plt.legend()
  plt.show()
  ```
  ![결과](/study/imgs/Figure_1-1.png)
  - `np.arange(시작, 끝, 간격)` : 끝 전까지의 등간격 배열을 만듦. (끝은 포함하지 않음)
  - `np.sin(x)` : 배열 전체에 한 번 적용. 원소별 연산 & 반복문 없음
  - `plt.plot(x, y)` : 각 배열에서 같은 인덱스끼리 짝지어 점을 구성하고, 선을 그림
- ReLU 미리보기 : 0보다 작으면 0, 아니면 그대로인 활성화 함수
  ``` python
  import numpy as np
  import matplotlib.pyplot as plt

  x = np.arange(-5, 5, 0.1)
  y = np.maximum(0, x)
  plt.plot(x, y)
  plt.show()
  ```
  ![결과](/study/imgs/Figure_1-2.png)

---

## 실습 체크리스트
> 직접 계산·구현·실행한 뒤에만 체크합니다. (출처: `STUDY_PLAN.md`)

- [x] NumPy 배열·shape·브로드캐스트 예제를 직접 실행한다.
- [x] 작은 배열 두 개로 `x @ W`의 결과 shape를 적어 본다. (STUDY_PLAN 1번)

---

<p align="right">
  <a href="./00-overview.md">⬅ 목차</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="./02-perceptron.md">다음 장 ➡</a>
</p>
