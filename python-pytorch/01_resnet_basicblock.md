# ResNet BasicBlock 정리

## 1. 핵심 아이디어: 잔차 연결 (`F(x) + x`)
- 입력 `x`를 그대로 더해주는 지름길(`shortcut`)을 두어, 출력 전체가 아니라 입력 대비 변화량(잔차, Residual)만 학습하도록 만든 구조
- 깊은 신경망에서 역전파 시 기울기가 소실되는 현상을 완화하는 데 핵심적인 역할

## 2. `shortcut`이 필요한 경우
- 입력 `x`와 두 번의 Conv를 거친 출력 `out`의 텐서 shape(채널 수, 높이·너비)이 같으면 `x`를 그대로 더함
- `stride=2`로 크기를 줄이거나 채널 수(`in_channels` → `out_channels`)가 바뀔 때는 shape을 맞추기 위해 `1x1 Conv + BatchNorm` (필요시 `stride=2`)을 적용함

## 3. 주의할 점
- `out + shortcut(x)`로 잔차를 먼저 더한 뒤에 마지막 `ReLU`를 적용함

## 4. `AdaptiveAvgPool2d((1, 1))`와 분류기(`fc`)
- 마지막 feature map을 `(1, 1)` 크기로 평균 풀링해 채널 수 `C`에 맞춘 고정 길이 벡터 `(B, C)`로 만든다.
- 입력 해상도나 앞단 공간 크기 변화에 덜 의존하게 만들어 분류기(`fc`) 입력 차원을 일정하게 유지한다.

## 5. 실습 메모
- `stride=2` 또는 채널 변경 시 `shortcut`에 `1x1 Conv + BatchNorm`이 들어가고, `AdaptiveAvgPool2d((1, 1))` 뒤 `flatten`을 거쳐 `fc`로 이어지는 흐름을 기준으로 이해한다.
