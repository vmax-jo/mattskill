# 研究：billion-context / dsh-mnemon / memsearch 职责重叠

> 事实来源：插件根目录 `C:\Users\jojo\.dsh\profiles\desktop\node_modules` 下三份 README，及 2026-12-07 实测目录。引用行号见各小节。

## 1. 压缩：只有 billion-context 管会话压缩

- billion-context 是代理与模型 API 之间的压缩代理：何时压、压什么由模型通过注入的 4 个工具（compress / decompress / search_context / acp_status）决定，不是固定截断上限。（billion-context/README.ja.md L73、L87-92）
- 触发点：上下文增长时的温和 nudge（默认约每 50K 增长 token，`compress.nudgeGrowthTokens` 可调），输入将超窗时预检作最后防线（#470）。（L381-385）
- 保留/丢弃：消费掉的对话按小范围写成高保真分层摘要，可 decompress 还原，前缀缓存友好；它不改客户端会话文件——压的是"发往模型的请求"。（L77-79、L387-395）
- 与 DSH 原生 compaction：dsh 下 bili 生效期间宿主自动压缩被禁用，避免两套压缩机制抢同一份历史（#1772/#2474/#3354）。（L391-395）
- 压缩状态存 bili 自有存储（`~/.local/share/billion-context/`、日志 `~/.local/state/billion-context/bili.log`），与记忆系统无关；1 会话终身绑定 1 实例，实例间无共享存储。（L446-449、L644-648）

## 2. 每轮常驻：只有 dsh-mnemon runtime 层

- dsh-mnemon 三层：runtime（偏好/工作事实，USER.md+MEMORY.md 每轮注入）、Project Documents（先检索再读）、Memory Spaces（按 Provider 按需召回）。（dsh-mnemon/README.md L67-75）
- 默认 Layered 策略：runtime 常驻、其余按需；General 策略（全部源进一个预算）默认关闭。（L75、L136-137）
- 配置入口：Plugins 页（bundled `cordis.patch.yml` 自动加载，勿手拷 insert 块）；存储可全局/按 workspace/集中/自选目录，默认 Mnemon Native 本地。（L95、L40、L142）
- memsearch 不常驻内容：仅在每轮第一步提醒 agent 必要时用 memory-recall（hint），是否调用由 agent 决定。（@zilliz/memsearch-dsh/README.md L10、L225-227）

## 3. 长期召回：mnemon 与 memsearch 的重叠区

- memsearch 四条路径：capture（turn/end → 摘要 → 追加 `memory/YYYY-MM-DD.md`，锚 `<!-- session:<id> turn:<N> db:<path> -->`，幂等去重）、hint、recall（memory-recall skill：search→expand→transcript）、review（web 面板 GET/POST `/memsearch-dsh/*`）。（memsearch README L8-13、L216-231）
- 写盘时机：每个 turn/end 事件即追加；摘要失败写 unavailable 备注、不写原文。（L216-224、L209-212）
- mnemon 长期召回走 Memory Spaces（Provider 后端，默认 Mnemon Native）或 Documents 检索；写入靠 brain mark 手动或 auto-capture 增强（默认关）。（mnemon README L37、L74、L135-138）
- memsearch 维护任务（PROJECT.md / USER.md / skill 蒸馏）默认全部关闭，需在 `~/.memsearch/config.toml` 开启。（memsearch README L130-143）

## 4. 实测目录（2026-12-07）

- 项目 `.memsearch/memory/2026-12-07.md` 存在：真实 capture 在跑（摘要因 dsh CLI 缺失写 unavailable，锚点指向 `~/.dsh/sessions/.../session.v4.jsonl.zstd`）。
- `~/.memsearch` 不存在 → 无全局 memsearch 配置，嵌入走 ONNX 本地（README L97-99）。
- `~/.dsh`（DSH_HOME）只放 profiles/sessions/skills/storages；billion-context 状态不在 DSH_HOME。
- 三者写入目录互不共用：memsearch=`<project>/.memsearch/memory/`（或 `MEMSEARCH_DIR`）；mnemon=Mnemon 存储根（独立目录）；billion-context=自有 SQLite。**无文件级覆盖风险**；风险在语义层（同一事实记两份）。

## 5. 重叠与取舍（选项，不拍板）

重叠点：长期召回（mnemon Spaces/Documents vs memsearch recall）、长期事实双份记录。

- **选项 A：单一长期库**——只留 memsearch（markdown+锚点、可回溯）或只留 mnemon（结构化 Spaces）。省一套维护，代价是丢另一方的检索形态。
- **选项 B：分层分工**——memsearch 当项目日志（逐 turn 锚点），mnemon 当跨项目蒸馏事实（偏好/决策）；并关掉其一的自动 capture（memsearch `captureEnabled` / mnemon auto-capture 默认已关）防重复。
- **选项 C：全开划边界**——memsearch 只管本项目 session 历史，mnemon 只管用户级/跨项目记忆；接受语义重复，靠 review 面板与检索去重。
- 压缩不受影响：bili 只改出站请求，memsearch 从 session 事件读全量 turn，两者不冲突；真正要防的是"双自动 capture"。

来源：`node_modules/billion-context/README.ja.md`、`node_modules/dsh-mnemon/README.md`、`node_modules/@zilliz/memsearch-dsh/README.md`；实测目录见第 4 节。
