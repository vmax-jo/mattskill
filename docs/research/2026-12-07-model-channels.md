# 五个模型渠道插件的额度、切换与回退（研究笔记）

> Issue #5 产出。只核实事实，不拍板。来源均为本机插件文件与 profile 配置（路径见各条）。

## 事实表：渠道 × 额度 × 切换入口

| 渠道 | 额度来源 | 接入方式 / 可用模型 | 切换入口 | 额度见底 / 受限表现 |
|---|---|---|---|---|
| dsh-our-free-model 3.0.0 | 免费车道直连 OpenCode 免密网关、Kilo 免费池，均无需账号/Key；另有 EAC（GitHub 登录+Star）、10 个账号渠道（LobsterAI/Qoder/TRAE/Cline 等）、77 家聚合渠道（自填 Key） | 纯挂载插件，本地网关 127.0.0.1:18899（Chat Completions/Responses/Anthropic Messages）；模型清单每次刷新向上游拉取，可用性由本机出口实测 | 输入框模型选择器（各车道进同一份清单）；设置→Our Free Model 十四页；`combo:<name>` 降级链正文前静默换下一环 | 免费车道无额度体系但按 session 限速，短时打满返回 429，插件标记限额，下一轮探测自动恢复 |
| dsh-codearts 1.4.17 | 华为云 CodeArts 账号（个人免费档；CodeArts 无额度接口，官方明细在官网） | OAuth2 登录（PKCE+DPoP），凭证落 `$DSH_HOME/.codearts-auth.json`；loopback shim 注入 x-auth-token + AK/SK HMAC 签名；模型自动发现（内置/限时福利/agent-center 三路合并）：GLM-5.2、盘古、Qwen、DeepSeek 等 | 新建对话选 provider `codearts` 再选模型；设置→CodeArts 卡片（登录、`enabledModels` 勾选、多账号、并发 ±） | 每账号并发会话上限 3、占槽约 1 分钟且停止生成不减免；自动排队并轮转到有余量账号，单账号时重问约等半分钟；高峰期被付费用户挤占变慢 |
| dsh-connect-workbuddy 5.36.1 | 本机已登录 WorkBuddy 账号（国内 `workbuddy` / 国际 `workbuddy-global` 双栈并行），按上游倍率真实扣费；签到 100/天（30 天有效） | 复用 WorkBuddy 桌面 App 登录态（非官方接口，不启动 OAuth）；目录含 Hy4、Hy4 flash（限时免费）、MiniMax-M4、DeepSeek-V4.1-Flash、GLM-5.x、Kimi-K3.1-Pro、Space-Bunny、Step-5、MiMo-V2.6-Pro 等 | 设置面板左侧导航「WorkBuddy」；模型选择器选 provider 下模型；账号池多选、自动换号；输入框积分胶囊 | DeepSeek 每天请求过多临时封禁 1 天（次日自解）；超出频率强制暂停 |
| dsh-connect-teleagent 1.2.6 | 中国电信天翼 AI 星辰账号；积分余额 `current_points_balance`，签到 100/天 | v1 云网关签名（两轮 HMAC-SHA256，`X-Superagent-Signature`），复用 `~/.dsh/.credentials.yaml` 凭据；手动粘贴 token 登录（自动登录已移除）；静态三档 `chat-nano`/`chat-lite`/`chat-pro`，共享 100K 上下文 / 16384 输出（可声明 100K–1M） | 模型选择器选 `teleagent` provider；设置→TeleAgent；斜杠命令 `/teleagent status|login|repair|balance|checkin|claim`；输入框账号条 | 风控 `40105 疑似攻击`→`40109` 账号级封禁（官方 App 同失）；建议串行、控量 |
| dsh-cyberegg 0.1.6 | 无自身额度，聚合读其它插件已存的余额/签到（OFM channel-pack、trae、workbuddy、codearts、teleagent RPC、WPS 灵犀、MobileClaw） | 只读面板：查余额、手动签到；不登录、不存凭据、不注册 LLM provider（其 cordis.patch.yml 仅一行 insert） | 侧栏「积分」图标；每平台可设刷新间隔、排序、折叠、隐藏 | 不涉及推理路由；缺依赖插件只是少几行，不报错 |

## 当前默认与多 provider 路由

- `cordis.patch.yml` 中 `agent-default-model` 指定 `provider: codearts`、`model: deepseek-v4.1-flash-1017`（即当前默认，与任务已知一致）。
- 各插件 patch 注释均写明注册 provider「without changing the profile's current default model」：多 provider 共存时默认模型由 `agent-default-model` 决定，会话内靠模型选择器手动切换；profile `package.json` 的 `dsh.profile.bundles` 里五个插件同时挂载（本机即如此），可同时装。
- 唯一冲突：teleagent 插件与 `dsh-codearts-auth` 的 provider id 同为 `teleagent`，同时启用会冲突；本 profile 只装了前者。

## 手动切换步骤（选项）

1. 会话内：输入框模型选择器选目标 provider/模型（各插件模型都进同一选择器）。
2. 改默认：编辑 `cordis.patch.yml` 的 `agent-default-model`（provider+model）后重启。
3. OFM 内部：设置→路由建 `combo:<name>` 降级链，正文前失败静默换环。
4. codearts：设置卡片添加第二账号即可自动轮转抗槽位；`dsh-codearts models` 排查模型缺失。

## 什么任务适合哪个渠道（选项，不拍板）

- 无 Key 尝鲜/轻量日常：OFM 免费车道（注意 Kilo 免费池 prompt 可能被上游记录，勿发敏感内容）。
- 已有华为云账号、要 1M 上下文与 DeepSeek-V4.1-Flash 免费档：codearts（多账号抗限）。
- 已登录 WorkBuddy、要 Hy4/MiniMax/GLM/Kimi 多模型且倍率低（如 `deepseek-v4.1-flash` 0.11、`hy4flash-free` 限时 0）：workbuddy。
- 天翼 AI 账号、chat-pro 旗舰、轻量串行任务：teleagent（留意封号风险）。
- 只想统一看各平台积分与签到：cyberegg（不影响路由）。

## 免责

各插件 README 均声明仅供个人学习研究、账号风险自负；WorkBuddy/TeleAgent 走非官方接口，上游改版可能失效。
