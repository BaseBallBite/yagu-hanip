<div align="center">

<img src="frontend/public/images/yagu-hanip-logo.png" alt="야구한입 로고" width="160" />

# 야구한입 ⚾

**"공을 안 잡았는데 왜 아웃이에요?"** <br>
야구를 몰라도 **🤔 왜?** 버튼 한 번으로 방금 장면을 이해하는 AI 해설 서비스

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

2026-2 성신여자대학교 AI융합학부 생성형AI 팀 프로젝트 · Team **B.B.B (BaseBallBite)**

</div>

<p align="center">
  <img src="docs/ai-explanation.png" width="32%" />
  <img src="docs/highlight.png" width="32%" />
  <img src="docs/dictionary.png" width="32%" />
</p>

---

## ✨ 이런 걸 합니다

| | 기능 | 설명 |
|---|---|---|
| 🤔 | **"왜?" 장면 해설** | 플레이를 고르고 질문 칩(「한입만」, 「한입 더」)을 누르면, 문장마다 근거가 붙은 해설을 보여줍니다 |
| 🎬 | **하이라이트 맥락 복원** | 하이라이트 영상을 재생하면 그 순간의 주자·아웃·점수와 직전 플레이를 상황 카드로 띄워줍니다 |
| 📖 | **야구 사전** | 규칙·용어 카드 198장. 해설이나 하이라이트에서 모르는 말을 누르면 바로 열립니다 |
| 📊 | **경기 기록** | 2026 KBO 정규시즌 720경기의 타석·투구·스트라이크존 조회 |

## 🧠 핵심 아이디어: AI가 추측하지 않는다

일반 챗봇에 야구 장면을 물어보면 점수나 주자, 선수 이름을 그럴듯하게 지어내곤 합니다. 야구한입은 역할을 나눴습니다.

- **경기 사실은 규칙으로 계산합니다.** 주자·아웃·점수는 문자중계에서 규칙 기반으로 복원합니다
- **AI는 근거를 쉬운 말로 풀어쓰기만 합니다.** 모든 문장에 근거(R 문자중계 · F 정리된 기록 · K 사전 카드)를 붙입니다
- **근거와 안 맞는 문장은 지웁니다.** 규칙 검증기와 직접 학습한 KLUE-RoBERTa 검증 모델이 문장을 거릅니다
- **모르면 모른다고 표시합니다.** 전광판이 안 보이는 장면은 '추정' 또는 '확인 불가'로 구분합니다

<!-- 보고서 그림 1을 docs/images/architecture.png 로 저장해서 넣기 -->
<!-- ![처리 흐름](docs/images/architecture.png) -->

```
🤔 해설   질문 칩 → 근거 조회(R·F·K) → Gemini 해설 생성 → 규칙 검증 → KLUE 검증 → 화면
🎬 하이라이트   영상 5초 캡처 → Gemini 전광판 읽기 → 경기 기록과 대조 → 장면 표 → 재생 시간에 맞춰 상황 카드
```

## 📈 결과 한눈에

**AI 해설 정확성** (30장면, 문장 731개, 두 명이 채점 · Cohen's κ = 0.963)

| 조건 | 근거 없는 주장 비율 | 인용 정확도 |
|---|---|---|
| Gemini (B0~B2) | **0%** (세 조건 모두) | 94~98% |
| 직접 학습한 소형 모델 (Qwen2.5-3B + QLoRA) | 45.7% → **13.8%** (학습 전 → 후) | 32.4% → 86.7% |

**하이라이트 장면 ↔ 타석 연결** (4경기 117장면, 정답표 직접 구축)

| 방식 | 재현율 | 정밀도 | 틀린 연결 |
|---|---|---|---|
| Gemini 판독값 그대로 믿기 | 43% | 88% | 6개 |
| **기록 대조 (제안)** | **65%** | **96%** | **3개** |

→ 전광판이 보이는 장면은 67개 중 66개를 맞혔습니다. 개발에 쓰지 않은 3경기에서도 64% / 96%로 비슷했습니다.

## 🚀 실행하기

### 준비

- Python 3, Node.js
- 경기 데이터 `B1_corrected_v2.zip` → `data/raw/b1_v2/`, `B3_final_data_v2.zip` → `data/raw/b3_v2/`
  (저장소에는 포함되지 않습니다)

### 백엔드

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn pydantic pyyaml google-genai

python -m backend.game.store build        # 경기 DB 생성 (최초 1회, 몇 분 소요)
python -m backend.highlight.store build   # 하이라이트 장면 DB 생성 (최초 1회)

uvicorn backend.api.main:app --reload --port 8000   # API 문서: http://localhost:8000/docs
```

### 프론트엔드

```bash
cd frontend
npm install
npm run dev   # http://localhost:3000
```

### AI 해설 생성 켜기

| 환경변수 | 용도 |
|---|---|
| `GEMINI_API_KEY` | Gemini API 키 |
| `EXPLANATION_GENERATION_ENABLED=1` | 해설 생성 API 활성화 |
| `KLUE_MODEL_DIR`, `KLUE_APPLY_DIR`, `KLUE_PYTHON` | KLUE 검증 모델 폴더, 실행 코드 폴더, 별도 가상환경의 Python 경로 |
| `VITE_API_BASE_URL` (선택) | 프론트가 호출할 백엔드 주소 (기본값 `http://localhost:8000`) |
| `YAGU_DB` (선택) | 경기 DB 경로 (기본값 `data/db/yagu.sqlite`) |

### 실험 재현

```bash
# 해설 생성 (예시 3문항. 본 평가용 30장면 테스트셋은 저장소에 포함하지 않았습니다)
cd ai/explain
python generate.py --testset data/testset_dev.jsonl --cards ../../cards

# 하이라이트 연결 평가 (4경기 채점)
cd ai/highlight
python score_all.py
```

## 📁 폴더 구조

```
ai/
├─ explain/      해설 생성 파이프라인, 검증기, 테스트셋 도구
└─ highlight/    전광판 읽기, 기록 대조, 장면 표, 평가
backend/
├─ api/          FastAPI (경기, 해설, 하이라이트, 사전)
├─ explanation/  해설 서비스 (근거 조회 → 생성 → 검증)
├─ game/         문자중계 정규화, 상태 복원, 투구 연결, DB
└─ highlight/    하이라이트 장면 DB
cards/           규칙(rule.*) · 용어(term.*) 카드 YAML
data/dict/       사전 데이터, 구종 다이어그램
frontend/        React + TypeScript + Vite + Tailwind
docs/            API 문서
```

## 👥 팀

| 이름 | 역할 | 맡은 일 |
|---|---|---|
| [@statdusthub](https://github.com/statdusthub) | PM · AI | 사전 카드 198장, 상태 규칙·카드 대조, KLUE 검증 모델, Qwen QLoRA, 질문 칩, 해설 평가 설계 |
| [@YOONKYEONG07](https://github.com/YOONKYEONG07) | AI | 하이라이트 전광판 읽기·기록 대조·장면 표·평가, 해설 생성 파이프라인·기본 검증기, 저장소 운영 |
| [@yogurr](https://github.com/yogurr) | Backend | 시즌 데이터 수집·정규화, 투구 연결, 근거 조회, 해설 API |
| [@nioyh](https://github.com/nioyh) | Backend | 상태 복원, 플레이 사실(F)·유형 태그, 경기 DB, 조회 API |
| [@geunrryeong](https://github.com/geunrryeong) | Frontend | 웹 서비스, 해설 근거 시각화, 하이라이트 영상 동기화, 사전 화면 |

## 📝 참고

- 경기 데이터는 네이버 스포츠 문자중계를 수집해 사용했습니다. 원본 데이터와 영상은 저장소에 포함하지 않습니다
- 수집 코드는 [wantaekchoi/kbotop](https://github.com/wantaekchoi/kbotop)의 요청 경로를 참고했습니다
- KBO 구단 로고 등 상표권은 각 권리자에게 있습니다
- 비상업적 교육 목적으로 만든 수업 프로젝트입니다
