# Awesome 港美股投资 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 🚀 一份精心整理的港美股投资资源清单，涵盖数据源、交易API、量化框架、学习资源、工具软件等

[![Stars](https://img.shields.io/github/stars/your-repo/awesome-hk-us-stocks?style=social)](https://github.com/your-repo/awesome-hk-us-stocks)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/your-repo/awesome-hk-us-stocks/graphs/commit-activity)

<p align="center">
  <img src="https://raw.githubusercontent.com/your-repo/awesome-hk-us-stocks/main/banner.png" alt="Awesome HK US Stocks" width="600">
</p>

## 📋 目录

- [📊 行情数据源](#-行情数据源)
  - [免费数据源](#免费数据源)
  - [付费数据源](#付费数据源)
  - [另类数据](#另类数据)
- [🏦 券商与交易API](#-券商与交易api)
  - [美股券商](#美股券商)
  - [港股券商](#港股券商)
  - [全球多市场](#全球多市场)
- [🤖 量化交易框架](#-量化交易框架)
  - [Python框架](#python框架)
  - [回测引擎](#回测引擎)
  - [实盘交易系统](#实盘交易系统)
- [📈 技术分析库](#-技术分析库)
- [🧠 机器学习与AI](#-机器学习与ai)
- [📰 新闻与舆情](#-新闻与舆情)
- [📚 学习资源](#-学习资源)
  - [书籍推荐](#书籍推荐)
  - [在线课程](#在线课程)
  - [论文与研究](#论文与研究)
- [🛠️ 实用工具](#️-实用工具)
  - [股票筛选器](#股票筛选器)
  - [财务分析](#财务分析)
  - [投资组合管理](#投资组合管理)
- [📱 移动应用](#-移动应用)
- [💬 社区与论坛](#-社区与论坛)
- [📅 财经日历](#-财经日历)
- [🔔 监管与合规](#-监管与合规)
- [🎯 策略模板](#-策略模板)
- [贡献指南](#贡献指南)

---

## 📊 行情数据源

### 免费数据源

| 名称 | 覆盖市场 | 数据类型 | 频率限制 | 说明 |
|------|----------|----------|----------|------|
| [Yahoo Finance](https://finance.yahoo.com/) | 🇺🇸🇭🇰 全球 | OHLCV、基本面 | 2000次/小时 | 最广泛使用的免费数据源 |
| [Alpha Vantage](https://www.alphavantage.co/) | 🇺🇸 美股为主 | 实时/历史行情 | 5次/分钟 | 提供技术指标API |
| [Finnhub](https://finnhub.io/) | 🇺🇸🇭🇰 全球 | 实时行情、新闻 | 60次/分钟 | WebSocket实时推送 |
| [IEX Cloud](https://iexcloud.io/) | 🇺🇸 美股 | 实时/历史行情 | 免费额度有限 | 高质量美股数据 |
| [Polygon.io](https://polygon.io/) | 🇺🇸 美股 | Tick级数据 | 5次/分钟(免费) | 专业级市场数据 |
| [Tiingo](https://www.tiingo.com/) | 🇺🇸 美股 | EOD/IEX实时 | 500次/小时 | 新闻+价格数据 |
| [EODHD](https://eodhd.com/) | 🇺🇸🇭🇰 全球 | EOD数据 | 20次/天(免费) | 70+交易所覆盖 |
| [Quandl/Nasdaq](https://data.nasdaq.com/) | 🇺🇸 美股 | 另类数据 | 视数据集而定 | 被Nasdaq收购 |
| [yfinance](https://github.com/ranaroussi/yfinance) | 🇺🇸🇭🇰 全球 | OHLCV | 无官方限制 | Python库，Yahoo数据 |
| [akshare](https://github.com/akfamily/akshare) | 🇨🇳🇭🇰🇺🇸 | 全品种 | 视来源而定 | 中文友好，数据源丰富 |
| [Tushare](https://tushare.pro/) | 🇨🇳🇭🇰 | A股港股 | 积分制 | 中国市场首选 |
| [OpenBB](https://openbb.co/) | 🇺🇸🇭🇰 全球 | 综合终端 | 开源免费 | 开源Bloomberg替代品 |

### 付费数据源

| 名称 | 覆盖市场 | 特点 | 价格范围 |
|------|----------|------|----------|
| [Bloomberg Terminal](https://www.bloomberg.com/professional/solution/bloomberg-terminal/) | 全球 | 行业标准，最全面 | $24,000+/年 |
| [Refinitiv Eikon](https://www.refinitiv.com/en/products/eikon-trading-software) | 全球 | 路透社数据，实时新闻 | $22,000+/年 |
| [FactSet](https://www.factset.com/) | 全球 | 深度基本面分析 | 定制价格 |
| [S&P Capital IQ](https://www.spglobal.com/marketintelligence/en/solutions/sp-capital-iq-platform) | 全球 | 企业信用、估值 | 定制价格 |
| [Intrinio](https://intrinio.com/) | 🇺🇸 美股 | API友好，价格适中 | $75+/月 |
| [Quiver Quant](https://www.quiverquant.com/) | 🇺🇸 美股 | 国会交易、对冲基金持仓 | $10+/月 |
| [Koyfin](https://www.koyfin.com/) | 全球 | 可视化分析平台 | $0-49/月 |
| [SimFin](https://simfin.com/) | 🇺🇸 美股 | 基本面数据 | $0-29/月 |

### 另类数据

| 名称 | 数据类型 | 说明 |
|------|----------|------|
| [Sentdex](https://sentdex.com/) | 情感分析 | 新闻情感指数 |
| [StockTwits](https://stocktwits.com/) | 社交情感 | 股票社交平台 |
| [Reddit API](https://www.reddit.com/dev/api/) | 社交讨论 | WSB等subreddit分析 |
| [SEC EDGAR](https://www.sec.gov/edgar) | 监管文件 | 13F、10K、8K等 |
| [Unusual Whales](https://unusualwhales.com/) | 期权流 | 大单期权监控 |
| [Insider Trading](https://www.secform4.com/) | 内部交易 | Form 4数据 |
| [Short Interest](https://www.finra.org/finra-data/browse-catalog/short-sale-volume-data) | 做空数据 | FINRA官方数据 |
| [Dark Pool](https://www.cboe.com/us/equities/market_share/) | 暗池交易 | 场外交易占比 |

---

## 🏦 券商与交易API

### 美股券商

| 券商 | API支持 | 佣金 | 特点 | 适合人群 |
|------|---------|------|------|----------|
| [Interactive Brokers](https://www.interactivebrokers.com/) | ✅ TWS/Web API | $0.0005-0.005/股 | 专业级，全球市场 | 专业交易者 |
| [Alpaca](https://alpaca.markets/) | ✅ REST/WebSocket | $0 | 专为算法交易设计 | 量化开发者 |
| [TD Ameritrade](https://www.tdameritrade.com/) | ✅ thinkorswim API | $0 | 强大图表工具 | 技术分析者 |
| [Robinhood](https://robinhood.com/) | ⚠️ 非官方 | $0 | 简洁易用 | 新手投资者 |
| [E*TRADE](https://us.etrade.com/) | ✅ REST API | $0 | 期权工具强大 | 期权交易者 |
| [Tradier](https://tradier.com/) | ✅ REST API | $0 股票 / $0.35期权 | API优先设计 | 开发者 |
| [Webull](https://www.webull.com/) | ⚠️ 非官方 | $0 | 免费Level 2 | 日内交易者 |
| [Firstrade](https://www.firstrade.com/) | ❌ | $0 | 中文服务好 | 华人投资者 |

### 港股券商

| 券商 | API支持 | 佣金 | 特点 | 适合人群 |
|------|---------|------|------|----------|
| [富途证券 Futu](https://www.futunn.com/) | ✅ OpenAPI | 万3 | API完善，社区活跃 | 量化用户 |
| [老虎证券 Tiger](https://www.itiger.com/) | ✅ Open API | 万2.9 | 一户通全球 | 多市场交易者 |
| [盈透证券 IBKR](https://www.interactivebrokers.com.hk/) | ✅ TWS API | 0.08% min $18 | 专业级 | 机构/专业户 |
| [长桥证券 Longbridge](https://longbridge.com/) | ✅ OpenAPI | 万3 | 产品体验好 | 新一代投资者 |
| [华盛证券](https://www.hstong.com/) | ⚠️ 有限 | 万2.5 | 港股通 | 大陆投资者 |
| [耀才证券](https://www.bfrss.com.hk/) | ❌ | 万2.5 | 本地老牌 | 香港本地人 |
| [辉立证券](https://www.poems.com.hk/) | ⚠️ 有限 | 0.25% | 多市场 | 传统投资者 |

### 全球多市场

| 平台 | 覆盖市场 | API | 说明 |
|------|----------|-----|------|
| [Interactive Brokers](https://www.interactivebrokers.com/) | 150+市场 | ✅ | 全球最广覆盖 |
| [Saxo Bank](https://www.home.saxo/) | 40+市场 | ✅ | 欧洲领先 |
| [IG](https://www.ig.com/) | 全球CFD | ✅ | CFD专家 |
| [OANDA](https://www.oanda.com/) | 外汇+CFD | ✅ | 外汇首选 |

---

## 🤖 量化交易框架

### Python框架

| 名称 | Stars | 特点 | 适用场景 |
|------|-------|------|----------|
| [Zipline](https://github.com/quantopian/zipline) | ![](https://img.shields.io/github/stars/quantopian/zipline?style=social) | Quantopian开源，事件驱动 | 策略回测 |
| [Backtrader](https://github.com/mementum/backtrader) | ![](https://img.shields.io/github/stars/mementum/backtrader?style=social) | 灵活强大，文档完善 | 回测+实盘 |
| [VectorBT](https://github.com/polakowo/vectorbt) | ![](https://img.shields.io/github/stars/polakowo/vectorbt?style=social) | 向量化回测，速度极快 | 高频回测 |
| [QLib](https://github.com/microsoft/qlib) | ![](https://img.shields.io/github/stars/microsoft/qlib?style=social) | 微软出品，AI量化 | ML/AI策略 |
| [PyAlgoTrade](https://github.com/gbeced/pyalgotrade) | ![](https://img.shields.io/github/stars/gbeced/pyalgotrade?style=social) | 轻量级，易上手 | 入门学习 |
| [Lean](https://github.com/QuantConnect/Lean) | ![](https://img.shields.io/github/stars/QuantConnect/Lean?style=social) | QuantConnect引擎，工业级 | 专业量化 |
| [Jesse](https://github.com/jesse-ai/jesse) | ![](https://img.shields.io/github/stars/jesse-ai/jesse?style=social) | 加密货币为主 | 加密交易 |
| [Freqtrade](https://github.com/freqtrade/freqtrade) | ![](https://img.shields.io/github/stars/freqtrade/freqtrade?style=social) | 加密货币机器人 | 自动交易 |
| [vnpy](https://github.com/vnpy/vnpy) | ![](https://img.shields.io/github/stars/vnpy/vnpy?style=social) | 国产开源，中文友好 | A股期货 |
| [QUANTAXIS](https://github.com/QUANTAXIS/QUANTAXIS) | ![](https://img.shields.io/github/stars/QUANTAXIS/QUANTAXIS?style=social) | 全栈量化解决方案 | 全市场 |
| [Rqalpha](https://github.com/ricequant/rqalpha) | ![](https://img.shields.io/github/stars/ricequant/rqalpha?style=social) | 米筐开源引擎 | A股 |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | ![](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRL?style=social) | 强化学习框架 | DRL策略 |

### 回测引擎

```python
# 快速对比代码示例

# Backtrader
import backtrader as bt
cerebro = bt.Cerebro()
cerebro.addstrategy(MyStrategy)
cerebro.run()

# VectorBT (向量化，更快)
import vectorbt as vbt
pf = vbt.Portfolio.from_signals(close, entries, exits)
pf.total_return()

# QLib (AI导向)
from qlib.contrib.strategy import TopkDropoutStrategy
strategy = TopkDropoutStrategy(model=model, topk=50)
```

### 实盘交易系统

| 名称 | 支持券商 | 特点 |
|------|----------|------|
| [ib_insync](https://github.com/erdewit/ib_insync) | IBKR | 异步IB接口封装 |
| [alpaca-trade-api](https://github.com/alpacahq/alpaca-trade-api-python) | Alpaca | 官方Python SDK |
| [futu-api](https://github.com/FutunnOpen/py-futu-api) | 富途证券 | 官方OpenAPI |
| [tigeropen](https://github.com/tigerbrokers/openapi-python-sdk) | 老虎证券 | 官方SDK |
| [longbridge](https://github.com/longbridge/openapi-sdk) | 长桥证券 | 官方OpenAPI |

---

## 📈 技术分析库

| 名称 | 语言 | 指标数量 | 特点 |
|------|------|----------|------|
| [TA-Lib](https://github.com/mrjbq7/ta-lib) | C/Python | 150+ | 行业标准 |
| [pandas-ta](https://github.com/twopirllc/pandas-ta) | Python | 130+ | Pandas原生 |
| [ta](https://github.com/bukosabino/ta) | Python | 40+ | 简洁易用 |
| [finta](https://github.com/peerchemist/finta) | Python | 80+ | 轻量级 |
| [tulip](https://github.com/TulipCharts/tulipindicators) | C | 100+ | 高性能 |
| [Indicators.jl](https://github.com/dysonance/Indicators.jl) | Julia | 50+ | Julia生态 |

### 常用指标速查

```python
import pandas_ta as ta

# 趋势指标
df['SMA_20'] = ta.sma(df['close'], length=20)
df['EMA_12'] = ta.ema(df['close'], length=12)
df['MACD'] = ta.macd(df['close'])

# 动量指标
df['RSI'] = ta.rsi(df['close'], length=14)
df['STOCH'] = ta.stoch(df['high'], df['low'], df['close'])

# 波动率
df['ATR'] = ta.atr(df['high'], df['low'], df['close'])
df['BBANDS'] = ta.bbands(df['close'])

# 成交量
df['OBV'] = ta.obv(df['close'], df['volume'])
df['VWAP'] = ta.vwap(df['high'], df['low'], df['close'], df['volume'])
```

---

## 🧠 机器学习与AI

### ML库与框架

| 名称 | 用途 | 说明 |
|------|------|------|
| [scikit-learn](https://scikit-learn.org/) | 传统ML | 分类、回归、聚类 |
| [XGBoost](https://github.com/dmlc/xgboost) | 梯度提升 | 竞赛首选 |
| [LightGBM](https://github.com/microsoft/LightGBM) | 梯度提升 | 速度快，内存低 |
| [CatBoost](https://github.com/catboost/catboost) | 梯度提升 | 类别特征友好 |
| [PyTorch](https://pytorch.org/) | 深度学习 | 研究首选 |
| [TensorFlow](https://www.tensorflow.org/) | 深度学习 | 生产部署 |
| [Keras](https://keras.io/) | 深度学习 | 快速原型 |

### 金融专用

| 名称 | 特点 |
|------|------|
| [QLib](https://github.com/microsoft/qlib) | 微软AI量化平台 |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 强化学习交易 |
| [FinBERT](https://github.com/ProsusAI/finBERT) | 金融NLP情感分析 |
| [Stock-Prediction-Models](https://github.com/huseinzol05/Stock-Prediction-Models) | 100+预测模型 |
| [mlfinlab](https://github.com/hudson-and-thames/mlfinlab) | Lopez de Prado方法实现 |
| [tsfresh](https://github.com/blue-yonder/tsfresh) | 时序特征自动提取 |

### 因子挖掘

```python
# 使用 QLib 进行因子挖掘
from qlib.contrib.data.handler import Alpha158

# 158个常用因子
handler = Alpha158(
    instruments='csi300',
    start_time='2010-01-01',
    end_time='2023-12-31'
)

# 使用 alphalens 分析因子
import alphalens as al
factor_data = al.utils.get_clean_factor_and_forward_returns(
    factor, prices, periods=[1, 5, 10]
)
al.tears.create_full_tear_sheet(factor_data)
```

---

## 📰 新闻与舆情

| 来源 | 类型 | API | 说明 |
|------|------|-----|------|
| [Benzinga](https://www.benzinga.com/) | 财经新闻 | ✅ | 实时新闻API |
| [NewsAPI](https://newsapi.org/) | 综合新闻 | ✅ | 多源聚合 |
| [Seeking Alpha](https://seekingalpha.com/) | 分析文章 | ⚠️ | 深度分析 |
| [Reuters](https://www.reuters.com/) | 权威新闻 | 💰 | 路透社 |
| [Bloomberg](https://www.bloomberg.com/) | 财经新闻 | 💰 | 行业标准 |
| [CNBC](https://www.cnbc.com/) | 财经电视 | ⚠️ | 视频+文字 |
| [WSJ](https://www.wsj.com/) | 商业新闻 | 💰 | 华尔街日报 |
| [财联社](https://www.cls.cn/) | 🇨🇳 中文 | ⚠️ | 7x24快讯 |
| [东方财富](https://www.eastmoney.com/) | 🇨🇳 中文 | ⚠️ | 综合财经 |
| [雪球](https://xueqiu.com/) | 🇨🇳 社区 | ⚠️ | 投资社区 |

---

## 📚 学习资源

### 书籍推荐

#### 量化交易

| 书名 | 作者 | 难度 | 推荐理由 |
|------|------|------|----------|
| 《Advances in Financial Machine Learning》 | Marcos López de Prado | ⭐⭐⭐⭐⭐ | ML量化圣经 |
| 《Quantitative Trading》 | Ernest P. Chan | ⭐⭐⭐ | 入门首选 |
| 《Algorithmic Trading》 | Ernest P. Chan | ⭐⭐⭐⭐ | 实战进阶 |
| 《Machine Learning for Algorithmic Trading》 | Stefan Jansen | ⭐⭐⭐⭐ | ML系统实战 |
| 《Python for Finance》 | Yves Hilpisch | ⭐⭐⭐ | Python金融 |
| 《Trading and Exchanges》 | Larry Harris | ⭐⭐⭐⭐ | 市场微观结构 |

#### 投资理论

| 书名 | 作者 | 类型 |
|------|------|------|
| 《聪明的投资者》 | Benjamin Graham | 价值投资 |
| 《证券分析》 | Graham & Dodd | 基本面分析 |
| 《股票大作手回忆录》 | Edwin Lefèvre | 交易心理 |
| 《金融炼金术》 | George Soros | 宏观策略 |
| 《漫步华尔街》 | Burton Malkiel | 指数投资 |
| 《期权期货及其他衍生品》 | John Hull | 衍生品 |

### 在线课程

| 课程 | 平台 | 难度 | 说明 |
|------|------|------|------|
| [Machine Learning for Trading](https://www.udacity.com/course/machine-learning-for-trading--ud501) | Udacity | ⭐⭐⭐ | Georgia Tech |
| [Computational Investing](https://www.coursera.org/learn/computational-investing) | Coursera | ⭐⭐⭐ | Tucker Balch |
| [Financial Engineering](https://www.coursera.org/specializations/financial-engineering) | Coursera | ⭐⭐⭐⭐ | Columbia |
| [Python and Statistics for Financial Analysis](https://www.coursera.org/learn/python-statistics-financial-analysis) | Coursera | ⭐⭐ | HKUST |
| [Algorithmic Trading Strategies](https://www.quantinsti.com/) | QuantInsti | ⭐⭐⭐⭐ | EPAT认证 |

### 论文与研究

| 论文 | 作者 | 主题 |
|------|------|------|
| [Empirical Asset Pricing via Machine Learning](https://academic.oup.com/rfs/article/33/5/2223/5758276) | Gu, Kelly, Xiu | ML资产定价 |
| [Deep Learning for Asset Management](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3350138) | Rasekhschaffe, Jones | 深度学习 |
| [The Cross-Section of Expected Stock Returns](https://www.jstor.org/stable/2328636) | Fama, French | 因子模型 |
| [Momentum](https://www.jstor.org/stable/2328882) | Jegadeesh, Titman | 动量策略 |
| [Market Microstructure](https://academic.oup.com/rfs) | Various | 微观结构 |

---

## 🛠️ 实用工具

### 股票筛选器

| 工具 | 覆盖 | 特点 |
|------|------|------|
| [Finviz](https://finviz.com/) | 🇺🇸 美股 | 最强免费筛选器 |
| [TradingView](https://www.tradingview.com/) | 全球 | 图表+筛选 |
| [Stock Rover](https://www.stockrover.com/) | 🇺🇸 美股 | 深度研究 |
| [Zacks](https://www.zacks.com/) | 🇺🇸 美股 | 评级系统 |
| [Macroaxis](https://www.macroaxis.com/) | 全球 | 组合优化 |
| [Simply Wall St](https://simplywall.st/) | 全球 | 可视化分析 |
| [富途牛牛](https://www.futunn.com/) | 🇭🇰🇺🇸 | 港美股筛选 |
| [雪球](https://xueqiu.com/) | 🇨🇳🇭🇰🇺🇸 | 综合筛选 |

### 财务分析

| 工具 | 用途 |
|------|------|
| [SEC EDGAR](https://www.sec.gov/edgar) | 美股财报原文 |
| [Macrotrends](https://www.macrotrends.net/) | 长期财务数据 |
| [GuruFocus](https://www.gurufocus.com/) | 价值投资分析 |
| [Whale Wisdom](https://whalewisdom.com/) | 13F持仓追踪 |
| [OpenInsider](http://openinsider.com/) | 内部交易 |
| [港交所披露易](https://www.hkexnews.hk/) | 港股公告 |

### 投资组合管理

| 工具 | 特点 |
|------|------|
| [Portfolio Visualizer](https://www.portfoliovisualizer.com/) | 回测+优化 |
| [Morningstar Portfolio](https://www.morningstar.com/) | X-Ray分析 |
| [Personal Capital](https://www.personalcapital.com/) | 综合理财 |
| [Sharesight](https://www.sharesight.com/) | 全球组合 |

---

## 📱 移动应用

| 应用 | 平台 | 特点 |
|------|------|------|
| [TradingView](https://www.tradingview.com/mobile/) | iOS/Android | 最强图表 |
| [Webull](https://www.webull.com/) | iOS/Android | 免费Level2 |
| [Robinhood](https://robinhood.com/) | iOS/Android | 简洁易用 |
| [富途牛牛](https://www.futunn.com/) | iOS/Android | 港美股首选 |
| [老虎证券](https://www.itiger.com/) | iOS/Android | 多市场 |
| [雪球](https://xueqiu.com/) | iOS/Android | 社区+交易 |
| [同花顺](https://www.10jqka.com.cn/) | iOS/Android | A股综合 |
| [Investing.com](https://www.investing.com/) | iOS/Android | 全球行情 |

---

## 💬 社区与论坛

### 英文社区

| 社区 | 特点 | 活跃度 |
|------|------|--------|
| [r/wallstreetbets](https://www.reddit.com/r/wallstreetbets/) | 散户文化代表 | 🔥🔥🔥🔥🔥 |
| [r/investing](https://www.reddit.com/r/investing/) | 长期投资 | 🔥🔥🔥🔥 |
| [r/stocks](https://www.reddit.com/r/stocks/) | 股票讨论 | 🔥🔥🔥🔥 |
| [r/algotrading](https://www.reddit.com/r/algotrading/) | 算法交易 | 🔥🔥🔥 |
| [r/quant](https://www.reddit.com/r/quant/) | 量化金融 | 🔥🔥🔥 |
| [Elite Trader](https://www.elitetrader.com/) | 专业交易者 | 🔥🔥🔥 |
| [QuantConnect](https://www.quantconnect.com/forum) | 量化平台 | 🔥🔥🔥 |
| [Wilmott](https://forum.wilmott.com/) | 量化金融 | 🔥🔥 |

### 中文社区

| 社区 | 特点 | 活跃度 |
|------|------|--------|
| [雪球](https://xueqiu.com/) | 港美A股 | 🔥🔥🔥🔥🔥 |
| [富途社区](https://www.futunn.com/) | 港美股 | 🔥🔥🔥🔥 |
| [集思录](https://www.jisilu.cn/) | 低风险投资 | 🔥🔥🔥🔥 |
| [淘股吧](https://www.taoguba.com.cn/) | 短线交易 | 🔥🔥🔥 |
| [BigQuant](https://bigquant.com/) | 量化平台 | 🔥🔥🔥 |
| [聚宽](https://www.joinquant.com/) | 量化平台 | 🔥🔥🔥 |
| [RiceQuant](https://www.ricequant.com/) | 量化平台 | 🔥🔥 |
| [LINUX DO](https://linux.do/) | 技术社区 | 🔥🔥🔥 |

---

## 📅 财经日历

| 工具 | 覆盖 | 特点 |
|------|------|------|
| [Investing.com Calendar](https://www.investing.com/economic-calendar/) | 全球 | 最全面 |
| [Forex Factory](https://www.forexfactory.com/calendar) | 全球 | 外汇首选 |
| [Earnings Whispers](https://www.earningswhispers.com/) | 🇺🇸 美股 | 财报日历 |
| [MarketWatch](https://www.marketwatch.com/tools/earnings-calendar) | 🇺🇸 美股 | 财报+经济 |
| [TradingEconomics](https://tradingeconomics.com/calendar) | 全球 | 宏观数据 |
| [富途财报日历](https://www.futunn.com/) | 🇭🇰🇺🇸 | 港美股 |

---

## 🔔 监管与合规

### 美国

| 机构 | 职责 | 网站 |
|------|------|------|
| [SEC](https://www.sec.gov/) | 证券监管 | 财报披露、执法 |
| [FINRA](https://www.finra.org/) | 券商监管 | 经纪商合规 |
| [CFTC](https://www.cftc.gov/) | 期货监管 | 衍生品市场 |
| [Federal Reserve](https://www.federalreserve.gov/) | 货币政策 | 利率决议 |

### 香港

| 机构 | 职责 | 网站 |
|------|------|------|
| [SFC 证监会](https://www.sfc.hk/) | 证券监管 | 持牌机构 |
| [HKEX 港交所](https://www.hkex.com.hk/) | 交易所 | 上市规则 |
| [HKMA 金管局](https://www.hkma.gov.hk/) | 货币政策 | 银行监管 |

### 合规要点

- **PDT规则**：美股日内交易需$25,000+资金
- **Reg T**：融资融券规则，T+2结算
- **Pattern Day Trader**：5个交易日内4次+日内交易
- **Wash Sale**：亏损卖出30天内买回不能抵税
- **香港印花税**：0.13%买卖双向

---

## 🎯 策略模板

### 动量策略

```python
"""
双均线动量策略模板
"""
import pandas as pd
import numpy as np

def momentum_strategy(df, fast_period=10, slow_period=30):
    """
    双均线交叉策略
    """
    df['SMA_fast'] = df['close'].rolling(fast_period).mean()
    df['SMA_slow'] = df['close'].rolling(slow_period).mean()

    # 生成信号
    df['signal'] = np.where(df['SMA_fast'] > df['SMA_slow'], 1, -1)
    df['position'] = df['signal'].shift(1)  # 避免未来函数

    # 计算收益
    df['strategy_return'] = df['position'] * df['close'].pct_change()

    return df
```

### 均值回归策略

```python
"""
布林带均值回归策略
"""
def mean_reversion_strategy(df, period=20, num_std=2):
    """
    布林带均值回归
    """
    df['MA'] = df['close'].rolling(period).mean()
    df['std'] = df['close'].rolling(period).std()
    df['upper'] = df['MA'] + num_std * df['std']
    df['lower'] = df['MA'] - num_std * df['std']

    # 触及下轨买入，触及上轨卖出
    df['signal'] = np.where(df['close'] < df['lower'], 1,
                   np.where(df['close'] > df['upper'], -1, 0))

    return df
```

### 因子选股策略

```python
"""
多因子选股模板
"""
def multi_factor_strategy(df):
    """
    价值+动量+质量因子组合
    """
    # 价值因子
    df['value_score'] = -df['PE'].rank(pct=True)  # PE越低分越高

    # 动量因子
    df['momentum_score'] = df['return_12m'].rank(pct=True)

    # 质量因子
    df['quality_score'] = df['ROE'].rank(pct=True)

    # 综合得分
    df['composite_score'] = (
        0.4 * df['value_score'] +
        0.3 * df['momentum_score'] +
        0.3 * df['quality_score']
    )

    # 选取得分最高的N只股票
    top_stocks = df.nlargest(20, 'composite_score')

    return top_stocks
```

---

## 贡献指南

### 如何贡献

1. **Fork** 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 **Pull Request**

### 贡献标准

- ✅ 资源必须与港美股投资相关
- ✅ 优先收录开源、免费资源
- ✅ 付费资源需标注价格范围
- ✅ 保持格式一致
- ✅ 简洁明了的描述
- ❌ 不收录过时、失效链接
- ❌ 不收录纯广告内容

### Star History

[![Star History Chart](https://api.star-history.com/svg?repos=your-repo/awesome-hk-us-stocks&type=Date)](https://star-history.com/#your-repo/awesome-hk-us-stocks&Date)

---

## 📜 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本项目采用 [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) 协议发布。

---

## 💖 致谢

感谢所有贡献者和开源社区！

<a href="https://github.com/your-repo/awesome-hk-us-stocks/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=your-repo/awesome-hk-us-stocks" />
</a>

---

<p align="center">
  <b>如果这个项目对你有帮助，请给一个 ⭐ Star！</b>
  <br><br>
  <a href="https://github.com/your-repo/awesome-hk-us-stocks">
    <img src="https://img.shields.io/github/stars/your-repo/awesome-hk-us-stocks?style=for-the-badge&logo=github" alt="GitHub stars">
  </a>
</p>

---

朋友们现在的Tardis API是solo 1200每月的档位，年付年付！（14400美元折合人民币10万多人民币）
现货、期货、期权的数据都有啦！需要数据的联系微信a13479004101，代下载每一T收费249，单次最低99。

致富证券可能是一张内地身份证5分钟线上开户美港股的最后一台车了。
开户奖励很丰厚，总价值高达HK$8,800，包括现金券、返现、股票和转仓回赠。推荐好友还能额外拿钱，上不封顶。具体奖励有：1. 开户直接拿HK$200现金券+交易券；2. 入金最高返HK$1,300，还送NVIDIA股票；3. 转仓最高回赠HK$7,000；4. 推荐好友每成功一个得HK$300。

注意需要通过我的邀请码XC6774（二维码：https://image2url.com/r2/default/images/1770021823559-f8b6c7cb-d63d-4b01-9ead-48455da15c08.png或者https://mp.weixin.qq.com/s/NnIA1hszlLCyQ6BVxTmMAw）注册才有数千额外奖励QAQ。

致富支持大陆用户无港卡开户 ，可尝试用工商银行等快速入金，需开户7天内入金1万港币等值的前才有上述奖励。

致富chief.apk
链接: https://pan.baidu.com/s/1gpI4JSYY6MwZqP8Ywor9Tw?pwd=hmec 提取码: hmec

![32ed3917f1f7f20f3e561e3b386da68e](https://github.com/user-attachments/assets/e6ad42c2-3bd1-4426-a4ac-53458cf2ce84)
![f2ded2c901a4e731b32d4addcce25f3c](https://github.com/user-attachments/assets/10d5fefd-a939-435a-b252-ec29f2bbbbea)
![微信图片_20260203141110_215_152](https://github.com/user-attachments/assets/bced6473-80cd-4569-9d20-44c46ffde382)
![微信图片_20260203141111_216_152](https://github.com/user-attachments/assets/320f2928-8201-4977-b81d-9dd47f94c48f)

**免责声明**: 本仓库仅供学习参考，不构成投资建议。投资有风险，入市需谨慎。
