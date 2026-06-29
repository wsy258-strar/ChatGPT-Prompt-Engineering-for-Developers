# ChatGPT Prompt Engineering for Developers

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

基于 DeepLearning.AI 与 OpenAI 联合推出的 **[ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)** 课程的中文实践笔记。

本课程由 **Andrew Ng（吴恩达）** 和 **Isa Fulford（OpenAI）** 联合讲授，面向开发者系统地讲解如何构建有效的 Prompt（提示词），充分发挥大语言模型（LLM）的能力。

---

## 📖 内容概览

本项目以 Jupyter Notebook 的形式，通过可运行的代码示例，涵盖了 Prompt Engineering 的核心技巧：

### 原则一：编写清晰、具体的指令

| 技巧 | 说明 |
|------|------|
| **使用分隔符** | 使用 ` ``` `、`"""`、`< >` 等符号清晰划分输入的不同部分，防止 Prompt 注入 |
| **寻求结构化输出** | 要求模型以 JSON、HTML 等结构化格式输出，便于程序解析 |
| **要求模型检查条件** | 让模型根据输入内容是否满足条件来执行不同的任务 |
| **提供少量示例（Few-shot）** | 在 Prompt 中给出示例，引导模型以一致的风格完成回答 |

### 原则二：给模型时间去思考

| 技巧 | 说明 |
|------|------|
| **指定完成任务所需的步骤** | 将复杂任务拆解为清晰的步骤，让模型逐步执行 |
| **指导模型先自行求解** | 让模型先独立思考得出自己的解法，再与给定答案对比，避免匆忙做出错误判断 |

### 模型的局限性

- **幻觉（Hallucination）**：模型可能生成看似真实但实则编造的内容，在开发应用时需格外注意。

---

## 🚀 快速开始

### 环境要求

- Python 3.8+
- OpenAI API Key（[获取地址](https://platform.openai.com/api-keys)）

### 安装依赖

```bash
pip install -q python-dotenv
pip install -q openai==0.28
```

> **注意**：本项目使用 `openai==0.28`（旧版 API），新版 `openai>=1.0.0` 的调用方式有所不同。如需升级，请参考 [OpenAI Python SDK 迁移指南](https://github.com/openai/openai-python/discussions/742)。

### 配置 API Key

推荐使用 `.env` 文件管理密钥：

1. 在项目根目录创建 `.env` 文件
2. 添加以下内容：

```bash
OPENAI_API_KEY=your-api-key-here
```

或者在 Notebook 中直接设置：

```python
openai.api_key = "your-api-key-here"
```

> ⚠️ **安全提醒**：切勿将真实的 API Key 提交到 Git 仓库！

### 运行 Notebook

```bash
jupyter notebook "ChatGPT Prompt Engineering for Developers.ipynb"
```

---

## 📓 Notebook 结构

```
ChatGPT Prompt Engineering for Developers.ipynb
├── 环境配置（安装依赖、设置 API Key）
├── get_completion() 辅助函数
├── 原则一：编写清晰、具体的指令
│   ├── 1. 使用分隔符区分输入的不同部分
│   ├── 2. 寻求结构化的输出（JSON）
│   ├── 3. 要求模型检查是否满足条件
│   └── 4. 提供少量示例（Few-shot Prompting）
├── 原则二：给模型时间去思考
│   ├── 1. 指定完成任务所需的步骤
│   └── 2. 指导模型在下结论之前找出自己的解法
└── 局限性：幻觉（Hallucination）
```

---

## 🔑 核心代码

整个 Notebook 的核心是一个简洁的辅助函数：

```python
def get_completion(prompt, model="gpt-3.5-turbo"):
    messages = [{"role": "user", "content": prompt}]
    response = openai.ChatCompletion.create(
        model=model,
        messages=messages,
        temperature=0,  # 设置为 0 以获得更确定性的输出
    )
    return response.choices[0].message["content"]
```

通过调整 `prompt` 的内容和结构，即可演示各种 Prompt Engineering 技巧的效果。

---

## 📚 相关资源

- [DeepLearning.AI 官方课程](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)
- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [OpenAI Python SDK (v1.0+)](https://github.com/openai/openai-python)
- [OpenAI API 文档](https://platform.openai.com/docs/api-reference)

---

## 📝 License

本项目仅用于学习目的。代码部分采用 [MIT License](LICENSE)。

---

## ⭐ 致谢

感谢 **DeepLearning.AI** 和 **OpenAI** 提供如此优秀的课程，感谢 **Andrew Ng** 和 **Isa Fulford** 的精彩讲解。
