---
title: '大模型开发学习Day6——两种长期存储记忆的方法'
date: 2026-11-20 22:47:15
categories:
  - 技术
tags:
  - AI
  - 项目实践
---

大模型开发学习Day6——两种长期存储记忆的方法`SqliteStore`和`Chroma`
```
from langgraph.store.sqlite import SqliteStore
from langchain_chroma import Chroma
```
二者的区别在于：
- **SqliteStore**：适合保存 Agent 的长期记忆，例如用户姓名、爱好、习惯、偏好等。
- **Chroma**：适合构建 RAG 知识库，例如存储论文片段，并根据问题检索相关知识。
# SqliteStore
1. 创建数据库
```
namespace = ("users", "user_001")
with SqliteStore.from_conn_string("memory.sqlite") as store:
    store.setup()
```
- `from_conn_string()`：创建 SQLite 存储实例。
- `memory.sqlite`：数据库文件路径，重启后数据仍然存在。
- `store.setup()`：初始化所需数据库表。
- `with`：代码块结束后自动关闭连接。
注意：以下操作均写在同一个 `with` 代码块内，with结束后会关闭所有操作
2. 写入数据
```
store.put(namespace, "likes", {"drink": "咖啡"})
```
put接收的参数如下：

| 参数          | 含义             | 当前值                     |
| ----------- | -------------- | ----------------------- |
| `namespace` | 命名空间，用于组织和隔离记忆 | `("users", "user_001")` |
| `key`       | 记忆的唯一标识        | `"likes"`               |
| `value`     | 要保存的数据，通常是字典   | `{"drink": "咖啡"}`       |

相同的 `namespace` 和 `key` 标识同一条记录。再次调用 `put()` 会替换这条记录的整个 `value`，不会自动合并字典字段。

3. 读取数据
```
item = store.get(namespace, "likes")
print(item.value)
```
4. 更新记忆
```
store.put(
   namespace,
   "likes",
   {"drink": "拿铁", "activity": "下雨天看书"},
)
```
5. 删除记忆
```
store.delete(namespace, "likes")
```
6. 列出该用户命名空间下的记忆
```
store.search(namespace)
```

# Chroma
先导入必要的包
```
from langchain_chroma import Chroma
from langchain_community.embeddings import DashScopeEmbeddings
from dotenv import load_dotenv
from pathlib import Path
```
1. 创建Embedding模型
```
DASHSCOPE_API_KEY = "..."
embedding = DashScopeEmbeddings(
    model="text-embedding-v4",
    dashscope_api_key=DASHSCOPE_API_KEY,
)
```
Embedding 模型负责将文本转换成向量
“RAG 通过检索外部知识增强回答” -> [0.12, -0.35, 0.76, ...]
`DASHSCOPE_API_KEY`需要自行在阿里云百炼平台申请，并且显示配置
2. 创建 Chroma 数据库
```
db = Chroma(
	collection_name="papers",
	embedding_function=embedding,
	persist_directory="./chroma_db"
)
```

| 参数                   | 作用            |
| -------------------- | ------------- |
| `collection_name`    | 集合名称，用于组织向量数据 |
| `embedding_function` | 指定文本向量化模型     |
| `persist_directory`  | 保存向量数据库的本地目录  |

3. 写入文本
```
db.add_texts(
    texts=["论文提出了一种新的训练方法"],
    metadatas=[{"source": "paper.pdf"}],
    ids=["paper_001"]
)
```
这段代码主要完成：
	将文本交给 Embedding 模型转换成向量。
	把文本、向量、元数据和 ID 存入 Chroma。
	将这些数据持久化到本地目录。
4. 执行语义搜索
```
docs = db.similarity_search(
    "这篇论文的训练方法是什么？",
    k=3
)
```
k表示返回的最相关的数量
并进行读取
```
for doc in docs:
    print(doc.page_content)
    print(doc.metadata)
```
- `page_content` 保存文本内容。
- `metadata` 保存文件来源等附加信息。

ex.转换成 Retriever
```
retriever = db.as_retriever(
	search_type="mmr",
    search_kwargs={
        "k": 3,  # 检索回答数量
        "score_threshold": 0.7, # 其置信度
    },
)
docs = retriever.invoke("什么是RAG？")
```
转换的好处是，未来更改数据库只需要直接改db即可，下游的invoke不需要修改，而且也便于接入langchain的chain，并且可以灵活设置检索策略
- `search_type="similarity"`：默认方式，优先选择相似度最高的文档。
- `search_type="mmr"`：尽量兼顾相关性和结果多样性，减少重复内容。
- `search_type="similarity_score_threshold"`：按相关性分数阈值过滤结果。