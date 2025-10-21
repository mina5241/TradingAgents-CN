# 常用 LLM API 端点一览

本页汇总了 TradingAgents-CN 中最常用的大语言模型（LLM）服务的官方 API 端点 URL，并给出在代码与文档中的具体位置，便于快速查找与配置。

## 官方端点 URL

- OpenAI（官方）: https://api.openai.com/v1
- Google AI（Gemini）: https://generativelanguage.googleapis.com/v1

说明：
- OpenAI 端点同时适用于自定义 OpenAI 兼容端点的默认值（可通过环境变量覆盖）。
- Google AI（Gemini）使用官方 SDK（langchain-google-genai）进行调用，底层走上述 Google Generative Language API。

## 代码中的位置

- CLI 选项（内置常用端点清单）
  - 文件: cli/utils.py
  - 函数: select_llm_provider
  - 列表: BASE_URLS（包含 OpenAI 与 Google 的端点）

- 默认配置（OpenAI 默认后端 URL）
  - 文件: tradingagents/default_config.py
  - 键: backend_url = "https://api.openai.com/v1"

- 运行时组装端点并传入模型
  - 文件: tradingagents/graph/trading_graph.py
  - 说明: 根据 llm_provider 把 config["backend_url"] 传给 ChatOpenAI；Google 使用 ChatGoogleOpenAI（无需 base_url）

- Web 分析运行器（按提供商设置 backend_url）
  - 文件: web/utils/analysis_runner.py
  - 说明: 根据 llm_provider 设置 config["backend_url"]（Google 不依赖此值）

- Web UI 自定义端点
  - 文件: web/components/sidebar.py
  - 说明: “🔧 自定义OpenAI端点”中输入的 URL 会保存在 session，并由分析运行器带入配置

- Google AI 适配器（Gemini）
  - 文件: tradingagents/llm_adapters/google_openai_adapter.py
  - 说明: 使用 ChatGoogleGenerativeAI（langchain-google-genai），对应 Google Generative Language API

- OpenAI 兼容适配层（用于自定义 OpenAI 端点、DeepSeek、DashScope 等）
  - 文件: tradingagents/llm_adapters/openai_compatible_base.py
  - 说明: 支持通过 base_url 指定 OpenAI 格式的自定义端点

## 文档中的位置

- 自定义 OpenAI 端点指南（含常见端点示例与环境变量）
  - docs/configuration/custom-openai-endpoint.md
  - 示例端点：
    - 官方 OpenAI: https://api.openai.com/v1
    - DeepSeek: https://api.deepseek.com/v1
    - 本地服务: http://localhost:8000/v1

- Google AI（Gemini）配置指南（新增端点说明节）
  - docs/configuration/google-ai-setup.md
  - 官方端点：https://generativelanguage.googleapis.com/v1

- LLM 配置总览（含 backend_url 示例）
  - docs/configuration/llm-config.md
  - 示例：
    - OpenAI backend_url: https://api.openai.com/v1
    - Google backend_url: https://generativelanguage.googleapis.com/v1

## 环境变量快捷配置

- 自定义 OpenAI 端点（代理/聚合/本地部署）
  - CUSTOM_OPENAI_BASE_URL=https://api.openai.com/v1
  - CUSTOM_OPENAI_API_KEY=your_api_key

- Google AI（Gemini）
  - GOOGLE_API_KEY=your_google_api_key

## 相关链接

- 自定义 OpenAI 端点使用指南: docs/configuration/custom-openai-endpoint.md
- Google AI 设置指南: docs/configuration/google-ai-setup.md
- LLM 配置说明: docs/configuration/llm-config.md
