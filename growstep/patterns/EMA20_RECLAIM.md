# GROWSTEP — EMA20 RECLAIM

## Metadata

- Pattern ID: GS-001
- Version: 1.0
- Category: Swing Trading / Momentum
- Direction: LONG ONLY
- Primary Timeframe: Daily (1D)
- Confirmation Timeframe: 4H
- Entry Timeframe: 15m / 5m
- Status: Research / Backtesting Required

## 1. Pattern Definition

EMA20 Reclaim is a bullish setup in which
price recovers above the 20-day exponential
moving average following a pullback or
temporary consolidation.

The objective is to identify renewed bullish
momentum before the stock becomes extended.

## 2. Technical Indicators

- EMA20
- SMA50
- SMA200
- Volume
- ATR
- Relative Strength

## 3. Market Requirements

- US equities
- Sufficient trading liquidity
- Average daily dollar volume >= $20M
- Relative Strength >= 65
- Prefer a constructive market environment
- No short selling

## 4. Setup Conditions

- Price pulls back toward or below EMA20.
- Price reclaims EMA20 from below.
- Daily candle closes above EMA20.
- Prefer a rising SMA50.
- Prefer price above SMA50.
- Higher Low confirmation is preferred.
- Volume confirms renewed buying interest.

## 5. Volume Confirmation

- Minimum relative volume: 1.8x
- Compare against previous 20 daily sessions.
- Strong candle close is preferred.

This threshold requires historical validation.

## 6. Anti-Chase Rule

- Preferred EMA20 extension: 0% to 5%.
- Reject continuation entries more than 8%
  above EMA20.
- Avoid excessive price extension.

## 7. Entry Triggers

- EMA20 Reclaim confirmation.
- Higher Low Breakout.
- Breakout above confirmation candle high.
- Intraday confirmation on 15m or 5m.

## 8. Invalidation

- Failed EMA20 Reclaim.
- Breakdown below the confirmed Higher Low.
- Significant bearish volume.
- Deterioration of market structure.

## 9. Risk Management

- Define stop loss before entry.
- Calculate position size based on risk.
- Avoid moving stop loss further away.
- Partial profit taking is permitted.
- Manage remaining position by trend.

## 10. Research Requirements

Evaluate:

- Win Rate
- Profit Factor
- Expectancy
- Maximum Drawdown
- Average R Multiple
- Holding Period
- Market Regime Sensitivity
- Volume Confirmation Effectiveness

Include transaction costs, slippage and
out-of-sample testing.

Never use future data.

## 11. AI Guardrails

- Do not invent market data.
- Do not invent backtesting results.
- Distinguish facts from assumptions.
- Identify missing confirmation signals.
- Do not execute trades automatically.
- Treat this document as research material.

## 12. Knowledge Base Metadata

- Source: Growstep Automation Lab
- Created: 2026-12-14
- Knowledge Engine: Astra v1.0
- Document Type: Trading Pattern
- Language: English
- Validation Status: Not Yet Backtested

## 13. Changelog

### v1.0 - 2026-12-14

- Initial pattern definition.
- Added EMA20 Reclaim conditions.
- Added Higher Low confirmation.
- Added anti-chase rules.
- Added risk management.
- Initial knowledge synchronization test.
