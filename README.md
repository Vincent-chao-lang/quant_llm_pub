# A股股票智能分析系统

一个基于Python的A股量化分析系统，结合传统技术指标和LLM人工智能，为股票投资提供全面的量化分析报告。

## 功能特性

### 📊 多维度分析

#### 基本面分析 (100分制)
- **业绩增长 (30分)**: 营收YoY、净利润YoY
- **盈利能力 (25分)**: ROE、毛利率
- **估值水平 (25分)**: PE、PB
- **财务健康 (20分)**: 负债率、现金流

#### 技术面分析
- **趋势指标**: MA(5/10/20/60/120)、MACD
- **震荡指标**: KDJ、RSI(6/12/24)、CCI、威廉指标
- **压力支撑**: 布林带(BOLL)
- **量能分析**: OBV、换手率
- **波动率**: ATR、历史波动率

#### 资金流向分析
- **主力资金**: 大单/超大单净流入趋势
- **北向资金**: 沪深股通持仓变化
- **机构持仓**: 机构持股比例变化
- **板块资金**: 所属行业资金流向

#### 增强量化指标
- **分红收益率**: 历史分红数据及年度收益率
- **自由现金流**: 经营活动现金流-资本开支
- **ROA/ROIC**: 资产收益率及投入资本回报率
- **PEG估值**: 市盈率相对利润增长率的估值指标

### 🤖 LLM智能增强
- **新闻情绪分析**: 自动抓取最新新闻并分析市场情绪
- **智能报告生成**: 基于量化数据生成专业的投资分析报告
- **投资建议**: 综合评分和智能评级建议

### 📄 多格式输出
- **控制台**: Rich库美化的实时输出
- **图表**: K线图、技术指标图、资金流向图
- **文件导出**: JSON、Excel、Markdown格式

## 安装

### 环境要求
- Python 3.8+
- 推荐使用虚拟环境

### 依赖安装

```bash
# 基础依赖
pip install -r requirements.txt

# TA-Lib安装 (技术指标计算)
# macOS
brew install ta-lib
pip install TA-Lib

# Linux
wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz
tar -xzf ta-lib-0.4.0-src.tar.gz
cd ta-lib/
./configure --prefix=/usr
make
sudo make install
pip install TA-Lib

# Windows (使用预编译包)
# 从 https://www.lfd.uci.edu/~gohlke/pythonlibs/#ta-lib 下载对应版本
pip install TA_Lib‑0.4.28‑cp311‑cp311‑win_amd64.whl
```

## 配置

### 环境变量（可选）

创建 `.env` 文件配置LLM服务：

```bash
# DeepSeek API（推荐，默认）
LLM_PROVIDER=deepseek
LLM_API_KEY=your_api_key
LLM_BASE_URL=https://api.deepseek.com
LLM_MODEL=deepseek-chat

# 或使用OpenAI
LLM_PROVIDER=openai
LLM_API_KEY=your_openai_api_key
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4

# 或使用Ollama本地模型
LLM_PROVIDER=ollama
LLM_BASE_URL=http://localhost:11434/v1
LLM_MODEL=llama3
```

### 股票列表配置

编辑 `src/config.py` 中的默认股票列表：

```python
DEFAULT_STOCKS = [
    "600519",  # 贵州茅台
    "000858",  # 五粮液
    "300750",  # 宁德时代
    "601318",  # 中国平安
    "000333",  # 美的集团
]
```

## 使用方法

### 命令行使用

```bash
# 分析指定股票
python src/main.py --stocks 600519

# 分析多只股票
python src/main.py --stocks 600519 000858 300750

# 通过提示词分析（自动识别股票名称/代码）
python src/main.py --prompt "分析贵州茅台和五粮液"
python src/main.py --prompt "600519和000858的投资价值"

# 批量分析默认股票列表
python src/main.py --batch

# 禁用图表输出
python src/main.py --stocks 600519 --no-chart

# 禁用文件导出
python src/main.py --stocks 600519 --no-file

# 仅控制台输出
python src/main.py --stocks 600519 --no-chart --no-file
```

### Python代码使用

```python
from src.main import StockAnalyzer

# 创建分析器
analyzer = StockAnalyzer()

# 分析单只股票
result = analyzer.analyze_stock("600519")

# 批量分析
results = analyzer.analyze_stocks(["600519", "000858", "300750"])

# 获取分析结果
symbol = result["symbol"]
name = result["name"]
fundamental = result["fundamental"]
technical = result["technical"]
money_flow = result["money_flow"]
enhanced = result["enhanced"]
```

## 输出示例

### 控制台输出

```
[6/7] 抓取增强数据...
  - 分红收益率... 0.11%
  - 自由现金流... 877.85亿元
  - ROA/ROIC... 29.88%
  - PEG指标... 345.73

╔══════════════════════════════════════════════════════════════════╗
║                      增强量化指标                               ║
╚══════════════════════════════════════════════════════════════════╝
┌────────────┬─────────────────┬──────────────────────────────────┐
│ 分红收益率 │           0.11% │ 年均分红1.62元/股，收益率0.11%   │
│ 自由现金流 │    ↑ increasing │ 自由现金流877.85亿元，趋势上升    │
│ ROA / ROIC │ 29.88% / 29.88% │ ROA 29.88%，ROIC 29.88%          │
│ PEG估值    │   345.73 (偏高) │ PEG 345.73，估值偏高             │
└────────────┴─────────────────┴──────────────────────────────────┘

╔════════════════════════════════ 综合评级 ════════════════════════════════╗
║ ╔════════════╦════════╗                                              ║
║ ║ 基本面评分 ║ 20/100 ║                                              ║
║ ║ 技术面评分 ║ 62/100 ║                                              ║
║ ║ 资金面评分 ║ 38/100 ║                                              ║
║ ║            ║        ║                                              ║
║ ║ 综合评分   ║ 38/100 ║                                              ║
║ ║ 投资建议   ║   卖出 ║                                              ║
║ ╚════════════╩════════╝                                              ║
╚══════════════════════════════════════════════════════════════════════════╝
```

## 项目结构

```
quant_llm/
├── src/
│   ├── main.py                 # 主入口
│   ├── config.py               # 配置模块
│   ├── data_fetcher/           # 数据抓取
│   │   ├── base.py            # 基础数据（行情、财务）
│   │   ├── technical.py       # 技术数据（K线）
│   │   ├── money.py           # 资金流向
│   │   └── enhanced.py        # 增强数据（分红、现金流、ROA、PEG）
│   ├── analyzer/               # 分析模块
│   │   ├── fundamental.py     # 基本面分析
│   │   ├── technical.py       # 技术面分析
│   │   └── money_flow.py      # 资金流向分析
│   ├── indicators/             # 技术指标
│   │   ├── trend.py           # 趋势指标（MA、MACD、BOLL）
│   │   └── oscillator.py      # 震荡指标（KDJ、RSI、CCI、WR、ATR）
│   ├── output/                 # 输出模块
│   │   ├── console.py         # 控制台输出（Rich美化）
│   │   ├── chart.py           # 图表生成（Matplotlib）
│   │   └── file_export.py     # 文件导出（JSON、Excel、MD）
│   └── llm/                    # LLM模块
│       ├── client.py          # LLM客户端（支持多提供商）
│       ├── news.py            # 新闻抓取与情绪分析
│       └── report.py          # 智能报告生成
├── output/                     # 输出目录（图表、报告）
├── logs/                       # 日志目录
├── .env                        # 环境变量配置（可选）
└── requirements.txt            # 依赖列表
```

## 评级说明

### 综合评级标准

| 评级 | 评分范围 | 图标 | 操作建议 | 风险等级 |
|------|----------|------|----------|----------|
| 强烈买入 | 80-100 | 🔥 | 积极买入，目标收益20%+ | 低风险 |
| 买入 | 65-79 | ✅ | 建议买入，目标收益10-20% | 中等偏低风险 |
| 持有 | 45-64 | ⏸ | 继续持有，观望为主 | 中等风险 |
| 卖出 | 30-44 | 🔻 | 建议减仓或清仓 | 中等偏高风险 |
| 强烈卖出 | 0-29 | ❌ | 立即清仓，远离风险 | 高风险 |

### 评分权重

- **基本面**: 40%
- **技术面**: 30%
- **资金面**: 30%

## 数据来源

| 数据类型 | 数据源 | 接口 |
|---------|--------|------|
| 基本面/财务 | baostock | `stock_profit_sheet_by_yearly_em` 等 |
| 技术面/K线 | akshare | `stock_zh_a_hist` |
| 资金流向 | akshare | `stock_individual_fund_flow` |
| 北向资金 | akshare | `stock_em_hsgt_hist` |
| 分红数据 | akshare | `stock_history_dividend` |
| 现金流 | akshare | `stock_cash_flow_sheet_by_yearly_em` |
| 新闻数据 | 百度搜索 | 网页抓取 |

## 配置说明

### 技术指标参数

编辑 `src/config.py` 中的 `INDICATOR_PARAMS`：

```python
INDICATOR_PARAMS = {
    "ma_periods": [5, 10, 20, 60, 120],  # 均线周期
    "macd": {"fast": 12, "slow": 26, "signal": 9},
    "kdj": {"fastk": 9, "slowk": 3, "slowd": 3},
    "rsi": {"period": 14},
    "boll": {"period": 20, "nbdev_up": 2, "nbdev_down": 2},
    # ...
}
```

### 输出配置

编辑 `src/config.py` 中的 `OUTPUT_CONFIG`：

```python
OUTPUT_CONFIG = {
    "console": {"enabled": True, "color": True},
    "chart": {"enabled": True, "format": "png", "dpi": 100},
    "file": {"enabled": True, "formats": ["json", "excel", "markdown"]}
}
```

## 常见问题

### Q: LLM功能如何启用？
A: 在 `.env` 文件中配置 `LLM_API_KEY`，系统会自动检测并启用LLM功能。如未配置，系统将使用基础分析模式。

### Q: 支持哪些股票？
A: 支持A股所有上市股票，包括沪市(6xxx)、深市(0xxx/3xxx)、北交所(8xxx/4xxx)。

### Q: 输出文件保存在哪里？
A: 默认保存在 `output/` 目录下，包括JSON、Excel、Markdown格式的分析报告和图表文件。

### Q: TA-Lib安装失败？
A: 参考上方安装说明，根据操作系统选择对应的安装方式。Windows用户可使用预编译的whl文件。

### Q: 数据抓取失败？
A: 检查网络连接，系统依赖AKShare和baostock等接口获取实时数据。某些接口可能存在访问限制。

### Q: 图表显示中文乱码？
A: macOS系统会自动使用Arial Unicode MS，Linux需安装中文字体。

## 注意事项

1. **投资风险**: 本系统仅供学习参考，不构成投资建议。投资有风险，入市需谨慎。
2. **数据准确性**: 数据来源于公开接口，可能存在延迟或错误，请以实际市场数据为准。
3. **技术局限**: 技术分析存在局限性，建议结合基本面研究、行业分析等综合判断。
4. **LLM限制**: LLM分析结果基于模型推理，可能存在偏差，请谨慎参考。
5. **网络依赖**: 系统需要稳定的网络连接，某些API可能存在访问限制或频率限制。

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request！

## 联系方式 2819699195@qq.com



## 更新日志

### v1.1 (2026-02)
- 新增增强量化指标：分红收益率、自由现金流、ROA/ROIC、PEG
- 新增波动率指标：ATR、历史波动率
- 新增LLM智能分析：新闻情绪分析、智能报告生成
- 优化日志输出，明确显示抓取的数据类型

### v1.0 (初始版本)
- 基本面、技术面、资金流向三大分析维度
- 丰富的技术指标计算
- 多格式输出支持
