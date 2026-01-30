# 7개 매매 전략 아이디어 상세 리포트

VolumeQuant 레포지토리 분석을 통해 도출한 신규 매매 전략

**작성일**: 2026-01-30
**버전**: 1.0

---

## 목차

1. [Cross-Market Volume Divergence](#1-cross-market-volume-divergence)
2. [Multi-Timeframe Factor Fusion](#2-multi-timeframe-factor-fusion)
3. [Smart Money Flow Tracker](#3-smart-money-flow-tracker)
4. [Sector-Stock Cascade](#4-sector-stock-cascade)
5. [Volatility-Adjusted Volume Signal](#5-volatility-adjusted-volume-signal)
6. [AI-Enhanced Factor Timing](#6-ai-enhanced-factor-timing)
7. [Dynamic Portfolio Hedging](#7-dynamic-portfolio-hedging)

---

## 1. Cross-Market Volume Divergence

### 전략 개요
**한국과 미국 시장의 거래량 패턴 차이를 이용한 선행 신호 포착**

미국 시장이 한국 시간 밤 10시~새벽 5시에 거래되므로, 미국 섹터 ETF의 거래량 급증이 한국 관련주에 **8시간 먼저** 반영될 수 있다는 아이디어.

### 핵심 가설
```
미국 XLK (기술주) 거래량 급증 (Day T, 밤 11시)
  ↓ 8시간 정보 지연
한국 반도체/AI 종목 (Day T+1, 오전 9시)
  → 한국 시장은 미국 뉴스를 소화하지 못한 상태로 개장
  → 시가에 선매수 시 초과수익 기회
```

### 활용 레포지토리
- **sector_rotation_research**: 미국 섹터 ETF 거래량 신호
- **quant_py-main**: 한국 종목 펀더멘탈 스크리닝
- **etf-volume-portfolio**: 섹터별 거래량 집계

### 구현 방법

#### Step 1: 섹터-종목 매핑 테이블
```python
SECTOR_STOCK_MAPPING = {
    'XLK': {  # US Tech
        '삼성전자': '005930',
        'SK하이닉스': '000660',
        'NAVER': '035420',
        '카카오': '035720'
    },
    'XLF': {  # US Financial
        'KB금융': '105560',
        '신한지주': '055550',
        '하나금융지주': '086790'
    },
    'XLV': {  # US Healthcare
        '셀트리온': '068270',
        '삼성바이오로직스': '207940',
        '유한양행': '000100'
    }
}
```

#### Step 2: 미국 섹터 신호 감지
```python
def detect_us_sector_signal():
    """
    전날 밤 미국 장 마감 후 분석 (새벽 5시)
    """
    sectors = ['XLK', 'XLF', 'XLV', 'XLE', 'XLI']

    signals = []
    for sector in sectors:
        # 거래량 급증 확인
        vr = calculate_volume_ratio(sector, lookback=20)
        price_change = get_price_change(sector)

        if vr >= 2.5 and price_change >= 2.0:
            # Hidden Volume 패턴 (거래량 ↑, 가격 ↑)
            signals.append({
                'sector': sector,
                'vr': vr,
                'price_change': price_change,
                'strength': 'STRONG'
            })

    return signals
```

#### Step 3: 한국 종목 선별
```python
def select_kr_stocks(us_sector_signal):
    """
    한국 시장 개장 전 (오전 8:30) 실행
    """
    sector = us_sector_signal['sector']
    kr_candidates = SECTOR_STOCK_MAPPING[sector]

    # 펀더멘탈 필터 (quant_py)
    kr_filtered = []
    for stock_name, code in kr_candidates.items():
        # 마법공식 점수 확인
        score = get_magic_formula_score(code)
        if score > 0.5:  # 상위 50%
            kr_filtered.append(code)

    return kr_filtered
```

#### Step 4: 진입 및 청산
```python
def trade_execution():
    """
    한국 시장 개장 시 (오전 9:00)
    """
    # 시가 매수
    for stock in kr_filtered:
        buy_at_open(stock, position_size=0.05)  # 포트폴리오의 5%

    # 청산 규칙
    # - 3일 후 자동 청산 (단기 신호)
    # - 또는 +5% 수익 시 익절
    # - 또는 -3% 손실 시 손절
    exit_rules = {
        'holding_days': 3,
        'take_profit': 0.05,
        'stop_loss': -0.03
    }
```

### 백테스팅 계획

#### 데이터 기간
- **In-Sample**: 2020-2022 (코로나 이후 변동성 높은 시기)
- **Out-of-Sample**: 2023-2025 (최근 3년)

#### 검증 지표
```python
# 기대 성과
expected_metrics = {
    'CAGR': '12-15%',
    'MDD': '-25~30%',
    'Sharpe': 0.7-0.9,
    'Win Rate': '55-60%',
    'Avg Win': '+4.5%',
    'Avg Loss': '-2.8%',
    'Trades/Month': 8-12
}
```

### 리스크

1. **섹터 매핑 오류**: XLK 상승이지만 한국 반도체는 하락 (개별 이슈)
2. **갭 리스크**: 한국 시가가 전일 종가 대비 -5% 갭 하락 시 손실
3. **오버나잇 리스크**: 미국 뉴스가 이미 한국 프리마켓에 반영됨

### 개선 아이디어

- **방향성 필터**: 미국 섹터가 상승일 때만 (하락 시 제외)
- **뉴스 확인**: 섹터 상승 원인이 특정 기업 뉴스인지 확인 (kairos 활용)
- **다음날 갭 예측 ML**: 미국 섹터 변화 → 한국 시가 갭 예측 모델

---

## 2. Multi-Timeframe Factor Fusion

### 전략 개요
**장기 펀더멘탈 + 중기 모멘텀 + 단기 거래량을 계층적으로 필터링**

quant_py의 마법공식 30종목을 시작점으로, 거래량 신호와 뉴스 감성으로 정제하여 최종 10-15종목 선별.

### 핵심 가설
```
Level 1: 펀더멘탈 (장기, 3개월)
  → 마법공식 상위 30종목

Level 2: 모멘텀 (중기, 1개월)
  → 30종목 중 20일 이평선 상향 돌파만

Level 3: 거래량 (단기, 1주)
  → 거래량 비율 VR ≥ 1.5 (정상 이상)

Level 4: 뉴스 감성 (실시간)
  → 뉴스 감성 점수 ≥ 0.3 (중립 이상)

최종: 10-15종목 (High Conviction)
```

### 활용 레포지토리
- **quant_py-main**: Level 1 (마법공식)
- **volume-breakout-backtest**: Level 3 (거래량)
- **kairos-ai-prototype**: Level 4 (뉴스)

### 구현 방법

#### 전체 파이프라인
```python
def multi_timeframe_fusion():
    """
    매주 토요일 실행 (다음주 포트폴리오 생성)
    """

    # Level 1: 펀더멘탈 스크리닝 (quant_py)
    magic_30 = quant_py.select_magic_formula(n=30)
    print(f"Level 1: {len(magic_30)} stocks")

    # Level 2: 모멘텀 필터
    momentum_filtered = []
    for stock in magic_30:
        ma20 = get_moving_average(stock, period=20)
        price = get_current_price(stock)

        if price > ma20:  # 20일 이평선 상향
            momentum_filtered.append(stock)

    print(f"Level 2: {len(momentum_filtered)} stocks")

    # Level 3: 거래량 필터
    volume_filtered = []
    for stock in momentum_filtered:
        vr = calculate_volume_ratio(stock, lookback=20)

        if vr >= 1.5:  # 평균 거래량 1.5배 이상
            volume_filtered.append(stock)

    print(f"Level 3: {len(volume_filtered)} stocks")

    # Level 4: 뉴스 감성 필터
    final_stocks = []
    for stock in volume_filtered:
        sentiment = kairos.get_sentiment(stock)

        if sentiment >= 0.3:  # 중립 이상
            final_stocks.append({
                'code': stock,
                'sentiment': sentiment,
                'vr': vr
            })

    print(f"Level 4 (Final): {len(final_stocks)} stocks")

    # 포트폴리오 구성 (동일비중)
    portfolio = create_equal_weight_portfolio(final_stocks)

    return portfolio
```

#### 가중치 조정 (선택)
```python
def weighted_portfolio(final_stocks):
    """
    신호 강도에 따라 가중치 조정
    """
    for stock in final_stocks:
        # 복합 점수 계산
        composite_score = (
            0.4 * stock['fundamental_score'] +  # 펀더멘탈
            0.3 * stock['sentiment'] +          # 뉴스
            0.3 * min(stock['vr'] / 3.0, 1.0)   # 거래량 (최대 3배까지만)
        )

        stock['weight'] = composite_score

    # 정규화
    total_score = sum([s['weight'] for s in final_stocks])
    for stock in final_stocks:
        stock['weight'] /= total_score

    return final_stocks
```

### 백테스팅 계획

#### 비교 기준
```python
# Baseline: quant_py 마법공식 30종목 (동일비중)
baseline = {
    'CAGR': 12.7%,
    'MDD': -24.4%,
    'Sharpe': 0.53
}

# 목표: Multi-Timeframe Fusion (10-15종목)
target = {
    'CAGR': '14-17%',    # +1.3~4.3%p
    'MDD': '-20~25%',    # 개선
    'Sharpe': '0.8-1.0'  # +0.27~0.47
}
```

#### 검증 방법
- **2015-2019**: In-Sample (파라미터 최적화)
- **2020-2022**: Validation (오버피팅 검증)
- **2023-2025**: Out-of-Sample (최종 평가)

### 리스크

1. **Over-Filtering**: 30종목 → 5종목 미만으로 축소될 가능성
2. **Concentration Risk**: 소수 종목 집중 → 개별 종목 리스크 증가
3. **False Positive**: 뉴스 감성이 일시적 과열을 놓칠 수 있음

### 개선 아이디어

- **Dynamic Threshold**: 시장 환경에 따라 VR 임계치 조정
- **Sector Balance**: 특정 섹터로 쏠림 방지 (최대 40%)
- **Minimum Stocks**: 최소 8종목 유지 (분산투자)

---

## 3. Smart Money Flow Tracker

### 전략 개요
**금융투자+연기금의 선행 매수를 추적하여 개인 투자자 유입 전 진입**

volume-breakout-backtest에서 발견한 "기관 선행, 개인 후행" 패턴을 활용.

### 핵심 가설
```
Day 0 (T): 기관 대량 순매수 (500억+)
  → 시장 미인식 (뉴스 없음)

Day 1-2 (T+1~2): 소문 확산
  → 커뮤니티, 카톡방에서 소문
  → 개인 투자자 소량 유입 (+100~200억)

Day 3-5 (T+3~5): FOMO
  → 개인 본격 유입 (+500억~1000억)
  → 주가 급등 (+5~15%)

Day 6+ (T+6~): 고점
  → 기관 차익실현
  → 개인 "물림"
```

### 활용 레포지토리
- **volume-breakout-backtest**: 투자자별 수급 데이터 (pykrx)
- **quant_py-main**: 펀더멘탈 필터 (쓰레기 종목 제외)

### 구현 방법

#### Step 1: 기관 대량 매수 감지
```python
def detect_institution_accumulation():
    """
    매일 장 마감 후 실행
    """
    universe = get_kospi_kosdaq_top_350()

    signals = []
    for stock in universe:
        # 투자자별 수급 데이터 (pykrx)
        flow_data = get_investor_flow(stock, days=1)

        # 금융투자 + 연기금 합산
        institution_flow = (
            flow_data['금융투자'] +
            flow_data['연기금']
        )

        # 임계치: 500억 이상 순매수
        if institution_flow >= 50_000_000_000:  # 500억
            # 개인은 아직 미진입 (또는 소량)
            individual_flow = flow_data['개인']

            if individual_flow < 100_000_000_000:  # 100억 미만
                signals.append({
                    'stock': stock,
                    'inst_flow': institution_flow,
                    'ind_flow': individual_flow,
                    'ratio': institution_flow / max(individual_flow, 1)
                })

    return signals
```

#### Step 2: 개인 추종 확인
```python
def check_individual_followup(stock, entry_date):
    """
    진입 후 2일마다 확인
    """
    days_since_entry = (today - entry_date).days

    if days_since_entry == 2:
        # 2일 후 개인 유입 확인
        flow_2d = get_investor_flow(stock, days=2)
        ind_flow_2d = flow_2d['개인'].sum()

        if ind_flow_2d > 200_000_000_000:  # 200억 이상
            return 'HOLD'  # 개인 유입 시작, 계속 보유

    if days_since_entry == 5:
        # 5일 후 청산 (FOMO 정점)
        return 'SELL'

    return 'HOLD'
```

### 백테스팅 계획

#### 데이터 요구사항
- pykrx 투자자별 거래 데이터 (2020-2025)
- 일별 수급: 금융투자, 연기금, 개인, 외국인

#### 기대 성과
```python
expected = {
    'CAGR': '10-13%',
    'Win Rate': '52-57%',
    'Avg Holding': '3-5일',
    'Trades/Month': 10-15,
    'Sharpe': 0.6-0.8
}
```

### 리스크

1. **기관 실수**: 기관 매수가 잘못된 판단일 수 있음
2. **개인 미유입**: 개인이 따라오지 않으면 수익 없음
3. **급등락**: 5일 내 -10% 급락 가능성

### 개선 아이디어

- **기관 승률 추적**: 특정 증권사 자기매매팀의 역사적 승률 확인
- **뉴스 필터**: 기관 매수 당일 호재 뉴스 여부 확인
- **Pair Trading**: 기관 매도 종목 숏 + 기관 매수 종목 롱

---

## 4. Sector-Stock Cascade

### 전략 개요
**미국 섹터 ETF 강세 신호 → 한국 관련 테마주 자동 선별**

sector_rotation_research의 Hidden Volume 신호를 한국 시장에 적용.

### 핵심 가설
```
미국 XLK (기술주) Hidden Volume 신호
  → 기술주 전반 상승 기대
  → 한국 반도체/AI 관련주도 동반 상승 가능성

미국 XLV (헬스케어) Rotation Spread 상위
  → 헬스케어 섹터 강세
  → 한국 바이오/제약주도 수혜 예상
```

### 활용 레포지토리
- **sector_rotation_research**: 미국 섹터 신호
- **quant_py-main**: 한국 종목 스크리닝

### 구현 방법

#### Step 1: 섹터 신호 감지
```python
def get_us_sector_signals():
    """
    매일 미국 장 마감 후 (한국 시간 새벽 5시)
    """
    sectors = ['XLK', 'XLF', 'XLV', 'XLE', 'XLI', 'XLP', 'XLY', 'XLB', 'XLC', 'XLRE', 'XLU']

    signals = []
    for sector in sectors:
        # Hidden Volume 신호
        hv_score = sector_rotation.hidden_volume_score(sector)

        if hv_score > 0.7:  # 강한 신호
            signals.append({
                'sector': sector,
                'score': hv_score
            })

    return signals
```

#### Step 2: 한국 종목 매핑
```python
THEME_MAPPING = {
    'XLK': ['반도체', 'AI', '소프트웨어', 'IT서비스'],
    'XLF': ['은행', '증권', '보험', '캐피탈'],
    'XLV': ['바이오', '제약', '의료기기'],
    'XLE': ['정유', '에너지', '화학'],
    'XLI': ['건설', '기계', '조선', '항공'],
    'XLP': ['식품', '소비재'],
    'XLY': ['자동차', '유통', '엔터'],
    'XLB': ['철강', '화학', '소재'],
    'XLC': ['통신', '미디어'],
    'XLRE': ['리츠', '부동산'],
    'XLU': ['전력', '가스']
}

def map_theme_to_stocks(sector):
    themes = THEME_MAPPING[sector]

    # quant_py 마법공식 30종목 중 해당 테마 필터
    magic_30 = quant_py.select_magic_formula(n=30)

    matched_stocks = []
    for stock in magic_30:
        stock_theme = get_stock_theme(stock)  # 종목의 테마 분류

        if stock_theme in themes:
            matched_stocks.append(stock)

    return matched_stocks
```

### 백테스팅 계획

#### 상관성 분석
```python
# 섹터별 한미 상관계수 측정 (2020-2025)
correlations = {
    'XLK - 한국반도체': 0.65,  # 높음
    'XLF - 한국금융': 0.45,    # 중간
    'XLV - 한국바이오': 0.30,  # 낮음
    'XLE - 한국에너지': 0.55   # 중간
}

# 상관성 높은 섹터만 활용
```

#### 기대 성과
```python
expected = {
    'CAGR': '13-16%',
    'Win Rate': '58-63%',
    'Sharpe': 0.7-0.9
}
```

### 리스크

1. **상관성 불안정**: 한미 상관성이 시기별로 변동
2. **개별 이슈**: 섹터는 상승하지만 개별 종목은 하락
3. **Lag 불확실**: 미국 상승이 한국에 반영되는 시간 불명확

---

## 5. Volatility-Adjusted Volume Signal

### 전략 개요
**변동성(ATR)을 고려하여 거래량 임계치를 동적으로 조정**

volume-breakout의 고정 VR 임계치(3.0)를 변동성에 따라 조정.

### 핵심 가설
```
변동성 높은 종목 (ATR 5% 이상)
  → VR 3.0은 "정상" 수준
  → VR 5.0 이상만 의미 있음

변동성 낮은 종목 (ATR 1% 미만)
  → VR 2.0도 "비정상" 수준
  → VR 2.0 이상이면 강한 신호
```

### 구현 방법

```python
def volatility_adjusted_vr_threshold(stock):
    """
    ATR 기반 동적 VR 임계치
    """
    # ATR 계산 (14일)
    atr = calculate_atr(stock, period=14)
    close_price = get_close_price(stock)
    atr_pct = atr / close_price

    # 동적 임계치
    if atr_pct < 0.01:  # 변동성 극소 (1% 미만)
        vr_threshold = 2.0
    elif atr_pct < 0.03:  # 변동성 낮음 (1-3%)
        vr_threshold = 2.5
    elif atr_pct < 0.05:  # 변동성 보통 (3-5%)
        vr_threshold = 3.0
    else:  # 변동성 높음 (5% 이상)
        vr_threshold = 4.0

    return vr_threshold
```

### 백테스팅 계획

```python
# 비교: 고정 VR vs 동적 VR
baseline_fixed_vr = {
    'VR_threshold': 3.0,
    'Win_Rate': 47.3%,
    'Sharpe': 0.13
}

target_dynamic_vr = {
    'VR_threshold': 'ATR-based',
    'Win_Rate': '50-53%',  # +2.7~5.7%p
    'Sharpe': '0.5-0.7'    # +0.37~0.57
}
```

---

## 6. AI-Enhanced Factor Timing

### 전략 개요
**LLM 뉴스 감성 분석을 퀀트 팩터에 가중치로 적용**

kairos의 뉴스 감성을 quant_py 마법공식에 통합.

### 핵심 가설
```
마법공식 점수 높음 + 뉴스 긍정적
  → 더 높은 가중치

마법공식 점수 높음 + 뉴스 부정적
  → 가중치 축소 (펀더멘탈 재검토)
```

### 구현 방법

```python
def ai_enhanced_scoring(stock):
    """
    펀더멘탈 점수 + 뉴스 감성 결합
    """
    # 기본 마법공식 점수 (0-1)
    fundamental_score = quant_py.magic_formula_score(stock)

    # 뉴스 감성 (-1 ~ +1)
    sentiment = kairos.get_sentiment(stock)

    # 결합 점수
    if sentiment >= 0:
        # 긍정 뉴스: 가중치 증가
        combined_score = fundamental_score * (1 + 0.5 * sentiment)
    else:
        # 부정 뉴스: 가중치 감소
        combined_score = fundamental_score * (1 + 0.3 * sentiment)

    return combined_score
```

### 기대 성과
```python
expected = {
    'CAGR': '15-20%',
    'Sharpe': '0.9-1.2',
    'Alpha vs Baseline': '+3~7%p'
}
```

---

## 7. Dynamic Portfolio Hedging

### 전략 개요
**포트폴리오 MDD를 실시간 추적하여 동적으로 포지션 축소**

전체 포트폴리오의 MDD가 -20% 도달 시 자동으로 리스크 축소.

### 핵심 가설
```
포트폴리오 MDD < -20%
  → 시장 변동성 증가 신호
  → 포지션 축소 + 현금 증가

포트폴리오 MDD 회복 > -10%
  → 시장 안정화
  → 포지션 재확대
```

### 구현 방법

```python
def dynamic_hedging():
    """
    매일 장 마감 후 실행
    """
    current_dd = calculate_portfolio_dd()

    if current_dd < -0.20:  # MDD < -20%
        # 위험 모드
        target_allocation = {
            'stocks': 0.50,    # 주식 50%로 축소
            'cash': 0.50       # 현금 50%
        }
    elif current_dd < -0.35:  # MDD < -35% (비상)
        target_allocation = {
            'stocks': 0.30,
            'cash': 0.70
        }
    else:
        # 정상 모드
        target_allocation = {
            'stocks': 0.85,
            'cash': 0.15
        }

    rebalance_portfolio(target_allocation)
```

### 기대 성과
```python
expected = {
    'CAGR': '12-15%',
    'MDD': '-15~20%',  # 크게 개선
    'Sharpe': '1.0-1.5'  # 최우수
}
```

---

## 종합 비교표

| 전략 | 시간축 | 거래빈도 | 구현난이도 | 기대Sharpe | 특징 |
|------|--------|---------|-----------|-----------|------|
| Cross-Market Volume | 단기 | 주 2-3회 | ⭐⭐⭐ | 0.7-0.9 | 한미 시차 활용 |
| Multi-Timeframe | 중장기 | 주 1회 | ⭐⭐ | 0.8-1.0 | 계층적 필터링 |
| Smart Money Flow | 단기 | 주 2-3회 | ⭐⭐⭐ | 0.6-0.8 | 기관 선행 추적 |
| Sector-Stock | 중기 | 주 1회 | ⭐⭐ | 0.7-0.9 | 섹터 회전 활용 |
| Volatility-Adjusted | 단기 | 일 1-2회 | ⭐⭐⭐ | 0.5-0.7 | 동적 임계치 |
| AI-Enhanced | 장기 | 분기 1회 | ⭐⭐⭐⭐ | 0.9-1.2 | AI 통합 |
| Dynamic Hedging | - | 일 1회 | ⭐⭐⭐⭐ | 1.0-1.5 | 리스크 관리 |

---

## 결론

7개 전략은 각각 독립적으로 사용 가능하며, 2-3개를 조합하면 **포트폴리오 Sharpe 1.2-1.5** 달성 가능.

### 추천 조합

#### 보수형
- Multi-Timeframe (50%)
- Dynamic Hedging (30%)
- 현금 (20%)

#### 공격형
- AI-Enhanced (40%)
- Cross-Market (30%)
- Smart Money Flow (30%)

#### 균형형
- Multi-Timeframe (40%)
- Sector-Stock (30%)
- Dynamic Hedging (20%)
- 현금 (10%)

---

**다음 단계**: 각 전략의 상세 백테스팅 및 실전 검증

**작성**: VolumeQuant Research Team
**날짜**: 2026-01-30
