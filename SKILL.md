---
name: x-post-reader
description: "只给一条 X/推特链接或帖子 ID，就能读出原帖全文、转评赞数据、长推串和回复；也能看 X  trending 榜。不登录、不要 key。用户说「看看这条推」时用。"
metadata:
  version: "today.1"
  today:
    category: social-media
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# x-post-reader（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：转来一条 X 链接，想让我们读全文和互动数据
- **用**：想看这条推是不是长推串、下面回复说什么
- **用**：看 X 上现在大家在聊什么（trending）
- **不用**：按关键词批量搜推文、扫某个账号的全部时间线（上游依赖的免费接口已挂，见下）
- **不用**：代发帖、点赞、关注

## 怎么做

1. 运行 `python3 scripts/xpost.py tweet <链接或ID>` 取帖子全文与互动数；长推用 `thread`，看评论用 `replies`。
2. `python3 scripts/xpost.py trending` 取当前 X 趋势。
3. 用中文简报：谁说的、说了什么、数据多少（赞/转/评/浏览）、回复里主要声音；附原链接。

## 规则

- 数字必须来自脚本返回，取不到就写「未取到」，不估。
- 原帖是英文就附一句原文要点；转述不改变立场。
- 搜索类子命令（search/user/timeline）目前不通，别向用户承诺能搜。
