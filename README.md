# Toward Defect-Preserving Image Restoration for Industrial Inspection

**복원 화질이 좋아지면 이상 탐지도 좋아지는가 — ×4 초해상도 복원, 정상 특징 Bank 정합성 및 스마트폰 촬영 품질 제어**

서강대학교 전자공학과 디자인프로젝트(종합설계) **Team 2** (지도교수: 강석주 교수님)

[![Report](https://img.shields.io/badge/Report-Team_2_PDF-b31b1b)](results/report/team-2-report.pdf)
[![Poster](https://img.shields.io/badge/Poster-A0_Final_PDF-1f4e79)](results/report/team-2-a0-poster-final.pdf)
[![Figures](https://img.shields.io/badge/Figures-Gallery-2e7d32)](results/FIGURES.md)
[![Data](https://img.shields.io/badge/Data-Bank_28_%7C_PCB_%7C_Phone_50-6a1b9a)](results/README.md)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

---

## 핵심 질문과 요약

산업 비전 검사에서 저해상도·노이즈·저조도·초점 흐림으로 열화된 영상을 초해상도(SR) 모델로 복원하면 PSNR·SSIM 같은 화질 지표는 올라간다. 그러나 **화질 개선이 미세 결함 보존이나 실제 양산 운영점(미검·오검) 개선으로 이어지는지**는 별도로 검증해야 한다.

본 저장소는 공개 벤치마크(**MVTec AD Hazelnut·Screw**, **VisA PCB**)와 **스마트폰·이중 조명 실물 기판 시제품(개발 24장 + 별도 평가 50장, 블라인드 2인 판독)**을 하나의 재현 가능한 검증 체계로 연결해 다음 네 가지를 정량 규명했다.

| 핵심 영역 | 검증 내용 | 주요 정량 결과 (원본 CSV 기준) | 근거 자료 |
| :--- | :--- | :--- | :--- |
| **1. 화질 ≠ 탐지 이중 검증** | 평균(`pooled`) 개선 속 개별 결함 악화 및 LR 노이즈(`σ15`) 역전 규명 | Hazelnut pooled AU-PRO `0.819 → 0.843`이나 개별 결함 **30/70장(42.9%) 악화** (`suppression` 14 · `geometry candidate` 16)<br>LR 노이즈 `σ15`에서 SwinIR − Bicubic **전 반복 악화** (`-0.046 ~ -0.079` Hazelnut, `-0.037 ~ -0.046` Screw) | [Hazelnut 요약](analysis/hazelnut/summary.md)<br>[노이즈 반복 분석](analysis/realistic_degradation/RESULT.md) |
| **2. Bank × Query 도메인 정합** | 정상 특징 Bank(원본·SwinIR·Bicubic) × 검사 입력(Bicubic·SwinIR) **28조건** 교차 검증 | Screw(seed 11, 256 fit): SwinIR 입력에 SwinIR Bank 정합 시 **Image AUROC `0.671 → 0.916` (+0.245)**, pooled AU-PRO `0.853 → 0.938` (paired `+0.076`, 95% CI `[0.057, 0.097]`)<br>Bicubic Bank에 PSNR **+2.44 dB** 높은 SwinIR 입력 적용 시 **Image AUROC `0.934 → 0.726` (-0.208)** | [Bank 28조건 CSV](results/data/bank/bank-domain-28.csv)<br>[확장 교차 검토](analysis/jihyuk_bicubic_bank_return_20261117/REVIEW.md) |
| **3. 고해상도 PCB 타일링 & 운영점** | VisA PCB 1,101장 224 네이티브 타일링 경량화 및 `q0.99` 고정 운영점 미검 전환 분석 | **324개 8-연결 결함 성분 100% 보존**, Bank 용량 **`103.503 GiB → 1.000 GiB` (99% 경량화)**<br>테스트 200장(정상 100·결함 100): SwinIR은 pooled AU-PRO `0.939 → 0.944`, 오검 `3% → 1%`이나 **미검률 `29% → 46%` (+17%p)** (TP→FN 25건, FN→TP 8건; Image AUROC Clean `0.971` / Bicubic `0.968` / SwinIR `0.954`) | [PCB 코호트 결과](analysis/pcb_full_cohort/RESULT.md)<br>[점수·운영점 진단](analysis/image_score_diagnosis/REPORT.md)<br>[판정 전환 CSV](results/data/visa/decision-changes.csv) |
| **4. 저비용 실물 품질 제어 시제품** | 스마트폰 1대 + 책상 조명(`L0/L1`) 품질 게이트(`v0.3`) · 조건부 대체 촬영(`C2`) · 블라인드 2인 판독 | 평가 세션 50장(평가 46장, 23사이클): 고정 `v0.3` 정렬 성공 `15/46 (32.6%)` → 동일 조명 참조 정렬(개발 변형) **`38/46 (82.6%)`**, REVIEW `11 → 1건`<br>의도적 열화 10쌍: 대체 조명 후 2인 모두 '잘 보임' 합의 **`0/10 → 5/10 (50%)`**, 양측 흐림(`31→32`) 사람–자동 `REVIEW` 100% 일치 | [실물 50장 자료](results/data/phone/)<br>[블라인드 판독 CSV](results/data/phone/human-readability-46.csv)<br>[열화 10쌍 CSV](results/data/phone/capture-pairs-10.csv) |

---

## 주요 시각 결과

### 1) 평균 개선 속 개별 악화 & 노이즈 역전 / Bank × Query 도메인 정합
| Hazelnut 개별 악화 & LR 노이즈(σ15) 역전 | Screw 정상 Bank × 검사 입력 6조합 비교 |
| :---: | :---: |
| ![Hazelnut 개별 악화와 노이즈 역전](results/figures/overview/benchmark.png) | ![Screw Bank 도메인 비교](results/figures/overview/bank-domain.png) |

![동일 SwinIR 입력에서 원본 Bank vs SwinIR Bank 이상 지도](results/figures/overview/bank-fixed-query-screw.png)

### 2) VisA PCB 고정 운영점(`q0.99`) 미검 전환 사례
![VisA PCB 036번 Bicubic 검출에서 SwinIR 미검 전환](results/figures/visa/operating-point/pcb_anomaly_036.png)

> 036번은 기존 9사례 공간 분석과 연결된 대표 `Bicubic → SwinIR` 전환 사례이며, 원본과 Bicubic 모두 검출되었다가 SwinIR에서만 미검된 대표 사례(PCB 019번)를 포함한 전체 4사례는 [VisA PCB 사례 모음](results/figures/visa/README.md)에 정리되어 있다.

### 3) 스마트폰 · 이중 조명 실물 시제품 (`C2` 조건부 대체 촬영 & 50장 평가)
| 실물 검사 파이프라인 (`v0.3` + 조건부 대체 조명 `C2`) | 평가 세션 23사이클 최종 판정 (고정 `v0.3` vs 동일 조명 정렬) |
| :---: | :---: |
| ![실물 검사 흐름](results/figures/overview/station-flow.png) | ![50장 평가 결과](results/figures/overview/eval-outcomes.png) |

![실물 저조도 첫 촬영 → 대체 조명 L1 → 동일 조명 정렬 → 모사 이물 NG 검출](results/figures/overview/lowlight-retake-closeup.png)

---

## 문서 및 근거 자료 안내

최종결과보고서와 포스터의 모든 수치·그림은 아래 공개 파일과 직접 연결된다.

| 분류 | 경로 | 설명 |
| :--- | :--- | :--- |
| **보고서·포스터** | [`results/report/`](results/report/) | 상세 결과보고서([PDF](results/report/team-2-report.pdf) · [DOCX](results/report/team-2-report.docx)) 및 A0 포스터([최종 제출본 PDF](results/report/team-2-a0-poster-final.pdf) · [초안 PDF](results/report/team-2-a0-draft.pdf) · [PPTX](results/report/team-2-a0-draft.pptx)) |
| **결과 총괄·그림** | [`results/README.md`](results/README.md) · [`results/FIGURES.md`](results/FIGURES.md) | 수치 해석 기준, 결과 그림 모음, [출처·변환 기록](results/figure-provenance.csv), [라이선스](results/FIGURE_LICENSES.md) |
| **연구 결정 기록** | [`docs/RESEARCH_EVOLUTION.md`](docs/RESEARCH_EVOLUTION.md) · [`results/RESEARCH_HISTORY.md`](results/RESEARCH_HISTORY.md) | 61단계 연구 결정 과정, 실험 전환 근거, [진행 기록(`PROGRESS.md`)](PROGRESS.md) |
| **Bank 28조건 자료** | [`results/data/bank/bank-domain-28.csv`](results/data/bank/bank-domain-28.csv) | 기본 24조건(seed 11·23·37) + Bicubic Bank 확장 4조건(seed 11) 통합표 |
| **VisA PCB 자료** | [`analysis/pcb_full_cohort/RESULT.md`](analysis/pcb_full_cohort/RESULT.md) · [`results/data/visa/`](results/data/visa/) | 1,140단위 전체 코호트 결과, 200장 판정 전환표, 대표 4사례 |
| **실물 50장·판독 자료** | [`results/data/phone/`](results/data/phone/) · [`results/local-evidence/README.md`](results/local-evidence/README.md) | 개발 24장, 평가 50장 계획·고정/개발 판정, 블라인드 2인 판독 46장, 열화 10쌍 (공개 사진 EXIF·식별 표식 제거) |
| **핵심 소스 코드** | [`src/sr_anomaly/`](src/sr_anomaly/) · [`scripts/`](scripts/) · [`tests/`](tests/) | 열화·복원·PatchCore 평가, PCB 타일링, 스마트폰 정렬·품질 게이트(`phone_capture.py`, `phone_station.py`), 분석·검증 테스트 |

---

## 저장소 구조

```text
restoration-anomaly-benchmark/
├── src/sr_anomaly/        # 핵심 파이프라인 (열화, 복원/탐지 어댑터, PCB 타일링, 스마트폰 정렬·품질 게이트·검사)
├── scripts/               # 실험 실행, PatchCore/Bank 교차 비교, PCB 후처리, 실물 시제품 실행 CLI
├── tests/                 # CPU 단위·회귀·리포팅 검증 테스트
├── configs/               # 실험 및 통합 리포팅 설정 파일
├── analysis/              # 단계별 분석 보고서 및 파생 표 (Hazelnut, Screw, RRDB, PCB, Bank, Phone)
├── results/               # 통합 수치 CSV, 공개 그림, 상세 결과보고서 및 A0 포스터 초안
├── docs/                  # 실험 프로토콜(v0.1/v0.2), 연구 결정 기록(61단계), 설계 문서
├── handoff/               # 팀원 간 해시 검증 반환 기록 및 영수증(RECEIPT)
├── tools/                 # A0 포스터·그림 생성 스크립트
├── third_party/           # 고정 커밋 서브모듈 (PatchCore 등)
└── PROGRESS.md            # 전체 수행·검토 기록
```

---

## 환경 설정 및 빠른 검증

저장소 루트에서 서브모듈을 초기화한 뒤 Python 3.11 환경에서 CPU 스모크 테스트와 단위 테스트를 바로 실행할 수 있다. 대용량 원본 데이터셋(MVTec AD, VisA), 모델 체크포인트, 원시 배열(`outputs/`)은 라이선스 및 용량 정책에 따라 Git에서 제외된다.

**Windows PowerShell (Python 3.11):**

```powershell
git submodule update --init
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -e ".[dev]"
.venv\Scripts\python scripts\smoke_test.py
.venv\Scripts\python -m pytest -q
```

**Linux / macOS:**

```bash
git submodule update --init
python3.11 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'
.venv/bin/python scripts/smoke_test.py
.venv/bin/python -m pytest -q
```

<details>
<summary>상세 실험 재현 명령 (Legacy PatchCore · Branch A/B · CPU 파일럿 · 결과 뷰어)</summary>

### 1. Legacy PatchCore (Amazon 공식 구현, WideResNet50 · exact FAISS)

```powershell
git submodule update --init
uv pip install --python .venv\Scripts\python.exe -e ".[dev,legacy]"
New-Item -ItemType Directory -Force checkpoints\swinir | Out-Null
curl.exe -L --fail --output checkpoints\swinir\002_lightweightSR_DIV2K_s64w8_SwinIR-S_x4.pth https://github.com/JingyunLiang/SwinIR/releases/download/v0.0/002_lightweightSR_DIV2K_s64w8_SwinIR-S_x4.pth

# 소규모 CPU 확인 (16 train / 4 test)
.venv\Scripts\python -X utf8 scripts\run_legacy_patchcore.py --train-limit 16 --test-limit 4 --swinir-checkpoint checkpoints\swinir\002_lightweightSR_DIV2K_s64w8_SwinIR-S_x4.pth

# Branch A (Hazelnut 전체 391 train / 110 test)
.venv\Scripts\python -X utf8 scripts\run_legacy_patchcore.py --train-limit 0 --test-limit 0 --calibration-limit 0 --skip-nn-stats --swinir-checkpoint checkpoints\swinir\002_lightweightSR_DIV2K_s64w8_SwinIR-S_x4.pth --output-dir outputs\legacy-patchcore\hazelnut-full391-test110-repro

# Branch B (80/20 normal fit/calibration 분할, seed 11)
.venv\Scripts\python -X utf8 scripts\run_fusion_patchcore.py --category hazelnut --seed 11 --train-ratio 0.8 --test-limit 0 --swinir-checkpoint checkpoints\swinir\002_lightweightSR_DIV2K_s64w8_SwinIR-S_x4.pth --output-dir outputs\fusion-patchcore\hazelnut-313x78-test110
```

- `SwinIR-S x4` 체크포인트 SHA-256: `09fad24e32ae62722e1a055efde9921328f4137981bab0a42a4a3a806306c58e`
- `--device {cpu,auto,cuda}` 지원 (PatchCore 특징 추출과 SwinIR은 지정 장치, exact FAISS 검색은 CPU 고정)

### 2. 범용 실험 러너 · 평가 · 집계 · 로컬 뷰어

```powershell
# 단일 설정 실행 (기존 출력 디렉터리 덮어쓰기 금지)
py -3.11 scripts\run_experiment.py configs\example.yaml

# 저장 예측(NPZ) 평가
py -3.11 scripts\evaluate_predictions.py predictions.npz --output outputs\evaluation.json --image-threshold 0.5 --pixel-threshold 0.5

# 열화 단계 시트 생성 및 실행 집계
py -3.11 scripts\make_degradation_sheet.py data\images\sample.png outputs\degradation-sheet.png --seed 11
py -3.11 scripts\aggregate_results.py outputs\run-a\results.csv outputs\run-b\results.csv --output-dir outputs\comparison

# 로컬 읽기 전용 결과 뷰어 (원시 산출물 보유 시)
.venv\Scripts\python scripts/serve_results_demo.py --port 8765
```

- 상세 실험 프로토콜: [`docs/EXPERIMENT_PROTOCOL.md`](docs/EXPERIMENT_PROTOCOL.md) · [`docs/EXPERIMENT_PROTOCOL_V0.2.md`](docs/EXPERIMENT_PROTOCOL_V0.2.md)
- 어댑터 위치: 데이터셋(`src/sr_anomaly/dataset.py`: `folder`, `mvtec_ad`, `mvtec_ad2`, `visa_csv`), 복원·탐지(`src/sr_anomaly/models.py`), 스마트폰 시제품(`src/sr_anomaly/phone_capture.py`, `src/sr_anomaly/phone_station.py`).

</details>

---

## 검증 한계 및 해석 원칙

- **단일 기판 및 개발 변형 구분:** 실물 평가는 그래픽카드 뒷면 1개·모사 이물 반복 세션에서 수행했으며, 정렬 성공률을 높인 **동일 조명 참조 정렬**은 50장 평가 세션을 확인한 뒤 선택한 **개발 변형**이다. 새 기판과 사전 고정 규칙의 독립 세션 일반화 검증이 필요하다.
- **작은 이물 위치 특이도:** 평가 세션의 작은 이물 9건은 개발 변형에서 모두 `NG`였으나, 최대 이상 영역이 실제 이물 위치와 일치한 경우는 `3/9`건이다.
- **사람 판독과 실물 복원 비교:** 블라인드 2인 판독 완전 일치율은 평가 46장 중 `24/46 (52.2%)`이며, 직접 대립 9장은 모두 선명한 L0 사진에 집중되었다. 열화 10쌍 비교는 **별도 조명 대체 촬영** 기준이며, 동일 실물 저조도 사진의 원본–복원본 블라인드 쌍대 판독 및 실제 촬영 시간(초)·라인 FPS 계측은 후속 연구 범위다.
- **데이터셋 라이선스:** MVTec AD(CC BY-NC-SA 4.0) 및 VisA의 원본 아카이브는 포함하지 않으며, 그림·사례 출처는 [`results/FIGURE_LICENSES.md`](results/FIGURE_LICENSES.md)에 명시했다.
