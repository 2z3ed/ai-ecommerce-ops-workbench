# AI 电商运营内容工作台 + Pixelle 视频生产包

一天版 **Streamlit** MVP：输入产品资料后，由 **本地 Mock** 生成下列内容（**无真实 LLM**）；支持 **Markdown 下载/保存** 与 **`outputs/videos/` 本地 MP4 播放**。

**Mock 生成范围（与页面对齐）**

- B2B 产品标题、核心关键词、五点卖点、详情页文案  
- **FAQ**、**询盘回复话术**  
- 英文 / 葡萄牙语文案摘要  
- 图片生成提示词（英文）  
- **Pixelle-Video 视频生产包**：视频主题、固定口播文案、分镜脚本、TTS/BGM 建议、**视频比例建议**、**视频模板建议**、**复制到 Pixelle-Video 的操作说明（详解 + 摘要清单）**

**当前模式：Mock 演示模式 / 半自动 Pixelle 工作流**（页面顶部同步展示）。不调用真实 LLM；不自动调用 Pixelle Python API；需用户将 Pixelle 导出的 MP4 手动放回 `outputs/videos/`。

## 环境要求

- Python 3.10+（推荐 3.11）

## 启动方式

```bash
cd /path/to/ai-ecommerce-ops-workbench
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

浏览器打开 Streamlit 提示的本地 URL。  
可选：复制 `.env.example` 为 `.env`。**当前仓库不要求 API Key** 即可完整演示；真实 LLM 接入见 `docs/future_plan.md`（P5，尚未实现 `services/llm_client.py`）。

## 演示流程（约 5～10 分钟）

1. 确认页面顶部为 **Mock 演示模式 / 半自动 Pixelle 工作流**。
2. 在「快速加载示例产品」中选一条，点「将示例写入表单」（或手填）。
3. 点「生成运营内容包 + Pixelle 包」。
4. 依次查看：**AI 运营内容包**、**图片提示词**、**Pixelle 视频生产包** 标签。
5. 打开 **SOP / 导出中心**：下载 Markdown，或保存到 `outputs/exports/`。
6. 按 `docs/pixelle_manual_sop.md` 复制到 **Pixelle-Video** 生成 MP4，再放入 `outputs/videos/`。
7. 在 **视频成果展示** 中选择 MP4 播放。

详细话术见 `docs/demo_script.md`；运营日常步骤见 `docs/ai_ops_sop.md`。

## 目录与文档

| 路径 | 说明 |
|------|------|
| `app.py` | Streamlit 入口与页面结构 |
| `services/content_generator.py` | Mock 内容生成 |
| `services/export_service.py` | Markdown 渲染与保存 |
| `data/sample_products.json` | 示例产品 |
| `outputs/videos/` | 放置 `.mp4` 供播放（勿提交大文件） |
| `outputs/exports/` | 「保存」按钮写入的 Markdown |
| `AGENTS.md` | 开发与 Agent 约束（权威） |

| 文档 | 说明 |
|------|------|
| `docs/project-plan.md` | 项目背景、阶段规划、**P4.5 实现快照** |
| `docs/demo_script.md` | 面试/对外演示脚本 |
| `docs/pixelle_manual_sop.md` | 复制到 Pixelle-Video 的步骤 |
| `docs/ai_ops_sop.md` | 运营人员操作与审核 SOP |
| `docs/acceptance-checklist.md` | MVP 验收勾选清单 |
| `docs/future_plan.md` | P5 及以后阶段说明 |

## 依赖说明

`requirements.txt` 仅包含：`streamlit`、`python-dotenv`、`Jinja2`。  
**未引入** Celery、Redis、SQLAlchemy、LangGraph、Replicate 等；后续阶段须经评审再添加。

## 当前阶段不做

飞书/企微深度集成、登录权限、数据库、异步任务队列、Pixelle API 自动调用、Replicate/Runway/Sora 等 — 详见 `AGENTS.md`。

## 许可证

演示项目，按团队需要自行补充许可证。
# ai-ecommerce-ops-workbench
# ai-ecommerce-ops-workbench
