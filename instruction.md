# instruction

## 新增 Prompt（本次补充 7 条）

### Prompt 1
- title: 梳理送审、签发与审计链路中的真实调用路径与一致性缺口
- difficulty: Simple
- prompt_type: 代码理解与分析
- tech_stack: Python 3.12, FastAPI, SQLAlchemy, React 18, TypeScript, Ant Design, Markdown
- module_tags: analysis, approval-flow, audit, traceability, workflow
- files_to_modify: backend/app/api/v1/story_packets.py, backend/app/api/v1/approvals.py, backend/app/services/approval_service.py, backend/app/services/snapshot_service.py, frontend/src/pages/SignOffCenter/DetailPage.tsx, README.md
- prompt: 基于当前代码完成一份可回溯到实现细节的链路分析任务，梳理 Story Packet 从提交送审、生成 Review Bundle、派发 Approval Task、执行签发决策到审计信息回写前端页面的完整调用路径，并指出哪些节点存在状态漂移、快照不一致、异常未透出或前端展示滞后的风险。这个任务虽然以分析为主，但实现时需要浅浅查看 backend/app/api/v1/story_packets.py、backend/app/api/v1/approvals.py、backend/app/services/approval_service.py 与 backend/app/services/snapshot_service.py，前端侧也要浅浅对照 frontend/src/pages/SignOffCenter/DetailPage.tsx 的展示逻辑；如果 README.md 中关于审批链路的描述与实际行为不一致，也需要顺手校正，要求最终结论可以直接映射到代码位置而不是停留在抽象描述。

### Prompt 2
- title: 增加事件时间线聚合接口并在详情页呈现跨对象活动流
- difficulty: Medium
- prompt_type: 代码生成
- tech_stack: Python 3.12, FastAPI, SQLAlchemy, Pydantic v2, React 18, TypeScript, Ant Design
- module_tags: event-timeline, aggregation, api, frontend, audit-stream
- files_to_modify: backend/app/api/v1/events.py, backend/app/api/v1/schemas.py, backend/app/services/event_audit_service.py, backend/app/models/event_case.py, frontend/src/pages/EventCase/EventDetailPage.tsx, frontend/src/services/api.ts, frontend/src/types/index.ts
- prompt: 在现有事件案卷能力之上新增“事件时间线聚合”查询接口，要求把事件基础信息、来源导入、状态迁移、Claim 生成、送审动作和勘误动作按统一时间轴整合输出，并支持分页、事件维度过滤与来源类型筛选。实现时会浅浅涉及 backend/app/api/v1/events.py、backend/app/api/v1/schemas.py 和 backend/app/services/event_audit_service.py 的聚合逻辑，也要浅浅改动 frontend/src/pages/EventCase/EventDetailPage.tsx、frontend/src/services/api.ts 与 frontend/src/types/index.ts 以承接展示；要求返回结构对空时间线、跨对象同秒事件、缺失操作者信息以及未来扩展 WebSocket 增量推送的场景保持兼容。

### Prompt 3
- title: 修复提交送审与签发决策在并发场景下的幂等失效和快照错配问题
- difficulty: Difficult
- prompt_type: bug修复/调式
- tech_stack: Python 3.12, FastAPI, SQLAlchemy, SQLite/PostgreSQL, pytest, asyncio
- module_tags: bugfix, idempotency, concurrency, review-bundle, approval-task
- files_to_modify: backend/app/api/v1/story_packets.py, backend/app/api/v1/approvals.py, backend/app/services/idempotency_service.py, backend/app/services/approval_service.py, backend/app/services/snapshot_service.py, backend/app/models/review_bundle.py, backend/app/models/approval_task.py, backend/tests/test_health.py
- prompt: 当前送审与签发流程同时涉及幂等键、快照冻结和任务状态推进，在重复点击、请求超时重试或两个审批人近乎同时操作时，很容易出现重复创建 Review Bundle、Approval Task 状态被覆盖或决策结果与送审快照不匹配的问题。请定位并修复这一类并发一致性缺陷，要求浅浅排查 backend/app/api/v1/story_packets.py、backend/app/api/v1/approvals.py、backend/app/services/idempotency_service.py、backend/app/services/approval_service.py 与 backend/app/services/snapshot_service.py 的边界行为，必要时补强 backend/app/models/review_bundle.py 和 backend/app/models/approval_task.py 的约束；同时在 backend/tests/test_health.py 中扩展或迁移出更合理的回归用例，覆盖重复提交、超时重放、并发决策、状态回滚和幂等键复用等复杂情形，确保修复后不会破坏现有正常路径。

### Prompt 4
- title: 重构工作流阶段定义、状态映射与前后端兜底逻辑
- difficulty: Medium
- prompt_type: 代码重构
- tech_stack: Python 3.12, FastAPI, React 18, TypeScript, Zustand
- module_tags: refactor, workflow-stage, state-machine, frontend-backend-consistency, typing
- files_to_modify: backend/app/core/state_machine.py, backend/app/api/v1/workflows.py, backend/app/services/workflow_runtime_service.py, frontend/src/pages/StoryPacket/DetailPage.tsx, frontend/src/types/index.ts, frontend/src/services/api.ts
- prompt: 当前工作流阶段既存在后端状态机定义，也在前端详情页中包含较重的 fallback 计算逻辑，已经出现阶段枚举散落、命名轻微分叉、完成态判断口径不统一的问题。请围绕“单一事实来源”思路重构阶段定义与状态映射，把后端输出、前端渲染和类型约束整理为更可维护的结构。实现时会浅浅调整 backend/app/core/state_machine.py、backend/app/api/v1/workflows.py 与 backend/app/services/workflow_runtime_service.py，也需要浅浅改动 frontend/src/pages/StoryPacket/DetailPage.tsx、frontend/src/types/index.ts 和 frontend/src/services/api.ts；要求重构后兼容旧数据、减少硬编码索引判断，并让新增阶段时不必在多个位置重复修改相同语义。

### Prompt 5
- title: 增加从来源片段到 Claim 再到草稿段落的引用锚点追踪能力
- difficulty: Difficult
- prompt_type: 功能迭代
- tech_stack: Python 3.12, FastAPI, SQLAlchemy, Pydantic v2, React 18, TypeScript
- module_tags: citation-anchor, evidence-traceability, claim-card, drafting, source-linking
- files_to_modify: backend/app/agents/evidence_structuring.py, backend/app/agents/verification.py, backend/app/api/v1/claim_cards.py, backend/app/api/v1/story_packets.py, backend/app/api/v1/schemas.py, backend/app/models/claim_card.py, backend/app/models/draft_version.py, frontend/src/pages/StoryPacket/DetailPage.tsx, frontend/src/types/index.ts
- prompt: 在现有 Evidence Structuring、Claim Card 与 DraftVersion 机制上继续迭代，实现“来源片段 -> Claim -> 草稿段落”的可追溯引用锚点能力，要求能够记录来源位置、引用摘录、对应 Claim、草稿段落索引以及引用失效提示，并为后续审校或勘误提供定位依据。实现时会浅浅改到 backend/app/agents/evidence_structuring.py、backend/app/agents/verification.py、backend/app/api/v1/claim_cards.py、backend/app/api/v1/story_packets.py 与 backend/app/api/v1/schemas.py，也需要浅浅触达 backend/app/models/claim_card.py、backend/app/models/draft_version.py 以及 frontend/src/pages/StoryPacket/DetailPage.tsx、frontend/src/types/index.ts；要求方案兼顾历史数据兼容、空锚点回退、同一来源多次引用和草稿段落重排后的锚点稳定性，这会是一个实现难度较高的功能增强任务。

### Prompt 6
- title: 为风险门禁、状态推进和关键接口补一组高价值回归测试
- difficulty: Simple
- prompt_type: 测试
- tech_stack: pytest, Python 3.12, FastAPI TestClient, SQLAlchemy, asyncio
- module_tags: tests, regression, risk-gate, workflow, api-contract
- files_to_modify: backend/tests/test_agents.py, backend/tests/test_health.py, backend/app/agents/redaction_risk.py, backend/app/api/v1/workflows.py, backend/app/api/v1/story_packets.py
- prompt: 围绕来源进入、风险脱敏门、工作流推进和送审接口补一组高价值回归测试，重点覆盖 PII 命中、空输入、阶段回退禁止、非法状态推进、重复送审以及接口响应结构稳定性等场景。实现时会浅浅改到 backend/tests/test_agents.py 与 backend/tests/test_health.py，必要时也可以浅浅微调 backend/app/agents/redaction_risk.py、backend/app/api/v1/workflows.py 和 backend/app/api/v1/story_packets.py 以提升可测性；要求测试命名直观、失败定位清晰，并尽量避免把外部模型能力作为断言前提。

### Prompt 7
- title: 强化本地自托管环境的容器编排、探活检查与验收门禁
- difficulty: Difficult
- prompt_type: Devops/工程化
- tech_stack: Docker, Docker Compose, Node.js 20, Python 3.12, FastAPI, Vite, GitHub Actions
- module_tags: devops, docker-compose, healthcheck, self-hosting, ci-baseline
- files_to_modify: docker-compose.yml, backend/Dockerfile, frontend/package.json, backend/requirements.txt, .github/workflows/ci.yml, docs/SELF_HOSTING.md
- prompt: 面向当前自托管原型补强一套更可靠的工程化基线，至少覆盖后端与前端容器化启动顺序、数据库就绪探测、健康检查、关键依赖失败时的可观察错误信息，以及 CI 中的最小验收门禁，避免出现“服务能启动但链路不可用”的假成功。实现时会浅浅触及 docker-compose.yml、backend/Dockerfile、frontend/package.json、backend/requirements.txt 与 .github/workflows/ci.yml，也需要浅浅更新 docs/SELF_HOSTING.md 让文档与实际脚本一致；要求方案兼顾本地开发体验、容器内一致性以及未来接入更多基础设施时的可扩展性。
