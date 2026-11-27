[⬅ 목차](./00-overview.md)

---

# 6. 가중치 갱신과 학습 루프
> - 미니배치 학습 순서와 학습률
> - SGD·Momentum·AdaGrad·Adam, Xavier·He 초기화와 배치 정규화
> - 과적합·가중치 감소·드롭아웃·하이퍼파라미터 선택

---

## 실습 체크리스트
> 직접 계산·구현·실행한 뒤에만 체크합니다. (출처: `STUDY_PLAN.md`)

- [ ] `SGD.update`를 구현하고 테스트한다.
- [ ] `train()`의 Forward → Loss → Backward → Update를 연결하고 학습 Smoke 테스트를 확인한다.
- [ ] (참고) Momentum 이후 기법은 읽기만 한다. 필수 구현 범위가 아니다.

---

<p align="right">
  <a href="./05-backward.md">⬅ 이전 장</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="./07-verification.md">다음 장 ➡</a>
</p>
