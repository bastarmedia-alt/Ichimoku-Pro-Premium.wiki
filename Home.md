

# Ichimoku BUY SELL SIDEWAYS PRO PREMIUM
### Official Documentation & User Guide

**Author:** Ravi Raj  
**Brand:** © @ImLVNews  
**Platform:** TradingView  
**Language:** Pine Script v6  
**Project Type:** Technical Analysis Indicator

---

# 1. About the Project

Ichimoku BUY SELL SIDEWAYS PRO PREMIUM is a custom TradingView indicator developed by Ravi Raj using Pine Script v6.

The indicator combines the standard Ichimoku Cloud system with multi-timeframe trend confirmation, BUY/SELL signal conditions, sideways market detection, 52-week High/Low levels, signal strength assessment, and a premium dashboard.

Its purpose is to provide traders with a consolidated technical-analysis interface for evaluating market direction and price conditions.

# 2. Main Features

| Feature | Description |
|---|---|
| Ichimoku Cloud | Standard Ichimoku calculation system |
| Conversion Line | Short-term trend reference |
| Base Line | Medium-term trend reference |
| Leading Span A/B | Cloud boundaries |
| Chikou Span | Optional lagging span |
| BUY Signals | Bullish technical conditions |
| SELL Signals | Bearish technical conditions |
| SIDEWAYS Detection | ATR-based consolidation conditions |
| MTF Confirmation | 1H and 15M trend confirmation |
| 52-Week High/Low | Daily historical price levels |
| Signal Strength | Directional score from 0 to 3 |
| Dashboard | Consolidated market information |
| Alerts | Five configurable alert conditions |

# 3. Ichimoku Settings

The indicator uses the following default parameters:

| Parameter | Value |
|---|---:|
| Conversion Line | 9 |
| Base Line | 26 |
| Leading Span B | 52 |
| Displacement | 26 |

Users can customize the periods from the indicator settings.

# 4. Multi-Timeframe Confirmation

Default timeframe configuration:

- Higher Timeframe: 1 Hour
- Middle Timeframe: 15 Minutes

The MTF calculation evaluates the previous completed candle of the requested timeframe.

When MTF confirmation is enabled, BUY and SELL conditions require agreement from both configured timeframe trends.

# 5. BUY / SELL Signal Logic

## Early Mode

BUY:
- Conversion Line crosses above Base Line.
- Closing price is above Base Line.

SELL:
- Conversion Line crosses below Base Line.
- Closing price is below Base Line.

## Balanced Mode

BUY:
- Bullish Conversion/Base crossover.
- Price above the aligned Ichimoku cloud.
- Conversion Line above Base Line.

SELL:
- Bearish Conversion/Base crossover.
- Price below the aligned Ichimoku cloud.
- Conversion Line below Base Line.

## Strict Mode

Strict mode applies Balanced Mode conditions and additionally checks Base Line slope.

All signal modes are subject to the selected MTF and candle-close confirmation settings.

# 6. SIDEWAYS Detection

SIDEWAYS conditions are evaluated through:

1. Cloud Width / ATR
2. Conversion/Base Line Gap / ATR
3. Base Line Slope / ATR

The market is classified as SIDEWAYS when all configured thresholds are satisfied and SIDEWAYS detection is enabled.

Available controls:
- ATR Period
- Base Slope Lookback
- Cloud Width Limit
- Line Gap Limit
- Slope Limit
- SIDEWAYS Zone Highlight

# 7. 52-Week High / Low

The indicator calculates historical price levels using daily timeframe data.

Default:
- Timeframe: Daily
- Lookback: 252 daily bars

The High and Low levels can be independently displayed or hidden together through the 52 Week High / Low visibility setting.

# 8. Signal Strength

The indicator evaluates three directional components:

1. Current Chart Trend
2. Higher Timeframe Trend
3. Middle Timeframe Trend

Possible readings:

- BULLISH 2/3
- BULLISH 3/3
- BEARISH 2/3
- BEARISH 3/3
- NEUTRAL

This is a technical-condition score, not a probability of profit.

# 9. Dashboard Guide

The premium dashboard displays:

| Field | Meaning |
|---|---|
| Chart Trend | Current chart trend |
| 1H Trend | Higher timeframe trend |
| 15M Trend | Middle timeframe trend |
| Signal Strength | Directional confirmation score |
| Market State | Current classified market condition |
| Copyright | © @ImLVNews |

Available dashboard positions:
- Top Right
- Top Left
- Bottom Right
- Bottom Left

# 10. Alert Configuration

The indicator supports five alert conditions:

1. Premium BUY
2. Premium SELL
3. SIDEWAYS Started
4. Strong BUY
5. Strong SELL

To create an alert:

1. Add the indicator to your chart.
2. Open TradingView's Alert menu.
3. Select the indicator.
4. Select the required alert condition.
5. Configure notification preferences.
6. Create the alert.

# 11. Installation Instructions

1. Open TradingView.
2. Open a chart.
3. Launch Pine Editor.
4. Copy the complete `.pine` source code.
5. Paste it into Pine Editor.
6. Save the script.
7. Click Add to chart.
8. Configure the indicator settings.

# 12. Suggested Timeframes

| Trading Style | Timeframes |
|---|---|
| Scalping | 1H, 15M, 5M |
| Intraday | 1H, 15M, 5M |
| Swing Trading | 1W, 1D, 1H |

The default MTF settings remain 1H and 15M unless changed by the user.

# 13. Limitations

- Signals depend on predefined technical conditions.
- MTF confirmation can delay signals.
- Lower-timeframe requests require careful timeframe selection.
- SIDEWAYS thresholds may need symbol-specific evaluation.
- Historical performance does not guarantee future results.
- The indicator is not an automated trading or execution system.
- Compilation and backtesting should be performed in TradingView before live use.

# 14. Risk Disclaimer

This indicator is provided for educational and technical-analysis purposes only.

It does not constitute financial advice or a recommendation to buy or sell any financial instrument.

No signal guarantees profit or eliminates market risk. Users are responsible for independent analysis, testing, and risk management.

# 15. Author & Copyright

**Project:** Ichimoku BUY SELL SIDEWAYS PRO PREMIUM

**Author:** Ravi Raj

**Brand:** © @ImLVNews

**Platform:** TradingView

**Programming Language:** Pine Script v6

All Rights Reserved.

Unauthorized copying, redistribution, republishing, or commercial distribution is not permitted without prior written authorization from the copyright owner.

---

**© @ImLVNews | Developed by Ravi Raj**
