# Python AI智能体开发教学项目

本项目是一个Python AI智能体开发的学习项目，通过实践案例帮助学员掌握AI应用开发的核心技术。

## 项目结构

```
new/
├── .env                  # 环境变量配置文件（需从env.example复制）
├── env.example           # 环境变量配置模板
├── .gitignore           # Git忽略文件
├── README.md            # 项目说明文档
├── venv/                # Python虚拟环境
├── practice01/          # 实践案例目录
│   └── llm_client.py    # LLM API客户端（基础版）
├── practice02/          # 实践案例目录
│   └── stream_chat.py   # 流式对话客户端（进阶版）
└── practice03/          # 实践案例目录
    └── function_calling.py  # 工具调用（AI Agent）
└── practice04/          # 实践案例目录
    ├── intelligent_summarizer.py  # 智能压缩（记忆管理）
    └── enhanced_memory.py  # 增强记忆（5W信息提取+历史搜索）
└── practice05/          # 实践案例目录
    └── chat_client.py  # AnythingLLM集成（文档仓库查询）
└── practice06/          # 实践案例目录
    ├── skill_agent.py  # 技能系统（Agent技能加载）
    └── test_skills.py  # 技能测试脚本
└── .agents/            # 技能定义目录
    └── skills/         # 技能仓库
        └── notice/     # 通知撰写技能
└── practice07/          # 实践案例目录
    └── chained_tool_caller.py  # 链式工具调用（多步任务自动化）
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
   # 基础案例：单次API调用
   python practice01/llm_client.py
   
   # 进阶案例：流式对话
   python practice02/stream_chat.py
   
   # AI Agent案例：工具调用
   python practice03/function_calling.py
   
   # 记忆管理案例：智能压缩
   python practice04/intelligent_summarizer.py
   
   # 记忆管理案例：增强记忆（5W提取+历史搜索）
   python practice04/enhanced_memory.py
   
   # AnythingLLM案例：文档仓库集成
   python practice05/chat_client.py
   
   # 技能系统案例：Agent技能加载
   python practice06/skill_agent.py
   
   # 测试技能系统
   python practice06/test_skills.py
   
   # 链式调用案例：多步任务自动化
   python practice07/chained_tool_caller.py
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

### practice02 - 流式对话与上下文管理

**文件**: `practice02/stream_chat.py`

**功能概述**:
本案例在practice01基础上进行扩展，实现了完整的交互式AI对话系统，支持流式输出、多轮对话和智能上下文管理。

**核心功能**:

- 交互式终端界面：支持用户在终端输入问题进行实时对话
- 流式输出（SSE）：实时显示AI响应，支持Server-Sent Events协议
- 历史记录管理：自动维护对话上下文，自动添加到messages数组
- 上下文裁剪：当对话历史过长时，自动裁剪早期消息
- 优雅退出：支持Ctrl+C信号处理，确保程序正常退出
- 会话统计：统计对话轮次、消息数量等会话信息

**关键技术点**:

- 流式响应处理：解析SSE格式的流式数据，逐块读取和处理响应
- 信号处理：`KeyboardInterrupt`异常捕获，实现优雅的Ctrl+C退出
- 状态管理：`ChatHistory`类管理对话历史，维护对话上下文
- 循环交互：`while True`实现持续对话循环
- 缓冲区处理：处理SSE数据中的不完整行，确保数据完整性
- 用户体验：实时输出、流式显示、进度反馈

**流式输出原理**:

1. 客户端设置`stream: True`发送请求
2. 服务端以SSE格式分块返回数据
3. 客户端逐块读取并实时显示
4. 每个数据块格式: `data: {...}\n\n`
5. 结束标记: `data: [DONE]`

**ChatHistory类设计**:

```python
class ChatHistory:
    def __init__(self, max_turns=20):
        self.messages = []
        self.max_turns = max_turns
    
    def add_user_message(self, content):
        self.messages.append({'role': 'user', 'content': content})
    
    def add_assistant_message(self, content):
        self.messages.append({'role': 'assistant', 'content': content})
    
    def get_messages(self):
        return self.messages
```

**教学目标**:

1. 掌握SSE（Server-Sent Events）流式数据的解析和处理
2. 理解AI对话系统的上下文管理机制
3. 学习使用信号处理实现优雅的程序退出
4. 掌握实时流式输出的实现原理
5. 理解对话轮次和消息格式的设计
6. 学习交互式终端应用的设计模式
7. 掌握状态管理和数据持久化的基本方法

**使用说明**:

```bash
# 运行流式对话
python practice02/stream_chat.py

# 支持的命令
输入内容    - 发送问题给AI
clear       - 清空对话历史
quit/exit   - 退出程序
Ctrl+C      - 中断并退出
```

**预期输出示例**:

```
============================================================
                     🤖 AI 智能助手 (流式对话)
============================================================

📌 使用说明:
   • 输入你的问题，按回车发送
   • 输入 'clear' 清空对话历史
   • 输入 'quit' 或按 Ctrl+C 退出程序
------------------------------------------------------------

✓ 配置加载成功
  Base URL: https://api.openai.com/v1
  Model: gpt-3.5-turbo
  Context: 自动管理对话历史
============================================================

👤 你: 你好，请介绍一下Python

🤖 AI: Python是一种高级编程语言，由Guido van Rossum于1991年创建。
它具有简洁易读的语法，广泛应用于Web开发、数据科学、人工智能等领域。
Python的设计哲学强调代码的可读性和简洁性，使用缩进来表示代码块。
------------------------------------------------------------
📊 统计: 3.45秒 | 156字符 | 45.22字符/秒 | 上下文: 2条

👤 你: 它有什么主要特点？

🤖 AI: Python的主要特点包括：
1. 简洁易读的语法
2. 丰富的标准库和第三方包
3. 跨平台支持
4. 动态类型系统
5. 自动内存管理
6. 强大的社区支持
...
------------------------------------------------------------
📊 统计: 2.89秒 | 203字符 | 70.24字符/秒 | 上下文: 4条

👤 你: quit

👋 再见！感谢使用

============================================================
📝 会话统计:
   总对话轮次: 2
   总消息数: 4
============================================================
```

**进阶功能**:

1. **上下文窗口管理**
   - 自动统计tokens数量
   - 当接近token限制时提醒用户
   - 智能裁剪早期对话

2. **对话导出功能**
   - 支持导出会话历史为JSON
   - 支持Markdown格式导出
   - 支持保存和加载会话

3. **对话标签系统**
   - 为对话添加主题标签
   - 快速检索历史对话
   - 支持按标签过滤

### practice03 - 工具调用（Function Calling）

**文件**: `practice03/function_calling.py`

**功能概述**:
本案例实现了一个完整的AI工具调用系统，通过Function Calling机制让大模型理解和使用自定义工具。模型可以根据用户需求智能调用文件操作和网络访问工具，实现自动化文件管理和网页内容获取。

**6个核心工具函数**:

#### 1. list_files - 列出目录文件
```python
def list_files(directory):
    # 列出目录下所有文件和子目录
    # 返回: name, type, size, modified
```
**功能**:
- 列出指定目录的所有内容
- 显示文件类型（file/directory）
- 显示文件大小（字节）
- 显示最后修改时间
- 按类型和名称排序

#### 2. rename_file - 重命名文件
```python
def rename_file(directory, old_name, new_name):
    # 重命名指定目录下的文件或目录
```
**功能**:
- 重命名文件或目录
- 检查原文件是否存在
- 检查目标名称是否冲突
- 返回操作结果

#### 3. delete_file - 删除文件
```python
def delete_file(directory, filename):
    # 删除指定目录下的文件或目录
```
**功能**:
- 删除文件或目录（包括子目录）
- 区分文件和目录删除
- 返回删除结果和类型

#### 4. create_file - 创建文件
```python
def create_file(directory, filename, content=""):
    # 在指定目录下创建新文件并写入内容
```
**功能**:
- 创建新文件
- 支持写入内容
- 检查文件是否存在
- 返回文件信息（路径、大小、行数）

#### 5. read_file - 读取文件
```python
def read_file(directory, filename):
    # 读取指定目录下文件的内容
```
**功能**:
- 读取文件完整内容
- 支持UTF-8编码
- 返回文件元数据和内容
- 区分文件和目录

#### 6. curl_fetch_url - 网络访问
```python
def curl_fetch_url(url, timeout=30, user_agent="Mozilla/5.0"):
    # 通过HTTP/HTTPS请求获取网页内容
```
**功能**:
- 访问指定URL并获取网页内容
- 支持自定义请求头（User-Agent等）
- 自动处理响应编码（UTF-8优先）
- 返回状态码、内容、响应时间等详细信息
- 内容超过5000字符时自动截断
- 完善的错误处理（HTTP错误、网络错误）

**工具定义（TOOLS数组）**:

```python
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "list_files",
            "description": "...",
            "parameters": {
                "type": "object",
                "properties": {...},
                "required": [...]
            }
        }
    },
    # ... 其他5个工具
]
```

**Function Calling工作流程**:

1. **用户输入**: 用户描述需求
2. **模型分析**: LLM分析用户意图
3. **工具选择**: 模型选择合适的工具
4. **参数提取**: 从对话中提取参数
5. **工具执行**: 调用工具函数
6. **结果反馈**: 返回结果给模型
7. **最终回复**: 模型基于结果回复用户

```
用户: "列出practice01目录下的文件"

    ↓

LLM识别需要调用list_files工具
提取参数: directory="practice01"

    ↓

调用execute_tool()
执行list_files(directory="practice01")

    ↓

返回结果给LLM

    ↓

LLM生成自然语言回复给用户
```

**系统提示词设计（SYSTEM_PROMPT）**:

```python
SYSTEM_PROMPT = """你是一个智能文件管理助手，具有强大的文件操作和网络访问能力。
你可以使用的工具：
- list_files: 列出目录下的文件
- rename_file: 重命名文件
- delete_file: 删除文件
- create_file: 创建文件
- read_file: 读取文件内容
- curl_fetch_url: 通过URL获取网页内容

当前工作目录是项目根目录下的practice03。
请始终用中文回复，并确保操作安全。"""
```

**execute_tool执行器**:

```python
def execute_tool(tool_call):
    function_name = tool_call['function']['name']
    arguments = json.loads(tool_call['function']['arguments'])
    
    if function_name == 'list_files':
        return list_files(**arguments)
    elif function_name == 'rename_file':
        return rename_file(**arguments)
    elif function_name == 'delete_file':
        return delete_file(**arguments)
    elif function_name == 'create_file':
        return create_file(**arguments)
    elif function_name == 'read_file':
        return read_file(**arguments)
    elif function_name == 'curl_fetch_url':
        return curl_fetch_url(**arguments)
    
    return {"success": False, "error": f"未知工具: {function_name}"}
```

**教学目标**:

1. 理解Function Calling的概念和工作原理
2. 掌握OpenAI Function Calling API的请求格式
3. 学习设计有效的工具描述（description）
4. 掌握JSON Schema定义工具参数
5. 理解工具调用与AI推理的结合流程
6. 掌握工具执行器的实现方法
7. 学习构建多轮对话的工具调用循环
8. 理解安全性和错误处理在工具调用中的重要性

**使用说明**:

```bash
# 运行工具调用助手
python practice03/function_calling.py

# 示例对话
👤 你: 列出practice03目录下的所有文件
🔧 检测到工具调用...
📦 执行工具: list_files
   参数: {"directory": "practice03"}
   结果: {"success": true, "files": [...]}
🤖 AI: 当前目录下有3个文件...

👤 你: 创建一个测试文件hello.txt，内容是"Hello World"
🔧 检测到工具调用...
📦 执行工具: create_file
   参数: {"directory": "practice03", "filename": "hello.txt", "content": "Hello World"}
   结果: {"success": true, "message": "成功创建文件"}
🤖 AI: 已成功创建hello.txt文件！

👤 你: 读取这个文件的内容
🔧 检测到工具调用...
📦 执行工具: read_file
   参数: {"directory": "practice03", "filename": "hello.txt"}
   结果: {"success": true, "content": "Hello World"}
🤖 AI: 文件内容是：Hello World

👤 你: 帮我获取百度首页的内容
🔧 检测到工具调用...
📦 执行工具: curl_fetch_url
   参数: {"url": "https://www.baidu.com"}
   结果: {"success": true, "status_code": 200, "content_length": 12345, "response_time": 0.245}
🤖 AI: 已成功获取百度首页内容，页面大小约12KB，响应时间0.245秒！

**技术要点**:

1. **工具定义格式**
   - 遵循OpenAI Function Calling规范
   - 清晰的description帮助模型理解
   - 完整的parameters schema

2. **消息格式**
   - system: 系统提示词
   - user: 用户输入
   - assistant: 模型回复
   - tool: 工具执行结果

3. **迭代循环**
   - 支持多次工具调用
   - 最大迭代次数保护
   - 状态累积在messages中

4. **错误处理**
   - 工具执行错误捕获
   - API请求错误处理
   - 用户中断处理

### practice04 - 智能压缩与记忆管理

**文件**: `practice04/intelligent_summarizer.py`

**功能概述**:
本案例实现了一个智能对话压缩系统，当对话历史超过指定阈值（5轮对话或3000token）时，自动调用LLM对对话历史进行压缩总结。前70%的对话内容会被压缩为总结，后30%的对话内容保留原文，确保对话的连续性和关键信息不丢失。

**核心创新点**:

- **自动检测机制**：实时监控对话轮次和token数量
- **智能压缩策略**：70%历史压缩 + 30%近期保留
- **LLM驱动总结**：使用AI自动生成压缩总结
- **状态管理**：ConversationManager类统一管理对话状态
- **无缝衔接**：压缩后的对话继续保持上下文连贯性

**核心类设计**:

#### 1. ConversationManager - 对话管理器

```python
class ConversationManager:
    def __init__(self, max_turns=5, max_tokens=3000):
        self.messages = []          # 对话历史
        self.max_turns = max_turns  # 最大对话轮次
        self.max_tokens = max_tokens  # 最大token数
        self.turn_count = 0          # 当前轮次计数
        self.total_summarizations = 0  # 压缩次数统计
    
    def add_user_message(self, content):
        self.messages.append({"role": "user", "content": content})
        self.turn_count += 1
    
    def get_token_estimate(self):
        # 估算当前token数量（字符数/4）
        total_chars = sum(len(msg['content']) for msg in self.messages)
        return total_chars // 4
```

**核心方法**:
- `add_user_message()`: 添加用户消息
- `add_assistant_message()`: 添加AI回复
- `get_turn_count()`: 获取对话轮次
- `get_token_estimate()`: 估算token数量
- `should_summarize()`: 判断是否需要压缩
- `clear()`: 清空对话历史

#### 2. 压缩触发条件

```python
def should_summarize(self):
    if self.turn_count > self.max_turns:  # 超过5轮
        return True, f"对话轮次超过{self.max_turns}轮"
    if self.get_token_estimate() > self.max_tokens:  # 超过3000token
        return True, f"预估token超过{self.max_tokens}"
    return False, ""
```

**触发条件**:
- 条件1: 对话轮次 > 5轮
- 条件2: 预估token数 > 3000
- 任一条件满足即触发压缩

#### 3. 智能压缩算法

```python
def summarize_conversation(conv_manager, base_url, api_key, model):
    # 1. 获取全部对话历史
    all_messages = conv_manager.get_messages()
    
    # 2. 按比例分割
    split_point = int(len(all_messages) * 0.7)  # 70%分割点
    old_messages = all_messages[:split_point]    # 前70%
    recent_messages = all_messages[split_point:]  # 后30%
    
    # 3. 调用LLM总结前70%
    summary_result = call_summarize_llm(old_messages)
    summary_content = summary_result['choices'][0]['message']['content']
    
    # 4. 构建新对话历史
    summary_message = {
        "role": "system",
        "content": f"[对话历史总结]\n{summary_content}"
    }
    
    # 5. 重组：总结 + 后30%原文
    conv_manager.messages = [summary_message] + recent_messages
```

**压缩流程图解**:

```
原始对话历史（12条消息）:
├── 用户1: 问题A
├── AI1: 回答A
├── 用户2: 问题B
├── AI2: 回答B
├── 用户3: 问题C
├── AI3: 回答C
├── 用户4: 问题D
├── AI4: 回答D
├── 用户5: 问题E
├── AI5: 回答E
├── 用户6: 问题F
├── AI6: 回答F
    ↓
    分割（前70% / 后30%）
    ↓
前70%（8条）→ LLM总结 → [对话历史总结]
后30%（4条）→ 保留原文
    ↓
新对话历史:
├── [系统] [对话历史总结]: 用户和AI讨论了A、B、C、D的问题...
└── 用户5: 问题E
└── AI5: 回答E
└── 用户6: 问题F
└── AI6: 回答F
```

#### 4. 总结提示词设计

```python
SUMMARIZE_PROMPT = """你是一个对话总结专家。请将以下对话历史进行压缩总结。

要求：
1. 保留对话的核心主题和关键信息
2. 压缩前70%的内容，保留最后30%的原文
3. 用简洁的语言总结每个阶段的主要内容
4. 保留重要的操作结果和决定
5. 总结后的内容应该保留对话的逻辑连贯性

对话历史："""
```

**设计要点**:
- 明确压缩比例（70%/30%）
- 强调保留核心信息和逻辑连贯性
- 要求简洁但完整

#### 5. 整合Function Calling

**完整工作流程**:

```python
while True:
    # 1. 用户输入
    user_input = input("👤 你: ")
    conv_manager.add_user_message(user_input)
    
    # 2. 检测是否需要压缩
    if conv_manager.should_summarize()[0]:
        print("💡 触发智能压缩...")
        summarize_conversation(conv_manager, ...)
    
    # 3. 调用LLM（带工具）
    response = call_llm(
        conv_manager.messages,
        TOOLS  # 复用practice03的工具
    )
    
    # 4. 处理工具调用
    if 'tool_calls' in response:
        for tool_call in response['tool_calls']:
            result = execute_tool(tool_call)
            conv_manager.messages.append({...})
    
    # 5. 保存AI回复
    conv_manager.add_assistant_message(response['content'])
```

**智能监控循环**:

```
用户输入
    ↓
conv_manager.add_user_message()
    ↓
should_summarize()检测
    ├── False → 直接继续
    └── True → 触发压缩
            ↓
        调用LLM总结前70%
            ↓
        重组对话：[总结] + [后30%原文]
            ↓
    继续正常对话流程
```

**教学目标**:

1. 理解AI Agent中"记忆管理"的重要性和实现方法
2. 掌握对话历史压缩的算法设计和实现
3. 学习使用LLM进行文本摘要和压缩
4. 理解70/30压缩策略的设计原理
5. 掌握ConversationManager状态管理类的设计
6. 学习自动触发机制的实现（轮次/token双重检测）
7. 理解压缩后对话的连续性保证
8. 掌握与Function Calling的集成方法

**使用说明**:

```bash
# 运行智能压缩助手
python practice04/intelligent_summarizer.py

# 支持的命令
输入内容    - 发送问题给AI
clear       - 清空对话历史
status      - 查看当前状态（轮次、token、压缩次数）
quit/exit   - 退出程序
```

**预期输出示例**:

```
============================================================
             🛠️  AI 工具调用助手 (智能压缩版)
============================================================

📌 可用功能:
   • 工具调用: list_files, rename_file, delete_file, create_file, read_file
   • 智能压缩: 对话超过5轮或超过3000token时自动压缩
   • 压缩策略: 前70%压缩为总结，后30%保留原文

📌 使用说明:
   • 输入你的需求，按回车发送
   • 输入 'quit' 退出程序
   • 输入 'clear' 清空对话历史
   • 输入 'status' 查看当前状态
------------------------------------------------------------

✓ 配置加载成功
  Base URL: https://api.openai.com/v1
  Model: gpt-3.5-turbo
  压缩阈值: 5轮或3000token
------------------------------------------------------------

👤 你: 帮我列出practice01目录的文件

👤 你: 创建一个测试文件

👤 你: 读取这个文件

👤 你: 再列出目录看看

👤 你: 再问一个问题

💡 对话轮次超过5轮，触发智能压缩...
⏳ 正在生成总结...

📊 压缩策略:
   • 总消息数: 12
   • 前70% (8条) → 压缩为总结
   • 后30% (4条) → 保留原文

✅ 总结完成!
   总结长度: 256字符
   原始消息: 8条
   保留消息: 4条
   累计压缩次数: 1次

👤 你: 继续提问
🤖 AI: [基于压缩后的上下文继续回复]
```

**技术要点**:

1. **Token估算**
   - 简单方法：字符数/4
   - 实际应用中建议使用tiktoken等精确库

2. **压缩比例控制**
   - 70%压缩为总结
   - 30%保留原文
   - 可调整比例适应不同场景

3. **状态一致性**
   - 压缩后保持对话轮次准确
   - 工具调用上下文不丢失
   - 历史记录可追溯

4. **错误处理**
   - 总结失败时的回退策略
   - 用户中断处理
   - API超时处理

### practice04-增强版 - 增强记忆与历史搜索

**文件**: `practice04/enhanced_memory.py`

**功能概述**:
本案例在practice04智能压缩基础上进行扩展，实现了两个核心功能：
1. **自动5W关键信息提取**：每5轮对话自动调用LLM提取关键信息并保存到本地日志
2. **聊天历史搜索**：用户可以通过`/search`命令或自然语言表达搜索历史记录

**核心创新点**:

- **5W规则提取**：结构化提取谁(Who)、做什么(What)、何时(When)、何地(Where)、为何(Why)
- **增量日志更新**：关键信息追加写入`D:\chat-log\log.txt`，不覆盖历史记录
- **智能搜索触发**：支持`/search`命令和自然语言意图识别
- **日志文件管理**：自动创建目录和文件，确保日志持久化

**新增工具函数**:

#### search_chat_log - 搜索聊天历史

```python
def search_chat_log(query):
    # 读取D:\chat-log\log.txt
    # 搜索包含query的记录
    # 返回匹配的记录列表
```

**功能**:
- 读取本地聊天日志文件
- 模糊匹配搜索关键词
- 返回包含时间戳的完整记录
- 显示匹配数量和记录总数

**触发条件**:
1. 用户输入以`/search`开头
2. 用户表达"查找聊天历史"、"搜索之前的对话"等意图
3. LLM判断需要查询历史时

**5W信息提取流程**:

```python
def extract_and_save_key_info(conv_manager, base_url, api_key, model):
    # 1. 检测是否达到提取周期（每5轮）
    if not conv_manager.should_extract_key_info():
        return False
    
    # 2. 调用LLM提取关键信息
    result = call_extract_key_info_llm(conversation_history)
    
    # 3. 解析提取结果
    key_info = result['choices'][0]['message']['content']
    
    # 4. 追加写入日志文件
    LOG_FILE_PATH.parent.mkdir(parents=True, exist_ok=True)
    with open(LOG_FILE_PATH, 'a', encoding='utf-8') as f:
        f.write(f"\n[{current_time}] === 第{turn_count}轮对话关键信息 ===\n")
        f.write(key_info)
        f.write("\n")
```

**5W提取提示词设计**:

```python
EXTRACT_KEY_INFO_PROMPT = """你是一个信息提取专家。请从以下对话历史中提取关键信息，使用5W规则进行结构化提取。

5W规则：
- Who（谁）：谁做了这件事
- What（什么）：做了什么具体的事
- When（何时）：什么时候做的（可选）
- Where（何地）：在哪里做的（可选）
- Why（为什么）：为什么要做这件事（可选）

要求：
1. 每条关键信息都应该结构化地包含至少Who和What
2. When、Where、Why如果能确定就提取，如果不确定可省略
3. 用简洁的语言描述每个要点
4. 只提取与用户意图相关的关键行动和决定
5. 忽略寒暄和一般性对话
6. 输出格式：每条记录一行，便于追加到日志文件

对话历史："""
```

**日志文件格式**:

```
[2024-01-15 14:30:25] === 第5轮对话关键信息 ===
Who: 用户
What: 创建了一个Python测试文件test.py
When: 2024-01-15 14:30
Where: D:\new\practice04目录
Why: 用于测试文件创建功能

Who: AI
What: 执行了create_file工具，成功创建文件
When: 2024-01-15 14:30

[2024-01-15 14:35:10] === 第10轮对话关键信息 ===
Who: 用户
What: 询问了关于Python异步编程的问题
When: 2024-01-15 14:35
Why: 想了解asyncio库的使用方法
...
```

**搜索功能集成**:

```python
SYSTEM_PROMPT = """...
关于聊天记录搜索：
- 当用户输入以'/search'开头时，直接调用search_chat_log工具
- 当用户表达"查找聊天历史"、"搜索之前的对话"、"我之前说过什么"等意图时，调用search_chat_log
- 搜索结果会返回给模型，模型基于结果回答用户问题
..."""
```

**增强版ConversationManager**:

```python
class ConversationManager:
    def __init__(self, max_turns=5, max_tokens=3000, extract_interval=5):
        self.extract_interval = extract_interval
        self.total_extractions = 0
    
    def should_extract_key_info(self):
        if self.turn_count > 0 and self.turn_count % self.extract_interval == 0:
            return True
        return False
```

**教学目标**:

1. 理解AI Agent中长期记忆的重要性
2. 掌握5W结构化信息提取方法
3. 学习日志文件的增量更新机制
4. 掌握文件系统的目录和文件创建
5. 理解聊天历史搜索的实现原理
6. 掌握智能触发搜索的多种方式
7. 学习将日志内容融入LLM上下文
8. 理解持久化记忆与临时记忆的结合

**使用说明**:

```bash
# 运行增强记忆助手
python practice04/enhanced_memory.py

# 使用示例
👤 你: 帮我创建一个测试文件

👤 你: 重命名这个文件

👤 你: 读取文件内容

👤 你: 删除文件

👤 你: 再问一个问题

🔍 检测到需要提取关键信息...
⏳ 正在提取5W关键信息...
✅ 关键信息提取完成! 保存到 D:\chat-log\log.txt

👤 你: /search Python
🔍 搜索聊天记录: Python
   结果: 找到 3 条相关记录

👤 你: 我之前创建过什么文件？
🔧 检测到工具调用...
📦 执行工具: search_chat_log
   参数: {"query": "创建文件"}
🤖 AI: 根据聊天记录，你之前创建过以下文件...
```

**技术要点**:

1. **日志文件管理**
   - 使用`Path.mkdir(parents=True, exist_ok=True)`创建多级目录
   - 使用`'a'`模式追加写入，不覆盖历史
   - 自动添加时间戳和轮次标记

2. **5W信息提取**
   - 通过LLM自动提取关键信息
   - 结构化输出便于后续处理
   - 合理的提取频率（每5轮）

3. **搜索功能触发**
   - 命令式：`/search 关键词`
   - 意图识别：自然语言表达搜索需求
   - 主动触发：LLM判断需要搜索时

4. **上下文融合**
   - 搜索结果作为context传给LLM
   - LLM基于历史记录回答用户问题
   - 支持多轮搜索和追问

### practice05 - AnythingLLM文档仓库集成

**文件**: `practice05/chat_client.py`

**功能概述**:
本案例将AnythingLLM本地文档问答系统集成到AI Agent中，实现对项目文档仓库的查询功能。当用户提到"文档仓库"、"文件仓库"、"仓库"等关键词时，系统会自动调用AnythingLLM API查询相关文档。

**核心创新点**:

- **AnythingLLM集成**：通过subprocess调用curl访问本地AnythingLLM服务
- **文档仓库查询**：支持查询项目中存储的技术文档、知识库内容
- **智能触发机制**：通过关键词和意图识别自动触发查询
- **中文编码处理**：正确处理中文内容的编码问题

**anythingllm_query工具函数**:

```python
def anythingllm_query(query):
    # 使用subprocess调用curl访问AnythingLLM
    # API端点: http://localhost:3001/api/v1/workspace/{workspace_slug}/chat
    # 认证方式: Bearer Token
    # 返回: textResponse和sources
```

**API调用流程**:

```python
def anythingllm_query(query):
    # 1. 从环境变量读取配置
    api_key = os.environ.get('ANYTHINGLLM_API_KEY')
    workspace_slug = os.environ.get('ANYTHINGLLM_WORKSPACE_SLUG')
    
    # 2. 构造API URL
    url = f"http://localhost:3001/api/v1/workspace/{workspace_slug}/chat"
    
    # 3. 使用curl调用API
    curl_cmd = [
        'curl', '-X', 'POST', url,
        '-H', f'Authorization: Bearer {api_key}',
        '-H', 'Content-Type: application/json; charset=utf-8',
        '-d', query
    ]
    
    # 4. 执行curl命令
    result = subprocess.run(curl_cmd, capture_output=True, text=False)
    
    # 5. 解析响应
    response_data = json.loads(result.stdout.decode('utf-8', errors='replace'))
    
    return {
        "success": True,
        "response": response_data.get('textResponse', ''),
        "sources": response_data.get('sources', [])
    }
```

**触发条件**:

1. **显式触发**：
   - 用户输入包含"文档仓库"、"文件仓库"、"仓库"
   - 用户输入包含"文档库"、"知识库"
   - 用户输入包含"搜索文档"、"查找资料"

2. **隐式触发**：
   - 用户询问"查询项目文档"、"查找技术规范"
   - 用户询问关于已存储文档内容的问题
   - LLM判断需要查询文档仓库时

**环境变量配置**:

```env
# AnythingLLM配置
ANYTHINGLLM_API_KEY=VJDKYRC-NW34Z8P-G6B4FTR-6F077NP
ANYTHINGLLM_WORKSPACE_SLUG=ce4ba942-1768-4060-bdbf-42117bc7fd65
```

**系统提示词设计**:

```python
SYSTEM_PROMPT = """...
3. 文档仓库查询（AnythingLLM）：
   - 当用户提到以下关键词时，必须使用anythingllm_query工具：
     * "文档仓库"、"文件仓库"、"仓库"、"文档库"、"知识库"
     * "搜索文档"、"查找资料"、"查询知识"
     * 任何询问关于已存储文档内容的问题
   - AnythingLLM是一个本地部署的文档问答系统
..."""
```

**教学目标**:

1. 理解AI Agent与外部系统集成的原理
2. 掌握subprocess模块调用外部命令的方法
3. 学习处理中文编码问题
4. 理解API认证机制（Bearer Token）
5. 掌握环境变量的读取和使用
6. 学习设计智能触发关键词
7. 理解文档问答系统的集成方式
8. 掌握JSON响应的解析和处理

**AnythingLLM API文档参考**:

```
API端点: http://localhost:3001/api/v1/workspace/{workspace_slug}/chat
方法: POST
认证: Authorization: Bearer {API_KEY}
Content-Type: application/json

请求体:
{
    "message": "查询内容"
}

响应:
{
    "textResponse": "回答内容",
    "sources": [
        {"title": "文档标题", "source": "来源", ...}
    ]
}
```

**使用说明**:

```bash
# 运行AnythingLLM集成助手
python practice05/chat_client.py

# 使用示例
👤 你: 帮我搜索一下仓库里关于Python的文档

🔧 检测到工具调用...
📦 执行工具: anythingllm_query
   查询: Python相关的技术文档
   结果: 找到3个相关文档
   响应: 根据文档仓库的内容，Python相关的文档包括...
   来源数量: 3

👤 你: 文档仓库里有哪些关于项目架构的说明？
🔧 检测到工具调用...
📦 执行工具: anythingllm_query
   查询: 项目架构设计文档
🤖 AI: 根据文档仓库的内容，关于项目架构的说明包括...

👤 你: 查找知识库中关于API调用的资料
🔧 检测到工具调用...
📦 执行工具: anythingllm_query
   查询: API调用技术文档
🤖 AI: 在知识库中找到以下API相关资料...
```

**技术要点**:

1. **subprocess调用curl**
   ```python
   subprocess.run(['curl', '-X', 'POST', url, '-H', '...', '-d', data])
   ```

2. **中文编码处理**
   ```python
   response_text = result.stdout.decode('utf-8', errors='replace')
   ```

3. **环境变量配置**
   ```python
   os.environ['ANYTHINGLLM_API_KEY'] = value
   ```

4. **API响应解析**
   ```python
   response_data = json.loads(response_text)
   text_response = response_data.get('textResponse', '')
   sources = response_data.get('sources', [])
   ```

### practice06 - Agent技能系统

**文件**: `practice06/skill_agent.py`

**功能概述**:
本案例实现了一个AI Agent技能系统，通过动态加载机制让AI能够使用各种技能。系统从`.agents/skills`目录读取技能定义，解析YAML front matter，并通过Function Calling机制让AI调用技能。

**核心创新点**:

- **动态技能发现**：运行时扫描技能目录，自动发现可用技能
- **YAML front matter解析**：从SKILL.md中提取技能元数据（name、description）
- **技能内容加载**：按需加载技能完整内容
- **JSON格式传递**：通过system prompt以JSON格式传递技能列表

**核心函数**:

#### list_available_skills - 列出可用技能

```python
def list_available_skills():
    # 扫描 .agents/skills 目录
    # 读取每个子目录的 SKILL.md
    # 解析 YAML front matter
    # 返回技能列表
```

**技能目录结构**:
```
.agents/skills/
└── notice/
    └── SKILL.md
```

**SKILL.md格式**:
```markdown
---
name: notice
description: 撰写、修改、润色各类通知文档
---

# 技能正文内容
...
```

**load_skill_content - 加载技能内容**

```python
def load_skill_content(skill_name):
    # 读取指定技能的SKILL.md
    # 提取YAML front matter之后的内容
    # 返回技能正文
```

**系统提示词集成**:

```python
skills_json = json.dumps({"skills": skills_result['skills']}, ensure_ascii=False)

SYSTEM_PROMPT = f"""...
## 可用技能列表
{skills_json}
..."""
```

**测试案例**:

**测试1：用户未表明部门**
```
输入: 撰写关于五一节放假的通知
预期: 以"XX部通知"开头
```

**测试2：用户表明销售部**
```
输入: 我是销售部的，撰写关于五一节放假的通知
预期: 以"销售部通知"开头
```

**教学目标**:

1. 理解AI Agent技能系统的架构
2. 掌握YAML front matter解析方法
3. 学习动态技能加载机制
4. 掌握Function Calling的技能分发
5. 理解技能定义的标准化格式

### practice07 - 链式工具调用

**文件**: `practice07/chained_tool_caller.py`

**功能概述**:
本案例实现链式工具调用（Chained Tool Calls）功能，让LLM能够根据中间结果自主决定下一步操作，实现多步骤任务的自动化处理。

**核心创新点**:

- **ChainedCallContext类**：管理多工具调用之间的状态和中间变量
- **循环决策机制**：LLM根据历史执行结果决定下一步
- **最大迭代保护**：防止无限循环
- **JSON格式解析**：同时支持tool_calls格式和JSON content格式

**ChainedCallContext类**:

```python
class ChainedCallContext:
    def __init__(self, max_iterations=10):
        self.messages = []      # 消息历史
        self.steps = []        # 执行的步骤
        self.variables = {}    # 中间变量
        self.max_iterations = 10
        self.current_iteration = 0
    
    def add_step(self, tool_name, arguments, result):
        # 记录每一步的工具调用
        self.steps.append({tool_name, arguments, result})
    
    def set_variable(self, key, value):
        # 存储中间结果供后续使用
        self.variables[key] = value
```

**execute_chained_tool_call流程**:

```
用户请求
    ↓
初始化上下文 + system prompt
    ↓
循环 (最多max_iterations次)
    ├─ 构建分析提示词
    ├─ 调用LLM分析
    ├─ 解析LLM响应
    ├─ 判断: 完成? → 返回结果
    └─ 判断: 继续? → 执行工具 → 记录结果 → 继续循环
```

**输出格式**:

完成任务:
```json
{"done": true, "answer": "最终回答"}
```

继续调用:
```json
{"done": false, "tool_call": {"name": "工具名", "arguments": {"参数": "值"}}}
```

**测试案例**:

**测试1：文件搜索链式调用**
```
输入: "查找practice06目录下包含'def'的文件"
流程: list_files → 遍历文件 → search_in_file → 汇总结果
```

**测试2：多文件操作**
```
输入: "读取a.txt和b.txt，相加后写入result.txt"
流程: read_file(a.txt) → read_file(b.txt) → 相加 → create_file(result.txt)
```

**测试3：网页处理链式调用**
```
输入: "访问网页并保存到summary.txt"
流程: fetch_url_content → create_file(summary.txt)
```

**教学目标**:

1. 理解链式调用的核心原理
2. 掌握上下文状态管理
3. 学习循环决策机制
4. 掌握JSON解析和多格式支持
5. 理解防无限循环保护机制

## 扩展练习

完成基础案例后，可以尝试以下扩展：

1. **✅ 流式输出**：实现Server-Sent Events (SSE)流式响应（practice02已实现）
2. **✅ 多轮对话**：实现对话上下文管理，支持多轮对话（practice02已实现）
3. **✅ 工具调用**：实现Function Calling让AI使用工具（practice03已实现）
4. **✅ 技能系统**：实现Agent技能动态加载机制（practice06已实现）
5. **错误重试**：添加自动重试机制，处理临时性网络错误
6. **日志记录**：添加详细的请求和响应日志
7. **Token统计**：精确统计每次请求的token消耗和费用
8. **对话持久化**：保存和加载对话历史到文件
9. **扩展工具集**：添加网络搜索、代码执行等更多工具
10. **并发执行**：支持多个工具的并发调用

## 技术栈

- Python 3.6+
- 标准库：`urllib.request`, `json`, `time`, `pathlib`, `signal`, `datetime`
- API协议：OpenAI Chat Completions API (REST)
- 流式协议：Server-Sent Events (SSE)
- 工具调用：Function Calling / Tools API
- 认证方式：Bearer Token
- 状态管理：OOP面向对象编程
- 文件操作：pathlib, shutil标准库

## 注意事项

- 确保`.env`文件包含正确的API密钥
- API调用会产生费用，请注意控制调用频率
- 生产环境中建议使用更完善的错误处理和日志系统
