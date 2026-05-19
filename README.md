# Python AI智能体开发教学项目

本项目是一个Python AI智能体开发的学习项目，通过实践案例帮助学员掌握AI应用开发的核心技术。

## 项目结构

```
new/
├── .env                  # 环境变量配置文件（需从env.example复制）
├── env.example           # 环境变量配置模板
├── .gitignore           # Git忽略文件
├── venv/                # Python虚拟环境
└── practice01/          # 实践案例目录
    └── llm_client.py    # LLM API客户端
```

## 快速开始

1. **配置环境变量**
   ```bash
   copy env.example .env
   ```

2. **编辑.env文件**，填入你的API信息：
   ```env
   BASE_URL=https://api.openai.com/v1
   API_KEY=your-api-key-here
   MODEL=gpt-3.5-turbo
   ```

3. **运行脚本**
   ```bash
   python practice01/llm_client.py
   ```

## 实践案例

### practice01 - LLM API客户端基础

**文件**: `practice01/llm_client.py`

**功能概述**:
本案例实现了一个基础的LLM（大型语言模型）API客户端，演示如何使用Python标准库与OpenAI兼容的API进行交互。

**核心功能**:

- 环境配置管理：使用`.env`文件管理API凭证和配置
- HTTP请求处理：使用`urllib.request`发送POST请求到API端点
- 错误处理机制：捕获并处理HTTP错误、网络错误等异常情况
- 性能监控：统计API调用的响应时间、Token消耗和速度

**关键技术点**:

- 文件操作：读取和解析`.env`配置文件
- 网络编程：`urllib.request`实现HTTP POST请求
- JSON数据处理：`json.dumps()`和`json.loads()`进行数据序列化
- 时间测量：`time.time()`计算请求耗时
- API认证：Bearer Token认证方式
- RESTful API：理解`/chat/completions`端点的请求响应结构

**教学目标**:

1. 掌握使用Python标准库`urllib`进行HTTP网络请求
2. 理解API调用的基本流程和认证机制
3. 学习管理和读取环境变量配置
4. 掌握JSON数据的序列化与反序列化
5. 理解LLM API的请求和响应结构
6. 学习API性能监控和指标统计方法

**预期输出示例**:

```
============================================================
LLM API 调用测试
============================================================

配置信息:
  Base URL: https://api.openai.com/v1
  Model: gpt-3.5-turbo
  Timeout: 60s
------------------------------------------------------------

请输入你想问的问题: 你好

正在发送请求...
问题: 你好...
------------------------------------------------------------

✅ 请求成功!

📊 统计信息:
  响应时间: 2.34秒
  Prompt Tokens: 8
  Completion Tokens: 15
  总 Tokens: 23
  Token速度: 6.41 tokens/s

💬 模型回复:
------------------------------------------------------------
你好！有什么可以帮助你的吗？
------------------------------------------------------------
```

## 扩展练习

完成基础案例后，可以尝试以下扩展：

1. **支持流式输出**：实现Server-Sent Events (SSE)流式响应
2. **多轮对话**：实现对话上下文管理，支持多轮对话
3. **错误重试**：添加自动重试机制，处理临时性网络错误
4. **日志记录**：添加详细的请求和响应日志
5. **性能优化**：实现请求缓存和连接复用

## 技术栈

- Python 3.6+
- 标准库：`urllib.request`, `json`, `time`, `pathlib`
- API协议：OpenAI Chat Completions API (REST)
- 认证方式：Bearer Token

## 注意事项

- 确保`.env`文件包含正确的API密钥
- API调用会产生费用，请注意控制调用频率
- 生产环境中建议使用更完善的错误处理和日志系统
