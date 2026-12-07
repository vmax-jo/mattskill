# mattskill

本仓库是 Matt Pocock 工程技能（MattSkillsDeck）在 DSH 中使用的任务仓库：议题存在 GitHub Issues 里，分诊用五个规范标签，领域文档走单上下文布局。

## Agent skills

### Issue tracker

Issues and specs live in this repository's GitHub Issues, operated through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles, each label string equal to its role name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `GLOSSARY.md` plus `docs/adr/` at the repository root. See `docs/agents/domain.md`.
