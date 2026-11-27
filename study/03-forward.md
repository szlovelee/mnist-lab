[⬅ 목차](./00-overview.md)

---

# 3. 순전파와 출력층
> - 계단·시그모이드·ReLU 활성화 함수
> - 행렬곱을 이용한 순전파와 항등·softmax 출력층
> - MNIST 배치 추론과 logits·확률·예측

---

## 실습 체크리스트
> 직접 계산·구현·실행한 뒤에만 체크합니다. (출처: `STUDY_PLAN.md`)

- [ ] `Affine.forward`를 구현하고 해당 테스트를 통과한다.
- [ ] `ReLU.forward`를 구현하고 해당 테스트를 통과한다.
- [ ] `784 → 128 → 10`의 배열 모양과 막힌 점을 `LEARNING_LOG.md`에 적는다.

---

<p align="right">
  <a href="./02-perceptron.md">⬅ 이전 장</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="./04-loss.md">다음 장 ➡</a>
</p>
