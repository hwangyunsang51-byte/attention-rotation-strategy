
# Attention Rotation Strategy

시장 순환매 국면에서 **거래량**과 **뉴스/검색 기반 관심도(Attention)** 를 정량화해
**소외 → 관심 회복(또는 관심 과열 → 관심 둔화)** 전환 구간을 포착하는 연구/백테스트 프로젝트입니다.



---

## 핵심 아이디어

- 섹터/테마는 순환합니다(예: 조선 → 방산 → 반도체 등).
- 가격이 먼저 움직이는 경우도, **관심(Attention)이 먼저 움직이는** 경우도 있습니다.
- 따라서 `가격/거래량`과 `관심도`를 함께 보며 **전환점**을 찾습니다.

### 가설(예시)
1. **소외 구간**: 가격 횡보/하락 + 거래량 둔화 + 관심도 하락
2. **관심 회복 구간(리레이팅 시작)**: 거래량 회복 + 관심도 상승(뉴스/검색량) + 변동성 증가
3. **관심 과열 구간**: 관심도 급등(스파이크) + 급등락 + 추격 매수 증가
4. **관심 둔화/피로 구간**: 관심도 감소 + 거래량 감소 + 모멘텀 약화

---

## 범위(현재 계획)

- 한국 섹터/테마 ETF(예: 조선, 방산, 반도체 등)
- 관심도 지표: 
  - 1차: **뉴스 기사 수/키워드 빈도**(크롤링 또는 API)
  - 2차(옵션): **Google Trends** / **네이버 데이터랩**(가능하면)
- 보조 지표:
  - 거래량 z-score, 거래대금, 변동성(ATR), 모멘텀(ROC)

---

## Data Sources

- 가격/거래량
  - 1차: 국내 ETF 가격 데이터(수집 방식 확정 필요)
  - 2차(실험용): `yfinance` (일부 한국 티커는 제한이 있어 대안 필요)
- 뉴스
  - 뉴스 API 또는 RSS/크롤링(언론사/포털 정책 준수)

---

## Strategy Outline

1. **Universe 구성**: 섹터/테마 ETF 리스트 정의
2. **Feature 생성**
   - `volume_z`: 거래량 z-score(rolling)
   - `attention`: 뉴스량/트렌드 지표(rolling)
   - `price_mom`: 수익률/ROC
3. **Regime(국면) 분류**
   - `neglected`, `recovering`, `overheated`, `cooling`
4. **Signal 생성(연구용)**
   - 예: `recovering` 확률이 상승 + `volume_z` 상향 돌파
5. **Backtest / Evaluation**
   - 수익률, MDD, 샤프, turnover, 거래비용 민감도

---

## Repository Structure(예정)

```text
attention-rotate-strategy/
  README.md
  notebooks/
  src/
    data/
    features/
    signals/
    backtest/
  tests/
  requirements.txt
```

---

## Quickstart(초안)

```bash
# (예정) 가상환경 생성
python -m venv .venv
source .venv/bin/activate

# (예정) 의존성 설치
pip install -r requirements.txt

# (예정) 데이터 수집/전처리
python -m src.data.fetch_prices
python -m src.data.fetch_news

# (예정) 피처/시그널 생성
python -m src.features.build
python -m src.signals.generate

# (예정) 백테스트
python -m src.backtest.run
```

---

## Roadmap

- [ ] Step 1: 프로젝트 뼈대 + 환경 설정
- [ ] Step 2: 한국 ETF 가격 데이터 수집 경로 확정
- [ ] Step 3: 뉴스 기반 관심도 지표 v1 구현
- [ ] Step 4: 피처/국면 분류 로직 구현
- [ ] Step 5: 백테스트 + 거래비용 반영
- [ ] Step 6: 리포트/시각화(국면 전환 사례)

---

## Notes

- 한국 ETF 데이터는 제공처에 따라 **티커/휴장일/분배금/분할** 처리 이슈가 있습니다.
- 뉴스/트렌드 지표는 **정책/한도/지연**이 있어, 동일한 기준으로 재현 가능하게 만드는 것이 중요합니다.

---

## License

TBD