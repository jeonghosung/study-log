# ResNet18 전이학습 정리

## 1. 핵심 개념: 사전학습 가중치 활용
- `ResNet18_Weights.IMAGENET1K_V1` 등 미리 학습된 가중치를 가져와 새 작업에 활용하는 방식
- 출력 클래스 수에 맞게 마지막 분류기(`model.fc`)를 새 `nn.Linear`로 교체함

## 2. 전체 학습 vs 백본 동결(`requires_grad = False`) 후 `fc` 학습
- **백본 동결 후 `fc` 학습**: 기존 특징 추출기 가중치를 고정하고 분류기 위주로 학습하므로, 데이터가 적거나 학습 시간이 짧을 때 과적합 방지와 속도 면에서 유리함
- **전체 파라미터 학습**: 대상 도메인이 기존 사전학습 데이터와 차이가 크고 데이터가 충분할 때 표현력을 더 끌어올릴 수 있지만, 연산량과 과적합 위험을 함께 관리해야 함
- 옵티마이저에는 학습 대상 파라미터(`requires_grad=True`)만 넘겨 불필요한 갱신을 피함

## 3. 주의할 점
- 평가/검증 시 `model.eval()`과 `torch.no_grad()`를 사용해 `BatchNorm2d` 통계 갱신과 `Dropout` 활성화를 막아야 함
  
## 4. `model.fc` 교체와 옵티마이저 연결
- 출력 클래스 수에 맞춰 `model.fc`를 새 `nn.Linear(in_features, num_classes)`로 교체하면 새로 만든 레이어는 기본적으로 `requires_grad = True` 상태가 된다.
- 옵티마이저에는 `p.requires_grad`가 `True`인 파라미터만 넘겨 고정된 백본 파라미터의 불필요한 갱신을 피한다.
