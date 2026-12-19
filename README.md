# Fractal – HTF C2/C3/C4 Model with CISD

## Overview

**Fractal** is a NinjaTrader 8 indicator designed to identify and visualize HTF C2/C3/C4 price-action models, liquidity sweeps, and CISD confirmations.

It builds higher-timeframe candle structures from the active chart data and tracks bullish and bearish setups through their different phases. The indicator also provides HTF candle previews, equilibrium levels, T-Spot zones, deviation projections, and a customizable dashboard.

## Key Features

### 1. Fractal C2/C3/C4 Model
- Identifies bullish and bearish C2 setups.
- Tracks the development of C2, C3, and C4 phases.
- Monitors relevant HTF highs and lows and liquidity sweeps.
- Tracks setup invalidation and structural changes.
- Supports bullish, bearish, and neutral bias filtering.

### 2. CISD Confirmation
- Identifies potential bullish and bearish CISD levels.
- Displays early CISD indications when enabled.
- Confirms bullish CISD when price closes above the relevant level.
- Confirms bearish CISD when price closes below the relevant level.
- Includes optional early CISD alerts.

### 3. Multi-Timeframe Fractal Alignment

The indicator supports automatic, predefined, and custom timeframe configurations.

**Automatic mapping:**

| Chart Timeframe | HTF |
|---|---|
| 1 Minute | 15 Minutes |
| 3 Minutes | 30 Minutes |
| 5 Minutes | 1 Hour |
| 15 Minutes | 4 Hours |
| 1 Hour | 1 Day |
| 4 Hours | 1 Week |
| 1 Day | 1 Month |

**Predefined models:**
- 1m → 15m
- 3m → 30m
- 5m → 1H
- 15m → 4H
- 1H → 1D
- 4H → 1W
- 1D → 1W

Custom LTF and HTF periods are also supported.

### 4. HTF Candle Visualization
- Displays historical HTF candles on the right side of the chart.
- Customizable bullish and bearish candle colors.
- Optional HTF open line.
- Optional vertical lines marking HTF period changes.
- Configurable candle count and horizontal offset.
- Optional HTF high and low levels.

### 5. Liquidity & Price Action References
- Optional Candle 1 Sweep visualization.
- HTF high and low tracking.
- Visual references for relevant liquidity levels.
- Configurable line colors, styles, and widths.

### 6. T-Spot & Equilibrium
- Bullish and bearish T-Spot zones.
- Customizable zone colors and opacity.
- HTF equilibrium levels.
- Configurable equilibrium line appearance.

### 7. Deviation Projections
- Optional deviation level projections.
- Custom comma-separated deviation values.
- Supports Wick and Body calculation methods.
- Customizable line color, style, and width.
- Optional labels for projected levels.

Default deviation levels: `-1, -2, -3`.

### 8. Dashboard & Customization
- Displays instrument, timeframe alignment, directional bias, and date.
- Customizable dashboard position and colors.
- Configurable historical setup display.
- Adjustable labels and visual elements.
- Separate bullish and bearish CISD display options.

### 9. Alerts
- Optional bullish and bearish C2 alerts.
- Optional early CISD alerts.
- Alerts are generated in real-time.

## Installation

1. Download `FractalModel.cs`.
2. Open NinjaTrader 8.
3. Go to **New → NinjaScript Editor**.
4. Locate the **Indicators** folder.
5. Add the source code to your NinjaScript project.
6. Compile the script.
7. Add **Fractal** to your chart.

## Usage Guide

1. Add the indicator to a supported chart timeframe.
2. Select **Auto** to use automatic timeframe mapping, or choose a predefined model.
3. Use **Custom** to configure your own LTF and HTF periods.
4. Select the desired directional bias: Neutral, Bullish, or Bearish.
5. Enable or disable the visual components according to your preference.
6. Adjust HTF candle previews, T-Spot zones, equilibrium, and deviation settings.
7. Enable alerts if you want notifications for C2 formations or early CISD confirmations.

**Important:** The selected chart timeframe must be compatible with the chosen model. Auto mode supports the listed chart timeframes.

## Platform & Requirements

- Platform: NinjaTrader 8
- Indicator type: Overlay
- Calculation mode: On bar close

**Technical Note:** The code uses `Calculate.OnBarClose`, so setup detection and confirmation logic operate on completed bars, not intrabar tick-by-tick signals. This distinction is important when interpreting the timing of plotted setups and confirmations.

## Author

**Nabil Khattabi**

## Disclaimer

This indicator is intended for technical analysis and educational purposes only. It does not provide financial advice or guarantee trading results. Always test and evaluate the indicator before using it in live trading.

## Copyright

© Nabil Khattabi. All rights reserved.
