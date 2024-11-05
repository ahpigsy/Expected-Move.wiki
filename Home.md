# Expected Move and Expected Move Plus

Welcome to the Expected Move strategy tutorial!

## Introduction

![image](https://github.com/user-attachments/assets/e6aa4bcd-e569-440f-8311-938cd11d745f)


**Experience smarter trading with our advanced algorithmic strategy powered by Power Law!  Our code seamlessly integrates with Gunbot trading system, bringing you the following cutting-edge features**:  

**Time-based Execution:** Ensures trades are executed only when optimal conditions are met, reducing unnecessary transactions.
  
**Custom Indicators:** Utilizes a powerful Power Law custom indicator that calculates the average range between candle highs and lows over multiple periods, helping to predict market movements accurately.
  
**Volatility Measurement:** Computes a volatility score based on recent candles, giving you insights into market fluctuations. Trades can be automated based on this volatility score to ensure breakout moves are not missed. 
 
**Automated Order Management:** Automatically cancels all limit sell orders when certain conditions are met, preventing unwanted trades.
  
**Strategic Buying & Selling:** Implements sophisticated strategies combining stochastic indicators and expected price movements to determine the best times to buy or sell, maximizing your profit potential. 
 
**Dynamic Profit Targeting:** Adjusts sell targets based on volatility and profit goals, ensuring you capitalize on favorable market conditions. 
 
**Comprehensive Reporting:** Provides detailed insights and metrics, including total profit, buy/sell ratios, average buy prices, and trading days, all displayed in an easy-to-read sidebar.
  
**Real-time Notifications:** Keeps you informed with real-time notifications about current market conditions and trading actions, ensuring you're always in the loop.  

**Transform your trading approach with our intelligent algorithm, designed to optimize your strategy and enhance your trading efficiency. Whether you're aiming for short-term gains or long-term success, our code adapts to your needs, providing reliable and actionable insights every step of the way.**

## Getting Started  

![image](https://github.com/user-attachments/assets/e6512da5-868d-4632-8e5a-92e260991cf7)  
  
After adding a new pair from the Trading Settings Page, edit the pair.
You now need to select from the Strategy pulldown either 'expected_move' or 'expected_move_plus'  

![image](https://github.com/user-attachments/assets/878496e4-9362-40c1-927d-b6fda5682ba1)


From the Basic Strategy Settings add a Trading Limit, Period and if necessary an Ignore Trades Before value. Choosing "Stop On Next Full Sell" will cease all trading on the pair when the entire quote has been sold.  

![image](https://github.com/user-attachments/assets/57ee1e14-c680-4f28-b451-1715a7dd3807)  
Next choose your Trading Modes. Default values are shown, but you must at least choose one of the following. Expected Move Mode, Stoch Mode, Stoch and Expected Combined or Volatility Breakout.  
Select a profit target percentage and a Volatility Breakout Value.  

Update the pair settings and save changes and you're ready to go!

## Understanding the Side Panel  

![image](https://github.com/user-attachments/assets/9574033f-71f2-441c-a8c0-9b4333af7c86)  
Some are self explanatory others are explained here. 
 
**% Profit Vol (ROI)**  
The ROI formula calculates the percentage return on the invested capital. It shows how much profit or loss you have made relative to the amount of money invested. ROI measures the efficiency or profitability of an investment. A higher ROI indicates a more profitable investment, while a negative ROI indicates a loss.  
You can use this measure as a comparison to other Gunbot strategies. This calculation has been used in Gunbot competitions to determine the winning strategy.  

**Buy/Sell Ratio**  
Is a measure of the proportion of sell orders to buy orders.  
Different trading strategies can result in varying buy/sell ratios. For example, using the Expected Range mode often results in a higher buy/sell ratio. This is because the algorithm aims to buy low and sell high in a single step, ideally achieving a 1:1 ratio (displayed as 1.00). A higher ratio in this context suggests successful execution of this strategy, reflecting the algorithm's effectiveness in capitalizing on price fluctuations.  
The Stoch trading mode on the other hand will typically have a lower ratio because it will only buy below a certain Stoch value. It's may have several buys and make a single sell above the predetermined Stoch Sell level.  

**Stoch Buy Level**  
In the 'Stoch' or 'Expected & Stoch' trading modes, the Stoch Buy Level is the threshold value below which the strategy will initiate a market buy order.  

**Stoch Sell Level**  
In the 'Stoch' or 'Expected & Stoch' trading modes, the Stoch Sell Level is the threshold value above which the strategy will initiate a market sell order.  Is used in conjunction with Stoch Profit Target below.  

**Stoch Profit Target**  
The Stoch Profit Target works alongside the Stoch Sell Level to trigger a market sell order. Both conditions must be met for the sell order to be executed.  The selling price is determined by adding percentage value to the Average Buy Price. A custom indicator is shown on chart at the selling price, (see below).  
![image](https://github.com/user-attachments/assets/db50e042-bc66-4675-b7bc-54db9a88e4eb)  

**Volatility Indicator**  
The calculation measures the price volatility of the pair over a predetermined period. This score indicates how much the price fluctuates relative to the highest closing price in the specified period, providing a normalized measure of volatility.  
Typically a score of between 0 - 5 is Normal Volatility.  
5-10 is Moderate.  
10-20 is High.  
20+ is Extreme.  
Use this indicator in conjunction with the user submitted 'Volatility Value' to generate breakout buys, either from a higher high breakout or a breakout from the low price position.  

**Expected Move % Range**  
This power-law transformation expected range is used to understand typical price movement and volatility of the pair over a significant number of periods.  
![image](https://github.com/user-attachments/assets/e360d9c5-9226-40dd-b59a-719f73fd30a9)  
**It's the most critical aspect of the entire strategy.  On every candle change the strategy dynamically calculates the buy low and sell high price for a particular candle period to new values.**

## How to trade  

### Pair/Period/Trading Limit  

Expected Move strategy allows for several ways to increase your wealth.  Users need to consider what they are trying to achieve.  Slow and steady capital growth, moderate returns over time, or fast lower returns over smaller time periods.  
This is achieved by choosing the correct Pair/Period/Trading Limit for your circumstance.  
Simulator mode is your friend in this instance. Use the simulator to choose a pair and time frame and look at your Expected Move % Range.  See the examples below.  

![image](https://github.com/user-attachments/assets/d530a6ba-cb46-4d42-bf5a-4fa403ea69f4)  
**SOL/USDT 2.07%**  
![image](https://github.com/user-attachments/assets/63f72593-ca63-43d6-bfeb-fa2f55c3f827)  
**AVAX/USDT 3.3%**  
![image](https://github.com/user-attachments/assets/dc5da191-821e-4080-9c77-55903a9a18a4)  
**JASMY/USDT 1.76%**  
![image](https://github.com/user-attachments/assets/91e48694-93d9-4091-85a8-5344fa916fb2)  
**BTC/USDT 2.3%**  
![image](https://github.com/user-attachments/assets/0de7aae2-4192-42cd-89a7-de88d0aee3a0)  
**NOT/USDT 0.35%**  

The Expected Move % Range value gives you an indication as to the profit return you'll receive per trade when using the default trading mode Expected Move.  A higher Period will give you greater % returns but takes longer to achieve. Lower periods will give you lower returns but makes the trading more active with more frequent buys and sells. Carefully consider your Trading Limit/Period as this will impact your capital usage.

### Safety Feature 1 Trade Per Candle   
Expected Move has a safety feature that only allows 1 trade per candle period.  So consider the above trading scenarios and the consequences on your trading capital over a single days trading.  
SOL/USDT Trading period 60 minutes divided into 1440 minutes per day = 24 X $40 Trading Limit = Maximum possible expenditure of $960 per day.  
AVAX/USDT (1440 min/120 min) x $30TL = $360 per day.
JASMY/USDT (1440 min/15 min) x 12TL = $1152 per day.  
BTC/USDT (1440 min/240 min ) x 150TL = $900 per day.  
PEPE/USDT (1440 min/1 min) x 1TL = $1440 per day.  

**Consider these are the maximums that could happen per day. This is unlikely as it would require the pair to be hitting the lower bound buy price on every time frame without any retracement to the upside.**
 
So having said all this, generally a good starting point is to select a period that will generate a return of at least 1%.  Ultimately your aim is to choose your Trading Limit/Period that your financial situation can tolerate. Further capital preservation is carried out by using the differing trading modes to be explained below. 
  
  
### Trading Modes  
Several trading modes are available. All can be used in conjunction with each other to obtain a variety of trading strategies.  

**Expected Move**  
This is the default trading mode as described above. Buy low and sell high targets are calculated from our Power Law algorithm based on the candle time period that's been selected. As soon as a Market Buy is made a corresponding Limit Sell order is placed at the High Sell Target Level.
  
**Stoch**  
Uses an internally calculated Stoch Buy indicator that has been previously input by the user. When the value is hit a market buy order is made at the Trading Limit value. Stoch Sell Level inputs along with a percentage gain set by the user is used to set the selling price. A green indicator is shown on the chart to indicate the selling level (see the Expected Move % Range image above). The selling price is calculated as the Average Buy Price plus the Stoch Profit Target % value.
When this mode is used in isolation no buy or sell targets are show on screen only the custom sell indicator.
  
**Expected & Stoch**  
Combines both Expected and Stoch modes together. In order for a Market Buy to occur both the Lower Expected Buy Target and the Stoch Buy Level must be true. As with Expected Move mode, when a Market Buy order is placed a Limit Sell order is immediately placed at the Sell Target Level.  This trading mode is useful in limiting excessive buys at higher prices and conserving capital.
  
**Volatility Breakout**  
If the Volatility Indicator is above the user inputted Volatility Value a Market Buy occurs at the Expected Move Sell Target price.  As soon as a Market buy is made the green custom price target indicator is updated with the selling price. The selling price is calculated as the Average Buy Price plus the Stoch Profit Target % value. Use this trading mode to force buys on fast moving breakouts either from a low or high position.   This is a very powerful trading mode, but can also lead to bagging coins very quickly.  

**Stoch Limit Order**  
This is not so much a trading mode but rather an addition to the Stoch trading mode. Use this option to place Limit Sell orders instead of Market Sell orders at the Stoch Profit Target price.  

# **Introducing ExpectedMovePlus Volatility Hunter-Pair Selector**

Are you ready to take your crypto trading to the next level? Meet the **ExpectedMovePlus Volatility Hunter-Pair Selector**, a powerful Gunbot autoconfig designed to enhance your trading strategy by focusing on market volatility and maximizing profit opportunities.

### Key Features:

- **Targeted Pair Selection**: Automatically adds trading pairs, carefully selected based on standard deviation analysis. Pairs are chosen for short-term exposure and profitability, ensuring you’re trading only the most volatile and promising assets.

- **Strategic Trading Settings**: 
  - **Profit Target**: Configured for efficient scalping, capturing small but frequent profits from short-term market movements.
  - **Stochastic Oscillator**: Fine-tuned to optimize entry and exit points.
  - **Volatility Breakout**: Capitalizes on market volatility, allowing for more dynamic trading opportunities.

- **Smart Pair Management**:
  - **Automated Pair Removal**: Ensures that only active pairs remain in your trading list, removing any pairs that haven’t been active or hold no balance, thus keeping your portfolio lean and focused.

### Flexibility and Control:
- **Multiple Configurations Supplied**: Several pre-configured setups are provided, each tailored for different trading scenarios. These configurations can be manually edited by the user to fit their specific needs and preferences. Every aspect of the autoconfig is fully editable in the code editor, giving you complete control over your trading strategy.

### How to Use:
- **Three Default Settings**: The ExpectedMovePlus Volatility Hunter-Pair Selector comes with three default settings:
  - **5-minute timeframe**
  - **15-minute timeframe**
  - **30-minute timeframe**

  Each setting is configured to trade up to 10 pairs with a trading limit of $18. These settings are reasonably aggressive, with the 5-minute timeframe being the most aggressive and the 30-minute timeframe being the least aggressive. Lowering the number of pairs will reduce your overall market exposure, allowing for a more conservative approach if desired.

- **Getting Started**: To get started, simply rename one of the supplied configurations to `autoconfig.json` and load it into your root Gunbot folder. **Add at least one pair using the ExpectedMovePlus strategy (e.g., USDT-BTC), ensuring that it has at least some balance to prevent it from being automatically removed.**  
Turn on 'use autoconfig' from the 3 button pulldown next to the menu bar**

### Compatibility:
- **Works with ExpectedMovePlus**: This autoconfig is specifically designed to work with the ExpectedMovePlus strategy, leveraging its enhanced features.

### Why Choose ExpectedMovePlus Volatility Hunter-Pair Selector?

This autoconfig is perfect for traders who want to harness the power of volatility and scalping strategies to maximize their trading potential. The **ExpectedMovePlus Volatility Hunter-Pair Selector** empowers you to take advantage of short-term market opportunities with confidence, allowing you to trade smarter and achieve better results.

### **Warnings:**
- **Relatively Experimental:** This autoconfig is relatively experimental. We do not recommend holding the selected pairs long term—they are designed for quick in-and-out trades.
- **Frequent Cycling:** Gunbot will cycle through trades frequently. For optimal performance, it’s best to leave it alone to do its thing without manual intervention.
- **Base Currency Usage:** While trading limits are set to be low, this autoconfig will use all available base currency if necessary. Ensure you have an adequate base balance and appropriate risk management strategies in place to prevent overexposure.
- **Volatility Breakouts:** This autoconfig is set to buy during volatility breakouts, which can lead to quick market entries. This feature can be disabled by the user if desired.
- **Pair Selection:** This autoconfig may trade pairs you probably don’t want to own, as pairs are chosen for short-term exposure and profitability. If you don't like the pair it has picked, just disable it in settings—it will be removed in the next round.
- **Turning Off Autoconfig:** If you decide you don't want to use this autoconfig, simply use the 3-button pulldown menu and turn off autoconfig to stop it.
- **Separate Instance:** **Do not use or combine this autoconfig with any other autoconfig file.** It is recommended that you use this autoconfig in a separate instance of Gunbot to avoid conflicts.
- **Simulator Mode:** Works in simulator mode. **Try it there first to get a feel for how it operates before using it in live trading.**

### **How to Get It:**
- **Not Included with Standard ExpectedMove:** The ExpectedMovePlus Volatility Hunter-Pair Selector is not provided with the standard ExpectedMove download. It can only be obtained by direct contact with Ahpigsy.
- **Paid-Up Users Only:** To access the ExpectedMovePlus Volatility Hunter-Pair Selector autoconfig, you must be a paid-up user.
- **Contact Ahpigsy:** Once you're eligible, contact Ahpigsy on Telegram to get the autoconfig.
- **Join Our Community:** Join our Telegram group at [https://t.me/+lyDYxBTV0atkMTc1](https://t.me/+lyDYxBTV0atkMTc1) for support, updates, and to connect with other traders.
- **Get Free 2 weeks usage:** New users can take advantage of our 2 weeks free usage allowing them to get started with ExpectedMove and ExpectedMovePlus. Contact Ahpigsy directly through the Telegram group to get this special access.

### **Availability:**
- **Exclusive Access:** This autoconfig and the included configurations are only available to paid-up users. Make sure you’re eligible to take full advantage of this powerful trading tool.


## What's the difference between Expected Move and Expected Move Plus Strategies?  
The major difference is that Expected Move Strategy makes greater use of Limit Sell orders. It will most always try and place a Limit Sell order at the Expected High Sell Target.  It's not uncommon to see many Limit Sell orders on screen waiting to be filled. This is normal trading behaviour.  
![image](https://github.com/user-attachments/assets/2b34f724-67e8-4ec3-bf90-5650e9227ade)  
Whereas Expected Move Plus uses a slightly different selling algorithm. It will initially try and place a Limit Sell order trying to maximise profit through a LIFO (last in first out) scenario. However if it sees better profit opportunities by holding and placing a Market Sell at a higher price it will. 
![image](https://github.com/user-attachments/assets/44b67433-1b06-4594-b3c4-0b21dd9b51b3)  
If you want instant gratification and a more volatile trading experience use Expected Move.  It can also help reduce holding bags of coins compared to Plus. However testing has shown that Expected Move Plus can possibly be more profitable and can certainly provide more hero trades.  


## What to do when the market goes against you?  
In a falling market the last thing you want to do is to try and catch a falling knife. You really need to conserve your capital, so stop buying or at least reduce your buying until conditions improve.  
There are a few things you can do.  
![image](https://github.com/user-attachments/assets/c6220b9b-db7f-4337-ab23-052c605f1ab5)  
_**Turning Buy Enabled off will stop buying altogether. Increasing the Trading Period will only allow one buy per candle period. Lowering the Trading Limit will lower your spend per buy.**_
 
**Increase your trading period.**  
Because Expected Move will only buy once per candle, increasing your Trading Period will slow down any buying. You can even slow buying to once a week if need be. Changing the Trading Period is not guaranteed that there will be a buy every candle period. It will depend if the candle falls to the expected low price before it will buy.  
**Lower your Trading Limit**  
Lowering your trading limit, or stop buying altogether until the market settles down.  
**Change Trading Mode to 'Expected & Stoch'**  
Doing this will force any buys to occur only when the Lower Expected Buy Target and the Stoch Buy Level are met.  The more you lower the Stoch level the harder it will become for a buy to take place.  This option is great for catching those deep wicky dips.  
**Trade only in Stoch Mode**  Setting Stoch to a very low value and trading in a higher time period can dramatically lower the frequency of buys and can catch some great dips at the same time.  

![image](https://github.com/user-attachments/assets/5736917e-d01a-47ab-a335-8b19aea972c5)
**This pair was trading on a 5 minute candle when Bitcoin had a crash. As the crash continued we moved the trading period upwards to 15, 30 and eventually 1 hour. This had the effect of widening the % range between buys and the corresponding sells too had a widening range. Because there were less buys (max 1 per candle) we kept our funds intact and when the bottom was in we turned the timeframe back to 5 minutes to take advantage of the volatility on the way back up.**   

## Best Practises and Notes  
1/ When changing settings it's always good practise to Stop Trading first, then make any changes and save them, then Start Trading again.  
2/ **WARNING: Expected Move does not have any stop loss feature and it will use all funds in your account if allowed.**  
3/ Don't change strategies between Expected Move and Expected Move Plus until you've exhausted your entire bag of quote.  Unpredictable PnL results (ie displayed trade losses) can occur if you change strategies mid stream.  
4/ Add the Stoch Indicator and choose the choose the %K setting to view where your Stoch Buy and Sell levels are at.  
![image](https://github.com/user-attachments/assets/f43c4c97-c81b-4613-9c72-d5380023f10a)
![image](https://github.com/user-attachments/assets/95b9f0a6-f90b-4e24-b8c5-5de54462160d)
![image](https://github.com/user-attachments/assets/949838fc-5291-48b3-985f-20ad5c658b17)

![image](https://github.com/user-attachments/assets/d98280b6-75eb-4588-b940-0cb3d04e4040)

5/ If you see the message "Expected range % is too low". It means that the internal algorithm either doesn't have enough data to calculate the expected range, or that conditions are unfavourable to trade in this candle range.  You have the option to wait until the algorithm decides it can start trading again. Or increase the trading period to the next highest timeframe. Keep doing so until the Expected Move % becomes positive. 



## Screenies  
![image](https://github.com/user-attachments/assets/858d1121-9ade-4a22-ae57-1a1c7f0b32a3)  
Expected Move strategy showing a line of Limit orders already sold and many more in the queue to be sold at at profit. 

![image](https://github.com/user-attachments/assets/2c01b520-f3dc-43e4-8dcc-0e8326e3b221)
Bitcoin doing some nice DCAing (Dollar Cost Averaging).  A wonderful example of Bitcon buying all the way day down to it's local low then selling it's entire bag to be fully in profit. Some things to note. High ROI. Longer trading period of 4 hours. Using Expected & Stoch trading mode.

![image](https://github.com/user-attachments/assets/4ba2bcbc-baf8-4395-881b-82b2198cb7ba)
From the previous screen above. Some exceptional individual BTC trading profits.  

![image](https://github.com/user-attachments/assets/fe49e228-c169-41ab-b3c9-da8afbeb733b)  
![image](https://github.com/user-attachments/assets/0d58ec77-7204-4461-b37a-70d807b5c1b3)

Two examples of Volitality Breakout Buying and the corresponding selling.  User sets a volatility breakout value. If the value is exceeded Expected Move will buy on the expected high price then place a Limit Sell trade at the Stoch Profit Target level.

![image](https://github.com/user-attachments/assets/9e38e401-447e-4a99-9eb8-ac217f638a82)  
Expected Move is kinda smart that it knows when it wants to trade a candle period or not. In this example on the left side of the chart it's happily trading at 5 minutes. Over this last weekend the market slowed down so much so that Expected Move % Range changed to 0%. No trading. I lifted the the period to 15m and the % changed to 1.4.  Even then it didn't want to trade for some time (no trades in middle part of chart) Now this morning it started trading again, I'm now able to turn 5 minute period  back on and it's trading with a % of 0.47.
We hope you enjoyed the wiki! This will be updated on an ongoing basis.
