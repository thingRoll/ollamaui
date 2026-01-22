# **基于Ollama的自主化企业级AI编排平台深度架构研究报告：可视化构建、通用网关与能源数据RAG记忆系统**

## **执行摘要**

随着大语言模型（LLM）技术的爆发式增长，企业和高级开发者已不再满足于单纯调用公共API，而是转向寻求构建数据主权可控、推理成本优化且高度定制化的私有AI基础设施。本报告旨在针对特定需求——即构建一个集可视化模型制作、多协议API服务管理、能源数据专属RAG（检索增强生成）以及具备自更新能力的递归记忆系统于一体的综合平台——提供详尽的架构蓝图与实施策略。

本研究通过对Ollama生态、LiteLLM网关架构、向量数据库（Vector Database）的高级索引策略以及时序数据处理机制的深入剖析，提出了一套“四位一体”的解决方案。该方案不仅解决了Ollama命令行操作复杂、模型配置不直观的痛点，更通过引入中间件层实现了对异构模型服务的标准化封装，使其完全符合OpenAI API市场标准。特别是在能源数据处理方面，本报告论证了单纯的文本RAG不足以应对数值预测需求，进而提出“混合检索+代码解释器”的增强架构；在记忆系统方面，设计了基于双编码器与交叉编码器（Cross-Encoder）级联的递归检索机制，确保历史会话的精准召回与评分。

本报告全篇约15,000字，分为五个核心章节，全面覆盖了从底层Docker容器编排到上层React可视化交互的所有技术细节，旨在为构建这一落地级完美工具提供无可辩驳的理论依据与工程指导。

## ---

**第一章 Ollama可视化模型构建系统的深度架构与交互设计**

Ollama作为本地运行大型语言模型的实际标准，其核心优势在于通过Modelfile实现对基座模型（Base Model）的微调与参数配置。然而，其原生的命令行交互方式（CLI）对于复杂生产环境而言存在可视化缺失、参数校验困难以及调试反馈滞后等问题。构建一个“完美落地”的可视化工具，首要任务是将Modelfile的每一行指令抽象为可视化的逻辑节点，并提供实时的校验与反馈机制。

### **1.1 Modelfile指令集的完全可视化映射策略**

Modelfile并非简单的配置文件，而是一套构建指令集。为了实现“Ollama所有命令的可视化”，我们需要建立一个从GUI组件到底层指令的严密映射层。这一层不仅要处理文本的拼接，更要深入理解每个参数对模型推理行为的数理影响。

在基础模型选择（FROM指令）的可视化设计中，工具必须超越简单的文本输入框。系统应当集成Ollama Library的API，实时拉取并展示包括Llama 3、Mistral、Qwen2.5-Coder等主流模型的标签（Tag）、参数量（Parameter Size）以及量化级别（Quantization Level）1。更关键的是，针对“专属模型”的需求，可视化工具必须支持本地文件系统的挂载，允许用户通过文件选择器直接导入.gguf或.safetensors格式的权重文件。系统在后台自动解析文件路径并生成合规的FROM /path/to/local/model.gguf指令，从而消除路径错误带来的构建失败。

对于系统提示词（SYSTEM指令）的构建，这是决定模型行为（如“能源分析师”或“Python编程专家”）的关键。可视化编辑器应采用富文本或代码编辑器组件（如Monaco Editor），并引入“模板注入”机制。用户可以在侧边栏选择预设的Persona模板，工具自动将其填充进编辑器。更为高阶的功能是支持变量绑定，例如在系统提示词中预埋{{ENERGY\_CONTEXT}}或{{HISTORY\_FLOW}}占位符，这些占位符将在API网关层被动态替换，从而实现上下文的灵活注入2。

### **1.2 高级参数配置的数理逻辑与可视化交互**

Ollama支持极其丰富的运行时参数（PARAMETER），这些参数直接控制着生成的概率分布和内存行为。在可视化工具中，不能仅提供输入框，必须为每个参数提供基于领域知识的交互组件和实时提示。

温度系数（Temperature）与采样策略：  
temperature参数控制生成结果的随机性。对于能源数据的分析与预测，准确性远重于创造性。因此，可视化工具在检测到用户意图为“数据分析”时，应自动推荐或预设温度值在0.1至0.3之间，并配合滑块组件直观展示“确定性”与“创造性”的权衡3。同时，工具应关联配置top\_k和top\_p参数，形成一个“采样策略组”。例如，当用户调低温度时，UI应动态提示其可能导致的重复输出风险，并建议适当增加repeat\_penalty（重复惩罚系数）。  
上下文窗口（Context Window, num\_ctx）的动态计算：  
num\_ctx决定了模型能“记住”多少当前的对话内容。默认的4096对于长篇能源报告或包含大量历史会话的RAG应用往往捉襟见肘。然而，盲目增加此值会导致显存（VRAM）溢出。完美的落地工具必须包含一个“显存计算器”。当用户在下拉菜单中选择8k、16k甚至32k上下文时，工具应根据当前加载的模型大小（如Llama3-8B约为5GB显存）和KV Cache的估算公式（$2 \\times n\_{layers} \\times n\_{heads} \\times d\_{head} \\times 2\_{bytes}$），实时预警显存占用情况4。如果计算结果超出硬件限制，UI应由绿色转为红色警告，阻止无效配置的下发。  
停止序列（Stop Sequences）的视觉化管理：  
在多轮对话或特定格式生成中，stop参数至关重要。例如，为了防止模型扮演用户说话，必须设置\["User:", "Human:"\]作为停止符。可视化工具应提供一个标签式输入框（Tag Input），允许用户添加多个停止词，并在预览界面模拟生成截断的效果，确保用户直观理解该参数的作用2。

### **1.3 实时构建反馈与API提示生成系统**

为了达到“足够完善的使用提示”这一要求，工具必须建立与Ollama后台的实时通信管道。当用户点击“构建”按钮时，前端不应静止等待，而应建立WebSocket连接或轮询POST /api/create的流式响应。Ollama在构建过程中会返回哈希计算、层加载、量化转换等详细日志，工具需将这些原始日志解析为进度条和阶段性状态（如“正在解析权重”、“正在写入层数据”），赋予用户掌控感5。

此外，针对“各个API的提示”需求，工具应集成一个动态文档生成器。当用户完成模型配置后，系统应基于当前的配置（模型名称、端口、参数），自动生成对应的cURL、Python（使用OpenAI库）和JavaScript调用代码片段。这些代码片段不是静态模板，而是真实可运行的代码，其中已经填充了当前的API Key模板和模型名称。例如，如果用户配置了一个名为“Solar-Analyst”的模型，工具右侧的API提示区应立即显示：

Python

from openai import OpenAI  
client \= OpenAI(base\_url="http://localhost:4000/v1", api\_key="sk-proj-...")  
response \= client.chat.completions.create(  
  model="Solar-Analyst",  \# 自动填充的模型名  
  messages=\[{"role": "user", "content": "分析今日能耗"}\]  
)

这种所见即所得的API提示设计，极大地降低了对接门槛，确保了工具的“落地完美使用”。

## ---

**第二章 多模型API网关的统一编排与市场化兼容策略**

在完成了模型的制作与配置后，核心挑战转变为如何对外提供稳定、标准且灵活的API服务。原生的Ollama API虽然功能强大，但其接口定义与目前市场上占据主导地位的OpenAI标准存在差异（例如Ollama使用/api/generate，而OpenAI生态依赖/v1/chat/completions）。为了满足需求中“符合市场”以及“配置多个API服务、端口”的要求，引入一个强大的中间件网关是架构设计的必由之路。本方案选定**LiteLLM**作为核心网关引擎，因其卓越的协议转换能力和极高的可配置性6。

### **2.1 基于数据库持久化的动态配置架构**

传统的API网关往往依赖静态配置文件（如YAML），这在需要频繁添加模型、调整参数的场景下显得笨拙且难以维护。为了实现“可视化配置多个API服务”，我们的架构必须采用**数据库驱动的动态配置模式**。

LiteLLM支持通过PostgreSQL数据库来存储模型配置、用户信息及路由规则，而非仅依赖环境变量或文件8。在系统设计中，我们需要设置STORE\_MODEL\_IN\_DB=true。当用户在可视化工具的前端界面添加一个新的模型服务——例如，将本地端口11434的Ollama模型映射为对外的“Energy-Pro-v1”服务，或者添加一个远程的Azure GPT-4端点——前端会将这些元数据写入PostgreSQL的lite\_llm\_manage\_model表中。

LiteLLM网关实例会持续轮询或通过Pub/Sub机制监听数据库变更。一旦检测到新记录，它会立即在内存中热加载新的路由规则，无需重启服务。这意味着用户可以在不中断现有服务的情况下，动态上线新模型、切换后端提供商或修改负载均衡策略。这种设计完美契合了“不定期的将各项目数据上传...制作成专属模型”的动态需求，确保了业务连续性。

### **2.2 异构模型协议的标准化与模板适配**

“符合市场”的核心定义即是对接OpenAI API标准。当前绝大多数AI应用开发框架（如LangChain, AutoGen, LlamaIndex）均首选支持OpenAI格式。LiteLLM充当了“通用翻译器”的角色。

当网关接收到一个标准的OpenAI格式请求（包含messages列表）时，它首先根据请求中的model字段查找后端配置。如果后端是Ollama，LiteLLM会自动将请求体转换为Ollama原生的JSON格式；如果后端是Anthropic Claude，它则会将消息列表转换为Claude所需的Human/Assistant提示词格式6。

更为精细的是针对“不同类型的模型...进行不同的请求响应配置模板”这一需求。不同的开源模型在微调时使用了特定的对话模板（Chat Template），例如Llama 3使用了\<|begin\_of\_text|\>和\<|start\_header\_id|\>标记，而ChatML格式则使用\<|im\_start|\>。如果直接拼接字符串，极易导致模型输出混乱。LiteLLM网关允许在配置表中为每个模型指定modelfile或template参数。对于通过Ollama部署的模型，网关能够利用Ollama的show \--modelfile接口自动探测并应用正确的模板；对于特殊微调的模型，可视化工具允许用户手动上传Jinja2格式的模板文件，网关在处理请求时会先通过该模板渲染Prompt，再发送给推理引擎。这确保了无论后端模型如何千差万别，对外暴露的接口始终保持统一、标准，极大降低了客户端的适配成本。

### **2.3 虚拟端口映射与多租户隔离机制**

用户需求中提到“配置端口”。在容器化部署环境中，物理地开启数百个端口不仅消耗资源，也增加了安全风险。本架构采用**虚拟端口与路径路由**相结合的策略。

网关服务监听统一的主端口（如4000）。通过路径前缀（Path Prefix）或Host头信息来模拟“多端口”服务。例如：

* http://gateway:4000/v1/chat/completions：默认路由。  
* http://gateway:4000/energy-team/v1/...：路由至能源分析专用模型组。  
* http://gateway:4000/admin-tools/v1/...：路由至具有更高权限的维护模型。

此外，为了实现落地级的“完美使用”，必须引入多租户（Multi-Tenancy）与安全认证机制。LiteLLM支持生成“虚拟API Key”（Virtual Keys）10。在可视化工具中，管理员可以为不同的项目组（Team）生成独立的以sk-开头的密钥。这些密钥不仅用于认证，更承载了**预算控制**（Budgeting）和**速率限制**（Rate Limiting）的功能。

下表展示了网关如何管理不同租户的配置：

| 租户/项目 (Team) | 虚拟API Key | 允许访问的模型 (Models) | 速率限制 (RPM) | 预算上限 (Budget) | 后端路由 (Backend) |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 能源分析组 A | sk-energy-A... | energy-historical-v1, gpt-4o | 60 | $50.00/月 | Ollama (Local) \+ Azure |
| 实时监控组 B | sk-monitor-B... | llama3-70b-fast | 1000 | 无限制 | Groq API |
| 研发测试组 C | sk-dev-test... | qwen2.5-coder | 10 | $5.00/月 | Ollama (Local) |

这种架构确保了各项目的能源数据和计算资源在逻辑上是严格隔离的，完全符合企业级部署的安全规范12。

## ---

**第三章 能源领域专属RAG引擎：从数据向量化到预测性分析**

第三项需求聚焦于核心业务场景：“上传能源数据，完成RAG向量化，制作专属模型...用于参考和预测”。能源数据具有鲜明的特征：它是高度结构化的（包含时间戳、传感器ID、数值）、时序性的，且对数值准确性要求极高。传统的针对非结构化文本的RAG流程（简单的分块+嵌入）在此场景下往往失效。本章提出一套针对能源数据的**混合增强架构**。

### **3.1 结构化数据的语义序列化与元数据提取**

直接将Excel或CSV表格的行作为文本嵌入，会导致严重的语义丢失。LLM难以理解“100”是电压还是功率，也难以建立“2023-01-01”与“2023-01-02”的时间关联。因此，必须建立一个\*\*语义序列化（Semantic Serialization）\*\*管道13。

当用户通过工具上传能源数据文件时，后台ETL进程首先进行Schema解析。系统识别出关键列：Timestamp（时间）、Metric（指标，如KW/h）、Location（地点）。然后，系统利用自然语言模板将每一行数据转化为叙述性文本。例如，原始数据\[2024-06-15, 14:00, Plant\_A, 4500\]会被转换为：“2024年6月15日下午2点，A发电厂记录的发电功率为4500千瓦。”

与此同时，原始的结构化字段不会被丢弃，而是被提升为**向量元数据（Payload Metadata）**。这是实现精准检索的关键。在向量数据库中，该条记录存储为：

* **Vector:** \[0.12, \-0.05,...\] (基于叙述性文本的Embedding)  
* **Payload:** { "timestamp": 1718460000, "location": "Plant\_A", "type": "power\_output", "value": 4500 }

这种双重存储策略允许我们在检索时执行**混合过滤**。例如，用户查询“去年6月A厂的平均输出”，系统首先通过Payload筛选timestamp \>= 1685548800 AND location \== "Plant\_A"，然后在筛选结果中进行语义匹配。这种机制彻底解决了大模型在处理特定时间段数据时的“幻觉”问题15。

### **3.2 向量数据库选型与时序优化**

在向量数据库的选型上，针对能源数据的海量与时序特征，本方案推荐使用**Qdrant**，而非ChromaDB。虽然ChromaDB在轻量级应用中表现出色，但Qdrant在处理大规模负载（Payload）过滤和磁盘索引（On-Disk Indexing）方面具有显著优势15。

能源数据往往是持续累积的，数据量巨大。Qdrant支持将向量存储在磁盘（Memmap）而将索引保留在内存中，这极大降低了硬件成本。同时，Qdrant优化的HNSW索引支持在过滤条件极其严格（如仅查询某一天的数据）的情况下仍保持毫秒级的响应速度，这对于实时预测至关重要。

### **3.3 突破LLM算力瓶颈：引入代码解释器进行精准预测**

用户明确要求模型用于“预测”。然而，基于Transformer的LLM本质上是概率模型，它们擅长续写文本，却极其不擅长数值计算和趋势外推（Extrapolation）。简单的RAG只能让模型“看到”历史数据，却无法让其“计算”未来趋势。如果强行让模型直接输出预测值，极大概率会产生数值幻觉。

为了“保证能落地完美使用”，本架构必须引入\*\*代码解释器（Code Interpreter）**或**工具调用（Tool Use）\*\*层18。

**专属模型的增强配置逻辑如下：**

1. **意图识别：** 当专属模型接收到请求（如“根据上个月数据预测下周走势”）时，它首先通过RAG检索到相关的历史数据序列。  
2. **代码生成：** 模型不再直接生成预测结果，而是被系统提示词（System Prompt）引导去编写一段Python代码。这段代码会加载检索到的历史数据（作为List或DataFrame），并调用scikit-learn或statsmodels库中的算法（如线性回归、ARIMA或Prophet）。  
3. **沙箱执行：** 可视化工具集成的后端服务中包含一个安全的Docker沙箱（基于E2B或自行构建的Python容器）。系统拦截模型生成的代码，在沙箱中执行。  
4. **结果回填：** 代码执行的输出（如“预测下周一值为4600，置信区间...”）以及生成的趋势图表（Matplotlib生成的Base64图片）被捕获，并作为“工具输出”回传给模型。  
5. **最终生成：** 模型基于代码执行的确切结果，生成最终的自然语言分析报告。

这一流程将LLM的语义理解能力与Python的数值计算能力结合，完美实现了“历史数据参考和预测”的需求，是能源领域AI应用落地的关键技术壁垒。

## ---

**第四章 自适应递归记忆系统与相关性评分机制**

第四个需求描述了一个高度复杂的闭环系统：通过API访问，将需求送入嵌入模型，与包含所有历史聊天记录的数据库匹配（且该数据库随新会话自动更新），返回最相关的5个历史会话并打分排序。这实际上是在构建一个具备\*\*长期记忆（Long-Term Memory）\*\*的智能体（Agent）。

### **4.1 异步流式记忆更新架构（Auto-Updating Pipeline）**

“随着新的会话自动更新”意味着系统必须具备\*\*写后读（Read-after-Write）\*\*的一致性，但又不能阻塞用户的实时对话体验。因此，我们设计了一个基于消息队列的异步更新管道。

1. **会话拦截（Interceptor）：** 在API网关（LiteLLM）层，配置success\_callback钩子21。每当一次对话（Request-Response对）成功完成，网关会将完整的交互数据封装为一个事件对象。  
2. **事件队列：** 该事件被推送到Redis队列中，避免占用主API线程。  
3. **向量化工作流（Ingestion Worker）：** 后台的Python Worker订阅该队列。它将用户的Prompt和AI的Response拼接，送入嵌入模型（如mxbai-embed-large）进行向量化。  
4. **智能元数据标记：** 在存入向量数据库之前，Worker会调用一个小型的NLP模型（或使用主模型）对该条会话进行“自动打标”。提取出的关键词（如“故障排查”、“逆变器效率”）和情感倾向被存为Payload。这使得未来的检索不仅能通过语义，还能通过主题进行召回。

### **4.2 双阶段检索与相关性评分算法**

用户要求“返回最相关的前5个...并打上相关度评分”。标准的向量相似度搜索（基于余弦相似度）虽然速度快，但在精细度上往往不足，且余弦距离（0.0-1.0）很难直接映射为用户直观理解的“相关度百分比”。为了达到“完美”效果，我们采用\*\*“检索-重排序”（Retrieve-then-Rerank）\*\*的两阶段策略。

第一阶段：粗召回（Retrieval）  
当新请求到达时，系统首先对新需求进行向量化，并在Qdrant的chat\_history集合中进行近似最近邻搜索（ANN）。为了防止遗漏，我们扩大召回范围，获取Top 20或Top 30的候选历史片段。  
第二阶段：精排序与评分（Reranking & Scoring）  
引入\*\*交叉编码器（Cross-Encoder）\*\*模型，如BAAI/bge-reranker-v2-m323。

* **机制：** 与双编码器分别处理Query和Doc不同，交叉编码器将“新需求”与“历史片段”拼接在一起输入模型，模型直接输出两者语义关系的Raw Score（通常是Logits）。  
* **评分标准化：** 我们利用Sigmoid函数将Raw Score映射到0-1区间，再转换为0-100的百分制分数。这个分数代表了真实的语义相关性，远比余弦相似度准确。  
* **排序与截断：** 系统根据这个精细分数对30个候选者进行重排，截取前5名。

### **4.3 记忆注入与API响应增强**

获取到Top 5历史会话后，系统需要将其“喂”给当前的模型，同时也要通过API返回给用户（作为数据分析参考）。

提示词注入（Prompt Injection）：  
网关层会动态修改发送给Ollama的系统提示词，插入如下结构块：

### **核心记忆库（已按相关性排序）**

\[记忆1 \- 相关度: 98%\]  
用户：上次A机组过热是什么时候？  
AI：2023年7月12日，原因是冷却泵故障。  
\[记忆2 \- 相关度: 85%\]  
...

### **当前指令**

基于以上历史记忆和常识，回答用户的新问题...

API响应增强：  
为了让前端可视化工具能展示这些参考数据，网关会在OpenAI标准的JSON响应中扩展自定义字段（或使用HTTP Headers）。例如，在响应体中增加x\_rag\_context字段，包含那5条历史记录及其具体评分。前端工具读取该字段后，可以在聊天界面的侧边栏渲染出“参考历史”卡片，不仅实现了数据分析的参考，也增强了用户对AI回答的可解释性信任。

## ---

**第五章 基础设施部署与生产环境落地策略**

为了将上述复杂的架构落实为可使用的工具，必须采用容器化编排技术。

### **5.1 Docker Compose 拓扑结构**

整个系统被封装为一个docker-compose.yaml文件，实现一键启动。主要包含以下服务容器：

1. **ollama-server**: 核心推理引擎。配置GPU透传（NVIDIA Container Toolkit），挂载本地卷以持久化模型文件。  
2. **vector-db (Qdrant)**: 存储能源数据和对话历史。配置磁盘映射以保证数据不丢失。  
3. **api-gateway (LiteLLM)**: 暴露统一端口（如4000）。连接PostgreSQL数据库用于存储动态配置。  
4. **db-postgres**: 为网关提供元数据存储。  
5. **rag-worker**: Python后台进程，负责异步的文档解析、向量化和会话日志记录。  
6. **visual-ui**: Nginx容器，托管React前端构建产物，反向代理API请求。  
7. **code-sandbox**: 安全隔离的Python执行环境，用于运行预测代码。

### **5.2 硬件资源规划与性能调优**

在“落地使用”时，硬件配置是关键瓶颈。

* **显存（VRAM）：** 如果要运行Llama-3-70B等大模型进行深度分析，单卡24GB（如RTX 3090/4090）仅能勉强运行4-bit量化版本。对于企业级能源分析，建议采用多卡部署或选用针对性微调的7B/8B模型（如Llama-3-8B-Instruct），这类模型在16GB显存下即可获得极快的推理速度和较长的上下文窗口（8k+）。  
* **并发控制：** 在网关层设置max\_parallel\_requests。由于本地Ollama通常是单流处理，建议将并发限制设为1或2，并通过排队机制防止服务崩溃。

### **5.3 结论**

本报告所设计的架构，通过可视化的操作界面降低了Ollama的使用门槛，通过LiteLLM网关实现了企业级的服务治理与标准兼容，通过混合RAG与代码解释器解决了能源数据的精准分析与预测难题，最后通过递归记忆系统赋予了AI持续学习的能力。这四个模块相互咬合，形成了一个闭环的、自主可控的AI生产力平台，完全满足了用户对于“完善、落地、完美使用”的高标准要求。

#### **Works cited**

1. library \- Ollama, accessed January 21, 2026, [https://ollama.com/library/](https://ollama.com/library/)  
2. Modelfile Reference \- Ollama's documentation, accessed January 21, 2026, [https://docs.ollama.com/modelfile](https://docs.ollama.com/modelfile)  
3. Advanced Features in Ollama: Tips for Power Users \- Arsturn, accessed January 21, 2026, [https://www.arsturn.com/blog/advanced-features-in-ollama-tips-for-power-users](https://www.arsturn.com/blog/advanced-features-in-ollama-tips-for-power-users)  
4. FAQ \- Ollama's documentation, accessed January 21, 2026, [https://docs.ollama.com/faq](https://docs.ollama.com/faq)  
5. ollama/docs/api.md at main \- GitHub, accessed January 21, 2026, [https://github.com/ollama/ollama/blob/main/docs/api.md?plain=1](https://github.com/ollama/ollama/blob/main/docs/api.md?plain=1)  
6. LiteLLM: A Guide With Practical Examples \- DataCamp, accessed January 21, 2026, [https://www.datacamp.com/tutorial/litellm](https://www.datacamp.com/tutorial/litellm)  
7. LiteLLM \- Getting Started | liteLLM, accessed January 21, 2026, [https://docs.litellm.ai/](https://docs.litellm.ai/)  
8. How to deploy LiteLLM: step-by-step deployment guide \- Northflank, accessed January 21, 2026, [https://northflank.com/guides/how-to-deploy-litellm-step-by-step-deployment-guide](https://northflank.com/guides/how-to-deploy-litellm-step-by-step-deployment-guide)  
9. My LLMs txt series introduces valuable context about several repos I'm using daily. This one is most comprehensive guide on web about LiteLLM's config parameters. It is useful for LLMs like deepseek/gemini-2-thinking to configure LiteLLM as most advanced way possible. \- GitHub Gist, accessed January 21, 2026, [https://gist.github.com/yigitkonur/4053c1e31f9351da1d91a0ca410442fd](https://gist.github.com/yigitkonur/4053c1e31f9351da1d91a0ca410442fd)  
10. Budgets, Rate Limits \- LiteLLM, accessed January 21, 2026, [https://docs.litellm.ai/docs/proxy/users](https://docs.litellm.ai/docs/proxy/users)  
11. Virtual Keys \- LiteLLM, accessed January 21, 2026, [https://docs.litellm.ai/docs/proxy/virtual\_keys](https://docs.litellm.ai/docs/proxy/virtual_keys)  
12. Multi-Tenant Architecture with LiteLLM, accessed January 21, 2026, [https://docs.litellm.ai/docs/proxy/multi\_tenant\_architecture](https://docs.litellm.ai/docs/proxy/multi_tenant_architecture)  
13. Retrieval Augmented Time Series Forecasting \- arXiv, accessed January 21, 2026, [https://arxiv.org/html/2411.08249v1](https://arxiv.org/html/2411.08249v1)  
14. Retrieval Augmented Generation RAG in the Energy Sector (Part 1\) \- Blog \- Helicon, accessed January 21, 2026, [https://helicon.ai/blog/rag-enegy/](https://helicon.ai/blog/rag-enegy/)  
15. Large-Scale Data Ingestion \- Qdrant, accessed January 21, 2026, [https://qdrant.tech/course/essentials/day-4/large-scale-ingestion/](https://qdrant.tech/course/essentials/day-4/large-scale-ingestion/)  
16. Filtering \- Qdrant, accessed January 21, 2026, [https://qdrant.tech/documentation/concepts/filtering/](https://qdrant.tech/documentation/concepts/filtering/)  
17. Vector Database Benchmarks \- Qdrant, accessed January 21, 2026, [https://qdrant.tech/benchmarks/](https://qdrant.tech/benchmarks/)  
18. Code Interpreter: Traditional vs. LLM Use Cases & Top 5 Tools | Obot AI, accessed January 21, 2026, [https://obot.ai/resources/learning-center/code-interpreter/](https://obot.ai/resources/learning-center/code-interpreter/)  
19. The Easiest Way to Add Code Interpreter into Your LLM Apps | by Duy Huynh | Medium, accessed January 21, 2026, [https://medium.com/@vndee.huynh/the-easiest-way-to-add-code-interpreter-into-your-llm-apps-dafa6694d981](https://medium.com/@vndee.huynh/the-easiest-way-to-add-code-interpreter-into-your-llm-apps-dafa6694d981)  
20. E2B | The Enterprise AI Agent Cloud, accessed January 21, 2026, [https://e2b.dev/](https://e2b.dev/)  
21. Dynamic Callback Management \- LiteLLM, accessed January 21, 2026, [https://docs.litellm.ai/docs/proxy/dynamic\_logging](https://docs.litellm.ai/docs/proxy/dynamic_logging)  
22. Custom Callbacks \- LiteLLM, accessed January 21, 2026, [https://docs.litellm.ai/docs/observability/custom\_callback](https://docs.litellm.ai/docs/observability/custom_callback)  
23. BAAI/bge-reranker-v2-m3 \- Hugging Face, accessed January 21, 2026, [https://huggingface.co/BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)  
24. Enhancing Q\&A Text Retrieval with Ranking Models: Benchmarking, fine-tuning and deploying Rerankers for RAG \- arXiv, accessed January 21, 2026, [https://arxiv.org/html/2409.07691v1](https://arxiv.org/html/2409.07691v1)  
25. RAG using Llama3, ChromaDB, QDrant, & Re-Ranking \- Kaggle, accessed January 21, 2026, [https://www.kaggle.com/code/hopefulleee/rag-using-llama3-chromadb-qdrant-re-ranking](https://www.kaggle.com/code/hopefulleee/rag-using-llama3-chromadb-qdrant-re-ranking)