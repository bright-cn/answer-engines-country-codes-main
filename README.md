# 答案引擎国家/地区代码

此仓库包含各种答案引擎使用的国家/地区代码列表。每个 CSV 文件对应一个不同的引擎，并包含该引擎识别或支持的国家/地区代码及名称。

## CSV 文件

- `chatgpt_countries.csv`
- `copilot_countries.csv`
- `gemini_countries.csv`
- `perplexity_countries.csv`
- `google_aimode_countries.csv`
- `meta_countries.csv`
- `grok_countries.csv`

### 结构

所有 CSV 文件均包含以下列：

- `Country Code`：ISO 3166-1 alpha-2 国家/地区代码（例如 `US`、`GB`、`IN`）。
- `Country`：引擎识别的国家/地区名称（不同文件之间可能略有差异）。

### 用途

这些文件可用于比较不同答案引擎对国家/地区的支持情况和命名惯例，也可用于数据验证、分析，或与需要国家/地区代码映射的服务集成。
