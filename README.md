# study-log

대학원 랩실 프로젝트 지원 대비 및 PyTorch·Git 학습 기록 저장소

## 폴더 구조 및 노트 목록

### `python-pytorch/`
- `01_resnet_basicblock.md`: 잔차 연결(`F(x) + x`), `shortcut` (`1x1 Conv`), `AdaptiveAvgPool2d((1, 1))`
- `02_transfer_learning.md`: 사전학습 가중치 활용, `requires_grad` 동결 vs 전체 학습, `model.fc` 교체
- `03_dataloader_and_loop.md`: 시드 고정, 전처리 분리, `DataLoader` shape 점검, `train()`/`eval()` 및 `no_grad()`
- `04_checkpoint_and_leakage.md`: 최고 모델(`best.pt`) 저장과 테스트셋 데이터 누수 방지

### `code-reading/`
- `resnet_design_notes.md`: `BasicBlock`/`shortcut`, `AdaptiveAvgPool2d`, 전이학습 구조의 설계 의도
- `transfer_learning_structure.md`: 단계별 모델 구성, 전이학습 비교 및 데이터 전처리 분리 이유

### `git-vscode/`
- `git-workflow-cheatsheet.md`: Git 기본 명령어, 브랜치/동기화 습관, VS Code 활용 메모
