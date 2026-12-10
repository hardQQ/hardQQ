# QiangStack

我做保险 AI 应用和车险自动化。最近的工作集中在三件事：让保险问答有条款依据，让 Agent 能调用业务工具，以及让浏览器任务在需要时交给人工接手。

*Building AI agents, grounded retrieval, and browser automation for insurance workflows.*

## 我在做什么

- **保险 AI 助手** · 用 LangChain 和 LangGraph 串起保险咨询、工具调用和人工接入。涉及写入的操作先经过用户确认。
- **条款检索与引用** · 把保险 PDF 解析成可检索的条款，用向量检索、BM25 和重排寻找证据，在回答里给出对应条款和页码。
- **车险报价自动化** · 用 Playwright 执行浏览器报价流程，将登录检查、报价任务和人工接管拆成独立环节，保留报价结果和执行记录。

## 常用工具

Python · Java / Spring Boot · FastAPI · LangChain / LangGraph · PostgreSQL / pgvector · Playwright

## 开源项目收藏

- [all-in-rag](https://github.com/hardQQ/all-in-rag) · 中文 RAG 实战指南（Fork）
- [agency-agents-zh](https://github.com/hardQQ/agency-agents-zh) · 中文 Agent 角色与工作流示例（Fork）
