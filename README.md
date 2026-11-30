# 基于 LangChain 的企业级电商 RAG 知识库问答系统

面向电商平台商品知识库的企业级 RAG 问答系统：支持浏览器端知识库管理（管理员）、带引用溯源的知识库问答、多用户多会话管理、历史会话持久化、注册登录与修改密码，并在基础功能之上叠加多种检索增强与工程化优化。

## 技术栈

| 层 | 技术 |
|---|---|
| AI 框架 | **LangChain 1.x**（ChatOpenAI / EnsembleRetriever / BaseRetriever / ChatPromptTemplate / LCEL 链） |
| 大模型 | DeepSeek `deepseek-chat`（OpenAI 兼容接口，未配置 Key 时自动进入演示模式） |
| 向量模型 | BAAI/bge-small-zh-v1.5（本地，CPU 运行，零 API 费用） |
| 重排模型 | BAAI/bge-reranker-base（本地 CrossEncoder） |
| 向量库 | Chroma 持久化（每个知识库独立 collection） |
| 关系库 | SQLite + SQLAlchemy 2.0（异步，可平滑切换 MySQL） |
| 后端 | Python 3.10 + FastAPI（SSE/NDJSON 流式、Swagger 文档） |
| 前端 | Vue 3 + Vite + Element Plus + Pinia + markdown-it + ECharts |
| 认证 | JWT + bcrypt |

## 系统架构

```
浏览器 (Vue3 前端)
   │  REST + NDJSON 流式 (JWT)
   ▼
FastAPI 后端
 ├─ api 层:  auth / kb(仅admin写) / conversations / chat(流式) / stats(看板)
 ├─ service 层: 用户·知识库·会话·入库·问答编排
 └─ RAG 引擎 (LangChain):
      查询改写/多角度扩展 → 混合检索(向量+BM25, RRF融合) → 重排序(bge-reranker)
      → 语义缓存 → 上下文组装(历史+摘要) → DeepSeek 流式生成(强制[1][2]引用标注)
   │
   ├─ SQLite (users/conversations/messages/knowledge_bases/documents/semantic_cache)
   ├─ Chroma 持久化 (每个知识库一个 collection)
   └─ 本地模型单例 (BGE embedding + reranker, 全局复用)
```

## 功能清单

| 需求 | 实现 |
|---|---|
| 浏览器知识库管理 | 管理员：知识库 CRUD、文档上传（PDF/Word/Excel/TXT/MD/CSV）、入库进度、删除/重新入库、检索测试台 |
| 问答引用溯源 | 提示词强制 `[1][2]` 标注；引用片段随消息持久化；前端可点击引用卡片查看原文与来源 |
| 多用户多会话 | 会话按用户隔离，互不可见；新建/重命名/删除 |
| 历史会话持久化 | 全部消息落库，跨时间登录可找回 |
| 注册登录/改密 | JWT 认证 + bcrypt；修改密码后旧密码失效；打开网站自动静默登录 admin（演示模式，会话共享），退出后可注册普通用户 |
| 管理员权限 | 内置 admin/123456；知识库管理页仅管理员可见（前端路由守卫 + 后端接口鉴权双保险） |
| 企业级优化 | 混合检索、重排序、查询改写、语义缓存、SSE 流式、异步入库、批量向量化、长对话摘要压缩、限流、日志、pytest |

加分功能：回答点赞/点踩、对话标题自动生成、管理员数据看板（ECharts）、Swagger API 文档、演示模式（无 API Key 也可全流程演示）。

界面形式（仿 Prismix 智能体工作台）：灰底白卡片应用外壳、260px 会话侧栏（分组会话/搜索/重命名/删除）、欢迎页（系统标题 + 提问框 + 历史问答记录）、会话页（可重命名标题、流式正文、[n] 引用角标、右侧证据面板「引用/过程」、追问建议、语义缓存与检索耗时展示）、提问框左下方支持上传本地文档（管理员）、演示模式静默登录。

## 快速开始

### 1. 后端

```bash
# 创建虚拟环境（Windows）
python -m venv .venv
.venv\Scripts\activate

# 安装 PyTorch CPU 版（体积小，本机无 GPU 推荐）
pip install torch --index-url https://download.pytorch.org/whl/cpu

# 安装其余依赖
pip install -r backend/requirements.txt

# 配置 DeepSeek API Key（可选；不配则使用演示模式）
copy backend\.env.example backend\.env   # 编辑填入 DEEPSEEK_API_KEY

# 下载本地模型（国内镜像，bge-small 约 100MB，reranker 约 1.1GB）
python backend/scripts/download_models.py

# 生成电商样例数据（可选）
python backend/scripts/generate_sample_data.py

# 启动后端（端口 8000）
cd backend && uvicorn app.main:app --host 0.0.0.0 --port 8000
```

API 文档：http://localhost:8000/api/docs

### 2. 前端

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173（已配置 /api 代理到 8000）
```

### 3. 单端口部署（推荐：一个网址打开整个站点）

后端会自动托管 `frontend/dist`（SPA 回退已配置）：

```bash
cd frontend && npm run build      # 打包前端
cd ../backend
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

浏览器打开 **http://localhost:8000** 即可（前端路由 `/`、`/s/:id`、`/kb` 等均由后端回退到 index.html）。

### 4. 开始演示

1. 打开 http://localhost:8000，**打开即用**：未登录时自动静默登录为管理员（`admin / 123456`），所有访问者共享 admin 账号与会话列表（小组演示模式）；退出登录后可注册普通用户验证多用户隔离
2. **小组成员协同使用**：
   - 同一局域网内直连：成员访问 `http://<本机IP>:8000`（本机 IP 用 `ipconfig` 查看）；需防火墙放行 8000 端口（管理员 PowerShell 执行：`netsh advfirewall firewall add rule name="LangChainRAG-8000" dir=in action=allow protocol=TCP localport=8000`）
   - 校园网等存在「客户端隔离」的网络无法直连 → 使用内网穿透：双击 `tools/start_tunnel.bat`（cloudflared，免费免注册），把生成的 `https://xxxx.trycloudflare.com` 公网地址发给成员，任何网络均可访问（每次启动地址会变）
3. 顶栏选择知识库 → 直接提问（Enter 发送，Shift+Enter 换行），例如：
   - "星耀X1 Pro 的电池容量是多少？"（应回答并标注 [1]）
   - "手机保修多久？"（应引用售后政策）
   - "怎么做红烧肉？"（应明确拒答）
4. 回答下方的 [1][2] 引用角标可点击 → 右侧证据面板查看引用原文与「执行过程」（查询改写 → 混合检索 → 重排序 → 生成，含检索耗时与语义缓存命中信息）
5. 会话自动命名、可重命名/删除；重复提问观察语义缓存命中；侧栏底部入口进入「知识库管理」上传 `backend/sample_data/` 下的样例文档、「数据看板」查看统计；退出登录后可注册普通用户验证权限隔离

## 企业级优化说明（论文/答辩素材）

| 优化项 | 说明 | 可测指标 |
|---|---|---|
| 混合检索（BM25+向量 RRF 融合） | 关键词与语义互补，召回率更高 | 检索测试台对比单路检索 |
| bge-reranker 重排序 | 对 Top20 候选精排取 Top4，答案更精准 | 引用相关度得分 |
| 查询改写/多角度扩展 | 同一问题多角度召回，抗口语化表述 | 召回条数提升 |
| 语义缓存 | 相似问题直接返回缓存答案，零 LLM 调用 | 命中率、响应耗时（perf 事件） |
| SSE 流式输出 | 逐 token 输出，降低首字延迟 | 首字延迟 |
| 异步入库 + 批量向量化 | 大文档不阻塞请求，embedding 批量调用 | 入库耗时 |
| 长对话摘要压缩 | 历史超阈值自动摘要，控制 token 成本 | token 消耗 |
| 模型单例复用 | BGE/reranker 全局加载一次 | 无重复加载开销 |
| 限流 / 日志 / 输入校验 | 登录防爆破、问答防刷、上传类型大小校验 | — |

## 目录结构

```
LangChainRAG/
├─ backend/
│  ├─ app/
│  │  ├─ main.py / config.py / database.py / models/ / schemas/
│  │  ├─ api/        auth·kb·conversations·chat·stats
│  │  ├─ services/   用户·知识库·入库·问答编排
│  │  ├─ rag/        embedding·vector_store·retrievers(混合)·reranker·semantic_cache·prompts·chain
│  │  └─ core/       JWT/bcrypt·权限依赖·限流
│  ├─ scripts/       download_models.py · generate_sample_data.py
│  ├─ tests/         pytest（认证/知识库/会话/问答全链路）
│  └─ requirements.txt
├─ frontend/          Vue3 前端（Chat / KnowledgeBase / Dashboard / Profile / Login）
└─ data/              运行时生成：SQLite、Chroma、上传文件、模型、日志
```

## 测试

```bash
cd backend && pytest -v
```

测试使用确定性假向量/假重排模型与演示模式大模型，不依赖模型下载、不产生 API 费用，覆盖：认证权限、知识库隔离、文档入库全链路、会话隔离、流式问答事件序列、引用溯源、语义缓存命中。

## 常见问题

- **问答返回"检索服务异常"**：未运行 `download_models.py` 下载向量/重排模型，或模型目录不完整
- **想用真实大模型**：在 `backend/.env` 填入 `DEEPSEEK_API_KEY`（https://platform.deepseek.com 注册，充值几元即可支撑全程演示）
- **修改了知识库文档后检索没变化**：BM25 缓存会在入库/删除时自动失效；若异常可在「文档管理」中删除文档后重新上传
- **端口冲突**：后端 `--port` 与前端 `vite.config.js` 中 proxy 目标保持一致即可
