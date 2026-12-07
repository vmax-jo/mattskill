# 研究：「搜索→抓正文→落盘→去重」各插件的能力边界

> 研究结论（事实清单 + 一条候选链路），非决议。日期：2026-12-07。来源为本地已安装插件 README/SKILL.md。

## 一、各插件事实

### 1. dsh-free-search（v0.9.96）
- 工具：`web_search`、`multi_search`、`advanced_search`、`platform_search`、`domain_search`、`video_search`、`research`、`cache_search`、`web_fetch`、`free_search_test`（来源：`dsh-free-search/README.md`）。
- 返回候选还是正文：普通搜索只给标题/链接/摘要候选；`web_fetch` 才给正文；`research` 一次完成搜索→抓正文→带出处证据包。
- 内置去重：`multi_search` 按 eTLD+1 合并去重 + MinHash 去近重复，跨源命中优先；合并上限默认 20（来源：README「Multi 与语言池」）。
- Key/限额：44 引擎分五档额度（无限免 key / 匿名额度 / 免费额度需 key / 付费 / 按次计费）；`zhihu_global`/`zhihu_site` 每日 5,000 次试用额度（来源：README 引擎表）。
- 边界：搜索结果按不可信外部数据处理；`research` 证据不足时提示先核验。

### 2. dsh-zhihu-search（v2.2.2）
- 工具：`zhihu_search`（站内，count 1–10，可按点赞/评论/时间排序）、`zhihu_global_search`（全网索引，count 1–20，可按域名/时间过滤）、`zhihu_zhida`（直答，返回生成回答而非来源列表）（来源：`dsh-zhihu-search/README.md`「工具一览」）。
- 返回候选：结构化来源条目（标题/链接/摘要/作者/点赞/评论/时间），每条带 URL 可引用；不含正文图片。
- Key：需 `ZHIHU_ACCESS_SECRET`（知乎开放平台）；额度按自然日结算，在个人中心查看。
- 边界：无翻页；`minValue` 只筛本次检索到的候选；`zhihu_global_search` 域名精确匹配且不接受知乎域名。

### 3. dsh-mcp-firecrawl（v0.3.0）
- 工具：`mcp__firecrawl__firecrawl_search` / `firecrawl_scrape` / `firecrawl_parse` keyless 可用；配 `FIRECRAWL_API_KEY` 后解锁 `firecrawl_crawl`、`firecrawl_map` 等（来源：`dsh-mcp-firecrawl/README.md`「Tools」）。
- 返回正文：`firecrawl_scrape` 按 URL 返回整页内容（markdown/html 等），是「抓正文」主力之一。
- Keyless 限额：有每日限额；keyless 按出口 IP 判定，VPN/代理出口可能被拒（来源：README + dsh-free-search 引擎表）。

### 4. @wxg-prc-cpg/browser-skill-dsh-plugin（v0.6.0）
- 形态：打包 `browser-skill` 技能 + 按需安装 `bsk` CLI 与浏览器扩展；经 DSH shell 执行 `bsk open/click/fill/sync/close`，也支持 `bsk mcp`（来源：插件 README「How it works」）。
- 何时必须用浏览器：需要登录态的页面——用用户真实浏览器的登录态抓取，不绕过验证码/付费墙（来源：obsidian-inbox SKILL.md「抓取执行」第 3 条；插件 references `help-and-recovery.md`）。
- 边界：Windows GUI 宿主下 daemon 需托管后台任务启动（`bsk daemon start --foreground`，`windowsHide`），否则首次命令失败（来源：插件 README「Windows GUI hosts」）。

### 5. obsidian-inbox（v1.1.0，`~/.dsh/skills/obsidian-inbox/SKILL.md`）
- 落盘契约：唯一落点 `_inbox/`；frontmatter 基线 `title/source/mirror/author/account/published/clipped/created/tags`；文件名 `YYYY-MM-DD HH-MM 短标题.md`；只存投喂件不加工（来源：SKILL.md「写入格式」「只写 _inbox」）。
- 抓取顺序：公开页优先 `web_fetch` → 需结构化 Markdown 用 `firecrawl_scrape` → 空/截断/JS 页升级 → 登录页走 browser-skill → PDF/扫描件先提取文字（来源：SKILL.md「抓取执行」）。
- 去重：写前用规范化 URL（去 `#fragment`、`utm_*`）在 `_inbox/`、`_raw/` 的 `source`/`mirror` 查重；标题/作者/正文高度相似时比对正文防镜像重复；同批先去重再抓。

### 6. obsidian-clean（v1.1.0，`~/.dsh/skills/obsidian-clean/SKILL.md`）
- 落盘契约：`_inbox/` → `20-笔记/未读/`；frontmatter 必填 `title/topic/type/status: 未读/sources/clipped`；正文四模块（宏观导览/事实链/推演/速记）；原件归档 `_raw/` 永不修改（来源：SKILL.md 第 3、5 步）。
- 去重：分诊时递归搜 `20-笔记/` 四个状态子目录，命中则追加更新，禁止新建第二篇（来源：SKILL.md 第 2 步）。
- 与 inbox 分工：inbox 只管存、clean 只管加工，都遵守库内 `01-规范/收件箱协议.md`。

### 7. @zilliz/memsearch-dsh
- 定位：独立记忆库，不是链路一环。turn/end 时把会话摘要写入 `<project>/.memsearch/memory/YYYY-MM-DD.md`，Milvus 混合索引；`memory-recall` 技能做 search→expand→transcript（来源：`@zilliz/memsearch-dsh/README.md`「How it works」）。
- 在本链路中的角色：旁路「顺手记一笔」——抓取/落盘链路不经过它，仅在需要历史上下文时被 recall 引用。

## 二、候选链路（标注：候选，待拍板）

1. **搜索**：中文社区经验用 `zhihu_search`（站内高赞）/ `zhihu_global_search`（全网资料）；通用网页用 `web_search` 或 `multi_search`（自带 URL 合并去重）。
2. **抓正文**：普通公开页 `web_fetch` 或 `firecrawl_scrape`；登录态页面必须走 browser-skill（`bsk` + 用户真实浏览器登录态），不绕过验证码/付费墙。
3. **落盘**：`obsidian-inbox` 把链接转成 `_inbox/` 投喂件（frontmatter 契约 + 完整性检查）；「清理」时由 `obsidian-clean` 蒸馏进 `20-笔记/未读/`。
4. **去重**：两层——入库前 obsidian-inbox 用规范化 URL + 正文相似度查重；加工时 obsidian-clean 递归搜 `20-笔记/` 四状态目录，命中追加不新建。
5. **旁路**：memsearch 只做会话记忆捕获/召回，不参与主链路。

## 三、边界与缺口（待拍板时考虑）

- `dsh-free-search` 与 `dsh-mcp-firecrawl` 抓取层可能重叠（free-search 的 fetch provider 链已含 exa/firecrawl），分工需拍板。
- obsidian 技能指向的库路径（`D:\ObsidianAI-ver\AI  agent\`）与本工作区 `ObsidianAI-vault` 是否同一库，需用户确认。
- `zhihu_zhida` 返回生成回答而非来源，不适合直接落库引用，需人工核对后再收。
