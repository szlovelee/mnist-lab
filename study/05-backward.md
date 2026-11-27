[⬅ 목차](./00-overview.md)

---

# 5. 역전파와 기울기 확인
> - 계산 그래프·국소적 미분·연쇄법칙
> - 덧셈·곱셈·ReLU·시그모이드·Affine·SoftmaxWithLoss의 backward
> - 수치 미분과 역전파 결과의 비교: gradient check

---

## 실습 체크리스트
> 직접 계산·구현·실행한 뒤에만 체크합니다. (출처: `STUDY_PLAN.md`)

- [ ] 연쇄법칙을 작은 예제로 손으로 계산한다.
- [ ] `SoftmaxWithLoss.backward` → `ReLU.backward` → `Affine.backward`를 하나씩 구현·테스트한다.
- [ ] gradient check 결과와 이해한 수식·shape를 `LEARNING_LOG.md`에 적는다.

---

<p align="right">
  <a href="./04-loss.md">⬅ 이전 장</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="./06-training.md">다음 장 ➡</a>
</p>
