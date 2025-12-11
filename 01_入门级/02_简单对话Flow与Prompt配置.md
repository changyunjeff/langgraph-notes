## 目标与满分策略
- 任务：实现单Agent“客服FAQ”，使用固定知识回答，提供系统Prompt（含角色/语气/拒答或澄清策略），支持简单多轮上下文记忆。
- 满分对照评分点：节点与状态流转清晰（10分）+ Prompt含角色/语气/拒答/澄清策略（10分）+ 简单多轮记忆（5分）。
- 交付形式：可运行的最小仓库（或Notebook），附运行说明、示例对话与日志截屏。

## 技术选型与目录建议
- 语言/环境：Python 3.10+；依赖 `langgraph`, `langchain-core`, `langchain-openai`（或同等LLM），可选 `uv`/`poetry`/`pip`.
- 目录草案：
  - `requirements.txt` / `pyproject.toml`
  - `app/faq_flow.py`：图定义与运行入口
  - `app/prompt.py`：系统/开发者/用户Prompt模板
  - `data/faq.yaml`：固定知识库（Q/A或Q/多答案要点）
  - `tests/test_faq.py`：最小对话回归（2-3轮）
  - `README.md`：安装、运行、示例对话、依赖与环境

## 评分点拆解与检查清单
1) 节点与状态流转清晰（10分）
   - 定义状态结构：`{"history": [...], "query": str, "answer": str, "context": list[str]}`。
   - 图节点：`ingest_user`(收集输入) → `retrieve_faq`(本地FAQ匹配) → `llm_answer`(结合上下文生成) → `route_followup`(判断是否需澄清/结束)。
   - 添加循环边：当需要澄清或有后续时回到 `ingest_user`，并写入 `history`。
   - 画出简单时序/状态图，放入README。

2) Prompt含角色/语气/拒答/澄清策略（10分）
   - 系统Prompt必含：角色定位（专业客服）、语气（简洁友好）、风格（分点回答）、拒答策略（未知则说明无匹配并请求补充）、澄清策略（信息不足时提1-2个澄清问题）。
   - 加入引用格式：引用命中的FAQ条目，未命中时明确“未找到”并避免编造。
   - 模板示例（可直接使用，运行前将占位符改为变量）：
     ```
     你是{brand}客服，语气友好、简洁，使用用户语言回复。
     只依据提供的FAQ要点回答；若FAQ缺失或不确定，直接说明未找到并提出1-2条澄清问题。
     回答格式：
     - 结论：...
     - 依据：列出引用的FAQ标题或编号；若无匹配，写“未匹配FAQ”。
     - 澄清：如需要补充信息，提具体问题；否则写“无需澄清”。
     禁止编造超出FAQ的事实。
     ```

3) 简单多轮上下文记忆（5分）
   - 选型：`ConversationBufferMemory` 或自定义 `history` 列表（每轮`{"role","content"}`）。
   - 记忆读写位置：`ingest_user` 将用户消息附加；`llm_answer` 将模型回复附加；`retrieve_faq` 可读取最近一条用户消息做检索。
   - 防膨胀：只保留最近3-5轮或做简要摘要（可选）。

## 实施步骤（建议2小时内完成）
1) 环境与依赖
   - 创建虚拟环境并安装依赖：`pip install -r requirements.txt`。
   - 配置 LLM key（如 `OPENAI_API_KEY`），在 `.env.example` 里列出。

2) 准备FAQ数据
   - `data/faq.yaml` 示例：
     ```yaml
     - id: refund_time
       q: 退款多久到账
       a: 正常1-3个工作日，节假日顺延。
     - id: invoice
       q: 如何开具发票
       a: 下单后在订单详情申请电子发票，24小时内发送邮箱。
     ```
   - 检索策略：简单相似度（可用 `rapidfuzz`）或关键词包含；命中失败时返回空上下文以触发拒答/澄清。

3) 构建Graph
   - 定义状态 `TypedDict` 或 `pydantic` 用于类型安全。
   - 节点实现：
     - `ingest_user(state)`: 追加用户消息到 `history`。
     - `retrieve_faq(state)`: 基于最新 `query` 在 `faq.yaml` 检索，返回匹配的答案要点列表。
     - `llm_answer(state)`: 组合系统Prompt + FAQ要点 + 最近对话，生成结构化回答。
     - `route_followup(state)`: 判断回答是否包含澄清需求；若需要，等待下一轮输入并回到开头，否则结束。
   - 边：线性主路径 + 可回到 `ingest_user` 的循环。确保无死循环：若连续两次未匹配，直接结束并给出“人工升级”提示。

4) 运行与验证
   - 提供 `python app/faq_flow.py --query "如何退款"` 示例命令，输出包含“依据”字段。
   - 录制两轮对话示例：第一轮命中FAQ；第二轮提供新问题未命中，触发澄清。

5) 最小测试
   - 单测用 `pytest`：
     - 用例1：命中 `refund_time`，断言回答含“1-3个工作日”与“依据”。
     - 用例2：未命中时，回答包含“未找到/未匹配FAQ”且给出澄清问题。

## 关键代码片段（可直接改名使用）
```python
# app/prompt.py
SYSTEM_PROMPT = """你是{brand}客服，语气友好、简洁，使用用户语言回复。
只依据提供的FAQ要点回答；若FAQ缺失或不确定，直接说明未找到并提出1-2条澄清问题。
回答格式：
- 结论：...
- 依据：列出引用的FAQ标题或编号；若无匹配，写“未匹配FAQ”。
- 澄清：如需要补充信息，提具体问题；否则写“无需澄清”。
禁止编造超出FAQ的事实。"""
```

```python
# app/faq_flow.py (核心逻辑示意)
from langgraph.graph import StateGraph, START, END
from app.prompt import SYSTEM_PROMPT

def build_graph(llm, retriever):
    graph = StateGraph(dict)

    def ingest_user(state):
        state["history"] = state.get("history", []) + [{"role": "user", "content": state["query"]}]
        return state

    def retrieve_faq(state):
        faq_hits = retriever(state["query"])
        state["context"] = faq_hits
        return state

    def llm_answer(state):
        context = "\n".join(f"- {c['id']}: {c['a']}" for c in state.get("context", []))
        prompt = SYSTEM_PROMPT.format(brand="示例品牌")
        messages = [
            ("system", prompt),
            ("user", f"FAQ要点:\n{context or '无匹配'}"),
            ("user", state["query"]),
        ]
        answer = llm.invoke(messages)
        state["history"].append({"role": "assistant", "content": answer})
        state["answer"] = answer
        return state

    def route_followup(state):
        need_clarify = "澄清" in state["answer"] or "未匹配" in state["answer"]
        return state if need_clarify else END

    graph.add_node("ingest_user", ingest_user)
    graph.add_node("retrieve_faq", retrieve_faq)
    graph.add_node("llm_answer", llm_answer)
    graph.add_node("route_followup", route_followup)

    graph.add_edge(START, "ingest_user")
    graph.add_edge("ingest_user", "retrieve_faq")
    graph.add_edge("retrieve_faq", "llm_answer")
    graph.add_edge("llm_answer", "route_followup")
    graph.add_edge("route_followup", "ingest_user")  # 循环以支持澄清
    graph.add_edge("route_followup", END)
    return graph.compile()
```

## 自检清单（提交前逐条确认）
- README含：环境、安装、运行命令、示例对话截图/日志、依赖版本。
- Prompt明确角色/语气/拒答/澄清，回答含“依据”字段，未命中不编造。
- 状态流转图或文字描述，说明循环与结束条件。
- 记忆保留最近几轮，验证两轮对话正常。
- 至少2个自动化测试覆盖命中与未命中路径。
- 提交运行日志/截图，标注Python/依赖版本与模型名称。

