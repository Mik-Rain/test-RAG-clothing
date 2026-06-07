# test_RAG_clothing 项目说明

## 1. 项目定位

本项目是一个面向服装咨询场景的 RAG（Retrieval-Augmented Generation，检索增强生成）示例应用。它使用 Streamlit 提供两个页面：

- 知识库上传页面：上传 TXT 文档，将文本切分、向量化并写入本地 Chroma 向量库。
- 智能客服问答页面：用户输入服装相关问题，系统从 Chroma 检索相关资料，再结合历史对话调用通义千问模型生成回答。

当前知识库内容主要覆盖三类服装客服资料：

- 颜色选择
- 洗涤养护
- 尺码推荐

## 2. 核心技术栈

- Python
- Streamlit：提供 Web 页面、文件上传、聊天界面。
- LangChain：组织 RAG 调用链、提示词、消息历史、输出解析。
- Chroma / langchain_chroma：本地向量数据库。
- DashScopeEmbeddings：通义千问/百炼平台的文本嵌入模型，项目中使用 `text-embedding-v4`。
- ChatTongyi：通义千问聊天模型，项目中配置为 `qwen3-max`。

## 3. 运行链路概览

### 3.1 知识入库链路

1. 启动 `app_file_uploader.py`。
2. 用户上传 TXT 文件。
3. 页面读取文件内容。
4. `KnowledgeBaseService.upload_by_str()` 计算文本 MD5。
5. 如果该 MD5 已存在于 `md5.text`，跳过重复入库。
6. 如果文本较长，使用 `RecursiveCharacterTextSplitter` 切分文本。
7. 使用 `DashScopeEmbeddings` 生成向量。
8. 将文本片段和元数据写入 `chroma_db`。
9. 将 MD5 写入 `md5.text`。

### 3.2 问答链路

1. 启动 `app_qa.py`。
2. 用户在聊天输入框输入问题。
3. `RagService.chain.stream()` 接收用户输入和 `session_id`。
4. `VectorStoreService.get_retriever()` 从 Chroma 中取出向量检索器。
5. 检索器根据用户问题取回最相关的知识片段。
6. `rag.py` 将检索结果、历史对话、当前问题组装成 Prompt。
7. `ChatTongyi` 调用聊天模型生成回答。
8. `RunnableWithMessageHistory` 通过 `FileChatMessageHistory` 将对话追加到 `chat_history/user_001`。
9. Streamlit 以流式输出方式展示回答。

## 4. 目录和文件总览

```text
test_RAG_clothing/
├── app_file_uploader.py
├── app_qa.py
├── config_data.py
├── file_history_store.py
├── knowledge_base.py
├── rag.py
├── vector_stores.py
├── md5.text
├── 技术路线.png
├── data/
│   ├── 颜色选择.txt
│   ├── 洗涤养护.txt
│   └── 尺码推荐.txt
├── chat_history/
│   └── user_001
├── chroma_db/
│   ├── chroma.sqlite3
│   └── eeb78204-de20-46fd-8e31-e70ea9c6cd67/
├── __pycache__/
└── .idea/
```

说明：部分源码和文本文件中的中文在当前终端显示为乱码，但代码结构和调用关系可正常识别。文档中按实际功能用中文重新表述。

## 5. Python 源码文件详解

### 5.1 `app_file_uploader.py`

文件作用：提供“知识库更新服务”的 Streamlit 页面，用于上传 TXT 文件并写入向量知识库。

模块级逻辑：

- 导入 `time`、`streamlit` 和 `KnowledgeBaseService`。
- 使用 `st.title()` 设置页面标题。
- 使用 `st.file_uploader()` 创建 TXT 文件上传控件，只允许上传一个文件。
- 通过 `st.session_state["service"]` 缓存 `KnowledgeBaseService` 实例，避免页面重跑时反复初始化。
- 当用户上传文件后：
  - 读取文件名、MIME 类型、大小。
  - 在页面展示文件信息。
  - 将上传文件字节内容按 UTF-8 解码为字符串。
  - 调用 `KnowledgeBaseService.upload_by_str(text, file_name)` 将内容入库。
  - 使用 `st.spinner()` 显示处理中的加载状态。

类：无。

函数：无显式函数定义，主要由 Streamlit 页面级脚本逻辑组成。

### 5.2 `app_qa.py`

文件作用：提供“智能客服”的 Streamlit 聊天页面，用于向 RAG 服务提问并流式展示回答。

模块级逻辑：

- 导入 `time`、`RagService`、`streamlit`、`config_data`。
- 使用 `st.title()` 和 `st.divider()` 创建页面标题和分隔线。
- 初始化 `st.session_state["message"]`，保存页面展示用的聊天消息列表。
- 初始化 `st.session_state["rag"]`，保存 `RagService` 实例。
- 遍历历史消息，用 `st.chat_message()` 渲染到页面。
- 使用 `st.chat_input()` 在页面底部接收用户输入。
- 当用户输入问题后：
  - 将用户问题显示在页面并追加到 `st.session_state["message"]`。
  - 调用 `st.session_state["rag"].chain.stream({"input": prompt}, config.session_config)` 获取流式回答。
  - 将流式输出一边展示，一边缓存到 `ai_res_list`。
  - 回答结束后，将完整 AI 回复追加到页面消息列表。

内部函数：

- `capture(generator, cache_list)`
  - 定义位置：`if prompt:` 分支内部。
  - 参数：
    - `generator`：模型/链路返回的流式生成器。
    - `cache_list`：用于缓存每个输出片段的列表。
  - 作用：包装原始流式生成器。每收到一个 `chunk`，先加入缓存列表，再 `yield` 给 Streamlit 显示。
  - 返回：生成器形式逐段返回模型输出。

类：无。

### 5.3 `config_data.py`

文件作用：集中管理项目配置常量，供知识库、向量检索和问答链路复用。

配置项：

- `md5_path = "./md5.text"`
  - 保存已入库文本 MD5 的文件路径，用于避免重复入库。

- `collection_name = "rag"`
  - Chroma 中使用的集合名称。

- `persist_directory = "./chroma_db"`
  - Chroma 本地持久化目录。

- `chunk_size = 1000`
  - 长文本切分后每个片段的最大长度。

- `chunk_overlap = 100`
  - 相邻文本片段之间的重叠字符数，有助于保留上下文连续性。

- `separators = [...]`
  - 递归文本切分器使用的分隔符优先级列表，包括段落、换行、英文标点、中文标点、空格等。

- `max_split_char_number = 1000`
  - 是否触发文本切分的阈值。超过该长度才切分，否则整段入库。

- `similarity_threshold = 1`
  - 检索时返回的最相关文档数量。这里实际作为 Chroma retriever 的 `k` 使用，不是相似度分数阈值。

- `embedding_model_name = "text-embedding-v4"`
  - 嵌入模型名称。

- `chat_model_name = "qwen3-max"`
  - 聊天模型名称。

- `session_config`
  - LangChain `RunnableWithMessageHistory` 使用的会话配置。
  - 当前固定为 `session_id = "user_001"`，对应历史文件 `chat_history/user_001`。

类：无。

函数：无。

### 5.4 `file_history_store.py`

文件作用：实现基于本地文件的 LangChain 聊天历史存储。

#### 函数：`get_history(session_id)`

- 参数：
  - `session_id`：会话 ID，例如 `user_001`。
- 作用：创建并返回一个 `FileChatMessageHistory` 实例。
- 返回：`FileChatMessageHistory(session_id, "./chat_history")`。
- 使用位置：`rag.py` 中传给 `RunnableWithMessageHistory`，让 RAG 链路具备历史对话读写能力。

#### 类：`FileChatMessageHistory(BaseChatMessageHistory)`

类作用：继承 LangChain 的 `BaseChatMessageHistory`，将聊天消息以 JSON 格式保存在本地文件中。

##### 方法：`__init__(self, session_id, storage_path)`

- 参数：
  - `session_id`：会话 ID。
  - `storage_path`：历史记录存储目录。
- 作用：
  - 保存会话 ID 和存储目录。
  - 拼接出完整历史文件路径：`storage_path/session_id`。
  - 确保历史目录存在。

##### 方法：`add_messages(self, messages: Sequence[BaseMessage]) -> None`

- 参数：
  - `messages`：要追加的新消息列表，元素为 LangChain 的 `BaseMessage`。
- 作用：
  - 读取当前已有历史消息。
  - 将新消息追加到已有消息后面。
  - 使用 `message_to_dict()` 将消息对象转成字典。
  - 通过 `json.dump()` 将完整消息列表写回本地历史文件。
- 注意：这里是整体覆盖写入，不是文件末尾追加。

##### 属性方法：`messages(self) -> list[BaseMessage]`

- 作用：
  - 从本地历史文件读取 JSON。
  - 使用 `messages_from_dict()` 将字典列表还原为 LangChain 消息对象列表。
  - 如果历史文件不存在，返回空列表。
- 返回：当前会话的消息历史。

##### 方法：`clear(self) -> None`

- 作用：清空当前会话历史，将历史文件内容写为 `[]`。

### 5.5 `knowledge_base.py`

文件作用：负责知识库入库逻辑，包括去重、文本切分、向量化、写入 Chroma。

#### 函数：`check_md5(md5_str: str)`

- 参数：
  - `md5_str`：待检查的 MD5 字符串。
- 作用：
  - 检查 `config.md5_path` 文件是否存在。
  - 如果不存在，创建空文件并返回 `False`。
  - 如果存在，逐行读取已记录的 MD5。
  - 如果找到相同 MD5，返回 `True`。
  - 如果没有找到，返回 `False`。
- 返回：
  - `True`：内容已经处理过。
  - `False`：内容没有处理过。

#### 函数：`save_md5(md5_str: str)`

- 参数：
  - `md5_str`：需要保存的 MD5 字符串。
- 作用：将 MD5 追加写入 `md5.text`，每个 MD5 一行。

#### 函数：`get_string_md5(input_str: str, encoding='utf-8')`

- 参数：
  - `input_str`：要计算 MD5 的文本。
  - `encoding`：编码方式，默认 `utf-8`。
- 作用：
  - 将字符串编码为字节。
  - 创建 `hashlib.md5()` 对象。
  - 更新 MD5 内容并返回十六进制字符串。
- 返回：文本内容的 MD5 十六进制摘要。

#### 类：`KnowledgeBaseService`

类作用：封装知识库服务，持有 Chroma 向量库实例和文本切分器实例。

##### 方法：`__init__(self)`

- 作用：
  - 确保 Chroma 持久化目录存在。
  - 初始化 `self.chroma`：
    - 集合名来自 `config.collection_name`。
    - 嵌入函数使用 `DashScopeEmbeddings(model="text-embedding-v4")`。
    - 持久化路径来自 `config.persist_directory`。
  - 初始化 `self.spliter`：
    - 使用 `RecursiveCharacterTextSplitter`。
    - 切分长度、重叠长度和分隔符均来自 `config_data.py`。

##### 方法：`upload_by_str(self, data: str, filename)`

- 参数：
  - `data`：上传文件的文本内容。
  - `filename`：上传文件名，用于写入文档元数据。
- 作用：
  - 计算文本内容 MD5。
  - 调用 `check_md5()` 判断是否重复入库。
  - 如果重复，返回跳过提示。
  - 如果文本长度超过 `config.max_split_char_number`，使用 `self.spliter.split_text(data)` 切分。
  - 如果文本不长，直接作为单个片段入库。
  - 构造元数据：
    - `source`：文件名。
    - `create_time`：当前时间。
    - `operator`：操作人，源码中写死为“小曹”（终端显示存在编码乱码）。
  - 调用 `self.chroma.add_texts()` 写入文本片段和对应元数据。
  - 调用 `save_md5()` 记录已入库内容。
  - 返回成功提示。

模块自测逻辑：

- `if __name__ == '__main__':`
  - 创建 `KnowledgeBaseService`。
  - 调用 `upload_by_str()` 上传一段测试文本。
  - 打印处理结果。

### 5.6 `rag.py`

文件作用：构建完整 RAG 问答链路，将检索器、提示词、聊天模型、输出解析和历史记录组合起来。

#### 函数：`print_prompt(prompt)`

- 参数：
  - `prompt`：LangChain 生成的 Prompt 对象。
- 作用：
  - 在终端打印分隔线。
  - 打印 `prompt.to_string()`，用于调试最终发送给模型的提示词。
  - 返回原始 `prompt`，保证链路继续向下执行。

#### 类：`RagService`

类作用：封装 RAG 问答服务，对外提供可调用/可流式调用的 `self.chain`。

##### 方法：`__init__(self)`

- 作用：
  - 创建 `VectorStoreService`，并传入 `DashScopeEmbeddings(model=config.embedding_model_name)`。
  - 构造 `ChatPromptTemplate`：
    - 系统消息要求模型以提供的参考资料为主，简洁、专业地回答用户问题。
    - 引入历史对话占位符 `MessagesPlaceholder("history")`。
    - 用户消息模板接收 `{input}`。
  - 创建 `ChatTongyi(model=config.chat_model_name)` 聊天模型。
  - 调用 `self.__get_chain()` 生成完整链路并赋值给 `self.chain`。

##### 私有方法：`__get_chain(self)`

- 作用：构造最终 RAG 执行链。
- 主要步骤：
  - 通过 `self.vector_service.get_retriever()` 获取 Chroma 检索器。
  - 定义若干链路内部格式化函数。
  - 构造 LangChain Runnable 管道：
    - 保留原始输入。
    - 从输入中提取用户问题给检索器。
    - 将检索到的文档格式化为字符串上下文。
    - 整理出 Prompt 需要的 `input`、`context`、`history`。
    - 生成 Prompt。
    - 打印 Prompt。
    - 调用聊天模型。
    - 用 `StrOutputParser()` 提取字符串结果。
  - 使用 `RunnableWithMessageHistory` 包装基础链路，为其增加历史消息读写能力。
- 返回：带历史记录能力的 conversation chain。

###### 内部函数：`format_document(docs: list[Document])`

- 参数：
  - `docs`：检索器返回的文档列表。
- 作用：
  - 如果没有文档，返回“无相关参考资料”。
  - 如果有文档，将每个文档的 `page_content` 和 `metadata` 拼接成一段上下文字符串。
- 返回：供 Prompt 使用的参考资料文本。

###### 内部函数：`format_for_retriever(value: dict) -> str`

- 参数：
  - `value`：链路输入字典。
- 作用：从输入字典中提取用户问题 `value["input"]`，作为向量检索 query。
- 返回：用户问题字符串。

###### 内部函数：`format_for_prompt_template(value)`

- 参数：
  - `value`：前置链路生成的复合结构，包含原始输入、检索上下文和历史消息。
- 作用：
  - 整理 Prompt 模板需要的字段：
    - `input`
    - `context`
    - `history`
  - 解决 `RunnableWithMessageHistory` 包装后输入结构嵌套的问题。
- 返回：新的 Prompt 入参字典。

模块自测逻辑：

- `if __name__ == '__main__':`
  - 构造一个固定 `session_id`。
  - 创建 `RagService`。
  - 调用 `chain.invoke()` 提问测试问题。
  - 打印回答结果。

### 5.7 `vector_stores.py`

文件作用：封装 Chroma 向量库访问，并向 RAG 链路提供 retriever。

#### 类：`VectorStoreService`

类作用：持有 Chroma 向量库对象，并提供统一的检索器获取方法。

##### 方法：`__init__(self, embedding)`

- 参数：
  - `embedding`：嵌入模型实例，例如 `DashScopeEmbeddings`。
- 作用：
  - 保存嵌入模型到 `self.embedding`。
  - 初始化 `self.vector_store`：
    - 集合名来自 `config.collection_name`。
    - 嵌入函数使用传入的 `embedding`。
    - 持久化目录来自 `config.persist_directory`。

##### 方法：`get_retriever(self)`

- 作用：
  - 调用 `self.vector_store.as_retriever()` 创建 LangChain 检索器。
  - `search_kwargs={"k": config.similarity_threshold}` 表示每次取回最相关的 `k` 条文档。
- 返回：可直接接入 LangChain chain 的 retriever。

模块自测逻辑：

- `if __name__ == '__main__':`
  - 创建 `DashScopeEmbeddings`。
  - 创建 `VectorStoreService` 并获取检索器。
  - 用示例问题调用 `retriever.invoke()`。
  - 打印检索结果。

## 6. 数据和运行产物文件详解

### 6.1 `data/颜色选择.txt`

文件作用：服装颜色搭配知识库原始资料。

主要内容：

- 肤色与服装颜色搭配原则。
- 不同场合的颜色选择，如通勤、正式场合、休闲、宴会。
- 不同体型的颜色修饰技巧。
- 春夏秋冬季节颜色推荐。
- 颜色搭配禁忌。
- 配饰颜色搭配技巧。

类：无。

函数：无。

### 6.2 `data/洗涤养护.txt`

文件作用：服装洗涤和养护知识库原始资料。

主要内容：

- 春季服装材质养护：纯棉、薄牛仔、针织棉、轻薄化纤等。
- 夏季服装材质养护：真丝、棉麻、冰丝、雪纺等。
- 秋季服装材质养护：羊毛/羊绒、厚牛仔、灯芯绒、麂皮绒等。
- 冬季服装材质养护：羽绒服、厚羊毛大衣、加绒牛仔、保暖内衣等。
- 通用养护建议：分类清洗、污渍及时处理、熨烫注意事项、长期收纳防霉防虫。

类：无。

函数：无。

### 6.3 `data/尺码推荐.txt`

文件作用：服装尺码推荐知识库原始资料。

主要内容：

- 按身高和体重区间推荐尺码。
- 尺码范围大致覆盖 S、M、L、XL、2XL、3XL、4XL、5XL。

类：无。

函数：无。

### 6.4 `md5.text`

文件作用：记录已经入库过的文本内容 MD5，用于去重。

当前内容：

- 文件中有 3 行 MD5，分别对应已处理过的三份知识库文本。
- `knowledge_base.check_md5()` 会读取此文件判断上传内容是否已经处理。
- `knowledge_base.save_md5()` 会在成功入库后追加新 MD5。

类：无。

函数：无。

### 6.5 `chat_history/user_001`

文件作用：保存 `session_id = user_001` 的历史对话。

存储格式：

- JSON 数组。
- 每条消息包含：
  - `type`：如 `human` 或 `ai`。
  - `data.content`：消息正文。
  - 其他 LangChain 消息元数据字段。

当前内容概览：

- 用户问过身高/体重对应尺码推荐。
- 用户问过春季、夏季颜色推荐。
- 用户问过针织毛衣保养。
- AI 回答内容也一并保存。

类：无。

函数：无。

### 6.6 `chroma_db/chroma.sqlite3`

文件作用：Chroma 向量数据库的 SQLite 元数据文件。

保存内容：

- collection 信息。
- 文档元数据。
- 向量索引相关元信息。
- Chroma 运行所需的持久化状态。

类：无。

函数：无。

### 6.7 `chroma_db/eeb78204-de20-46fd-8e31-e70ea9c6cd67/`

文件作用：Chroma 为某个向量集合/索引生成的底层持久化目录。

包含文件：

- `data_level0.bin`
  - 向量索引数据主体文件。
- `header.bin`
  - 索引头信息。
- `length.bin`
  - 索引长度或节点长度相关数据。
- `link_lists.bin`
  - HNSW 等近邻图索引的链接列表数据。当前文件大小为 0，可能表示当前索引规模较小或尚未写入该部分。

这些文件是 Chroma 内部二进制结构，不建议手动修改。

类：无。

函数：无。

### 6.8 `技术路线.png`

文件作用：项目技术路线图图片。

文件信息：

- 尺寸：1290 x 584。
- 大小约 237 KB。
- 用于说明项目流程或架构。

类：无。

函数：无。

### 6.9 `__pycache__/`

文件作用：Python 自动生成的字节码缓存目录。

包含文件：

- `config_data.cpython-310.pyc`
- `file_history_store.cpython-310.pyc`
- `knowledge_base.cpython-310.pyc`
- `rag.cpython-310.pyc`
- `vector_stores.cpython-310.pyc`

说明：

- 这些文件由 Python 解释器运行 `.py` 文件时自动生成。
- 可以加速后续导入。
- 不包含需要人工维护的业务逻辑。
- 删除后 Python 可自动重新生成。

类：无。

函数：无。

## 7. IDE 配置文件详解

### 7.1 `.idea/.gitignore`

文件作用：PyCharm/IntelliJ 项目目录内部的忽略规则。

主要忽略：

- `shelf/`
- `workspace.xml`
- `httpRequests/`
- `dataSources/`
- `dataSources.local.xml`

类：无。

函数：无。

### 7.2 `.idea/misc.xml`

文件作用：IDE 项目基础配置。

当前配置：

- 项目 SDK 为 `Python 3.12`。

类：无。

函数：无。

### 7.3 `.idea/modules.xml`

文件作用：IDE 模块配置入口。

当前配置：

- 将 `.idea/test_RAG_clothing.iml` 注册为项目模块文件。

类：无。

函数：无。

### 7.4 `.idea/test_RAG_clothing.iml`

文件作用：PyCharm Python 模块配置。

当前配置：

- 模块类型为 `PYTHON_MODULE`。
- 模块根目录是项目目录。
- 使用 `Python 3.12` SDK。
- 文档字符串格式配置为 Plain。

类：无。

函数：无。

### 7.5 `.idea/workspace.xml`

文件作用：IDE 工作区状态配置。

当前内容包括：

- 默认 changelist。
- 项目视图状态。
- IDE 属性，如 Node 包管理器路径。
- 共享索引信息。
- 默认任务信息。

说明：这是偏个人/本机状态的 IDE 文件，通常不属于业务代码。

类：无。

函数：无。

### 7.6 `.idea/inspectionProfiles/profiles_settings.xml`

文件作用：IDE 代码检查 profile 设置。

当前配置：

- 未强制使用项目级 inspection profile。

类：无。

函数：无。

### 7.7 `.idea/inspectionProfiles/Project_Default.xml`

文件作用：IDE 默认代码检查规则。

当前配置：

- 启用重复代码检查。
- 启用 PEP8 检查，并忽略 `E221`。
- 启用 Python 命名检查，并忽略 `N806`、`N801`。

类：无。

函数：无。

## 8. 文件之间的依赖关系

```text
app_file_uploader.py
└── knowledge_base.py
    ├── config_data.py
    ├── md5.text
    └── chroma_db/

app_qa.py
├── rag.py
│   ├── vector_stores.py
│   │   ├── config_data.py
│   │   └── chroma_db/
│   ├── file_history_store.py
│   │   └── chat_history/user_001
│   └── config_data.py
└── config_data.py
```

## 9. 关键设计点总结

- 配置集中在 `config_data.py`，便于统一修改向量库路径、模型名、切分参数和会话 ID。
- 知识入库通过 MD5 去重，避免相同文本被重复写入向量库。
- 向量库使用 Chroma 本地持久化，项目无需额外数据库服务即可运行。
- 问答链路使用 LangChain Runnable 管道，将检索、格式化、Prompt、模型调用和输出解析串联起来。
- 历史记录使用本地 JSON 文件保存，结构简单，便于调试和查看。
- Streamlit 页面没有显式路由系统，两个页面需要分别运行对应脚本。

## 10. 可能需要注意的问题

- 源码和数据文件的中文在当前环境中出现编码显示异常，建议统一保存为 UTF-8，并检查编辑器编码。
- `similarity_threshold` 实际用于 `k`，语义更像 `top_k`，可考虑重命名为 `retriever_top_k`。
- `KnowledgeBaseService.__init__()` 中嵌入模型名写死为 `text-embedding-v4`，而 `rag.py` 使用 `config.embedding_model_name`，建议保持一致。
- `session_config` 固定为 `user_001`，多用户场景需要动态传入 session ID。
- 项目没有 `requirements.txt` 或 `pyproject.toml`，部署时需要手动确认依赖。
- `__pycache__`、`chroma_db`、`chat_history`、`.idea/workspace.xml` 等运行/本机状态文件通常不建议提交到版本库。
