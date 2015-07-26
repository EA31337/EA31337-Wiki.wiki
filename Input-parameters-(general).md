## Brief

EA31337 Lite is divided into the following separate strategies:

  - MA (Moving Average),
  - MACD (Moving Averages Convergence/Divergence),
  - Alligator,
  - RSI (Relative Strength Index),
  - SAR (Parabolic Stop and Reverse system),
  - Bollinger Bands,
  - Envelopes,
  - WPR (Larry Williams' Percent Range),
  - DeMarker,
  - Fractals

each one working separately on M1, M5, M15 and M30 timeframes.

## User settings

### General EA Parameters
### Trailing Parameters

- TrailingStop (int)

  Default trailing stop loss value (in pips) for each opened order.

- DefaultTrailingStopMethod (ENUM_TRAIL_TYPE)

  Default trailing stop loss method. This is usually suppressed by the strategy specific method. Check Enumerations section for more details.

- TrailingStopOneWay (bool), suggested value: TRUE

  If TRUE, then trailing stop moves only in one direction. Otherwise can move in both ways.

- TrailingProfit (int)

  Default trailing profit take value (in pips) for each opened order.

- DefaultTrailingProfitMethod (ENUM_TRAIL_TYPE)

  Default profit take method. This is usually suppressed by the strategy specific method. Check Enumerations section for more details.

- TrailingProfitOneWay (bool), suggested value: TRUE

  If TRUE, then trailing profit moves only in one direction. Otherwise can move in both ways.

- TrailingStopAddPerMinute (int), suggested value: 0 (disabled)

  Decrease trailing stop (in pips) for each opened order per each bar. Set 0 to disable.
  
### Order Parameters

- LotSize (double), suggested value: 0 for auto

  Default lot size to trade. Set 0 for auto calculation which is based on available free margin, account leverage, RiskRatio and broker minimum/maximum values. If your broker supports micro trading, then make sure that TradeMicroLots is enabled.

- TakeProfit (double), suggested value: 0 for unlimited

  Take profit value in pips which is limit when to close the order with profit. If set to 0, the profit take is controlled by DefaultTrailingProfitMethod (which is recommended).

- StopLoss (double), suggested value: 0 for unlimited

  Stop loss value in pips which is limit when to close the order with loss. If set to 0, the profit take is controlled by DefaultTrailingStopMethod (which is recommended).

- MaxOrders (int), suggested value: 0 for auto

  Maximum orders to open at the same time. Set 0 for auto detection which is calculated based on the available free margin, leverage, lot size and RiskRatio.

- MaxOrdersPerType, suggested value: 0 for auto

  Maximum orders to open at the same time per strategy. Set 0 for auto detection which is calculated based on the maximum orders allowed and activated strategies. 

- MaxOrdersPerDay (not implemented yet)

- MinimumIntervalSec (int), suggested value: 0 to disable

  Minimum interval between subsequent trade signals.

- TradeMicroLots (bool), default: TRUE

  Set to TRUE, if your broker supports micro trades.

### Risk Parameters

- RiskRatio (double), suggested value: 0 for auto

  Risk ratio value. Set 1.0 to default, 2.0 to risk twice as normal or 0 for auto calculation which is based on equity/balance ratio and number of active strategies (it's usually low for balance less than 2000).

- MinimalizeLosses (bool), suggested value: FALSE

  Experimental option to minimalize the losses. So if order is profitable, the trailing stops are tighten up.

### Boosting Parameters

Boosting parameters are checked every hour, on the hour. This is useful for low-balance accounts during non-predictable periods when you'd like to disable non-profitable strategies to decrease the risk. Or when you would like to boost your profit when specific strategy is profitable for specific period of time, 


- BestDailyStrategyMultiplierFactor, default value: 1.0

  Lot multiplier boosting factor for the most profitable daily strategy.
 
- BestWeeklyStrategyMultiplierFactor, default value: 1.0

  Lot multiplier boosting factor for the most profitable weekly strategy.

- BestMonthlyStrategyMultiplierFactor, default value: 1.0

  Lot multiplier boosting factor for the most profitable monthly strategy.

- WorseDailyStrategyDividerFactor, default value: 1.0

  Lot divider factor for the worse profitable daily strategy.

- WorseWeeklyStrategyDividerFactor, default value: 1.0

  Multiplier boosting factor for the most profitable weekly strategy.
 
- WorseMonthlyStrategyDividerFactor, default value: 1.0

  Multiplier boosting factor for the most profitable monthly strategy.

### Market parameters

- MinPipChangeToTrade (double)

   Minimum pip change to trade before the bar change. Set 0 to process every tick. Lower is better for smaller spreads.

- MinVolumeToTrade (int)

   Minimum volume to trade.

- MinPipGap (int)

   Minimum gap in pips between trades of the same strategy.

- TrendMethod (bitwise int), valid range: 0-127

  Trend method calculation based on the open and close price values of the less timeframes (M15-MN1).
  For example, if price was opened below previous close price, the trend is considered bearish, etc.

- MaxOrderPriceSlippage (int)

   Maximum price slippage for buy or sell orders (in pips) when opening the order (See: OrderSend).

- DemoMarketStopLevel (int)

   Value of stop level in points (MODE_STOPLEVEL). It's usually 0 for demo, therefore we're hardcoding our value to simulate real market conditions.

- MagicNumber (int), default value: 31337

   Order magic number used as EA and strategy identifier.
   It can use +40 on top of it (each one for each strategy).
   Use different number when running multiple instances of this EA on the same account.

- MaxTries (int)
  
  Number of maximum attempts to execute the order. Re-tries doesn't block EA execution time, as they're queued by the task manager.

### Settings for logging & messages

- PrintLogOnChart (bool), suggested value: TRUE

  When TRUE, print EA statistics on the current chart.

- VerboseErrors (bool)

   When TRUE, print errors to the journal log

- VerboseInfo (bool)

   When TRUE, print info messages to the journal log

- VerboseDebug (bool)

   When TRUE, print debug messages to the journal log.

- VerboseTrace (bool) - not available in Lite version

  When TRUE, print trace messages to the journal log.
  
- WriteReport (bool)

   When TRUE, write report into the file on exit.
   When VerboseDebug is TRUE, it'll be printed to the journal log as well.

### Settings for User Interface & Experience

- SendEmailEachOrder (bool)

   If TRUE, send the e-mail for each opened order.

- SoundAlert (bool)

   If TRUE, play sound for each opened and closed order.

- SoundFileAtOpen (string)

   Sound filename to play when order is opened.

- SoundFileAtClose (string)

   Sound filename to play when order is closed.

- ColorBuy (color), default value: Blue

   Color of the opening arrow on the chart.

- ColorSell (color), default value: Red

   Color of the closing arrow on the chart.

### Other parameters

- E_Mail (string)

   E-mail address.

- License (string)

   License number.