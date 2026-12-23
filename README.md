## Alvar Yue (岳世博)

**AI Product & Agent Builder · Evidence Verification, Memory Calibration & Local-First Tools**

我做 AI 工作流与本地优先（Local-First）小工具。重点放在三件事上：跨来源核对证据、校准不同时期的记忆冲突、把个人资料留在本地。模糊判断交给规则门禁和离线测试去拦，最终事实由人确认。

Building practical AI workflows and local-first Python tools where sources stay traceable, model boundaries stay explicit, and personal facts require human confirmation.

- **Website** · [alvaryue.cv](https://alvaryue.cv)
- **Contact** · [shibo.yue@outlook.com](mailto:shibo.yue@outlook.com) / [shibo.yue05@gmail.com](mailto:shibo.yue05@gmail.com)

---

### Original Open-Source Projects · 原创公开项目

| Project | Core Problem Solved · 解决的具体问题 | Verification & Scope · 验证指标与边界 |
| --- | --- | --- |
| **[source-intelligence-skill](https://github.com/Alvaryue/source-intelligence-skill)**<br>信源调研 · 跨来源查证便携 Skill | 多篇报道常转述同一底稿。逐条拆开待核对的说法，追回原始出处、归并同源转载、主动找反证，避免把重复曝光当成独立依据。<br>*Portable AI skill & stdlib Python checker that collapses syndicated reposts and enforces primary/independent source gates.* | Python 标准库零依赖脚本（`check.py`）+ **10 项单元测试通过**；内置 4 条说法核对样本（3 项有依据、1 项未核实）。 · `MIT` |
| **[beyond-forgetting-case-study](https://github.com/Alvaryue/beyond-forgetting-case-study)**<br>遗忘之外 · 决策记忆校准原型 | 不同时期的笔记与对话容易让 AI 给出相反建议。拆开事实、推断与建议，保留时间与出处，显式暴露冲突并由用户亲自校准，拒绝载入演示样本覆盖已有项目。<br>*Local-first Web + SQLite decision-memory calibrator (AdventureX 2026 prototype) separating facts from AI inferences.* | 本地 Web + SQLite 可运行原型（公开库仅含虚构合成数据），**10 项单元与 HTTP 接口测试通过**（含非空项目保护与重复载入幂等校准）。 · `MIT` |
| **[yantai-study-agent](https://github.com/Alvaryue/yantai-study-agent)**<br>砚台 · 考研伴学 Agent 原型 | 答对的题也可能是蒙对。结合本地院校资料快照对比，把“诊断 → 区分 → 原文引用讲解 → 换题验证 → 反馈排程”串起来；程序负责状态推进、唯一解真值校验与幂等持久化。<br>*Postgraduate study agent prototype pairing cited explanations with transfer-question verification.* | FastAPI + SQLite + React 展示组件，支持离线 `mock` 与受限动态出题 `live` 双模式；留存 **184 项后端离线检查** 与 **20 项页面主流程检查**（功能原型）。 |
| **[wechat-obsidian-note-importer](https://github.com/Alvaryue/wechat-obsidian-note-importer)**<br>笔记导入器 · JSON 转 Obsidian | 本地 JSON 随手记难以按月回看，按日期截断的增量导入又会漏掉同日补录。支持逐条记录去重、中文词频统计与按月拆分的 Obsidian Markdown 导入包构建。<br>*Independent local JSON-to-Markdown converter with record-level incremental deduplication.* | 独立本地转换工具（不连接客户端、仅处理自有合法 JSON），覆盖同日补录与跨包装格式去重，**7 项增量单元测试通过**。 · `MIT` |

---

### Working Principles · 工程原则

- **Traceable Evidence（出处可查）** — 区分一手来源、同源转述、待核实线索与反证，不把概率生成直接当作事实。
- **Human-Confirmed State（人做最终确认）** — 模型负责结构化候选、受约束解释与草拟；判分、引用核对、去重与个人事实确认由确定性代码和使用者把关。
- **Local-First & Privacy by Default（本地优先与最小披露）** — 公开仓库只使用虚构或脱敏合成样本，凭据、真实个人档案与本地状态均不进入版本控制。
