---
title: '大模型开发学习Day5——工作流节点图'
date: 2026-11-17 22:45:50
categories:
  - 技术
tags:
  - AI
  - 项目实践
---
大模型开发学习Day5——工作流节点图

先导入所需的包
```
import os
from pathlib import Path
from dotenv import load_dotenv
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END
from langchain_openai import ChatOpenAI
```

前置条件准备
```
BASE_DIR = Path(__file__).resolve().parent
load_dotenv(BASE_DIR/".env")
URL = os.environ["URL"]
API = os.environ["API"]
MODEL_NAME = os.environ["MODEL_NAME"]
model = ChatOpenAI(
    model=MODEL_NAME,
    base_url=URL,
    api_key=API,
)
```

接下来创建一个符合这个结构的字典
```
class PaperState(TypedDict):
    question: str
    attempts: int
    context: str
    enough: bool
    answer: str
```
如果是不一定需要回答的，可以使用 `NotRequired` 指定非必填字段：
```
    answer: NotRequired[str]
```

为了便于理解，我先讲述图的建立和连接
```
# 图的建立
builder = StateGraph(PaperState)

# 添加retrieve、check_evidence和answer三个节点
builder.add_node("retrieve", retrieve)
builder.add_node("check_evidence", check_evidence)
builder.add_node("answer", answer)

# 添加节点之间的边
builder.add_edge(START, "retrieve")
builder.add_edge("retrieve", "check_evidence")
builder.add_conditional_edges("check_evidence", choose_next)
builder.add_edge("answer", END)
```
因此顺序为 START -> retrieve -> check_evidence -> answer -> END
`add_conditional_edges`的区别在于动态边，会根据返回结果进行下一次选择

接下来回到节点构建
```
# 模拟检索
def retrieve(state: PaperState):
    round_no = state["attempts"] + 1
    if round_no == 1:
        fragment = "论文采用两阶段训练"
    else:
        fragment = "第一阶段学习通用表示，第二阶段使用任务数据微调，以提高目标任务表现。"
    print(f"第{round_no}次检索:{fragment}")
    return {"attempts": round_no, "context": fragment}

# 模拟检查证据
def check_evidence(state: PaperState):
    context = state["context"]
    enough = "第一阶段" in context and "第二阶段" in context
    print(f"证据足够吗？{enough}")
    return {"enough": enough}
```

返回下一步的选择，是回答还是继续检索
```
def choose_next(state: PaperState):
    if state["enough"]:
        return "answer"
    return "retrieve"
```

最终调用大模型进行回答
```
def answer(state: PaperState):
    response = model.invoke([
        ("system", "只根据提供的论文片段回答；片段没有答案时明确说不知道。"),
        ("human", f"论文片段：{state['context']}\n\n问题：{state['question']}"),])
    return {"answer": response.content}
```

开始运行图并得到答案
```
graph = builder.compile()
    result = graph.invoke(
        {
           "question": "论文为什么采用两阶段训练？",
           "attempts": 0,
           "context": "",
           "enough": False,
           "answer": "",
        }
    )

    print("最终回答：",result["answer"])
    print("检索次数：",result["attempts"])
```