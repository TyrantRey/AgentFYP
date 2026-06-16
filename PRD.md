# DeepTube 产品需求文档 (PRD)
## AI YouTube Video Knowledge Extraction Agent (知识无人岛)

## 1. 产品定位与核心价值

### 1.1 产品定位
**DeepTube** 是一款面向学生、自学者、研究人员、知识工作者和内容创作者的 **AI YouTube 视频知识萃取 Agent**。
系统采用“**知识无人岛 (Animal Island)**”视觉主题，提供一个沉浸式、趣味性的知识获取环境。用户只需输入 YouTube 视频链接，系统即可自动获取、本地转录、深度摘要视频内容，并将长视频转化为可搜索、可学习、可复用的结构化知识资产（PPTX 简报、脑图、交互式问答及跨视频语义库）。

### 1.2 用户痛点与解决方案

| 用户痛点 | 解决方案 | 核心价值 |
| :--- | :--- | :--- |
| **长视频耗时，阅读成本高** | AI 结构化摘要与自适应模板，快速提炼核心要点。 | **节省时间**：1小时视频可在3分钟内掌握核心大纲。 |
| **英文及外语讲座理解困难** | 本地 Faster-Whisper 音频高精度转录 + LLM 翻译与提炼。 | **打破语言障碍**：顺畅学习全球优质一手知识。 |
| **无法快速定位关键内容** | 基于时间戳引用的结构化摘要与交互问答，点击时间戳跳转对应片段。 | **精准定位**：告别盲目拖动进度条。 |
| **多个视频难以横向比较** | 跨视频语义检索 (ChromaDB)，支持在个人知识库中进行全局关联搜索。 | **建立知识网**：打通多视频间的信息壁垒。 |
| **视频知识难以沉淀和复用** | 自动生成 Mermaid 知识脑图及可下载的 PPTX 学习路径简报。 | **高效复用**：将碎片的视频转化为可直接演示和复习的资料。 |

### 1.3 核心用户画像 (User Personas)
* **学生与自学者**：通过 DeepTube 快速消化网课、公开课，生成 PPT 复习大纲与脑图，辅助知识点记忆。
* **研究人员与知识工作者**：跨多部学术报告、行业论坛视频进行语义检索，搜集前沿信息并快速提取关键结论。
* **内容创作者**：快速拉取同类热门视频的逐字稿与大纲结构，寻找灵感，进行内容二次创作。

---

## 2. 系统架构与 Agent 协同

DeepTube 采用 **Multi-Agent 协同架构**，基于 **Google ADK (Agent Development Kit)** 框架进行开发，实现多 Agent 间的数据流转与任务流水线控制。

```mermaid
graph TD
    User([用户 URL & 配置]) --> Orchestrator[Orchestrator Agent]
    
    subgraph Multi-Agent Pipeline
        Orchestrator --> Ingestion[Ingestion Agent]
        Ingestion --> Summary[Summary Agent]
        Summary --> Slide[Slide Agent]
        Summary --> Memory[Memory Agent]
    end
    
    subgraph System Tools
        Ingestion -.-> T_Ingestion[Ingestion Tools<br>- parse_video_id<br>- fetch_metadata<br>- fetch_transcript<br>- download_and_transcribe]
        Summary -.-> T_Synthesis[Synthesis Tools<br>- summarize_content<br>- generate_mermaid<br>- generate_learning_path]
        Slide -.-> T_Synthesis
        Memory -.-> T_Memory[Memory Tools<br>- upsert_history<br>- query_history]
    end

    subgraph Storage Layer
        Memory --> DB_JSON[(JSON Record Store<br>Metadata & Summaries)]
        Memory --> DB_Vector[(ChromaDB<br>Transcript Chunks & Embeddings)]
    end

    classDef agent fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef tools fill:#f1f8e9,stroke:#33691e,stroke-width:1px;
    classDef storage fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    class Orchestrator,Ingestion,Summary,Slide,Memory agent;
    class T_Ingestion,T_Synthesis,T_Memory tools;
    class DB_JSON,DB_Vector storage;
```

### 2.1 Agent 职责分工

| Agent 名称 | 职责定位 | 核心逻辑与调用工具 |
| :--- | :--- | :--- |
| **Orchestrator Agent** (编排代理) | 负责全局 Session 初始化、任务状态管理、Agent 链条调度及 Pipeline 流程控制。 | 接收 `POST /process` 请求，解析基本参数，决定是否生成 Slide，监控异步流水线进度。对于超长视频，控制分段摘要并进行最终合并。 |
| **Ingestion Agent** (摄取代理) | 负责视频信息的爬取、元数据获取、字幕获取与离线音频转录。 | 1. `parse_video_id` 解析 YouTube 链接。<br>2. `fetch_metadata` 获取标题、作者、时长、元信息。<br>3. `fetch_transcript` 提取原生/自动字幕；若无字幕，则调用 `download_and_transcribe` 下载音频并由 Faster-Whisper 进行本地转录。 |
| **Summary Agent** (摘要代理) | 负责基于视频全量逐字稿，提取视频核心观点，并生成结构化的 Markdown 摘要。 | 根据视频内容特征自适应选择（或用户指定）摘要格式。调用 `summarize_content` 工具，通过 Gemini 3.1 Flash Lite 提取 Executive Summary、Timeline Summary、Key Points 及 Q&A。 |
| **Slide Agent** (幻灯片代理) | 负责根据摘要内容及逻辑，自动规划学习路径并生成可供下载的简报文件。 | 调用 `generate_learning_path`，提取内容大纲与章节重点，利用本地 Python-PPTX 模块渲染出格式统一、美观的 `.pptx` 幻灯片。 |
| **Memory Agent** (记忆代理) | 负责结构化知识存储、文本向量化及历史检索能力。 | 调用 `upsert_history` 将处理结果录入 `records.json` 并在后台对文本切片，利用本地 ONNX Embedding 写入 ChromaDB 向量库；支持 `query_history` 工具响应语义检索。 |

---

## 3. 功能需求说明 (Functional Requirements)

### 3.1 F1: YouTube 视频解析与元数据提取
* **功能描述**：自动解析用户输入的 YouTube URL，获取视频的元数据，建立唯一的内部 Video ID（使用 UUIDv7）并以此绑定该视频的所有派生资产。
* **输入**：YouTube 视频 URL（支持网页端 URL、移动端分享 URL）。
* **处理逻辑**：
  1. 通过正则表达式提取 11 位的 YouTube Video ID。
  2. 获取视频的元数据（包含视频标题 Title、作者/频道名 Author、视频时长 Duration、视频发布日期、封面图 URL）。
  3. 创建系统内部唯一的 `video_id` (UUIDv7)。
* **输出**：包含上述元数据的结构化 JSON，并在前端呈现视频的基本信息卡片。

### 3.2 F2: 字幕获取与本地音频转录 (P0)
* **功能描述**：保证所有输入视频都拥有带时间戳的完整逐字稿（Transcript）。
* **优先级**：**P0 (核心基础)**
* **处理逻辑**：
  ```
  [输入视频 URL] 
        │
        ├──> 尝试获取 YouTube 原生/自动生成的字幕 (fetch_transcript)
        │         │
        │         ├──> [成功] ──> 提取带时间戳的字幕文本 (Timestamp Transcript)
        │         │
        │         └──> [失败] (无原生字幕/禁止提取) 
        │                   │
        │                   └──> 下载视频的单流音频 (yt-dlp)
        │                             │
        │                             └──> 使用 Faster-Whisper 进行本地转录 (download_and_transcribe)
        │                                       │
        │                                       └──> 生成带时间戳的字幕文本 (Timestamp Transcript)
  ```
* **技术约束**：
  * **Faster-Whisper**：采用本地轻量化语音识别模型，利用 PyAV 进行音频流直接解码，无需严格依赖系统 `ffmpeg` 命令行程序。
  * **输出格式**：统一格式的 Transcript 段落，每段必须带有起始时间戳（例如 `[hh:mm:ss]`）和文本内容。

### 3.3 F3: AI 结构化摘要与长视频处理
* **功能描述**：利用大语言模型（默认 Gemini 3.1 Flash Lite）将逐字稿转换为 Markdown 格式的结构化摘要。
* **支持格式**：
  * **Executive Summary (执行摘要)**：一句话/简短段落高度概括视频主旨。
  * **Timeline Summary (时间线纪实)**：按视频推进的时间进度，提炼各阶段发生的核心讨论。
  * **Key Points (关键洞察)**：打破时间顺序，梳理出视频中最核心的知识点、概念或结论。
  * **Q&A Format (问答集锦)**：模拟用户最关心的几个核心问题并结合视频内容给出精确解答。
* **长视频处理策略**：
  * 若逐字稿字数超过大模型上下文单次处理的阈值，Orchestrator 会自动进行 **分段切片**。
  * 分段调用 `summarize_content` 提取分段摘要，最后再拼装成一个全局合并的多维度摘要。
  * 系统会根据用户选择的视频类型（如“学术讲座”、“教程演示”、“访谈播客”）自适应选择最贴合的摘要模板。

### 3.4 F4: 智能防幻觉视频问答 (Timestamped QA)
* **功能描述**：用户可以针对特定视频提出任何疑问，AI 仅根据该视频的逐字稿内容进行回答，且必须附带时间戳引用。
* **防幻觉设计规则**：
  1. **全量上下文注入**：将该视频的带时间戳逐字稿完整注入 LLM Prompt。
  2. **Prompt 强约束**：显式限制 LLM 只能依赖逐字稿提供的内容进行回答。若视频中未提及该问题，LLM 必须回答“无法根据视频内容回答”，严禁发散和胡乱捏造。
  3. **时间戳自动抽取**：提取出回答所依据的逐字稿时间区间，在输出的 Markdown 回答中自动附加 `[mm:ss]` 格式的 Citation（引用标记）。
  4. **UI 可视化跳转**：前端渲染 Citation 链接，用户点击 `[12:35]` 时，可以直接控制播放器跳转到视频的第 12 分 35 秒播放。

### 3.5 F5: Mermaid 知识图谱生成
* **功能描述**：将文本形式的摘要信息转化为直观的可视化思维导图（Mindmap）。
* **工作流**：
  1. 当用户成功生成 Markdown 摘要后，前端或后端自动调度 `generate_mermaid`。
  2. 使用 LLM 将摘要信息中的层级逻辑结构抽离，编写成合规的 `mermaid mindmap` 语法代码。
  3. 前端读取 Mermaid 源码，渲染为动态、可交互缩放的思维脑图。
* **应用场景**：辅助视觉学习型用户一秒看清全视频的脉络结构。

### 3.6 F6: 学习路径 PPT 自动生成
* **功能描述**：为希望离线汇报、复习或教学的用户，将视频摘要自动打包为 `.pptx` 幻灯片。
* **生成逻辑**：
  1. 调用 `generate_learning_path` 对视频的“学习路径”进行规划。
  2. 自动梳理 PPT 页面框架：封面页（视频标题与讲者）、目录页（核心章节）、各章节重点内容页（Key Points 结构化呈现）、总结页。
  3. 采用本地 Python-PPTX 脚本生成文件，确保排版美观、字体大小适中、信息结构化强。
  4. 用户点击前端“下载 PPT”按钮，通过 API `/ppt/{video_id}` 直接获取文件。

### 3.7 F7: 跨视频语义检索与记忆库
* **功能描述**：将 DeepTube 塑造成个人 YouTube 学习数据库，支持从已经看过的所有视频中查找信息。
* **数据流与架构 (RAG)**：
  * **JSON Record Store (`records.json`)**：保存轻量级结构化数据，包括 `video_id`、`youtube_id`、元数据、生成的 Markdown Summary、PPT 文件路径、Mermaid 脑图代码。支持视频历史列表的高效读取。
  * **ChromaDB 向量数据库**：将逐字稿进行文本切分（Chunks），在后台使用本地轻量 ONNX 嵌入模型生成 Embeddings，连同 `video_id` 和时间戳等元数据一并写入 ChromaDB。
* **检索功能**：
  * **跨视频语义检索 (`GET /history/search?q=...`)**：用户输入模糊的查询词（如“关于大模型微调的技巧”），系统通过向量匹配，跨越不同的视频，返回相关的视频列表以及**具体的字幕片段及其时间戳**。

### 3.8 F8: 客户端 BYOK 机制 (Bring Your Own Key)
* **功能描述**：为适应低成本公共部署，支持服务器无 Key 模式，由用户在前端自行输入 Gemini API Key 进行处理。
* **交互逻辑**：
  1. 页面加载时请求 `/config`。若服务器没有全局配置 `GOOGLE_API_KEY`，返回 `requires_api_key: true`。
  2. 前端展示配置悬浮面板，提示用户填入个人的 Gemini API Key 及其自定义的后端 API 网址。
  3. 用户的 Key 仅保存在浏览器本地的 `localStorage` 中，后续请求 `/process`、`/chat` 和 `/mermaid` 时，作为 HTTP Header `X-Gemini-Api-Key` 发送至后端。后端优先使用请求头中的 API Key。

---

## 4. 非功能性需求 (Non-Functional Requirements)

### 4.1 缓存机制与防重复处理 (Cache Strategy)
* **策略描述**：避免对同一视频进行重复的下载、Whisper 转录和 LLM 摘要，极大节省计算资源和 LLM Token。
* **工作流**：
  1. 接收到 `POST /process` 请求后，首先检查 YouTube 11 位唯一 ID。
  2. 如果在 `records.json` 中已存在匹配记录，直接命中缓存，将对应的 `video_id` 状态标为 `cached`。
  3. 立即返回已有的摘要、脑图和 PPT 路径，页面瞬间渲染完成。

### 4.2 本地运行与零外部音频依赖
* **私有部署友好**：为了降低对第三方 API 的强依赖，字幕转录 (Faster-Whisper)、向量计算 (ONNX Embeddings + ChromaDB) 和幻灯片生成 (python-pptx) 全部运行在服务器本地。
* **音频解码**：通过 PyAV 读取音频，无需在系统全局强制安装 `ffmpeg`，极大地简化了 Docker 镜像及跨平台环境的部署难度。

### 4.3 异步状态报告设计
* 为了应对长视频转录可能需要数分钟的处理时间，系统采用“粗粒度阶段 (Stage) + 细粒度进度 (Progress) + 详细描述 (Detail)”的汇报机制。
* **任务阶段 (Stage)** 包括：
  - `ingesting` (解析元数据与提取字幕)
  - `transcribing` (本地 Whisper 转录)
  - `summarizing` (生成摘要)
  - `generating_slides` (生成学习路径及幻灯片)
  - `memorizing` (索引构建与存储)
  - `finished` (任务完成)
* 前端通过轮询 `/jobs/{video_id}` 接口，获取最新的 `stage` 和 `progress` 数值，向用户展示漂亮的步进式加载状态。

---

## 5. UI/UX 体验与视觉规范 (Animal Island)

为了彻底告别普通 AI 系统的冰冷工业感，DeepTube 前端基于 **React 19 + Vite**，在设计上融入了“**知识无人岛**”这一带有自然、趣味、温馨风格的 UI 视觉：

* **配色与主题**：采用淡木色、草绿、暖阳黄等森林生态色系。卡片使用微弱的投影和圆润的角（Border Radius 12px+），营造出犹如《动物之森》的游戏界面般舒适的视觉体验。
* **微交互与动画**：
  * 视频处理的加载动画：设计成 Agent 在岛屿上“砍树”、“钓鱼（捞取字幕）”、“建造房屋（生成结构知识）”等情境化进度条。
  * 卡片悬停：带有细腻的轻微上浮和高光反馈。
* **页面布局**：
  * **左侧边栏**：搜索历史库、历史解析视频列表。
  * **主工作区**：
    - 上部：URL 提交栏、任务进度条。
    - 中部：视频详情、视频内嵌播放器、多维摘要卡片。
    - 侧部或下部：Mermaid 可变焦思维导图、PPT 下载入口、防幻觉 QA 对话框。

---

## 6. 未来迭代规划 (Roadmap)

```
       V1.0.0 (当前版本)                  V1.1.0 (规划中)                     V2.0.0 (远期蓝图)
┌───────────────────────────┐      ┌───────────────────────────┐      ┌───────────────────────────┐
│ • YouTube字幕/Whisper转录  │      │ • 多视频横向总结 (Synthesizer) │      │ • 自动化播客/精细化精剪排版 │
│ • Gemini 3.1 摘要生成     │ ───> │ • 自研 PPT 模版自选引擎     │ ───> │ • 接入 Web 搜索扩展知识面 │
│ • 本地 ChromaDB 语义检索  │      │ • 语音朗读 (TTS) 摘要小结  │      │ • 知识库一键导出 Notion/Obs │
│ • Mermaid 脑图与 Slide    │      │ • 视频关键画面帧提取拼贴    │      │ • 多语言智能互译精校系统  │
└───────────────────────────┘      └───────────────────────────┘      └───────────────────────────┘
```
