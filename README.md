# PII NER Assignment Solution  

**Name:** Sameer Deshpande
**Roll No** : CH21B033

This repo is a skeleton for a token-level NER model that tags PII in STT-style transcripts.

## Setup

```bash
pip install -r requirements.txt

## Setup

```bash
pip install -r requirements.txt
```

## Train

```bash
python src/train.py \
  --model_name distilbert-base-uncased \
  --train data/train.jsonl \
  --dev data/dev.jsonl \
  --out_dir out
```

## Predict

```bash
python src/predict.py \
  --model_dir out \
  --input data/dev.jsonl \
  --output out/dev_pred.json
```

## Evaluate

```bash
python src/eval_span_f1.py \
  --gold data/dev.jsonl \
  --pred out/dev_pred.json
```

## Measure latency

```bash
python src/measure_latency.py \
  --model_dir out \
  --input data/dev.jsonl \
  --runs 50
```


### NOTE

Each checkpoint directory (e.g., checkpoint_20251123_203916) includes a timestamp in the format YYYYMMDD_HHMMSS, indicating when the model was saved during training.

Each metrics or predictions file (e.g., metrics_20251123_202806.json) also uses the same timestamp format so results can be easily traced back to the exact training/evaluation run.

### Per-Entity Performance (Dev Set)

| Entity Type     | Precision | Recall | F1    |
| --------------- | --------- | ------ | ----- |
| **CITY**        | 0.000     | 0.000  | 0.000 |
| **CREDIT_CARD** | 1.000     | 1.000  | 1.000 |
| **DATE**        | 0.778     | 1.000  | 0.875 |
| **EMAIL**       | 0.578     | 0.867  | 0.693 |
| **LOCATION**    | 0.000     | 0.000  | 0.000 |
| **PERSON_NAME** | 0.837     | 0.906  | 0.870 |
| **PHONE**       | 0.714     | 0.714  | 0.714 |

### Macro-F1: 0.593

### PII vs Non-PII Performance

| Category                     | Precision | Recall    | F1        |
| ---------------------------- | --------- | --------- | --------- |
| **PII-only**                 | **0.809** | **0.913** | **0.858** |
| **Non-PII (CITY, LOCATION)** | 0.000     | 0.000     | 0.000     |


### Latency (CPU, batch_size=1)
| Metric          | Value         |
| --------------- | ------------- |
| **p50 latency** | **308.86 ms** |
| **p95 latency** | **806.15 ms** |


### Observations

There is a tradeoff between latency and predicion. Usage of a heavy model will give high precision but high latency. Usage of light weight model will give lower latency but lower precision.

Fine-tuning the model did not improve the precision and F1 score.

Reducing the max_length to 64 from 256 improved the latency from 806.15 ms to 170 ms, but it reduced the preformance of the model

I got PII Precision  = **0.809** which is less than 0.80