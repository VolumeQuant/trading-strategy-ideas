# 매매 전략 구현 계획

7개 전략의 우선순위 및 단계별 실행 로드맵

**작성일**: 2026-01-30
**목표 기간**: 12개월

---

## 📅 전체 로드맵

### Phase 1: 즉시 실행 (1개월)
**목표**: 기존 데이터만으로 구현 가능한 전략 2개 백테스팅

- ✅ Multi-Timeframe Factor Fusion
- ✅ Sector-Stock Cascade

### Phase 2: 단기 개발 (3개월)
**목표**: 새로운 데이터 수집 + ML 기초 모델

- Smart Money Flow Tracker
- Cross-Market Volume Divergence
- 데이터 통합 파이프라인 구축

### Phase 3: 고급 개발 (6개월)
**목표**: AI/ML 통합 + 자동화

- AI-Enhanced Factor Timing
- Volatility-Adjusted Volume Signal
- ML 모델 3종 개발

### Phase 4: 프로덕션 (12개월)
**목표**: 실전 트레이딩 시스템 완성

- Dynamic Portfolio Hedging
- 통합 API 및 대시보드
- 자동 트레이딩 시스템

---

## 🎯 Phase 1: 즉시 실행 (1개월)

### Week 1-2: Multi-Timeframe Factor Fusion

#### 목표
quant_py + kairos 조합으로 마법공식 30종목 → 10-15종목 정제

#### 작업 항목

1. **데이터 준비** (2일)
```bash
# quant_py 재무 데이터 수집
cd quant_py-main
python create_current_portfolio.py

# 결과: output/portfolio_2026_01_strategy_a.csv
```

2. **거래량 지표 추가** (2일)
```python
# volume-breakout 코드 활용
from volume_breakout import calculate_volume_ratio

for stock in magic_30:
    vr = calculate_volume_ratio(stock, lookback=20)
    stock['vr'] = vr
```

3. **뉴스 감성 통합** (3일)
```python
# kairos 감성 분석 API
from kairos import get_sentiment

for stock in magic_30:
    sentiment = get_sentiment(stock)
    stock['sentiment'] = sentiment
```

4. **백테스팅** (5일)
```python
# 2015-2025 백테스팅
# - In-Sample: 2015-2019
# - Validation: 2020-2022
# - OOS: 2023-2025

results = backtest(
    strategy='multi_timeframe',
    start='2015-01-01',
    end='2025-12-31'
)
```

5. **성과 분석** (2일)
```python
# 목표 지표
expected = {
    'CAGR': 14-17%,
    'MDD': -20~25%,
    'Sharpe': 0.8-1.0
}

# 실제 vs 목표 비교
```

#### 산출물
- `backtest_results/multi_timeframe_2015_2025.csv`
- `reports/multi_timeframe_report.md`
- `charts/multi_timeframe_equity_curve.png`

---

### Week 3-4: Sector-Stock Cascade

#### 목표
미국 섹터 신호 → 한국 테마주 선별

#### 작업 항목

1. **섹터-테마 매핑 테이블** (2일)
```python
SECTOR_THEME = {
    'XLK': ['반도체', 'AI', 'SW'],
    'XLF': ['은행', '증권'],
    ...
}
```

2. **미국 섹터 신호 수집** (3일)
```python
# sector_rotation_research 활용
from sector_rotation import hidden_volume_score

signals = []
for sector in ['XLK', 'XLF', ...]:
    score = hidden_volume_score(sector)
    if score > 0.7:
        signals.append(sector)
```

3. **한국 종목 매칭** (2일)
```python
# quant_py 마법공식과 테마 교집합
kr_stocks = match_theme_to_stocks(
    us_sector='XLK',
    kr_magic_30=magic_30
)
```

4. **백테스팅** (5일)
```python
# 2020-2025 백테스팅
# (더 짧은 기간, 최근 데이터 중요)

results = backtest(
    strategy='sector_cascade',
    start='2020-01-01',
    end='2025-12-31'
)
```

#### 산출물
- `mappings/sector_theme_mapping.yaml`
- `backtest_results/sector_cascade_2020_2025.csv`
- `reports/sector_cascade_report.md`

---

## 🚀 Phase 2: 단기 개발 (3개월)

### Month 2: 데이터 통합 파이프라인

#### 목표
5개 레포지토리 데이터를 단일 데이터베이스로 통합

#### 아키텍처
```
PostgreSQL (통합 데이터베이스)
├── fundamentals (일별)
│   ├── PER, PBR, ROE, ROIC
│   └── Source: FnGuide (quant_py)
│
├── volume_price (분별)
│   ├── OHLCV, 거래량
│   └── Source: pykrx (volume-breakout)
│
├── investor_flow (일별)
│   ├── 개인, 외국인, 기관, 연기금
│   └── Source: pykrx (volume-breakout)
│
├── us_sectors (일별)
│   ├── 11개 섹터 ETF OHLCV
│   └── Source: yfinance (sector_rotation)
│
└── news_sentiment (실시간)
    ├── 종목별 뉴스 감성 점수
    └── Source: 크롤링 + LLM (kairos)
```

#### 작업 항목

1. **DB 스키마 설계** (1주)
2. **ETL 파이프라인 개발** (2주)
3. **일일 업데이트 자동화** (1주)
4. **API 개발** (4주)

#### 산출물
- `unified_data/schema.sql`
- `etl/data_pipeline.py`
- `api/unified_data_api.py`

---

### Month 3: Smart Money Flow + Cross-Market

#### Smart Money Flow Tracker
```python
# 기관 선행 패턴 백테스팅
results = backtest(
    strategy='smart_money_flow',
    start='2020-01-01',
    end='2025-12-31'
)

# 목표
expected = {
    'CAGR': 10-13%,
    'Win Rate': 52-57%,
    'Trades/Month': 10-15
}
```

#### Cross-Market Volume Divergence
```python
# 한미 시장 상관성 분석
correlation = analyze_cross_market_correlation(
    us_sectors=['XLK', 'XLF', 'XLV'],
    kr_themes=['반도체', '금융', '바이오'],
    period='2020-2025'
)

# 백테스팅
results = backtest(
    strategy='cross_market',
    lag_hours=8,  # 시차
    start='2020-01-01',
    end='2025-12-31'
)
```

---

## 🤖 Phase 3: 고급 개발 (6개월)

### Month 4-5: ML 모델 개발

#### 1. 수급 추세 예측 (LSTM)
```python
class InvestorFlowPredictor(nn.Module):
    """
    Input: 10일 [개인, 외국인, 기관, 연기금]
    Output: 5일 후 수익률
    """
    pass

# 학습 데이터: 2018-2022
# 검증: 2023-2024
# 테스트: 2025
```

#### 2. 섹터 회전 예측 (GRU + Attention)
```python
class SectorRotationPredictor(nn.Module):
    """
    Input: 11개 섹터 상대 수익률
    Output: 다음 주 Top/Bottom 3
    """
    pass
```

#### 3. 종목 품질 필터 (XGBoost)
```python
class StockQualityFilter:
    """
    Input: 펀더멘탈 + 기술 + 거래량 + 뉴스
    Output: 6개월 후 상위 20% 확률
    """
    pass
```

---

### Month 6: AI-Enhanced Factor Timing

#### 뉴스 데이터 수집
```python
# 과거 뉴스 크롤링 (2015-2025)
news_data = crawl_historical_news(
    sources=['네이버금융', '연합인포맥스'],
    period='2015-2025'
)

# LLM 감성 분석
for news in news_data:
    sentiment = llm_sentiment_analysis(news)
```

#### 전략 통합
```python
def ai_enhanced_scoring():
    fundamental = quant_py.score()
    sentiment = kairos.sentiment()

    combined = fundamental * (1 + 0.5 * sentiment)
    return combined
```

---

## 🏭 Phase 4: 프로덕션 (12개월)

### Month 7-9: Dynamic Portfolio Hedging

#### 포트폴리오 MDD 추적
```python
class PortfolioMonitor:
    def __init__(self):
        self.daily_values = []
        self.peak = 0

    def update(self, current_value):
        self.daily_values.append(current_value)
        self.peak = max(self.peak, current_value)

        dd = (current_value - self.peak) / self.peak

        if dd < -0.20:
            self.trigger_risk_reduction()
```

#### 동적 리밸런싱
```python
def dynamic_rebalance():
    if portfolio_dd < -0.20:
        target = {'stocks': 0.50, 'cash': 0.50}
    elif portfolio_dd < -0.35:
        target = {'stocks': 0.30, 'cash': 0.70}
    else:
        target = {'stocks': 0.85, 'cash': 0.15}

    rebalance(target)
```

---

### Month 10-11: 통합 API 및 대시보드

#### FastAPI 서버
```python
@app.get("/api/signals")
def get_all_signals():
    """
    7개 전략의 현재 신호 반환
    """
    return {
        'multi_timeframe': get_mt_signals(),
        'cross_market': get_cm_signals(),
        'smart_money': get_sm_signals(),
        ...
    }

@app.get("/api/portfolio")
def get_current_portfolio():
    """
    현재 추천 포트폴리오
    """
    return {
        'stocks': [...],
        'weights': [...],
        'total_score': 4.2
    }
```

#### React 대시보드
```typescript
// 실시간 신호 모니터링
const Dashboard = () => {
  const signals = useSignals();

  return (
    <div>
      <SignalTable data={signals} />
      <PortfolioChart portfolio={portfolio} />
      <PerformanceMetrics />
    </div>
  );
};
```

---

### Month 12: 자동 트레이딩 시스템

#### 주문 실행 모듈
```python
class AutoTrader:
    def __init__(self, broker_api):
        self.broker = broker_api

    def execute_signal(self, signal):
        if signal.action == 'BUY':
            self.broker.buy(
                stock=signal.stock,
                quantity=signal.quantity
            )
        elif signal.action == 'SELL':
            self.broker.sell(...)
```

#### 리스크 체크
```python
def pre_trade_risk_check(signal):
    # 포지션 크기 확인
    if signal.position_size > 0.10:  # 10% 초과
        return False

    # MDD 확인
    if portfolio_dd < -0.30:
        return False

    return True
```

---

## 📊 성과 목표

### Phase별 마일스톤

| Phase | 기간 | 완료 전략 수 | 목표 Sharpe | 실전 운영 |
|-------|------|------------|------------|----------|
| Phase 1 | 1개월 | 2개 | 0.8-1.0 | 백테스트만 |
| Phase 2 | 3개월 | 4개 | 0.7-0.9 | 소액 실전 (100만원) |
| Phase 3 | 6개월 | 6개 | 0.9-1.2 | 중액 실전 (1000만원) |
| Phase 4 | 12개월 | 7개 | 1.0-1.5 | 본격 운영 (5000만원+) |

### 최종 목표 (12개월 후)

```python
final_target = {
    'Portfolio Sharpe': 1.2-1.5,
    'CAGR': '15-20%',
    'MDD': '-15~20%',
    'Win Rate': '60-65%',
    'Automated': True
}
```

---

## 🔧 필요 리소스

### 개발 환경
```bash
# Python
- Python 3.10+
- pandas, numpy, scipy
- scikit-learn, xgboost
- pytorch (ML 모델)

# Database
- PostgreSQL 14+
- Redis (캐싱)

# API
- FastAPI
- uvicorn

# Frontend
- React 18
- TypeScript
- Recharts

# Deployment
- Docker
- AWS EC2 / Railway
```

### 데이터 소스
```
한국:
- pykrx (무료)
- FnGuide 크롤링 (무료)
- 네이버금융 뉴스 (무료)

미국:
- yfinance (무료)
- Yahoo Finance API (무료)

AI:
- Groq API (무료 티어)
- OpenAI API (유료, $20/월)
```

### 예산
```
총 예산: $200-500/월

- 서버: $50/월 (AWS EC2 t3.medium)
- DB: $30/월 (RDS)
- LLM API: $50/월 (뉴스 분석)
- 데이터: $20/월 (프리미엄 데이터, 선택)
- 기타: $50/월 (도메인, 모니터링)

실전 투자금: 별도 (500만원~)
```

---

## ✅ 체크리스트

### Phase 1 (1개월)
- [ ] Multi-Timeframe 백테스팅 완료
- [ ] Sector-Stock 백테스팅 완료
- [ ] 성과 리포트 2개 작성
- [ ] 코드 GitHub 푸시

### Phase 2 (3개월)
- [ ] PostgreSQL 데이터베이스 구축
- [ ] ETL 파이프라인 완성
- [ ] Smart Money Flow 백테스팅
- [ ] Cross-Market 백테스팅
- [ ] 통합 API v0.1 배포

### Phase 3 (6개월)
- [ ] LSTM 모델 학습 완료
- [ ] GRU 모델 학습 완료
- [ ] XGBoost 모델 학습 완료
- [ ] AI-Enhanced 백테스팅
- [ ] Volatility-Adjusted 백테스팅

### Phase 4 (12개월)
- [ ] Dynamic Hedging 구현
- [ ] React 대시보드 완성
- [ ] 자동 트레이딩 시스템 완성
- [ ] 실전 운영 시작
- [ ] 월간 성과 리포트 자동화

---

## 📈 성공 지표

### 기술적 지표
- [ ] 7개 전략 모두 백테스팅 완료
- [ ] 통합 API 응답 시간 < 500ms
- [ ] 데이터 파이프라인 가동률 > 99%
- [ ] ML 모델 정확도 > 55%

### 비즈니스 지표
- [ ] 포트폴리오 Sharpe > 1.2
- [ ] 연 CAGR > 15%
- [ ] MDD < -20%
- [ ] 실전 운영 6개월 이상

---

## 🚨 리스크 및 대응

### 기술 리스크
**문제**: 데이터 수집 실패
**대응**: 백업 데이터 소스 확보

**문제**: ML 모델 과적합
**대응**: OOS 검증 철저히

### 시장 리스크
**문제**: 극단적 변동성 (코로나급)
**대응**: Dynamic Hedging 자동 발동

**문제**: 전략 실패
**대응**: 손절 규칙 준수, 최대 -5% 손실

---

**다음 단계**: Phase 1 Week 1 시작

**작성**: VolumeQuant Research Team
**날짜**: 2026-01-30
