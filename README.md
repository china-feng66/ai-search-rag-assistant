# Enterprise AI Search RAG Assistant

一个面向企业知识库场景的 AI 搜索问答系统原型。

本项目基于 Qwen-Agent 构建 RAG 问答能力，并扩展 Elasticsearch BM25 检索、Embedding 向量召回、Tavily MCP 外部搜索和 Gradio Web 界面。项目目标是帮助客服、运营、销售等业务人员从产品文档、保险条款、FAQ 等多文档知识库中快速获取答案。

---

## 1. 项目背景

在企业客服场景中，业务人员通常需要从大量产品说明、活动规则、保险条款、常见问题等文档中查找答案。传统人工检索效率低，且客服辅助系统对响应速度和答案准确性要求较高。

本项目围绕企业 AI 搜索问答需求，构建了一个可演示的 RAG 产品原型，支持：

- 本地多文档知识库问答
- Elasticsearch chunk 级检索
- Embedding 语义向量召回
- Tavily MCP 外部搜索
- Gradio 可视化交互界面
- 流式回答输出

---

## 2. 功能特性

- **多文档 RAG 问答**：基于 Qwen-Agent 加载本地知识库文件。
- **Elasticsearch 检索增强**：将文档切分为 chunk 后写入 ES，使用 BM25 进行段落级召回。
- **Embedding 向量检索实验**：使用 DashScope `text-embedding-v4` 生成 1024 维向量，实现语义相似度检索。
- **MCP 外部搜索**：接入 Tavily MCP，用于补充实时网络信息。
- **Gradio Web UI**：支持推荐问题、侧边栏、LOGO、CSS 美化和流式回答。
- **界面美化 Skill 辅助设计**：在 Gradio 界面优化阶段，使用 `frontend-design` skill 辅助完成产品化界面设计，包括视觉风格、布局结构、侧边栏导航、推荐问题区域、输入框样式和整体 CSS 美化。
- **RAG 后端切换**：通过 `rag_cfg` 控制使用默认检索或 Elasticsearch 检索。

---

## 3. 界面设计说明

项目在默认 Qwen-Agent WebUI 的基础上，使用 Gradio Blocks 重新搭建前端交互界面，并结合 `frontend-design` skill 对界面进行产品化美化。

界面设计重点包括：

- 使用左侧导航栏承载搜索、知识库、收藏、历史等入口；
- 使用项目 LOGO 强化应用识别度；
- 设置推荐问题，降低用户首次提问成本；
- 将回答结果改为流式输出，提升 AI 问答交互体验；
- 使用独立 CSS 文件管理页面样式，使代码结构更清晰；
- 对暂未实现的功能增加提示反馈，提升 Demo 完整度。

---

## 4. 项目架构

```text
User
 │
 ▼
Gradio Web UI
 │
 ▼
Qwen-Agent Assistant
 │
 ├── Memory
 │    ├── Default Retrieval
 │    └── ES Retrieval
 │
 ├── Doc Parser
 │    └── Chunking
 │
 ├── Elasticsearch
 │    └── BM25 Search
 │
 ├── Embedding Search
 │    └── text-embedding-v4
 │
 └── Tavily MCP
      └── External Search
```

---

## 5. 版本演进

### V1：Qwen-Agent 本地多文档 RAG

对应文件：

```text
ai_bot-1.py
```

主要实现：

- 使用 Qwen-Agent `Assistant` 加载本地 `docs` 文件夹中的多个文档；
- 使用 Qwen-Agent 默认 RAG 能力进行多文档问答；
- 使用 Qwen-Agent 自带 WebUI 启动图形界面；
- 初步验证本地知识库问答流程。

---

### V2：Elasticsearch 检索增强

对应文件：

```text
ai_bot-3.py
qwen_agent/memory/memory.py
qwen_agent/tools/es_retrieval.py
qwen_agent/searcher/elasticsearch_searcher.py
test_es_retrieval.py
```

主要实现：

- 扩展 Qwen-Agent 的 Memory 逻辑；
- 新增 Elasticsearch 检索后端；
- 将文档 chunk 写入 Elasticsearch；
- 使用 BM25 进行段落级召回；
- 支持通过 `rag_cfg` 指定使用 Elasticsearch 作为 RAG 后端；
- 使用 `test_es_retrieval.py` 单独测试 ES 检索链路。

---

### V3：Embedding 向量检索实验

对应文件：

```text
index_and_search_docs-embedding.py
```

主要实现：

- 使用 DashScope `text-embedding-v4` 生成文本向量；
- 将文本 chunk 和 1024 维向量写入 Elasticsearch；
- 使用 Elasticsearch kNN 实现向量相似度检索；
- 增加 `chunk_text` 方法，将长文档切分为带 overlap 的文本块，避免超出 embedding 输入长度限制。

---

### V4：Tavily MCP 外部搜索

对应文件：

```text
ai_bot-4.py
```

主要实现：

- 在本地知识库检索基础上接入 Tavily MCP；
- 支持在本地知识库没有相关信息时，通过外部搜索补充实时信息；
- 扩展系统的数据源能力。

---

### V5：Gradio 界面美化与流式输出

对应文件：

```text
ai_bot-6.py
static/styles.css
logo.jpg
```

主要实现：

- 使用 Gradio Blocks 重构前端界面；
- 使用 `frontend-design` skill 辅助进行界面美化；
- 增加左侧导航栏、LOGO、推荐问题区域；
- 将回答结果改为流式输出；
- 对知识库、收藏、历史等暂未实现功能增加提示反馈。

---

## 6. 环境准备

### 6.1 Python 环境

建议使用 Python 3.10+ / 3.11。

创建虚拟环境：

```bash
python -m venv venv
```

Windows 激活虚拟环境：

```bash
venv\Scripts\activate
```

macOS / Linux 激活虚拟环境：

```bash
source venv/bin/activate
```

安装依赖：

```bash
pip install -r requirements.txt
```

核心依赖包括：

```txt
qwen-agent
dashscope
elasticsearch
gradio==4.44.0
openai
pypdf
python-dotenv
json5
```

如果需要使用 Tavily MCP，还需要本地安装 Node.js，并确保可以使用 `npx` 命令。

---

## 7. 环境变量配置

项目依赖 DashScope API Key、Tavily API Key 和 Elasticsearch 连接信息。

建议在项目根目录创建 `.env` 文件：

```env
DASHSCOPE_API_KEY=your_dashscope_api_key
TAVILY_API_KEY=your_tavily_api_key

ES_HOST=https://localhost
ES_PORT=9200
ES_USER=elastic
ES_PASSWORD=your_elasticsearch_password
ES_INDEX_NAME=my_insurance_docs_index
```

也建议提供 `.env.example` 文件：

```env
DASHSCOPE_API_KEY=
TAVILY_API_KEY=

ES_HOST=https://localhost
ES_PORT=9200
ES_USER=elastic
ES_PASSWORD=
ES_INDEX_NAME=my_insurance_docs_index
```

> 注意：请不要将真实 API Key、Tavily Key、Elasticsearch 密码提交到 GitHub。  


> 建议将 `.env` 加入 `.gitignore`。



---

## 8. Elasticsearch 启动方式

本项目的 ES 检索版本依赖本地 Elasticsearch 服务。

### 8.1 启动 Elasticsearch

进入 Elasticsearch 安装目录的 `bin` 文件夹，执行：

Windows：

```bash
elasticsearch.bat
```

macOS / Linux：

```bash
./elasticsearch
```

启动成功后，访问：

```text
https://localhost:9200
```

如果开启了安全认证，需要输入用户名和密码。

默认用户名通常为：

```text
elastic
```

如果忘记密码，可以在 Elasticsearch 的 `bin` 目录下执行：

```bash
elasticsearch-reset-password -u elastic
```

### 8.2 检查 Elasticsearch 是否可用

可以使用浏览器访问：

```text
https://localhost:9200
```

或者使用 curl：

```bash
curl -k -u elastic:your_password https://localhost:9200
```

如果返回包含版本信息的 JSON，说明 Elasticsearch 启动成功。

---

## 9. 数据准备

将需要检索的知识库文档放入项目根目录下的 `docs` 文件夹：

```text
project/
├── docs/
│   ├── xxx.pdf
│   ├── xxx.txt
│   └── ...
```

当前项目主要用于保险知识库问答示例，例如：

- 雇主责任险
- 工伤保险
- 商业综合责任保险
- 施工保相关文档

---

## 10. 运行方式

### 10.1 运行基础版：Qwen-Agent 本地多文档 RAG

```bash
python ai_bot-1.py
```

该版本使用 Qwen-Agent 默认的文件检索能力，并通过 Qwen-Agent 自带 WebUI 启动页面。

---

### 10.2 运行 Elasticsearch RAG 版本

```bash
python ai_bot-3.py
```

该版本会：

1. 读取 `docs` 文件夹中的文档；
2. 调用 Qwen-Agent 的文档解析能力进行分块；
3. 将 chunk 写入 Elasticsearch；
4. 使用 Elasticsearch BM25 进行检索；
5. 将检索结果交给大模型生成回答。

示例问题：

```text
介绍下雇主责任险
```

```text
雇主责任险和工伤保险有什么主要区别？
```

---

### 10.3 运行 Elasticsearch + Tavily MCP 版本

```bash
python ai_bot-4.py
```

该版本在 Elasticsearch 本地知识库检索基础上，增加 Tavily MCP 外部搜索能力。

适合测试：

```text
施工保主要适用于哪些场景？
```

```text
最近有什么 AI 新闻？
```

> 注意：运行 Tavily MCP 需要配置 `TAVILY_API_KEY`，并确保本地可以执行 `npx`。



---

### 10.4 运行 Gradio 美化界面版本

```bash
python ai_bot-6.py
```

该版本使用 Gradio Blocks 自定义前端界面，并结合 `frontend-design` skill 对页面进行了产品化美化，支持：

- 左侧导航栏
- LOGO 展示
- 推荐问题
- 独立 CSS 样式
- 流式回答输出
- 暂未实现功能提示

启动后，终端会输出本地访问地址，通常为：

```text
http://127.0.0.1:7860
```

在浏览器中打开即可使用。

---

## 11. 单独测试 Elasticsearch 检索

如果不想启动完整 AI Assistant，可以先单独测试 ES 检索工具是否正常。

```bash
python test_es_retrieval.py
```

该脚本会：

1. 读取 `docs` 文件夹中的文档；
2. 将文档 chunk 写入测试索引；
3. 使用查询语句执行 ES 检索；
4. 打印召回的文档片段。

默认测试问题：

```text
介绍下雇主责任险
```

---

## 12. 单独测试 Embedding 向量检索

运行：

```bash
python index_and_search_docs-embedding.py
```

该脚本会：

1. 读取 `docs` 文件夹中的 PDF / TXT 文档；
2. 将长文档切分为 chunk；
3. 使用 DashScope `text-embedding-v4` 生成 1024 维向量；
4. 将文本和向量写入 Elasticsearch；
5. 使用 kNN 进行向量相似度搜索。

默认测试问题：

```text
工伤保险和雇主险有什么区别？
```

---

## 13. 推荐运行顺序

如果是第一次运行项目，建议按照以下顺序：

```bash
# 1. 启动 Elasticsearch
elasticsearch.bat

# 2. 测试 ES 检索是否正常
python test_es_retrieval.py

# 3. 运行 ES RAG 版本
python ai_bot-3.py

# 4. 运行最终 Gradio 美化版本
python ai_bot-6.py
```

如果需要测试向量检索：

```bash
python index_and_search_docs-embedding.py
```

---

## 14. 示例问题

可以使用以下问题测试系统效果：

```text
介绍下雇主责任险
```

```text
雇主责任险和工伤保险有什么主要区别？
```

```text
施工保主要适用于哪些场景？
```

```text
介绍一下平安商业综合责任保险（亚马逊）的保障范围。
```

```text
最近有什么 AI 新闻？
```

---

## 15. 常见问题

### 15.1 Elasticsearch 连接失败

请检查：

- Elasticsearch 是否已经启动；
- 地址是否为 `https://localhost:9200`；
- 用户名和密码是否正确；
- 是否需要设置 `verify_certs=False`；
- 当前代码中的 ES 密码是否和本地实际密码一致。

---

### 15.2 DashScope 调用失败

请检查：

- 是否配置了 `DASHSCOPE_API_KEY`；
- API Key 是否有效；
- 当前模型名称是否正确；
- 网络是否可以访问 DashScope 服务。

---

### 15.3 Tavily MCP 无法运行

请检查：

- 是否安装 Node.js；
- 是否可以执行 `npx`；
- 是否配置了 `TAVILY_API_KEY`；
- 网络是否可以访问 Tavily 服务。

---

### 15.4 Gradio 页面样式没有加载

请检查：

- `static/styles.css` 是否存在；
- `ai_bot-6.py` 中的 CSS 路径是否正确；
- `demo.launch(allowed_paths=[static_dir_path])` 是否包含静态文件目录授权。

---

## 16. 安全说明

本项目代码中涉及 DashScope API Key、Tavily API Key、Elasticsearch 用户名和密码等敏感信息。

上传 GitHub 前请务必：

- 删除代码中硬编码的 API Key；
- 删除代码中硬编码的 Elasticsearch 密码；
- 使用环境变量或 `.env` 文件管理密钥；
- 将 `.env` 加入 `.gitignore`；
- 提供 `.env.example` 作为配置模板。

推荐做法：

```python
import os

api_key = os.getenv("DASHSCOPE_API_KEY")
es_password = os.getenv("ES_PASSWORD")
tavily_api_key = os.getenv("TAVILY_API_KEY")
```

---

## 17. 项目定位

本项目更偏向 AI 产品原型和 AI 应用工程实践，重点展示：

- 对企业知识库问答场景的理解；
- 对 RAG 检索增强生成链路的实现；
- 对 Qwen-Agent 框架源码的分析和扩展；
- 对 Elasticsearch、Embedding、MCP 多种检索/搜索能力的集成；
- 对 Gradio 界面和 AI 产品交互体验的优化。

适合作为 AI 产品经理、AI 应用开发、AI 实习生方向的项目作品。
