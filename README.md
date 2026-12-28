# today-x-post-reader

```yaml
skill: x-post-reader
repo: https://github.com/AlibabaDamo888/today-x-post-reader
for: Today (todayai.cn) local skill
category: social-media
what: "只给一条 X/推特链接或帖子 ID，就能读出原帖全文、转评赞数据、长推串和回复；也能看 X  trending 榜。不登录、不要 key。"
use_when:
  - "转来一条 X 链接，想让我们读全文和互动数据"
  - "想看这条推是不是长推串、下面回复说什么"
  - "看 X 上现在大家在聊什么（trending）"
not_for:
  - "按关键词批量搜推文、扫某个账号的全部时间线（上游依赖的免费接口已挂，见下）"
  - "代发帖、点赞、关注"
triggers:
  - "看看这条推"
  - "这条 X 讲了什么"
  - "这条推底下评论怎么说"
  - "X 上现在什么在热"
skill_path: ~/.today/skills/user/x-post-reader/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-x-post-reader.git ~/.today/skills/user/x-post-reader
commands:
  - "python3 scripts/xpost.py tweet <url|id>"
  - "python3 scripts/xpost.py thread <url|id>"
  - "python3 scripts/xpost.py replies <url|id>"
  - "python3 scripts/xpost.py trending"
input: "一条 X/推特链接或帖子 ID；或想看趋势"
output: "帖子简报（作者、正文要点、互动数、回复要点、链接）"
runtime: "本地 Python 脚本（scripts/xpost.py，只用标准库，走公开接口）"
upstream: https://github.com/escape9th/x-post-reader
upstream_stars: "368"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [escape9th/x-post-reader](https://github.com/escape9th/x-post-reader)（2026-12-28：368 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-x-post-reader.git ~/.today/skills/user/x-post-reader
```

告诉它一条 X 链接：说「看看这条推」；想看趋势说「X 上现在什么在热」。脚本在 `~/.today/skills/user/x-post-reader/scripts/xpost.py`。

## 实测（2026-12-28，Today Linux 沙箱）

`xpost.py trending` 实测可用（返回趋势列表）；`tweet`、`replies`、`thread` 实测可用；`search` 实测不可用（api.fxtwitter.com 无 /2/search），`user`/`timeline` 有 bug 也不可用，已在 SKILL 里注明。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[escape9th/x-post-reader](https://github.com/escape9th/x-post-reader)

## 许可证

MIT，见 `LICENSE`。
