# today-li-comment

```yaml
skill: li-comment
repo: https://github.com/AlibabaDamo888/today-li-comment
for: Today (todayai.cn) local skill
category: career
what: "写 LinkedIn 评论：别人帖子下留一条像「有观点的人」而不是机器人的评论——针对原文某个具体点，加自己的经验或反对。"
use_when:
  - "「这条我该评论什么」「批量给同行的帖写评论」"
  - "维护关系、涨曝光"
not_for:
  - "刷屏、怼人、拉踩"
  - "带链接的引流评论"
triggers:
  - "帮我评论这条"
  - "这条怎么回"
  - "写条有观点的评论"
skill_path: ~/.today/skills/user/li-comment/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-li-comment.git ~/.today/skills/user/li-comment
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/linkedin-agent-skill）"
input: "一条 LinkedIn 帖子"
output: "1–3 条评论候选"
runtime: "纯提示词"
upstream: https://github.com/Jakeschincariol/linkedin-agent-skill
upstream_stars: "5,000"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)（2026-12-28：5,000 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-li-comment.git ~/.today/skills/user/li-comment
```

贴一条帖子，说「帮我写条评论」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)

## 许可证

MIT，见 `LICENSE`。
