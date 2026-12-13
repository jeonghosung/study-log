# Dataset, DataLoader와 학습/평가 루프 정리

## 1. 재현성과 데이터 분할 (`seed` & `transforms`)
- `torch.Generator().manual_seed(42)` 등으로 난수 시드를 고정해야 데이터 분할이나 실험 결과를 다시 재현할 수 있다.
- 데이터 증강(`RandomCrop`, `RandomHorizontalFlip` 등)은 학습 데이터에만 적용하고, 검증/테스트 데이터에는 결정적인 전처리(`ToTensor`, `Normalize`)만 적용한다.

## 2. `DataLoader`와 텐서 shape 확인
- `DataLoader`는 `Dataset`에서 샘플을 묶어 미니배치 `(batch_size, channels, height, width)` 형태로 꺼내 준다.
- 학습용은 `shuffle=True`, 검증/평가용은 `shuffle=False`로 두는 것이 일반적이며, `next(iter(train_loader))`로 배치 shape을 먼저 확인하는 습관이 중요하다.

## 3. 학습(`train()`) vs 평가(`eval()`) 루프 핵심
- 학습 시 `model.train()`을 호출해야 `BatchNorm2d`의 `running_mean`/`running_var` 갱신과 `Dropout`이 정상 동작한다.
- `optimizer.zero_grad()` → `loss.backward()` → `optimizer.step()` 순서로 그래디언트 초기화, 역전파, 파라미터 갱신을 수행한다.
- 평가/검증 시에는 `model.eval()`과 `with torch.no_grad():`를 사용해 불필요한 그래디언트 추적을 막고 추론 모드로 동작하게 한다.

## 4. 배치 shape 점검과 추론 디버깅
- `next(iter(train_loader))`로 한 배치의 텐서 shape과 dtype을 먼저 확인하면 차원 불일치 오류를 빠르게 잡을 수 있다.
- `model.eval()`은 `BatchNorm2d`가 누적된 `running_mean`/`running_var`를 고정 사용해 추론하고 `Dropout`을 비활성화하며, `torch.no_grad()`는 그래디언트 추적을 꺼서 메모리와 연산 시간을 줄인다.
