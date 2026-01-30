# Trading Strategy Ideas Lab

VolumeQuant 레포지토리 분석을 통한 신규 매매 전략 연구소

[![Status](https://img.shields.io/badge/status-Research-blue.svg)](https://github.com/VolumeQuant/trading-strategy-ideas)
[![Strategies](https://img.shields.io/badge/strategies-7+-green.svg)](./STRATEGY_IDEAS.md)

---

## 📊 프로젝트 개요

VolumeQuant의 5개 핵심 레포지토리를 심층 분석하여 도출한 **7개의 새로운 매매 전략 아이디어**를 문서화한 연구 프로젝트입니다.

### 분석 대상 레포지토리

1. **quant_py-main** - 한국 주식 펀더멘탈 전략 (마법공식, 멀티팩터)
2. **volume-breakout-backtest** - 거래량 폭발 + 투자자 수급 분석
3. **sector_rotation_research** - 미국 섹터 로테이션 (Hidden Volume, Rotation Spread)
4. **etf-volume-portfolio** - ETF 거래량 스파이크 탐지
5. **kairos-ai-prototype** - AI 뉴스 감성 분석

---

## 🎯 핵심 발견

### 전략 간 시너지
기존 전략들은 각각 다른 시간축, 시장, 데이터를 활용하여 **보완적 특성**을 보임:

| 전략 | 시간축 | 시장 | 핵심 데이터 | Sharpe |
|------|--------|------|------------|--------|
| quant_py | 장기 (3개월) | 한국 | 펀더멘탈 | 0.53 |
| volume-breakout | 단기 (1-10일) | 한국 | 거래량+수급 | 0.13 |
| sector_rotation | 중기 (1주-1개월) | 미국 | 섹터 회전 | ? |
| etf-volume | 단기 (5일) | 미국 | 거래량 | ? |
| kairos | 실시간 | 한국 | 뉴스 감성 | - |

### 미활용 기회

1. **Cross-Market**: 한국-미국 시장 간 8시간 정보 지연
2. **Multi-Factor**: 펀더멘탈 + 거래량 + 뉴스 동시 활용 부재
3. **AI/ML**: 뉴스 감성이 거래 신호로 미변환
4. **Risk Management**: 포트폴리오 수준의 동적 헤징 부재

---

## 💡 7개 전략 아이디어

### 1. Cross-Market Volume Divergence
**한미 시장 거래량 패턴 비교를 통한 선행 신호 포착**

- 미국 섹터 ETF 거래량 급증 → 한국 관련주 선매수
- 기대 Sharpe: 0.7-0.9
- 구현 난이도: ⭐⭐⭐

[상세 보기](./docs/01_cross_market_volume.md)

### 2. Multi-Timeframe Factor Fusion
**장기 펀더멘탈 + 중기 모멘텀 + 단기 거래량 계층적 필터링**

- quant_py (30종목) → 거래량 필터 → 뉴스 필터 → 10-15종목
- 기대 Sharpe: 0.8-1.0
- 구현 난이도: ⭐⭐

[상세 보기](./docs/02_multi_timeframe_fusion.md)

### 3. Smart Money Flow Tracker
**금융투자+연기금 수급과 ETF 흐름 통합 분석**

- 기관 선행 매수 → 개인 추종 전 진입
- 기대 Sharpe: 0.6-0.8
- 구현 난이도: ⭐⭐⭐

[상세 보기](./docs/03_smart_money_flow.md)

### 4. Sector-Stock Cascade
**미국 섹터 강세 → 한국 관련 종목 자동 선별**

- XLK (기술주) 상승 → 한국 반도체/AI 종목 매수
- 기대 Sharpe: 0.7-0.9
- 구현 난이도: ⭐⭐

[상세 보기](./docs/04_sector_stock_cascade.md)

### 5. Volatility-Adjusted Volume Signal
**변동성 고려한 거래량 신호 강도 조정**

- ATR 기반 거래량 임계치 동적 조정
- 기대 Sharpe: 0.5-0.7
- 구현 난이도: ⭐⭐⭐

[상세 보기](./docs/05_volatility_adjusted_volume.md)

### 6. AI-Enhanced Factor Timing
**LLM 뉴스 분석 + 퀀트 팩터 결합**

- 뉴스 감성 점수를 펀더멘탈 팩터에 가중치로 적용
- 기대 Sharpe: 0.9-1.2
- 구현 난이도: ⭐⭐⭐⭐

[상세 보기](./docs/06_ai_enhanced_timing.md)

### 7. Dynamic Portfolio Hedging
**포트폴리오 MDD 기반 동적 헤징 전략**

- MDD < -20% 시 자동 포지션 축소 + 현금 증가
- 기대 Sharpe: 1.0-1.5
- 구현 난이도: ⭐⭐⭐⭐

[상세 보기](./docs/07_dynamic_hedging.md)

---

## 📚 문서 구조

```
trading-strategy-ideas/
├── README.md                          # 프로젝트 개요 (이 파일)
├── STRATEGY_IDEAS.md                  # 전략 아이디어 종합 리포트
├── ANALYSIS_REPORT.md                 # 기존 레포지토리 심층 분석
├── IMPLEMENTATION_PLAN.md             # 구현 우선순위 및 계획
│
├── docs/                              # 개별 전략 상세 문서
│   ├── 01_cross_market_volume.md
│   ├── 02_multi_timeframe_fusion.md
│   ├── 03_smart_money_flow.md
│   ├── 04_sector_stock_cascade.md
│   ├── 05_volatility_adjusted_volume.md
│   ├── 06_ai_enhanced_timing.md
│   └── 07_dynamic_hedging.md
│
└── research/                          # 연구 노트
    ├── cross_market_analysis.md       # 한미 시장 상관성 분석
    ├── ml_model_proposals.md          # ML 모델 제안
    └── risk_management.md             # 리스크 관리 프레임워크
```

---

## 🚀 구현 우선순위

### Phase 1: 즉시 실행 가능 (1개월)

1. **Multi-Timeframe Factor Fusion** ⭐⭐
   - 기존 데이터 활용, 새로운 수집 불필요
   - quant_py + kairos 조합
   - 백테스팅: 2015-2025

2. **Sector-Stock Cascade** ⭐⭐
   - sector_rotation + quant_py 조합
   - 매핑 테이블 구축 필요

### Phase 2: 단기 개발 (3개월)

3. **Smart Money Flow Tracker** ⭐⭐⭐
   - volume-breakout 데이터 활용
   - 기관 선행 패턴 검증

4. **Cross-Market Volume Divergence** ⭐⭐⭐
   - 한미 시장 동조성 분석
   - 시차 최적화

### Phase 3: 고급 개발 (6개월)

5. **AI-Enhanced Factor Timing** ⭐⭐⭐⭐
   - LLM 통합 필요
   - 뉴스 데이터 수집 인프라

6. **Volatility-Adjusted Volume Signal** ⭐⭐⭐
   - ATR 계산 모듈
   - 동적 임계치 최적화

7. **Dynamic Portfolio Hedging** ⭐⭐⭐⭐
   - 포트폴리오 수준 MDD 추적
   - 자동 리밸런싱 시스템

---

## 📊 기대 성과

### 개별 전략 (단독 실행)

| 전략 | 기대 CAGR | 기대 MDD | 기대 Sharpe |
|------|----------|---------|------------|
| Cross-Market Volume | 12-15% | -25~30% | 0.7-0.9 |
| Multi-Timeframe | 14-17% | -20~25% | 0.8-1.0 |
| Smart Money Flow | 10-13% | -30~35% | 0.6-0.8 |
| Sector-Stock Cascade | 13-16% | -25~30% | 0.7-0.9 |
| Volatility-Adjusted | 9-12% | -35~40% | 0.5-0.7 |
| AI-Enhanced Timing | 15-20% | -20~25% | 0.9-1.2 |
| Dynamic Hedging | 12-15% | -15~20% | 1.0-1.5 |

### 통합 포트폴리오 (3-4개 전략 조합)

```
보수형 포트폴리오:
- Multi-Timeframe (50%) + Dynamic Hedging (30%) + 현금 (20%)
- 기대 CAGR: 12-14%
- 기대 MDD: -15~18%
- 기대 Sharpe: 0.9-1.1

공격형 포트폴리오:
- AI-Enhanced (40%) + Cross-Market (30%) + Smart Money (30%)
- 기대 CAGR: 16-20%
- 기대 MDD: -25~30%
- 기대 Sharpe: 0.8-1.0
```

---

## 🔬 연구 방법론

### 1. 전략 설계
- 기존 레포지토리 분석을 통한 강점/약점 파악
- 보완적 특성을 가진 전략 조합
- 시장 구조적 비효율성 활용

### 2. 백테스팅
- In-Sample (2015-2019): 파라미터 최적화
- Validation (2020-2022): 오버피팅 검증
- Out-of-Sample (2023-2025): 최종 성과 평가

### 3. 리스크 관리
- Kelly Criterion 기반 포지션 크기
- 포트폴리오 수준 MDD 모니터링
- 시간축별 손절 전략

### 4. 반복 개선
- 월간 성과 리뷰
- 시장 환경 변화 추적
- 파라미터 동적 조정

---

## 🎯 목표

### 단기 (3개월)
- [ ] 7개 전략 중 2개 백테스팅 완료
- [ ] 데이터 통합 파이프라인 구축
- [ ] Multi-Timeframe 전략 실시간 운영

### 중기 (6개월)
- [ ] 5개 전략 백테스팅 완료
- [ ] ML 모델 2개 개발 (LSTM, XGBoost)
- [ ] 통합 API 배포

### 장기 (12개월)
- [ ] 전체 전략 포트폴리오 Sharpe 1.2 이상 달성
- [ ] 자동 트레이딩 시스템 완성
- [ ] CAGR 15% + MDD -20% 목표 달성

---

## 🤝 기여

새로운 전략 아이디어, 백테스팅 결과, 개선 제안 환영합니다!

이슈 또는 풀 리퀘스트를 통해 참여해주세요.

---

## 📄 라이선스

MIT License

---

## 📞 문의

- GitHub Issues: [이슈 등록](https://github.com/VolumeQuant/trading-strategy-ideas/issues)
- 관련 프로젝트:
  - [quant_py-main](https://github.com/VolumeQuant/quant_py-main)
  - [volume-breakout-backtest](https://github.com/VolumeQuant/volume-breakout-backtest)
  - [sector_rotation_research](https://github.com/VolumeQuant/sector_rotation_research)

---

**작성일**: 2026-01-30
**버전**: 1.0 (Initial Research)
**상태**: 📝 연구 단계

Made with 💡 by VolumeQuant Research Team
