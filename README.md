# Qwen3 Dataset Collector

Qwen3 계열 모델 파인튜닝을 위한 데이터셋 수집/가공 파이프라인

## 목적

- 한국어 도메인 특화 데이터셋 수집
- HuggingFace / AIHub 등 공개 데이터셋 다운로드 및 변환
- SFT(Supervised Fine-Tuning) 포맷으로 통합 변환
- 데이터 품질 검증 및 필터링

## 프로젝트 구조

```
qwen3-dataset-collector/
├── scripts/           # 데이터 수집/변환 스크립트
├── configs/           # 데이터셋 설정 파일
├── data/              # 수집된 원본 데이터 (gitignored)
├── output/            # 변환된 학습용 데이터 (gitignored)
├── utils/             # 공통 유틸리티
└── README.md
```

## 설치

```bash
pip install -r requirements.txt
```

## 사용법

```bash
# 데이터셋 수집
python scripts/collect.py --config configs/dataset_config.yaml

# SFT 포맷 변환
python scripts/convert_to_sft.py --input data/ --output output/

# 데이터 품질 검증
python scripts/validate.py --input output/
```

## 지원 데이터 소스

- HuggingFace Datasets
- AIHub 공개 데이터
- 커스텀 데이터 (JSON/JSONL/CSV)

## 출력 포맷

Qwen3 파인튜닝에 적합한 ChatML 형식:

```jsonl
{"messages": [{"role": "system", "content": "..."}, {"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]}
```
