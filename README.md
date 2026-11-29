# de-ai-tone-zh

![项目 banner](banner.png)

中文写作去 AI 味的自检 skill。文章写完后跑一遍，对照负面清单逐条扫，命中就改——只做精准微调，不重写。

适合谁：写公众号、博客、小红书、报告、任何中文长短文的人，以及帮别人改稿时想有个统一口径的编辑/Agent。

## 目录

- [它解决什么](#它解决什么)
- [安装](#安装)
- [内容](#内容)
- [怎么用](#怎么用)
- [12 条一览](#12-条一览)
- [来源与许可](#来源与许可)

## 它解决什么

AI 写中文有一套稳定指纹：翻案腔、"说白了"起手、翻译腔长定语、破折号满天飞、朗诵体对仗、结尾口号加引流、单行金句收尾……读起来"很 AI"。这个 skill 把去味规则整理成 12 条可勾选的清单，并附上"哪些必须保住"的对照，避免把好句子、正常排版、信息密度一起砍掉。

核心立场：**去 AI 味是精准微调，不是重写。** 漏改一处比错砍一处代价小。

## 安装

**方式一：作为 Agent skill 安装**（推荐）

把本仓库放到你所用 Agent 的 skills 目录，例如：

```bash
# Claude Code / 支持 SKILL.md 的 Agent
git clone https://github.com/NQuality/de-ai-tone-zh.git ~/.claude/skills/de-ai-tone-zh
```

装好后，写完文章说一句"去 AI 味"即可触发；无 skill 机制的 Agent 可把 `SKILL.md` 作为规则文件/Rules 载入。

**方式二：手动使用**

无需安装，直接读 [SKILL.md](./SKILL.md)，把 12 条当 checklist 逐条对照即可。

## 内容

```
SKILL.md                    主入口：12 条速查 + 精准微调两栏 + 分级动刀 + 验收清单
references/
  rules-detail.md           每条规则的机制、信号、改法、正反例、边界
  writing-guide.md          正面写作模板：语言通则、两层画像、句长、开头结尾、标点、图文分流
  sources.md                来源、实测依据、许可署名、有意未收录项
examples/
  before-after.md           改前/改后对照样例，含"什么不该改"示范
LICENSE                     CC BY-NC 4.0
CHANGELOG.md                变更记录
```

## 怎么用

装成 Agent skill 后，写完文章说一句"去 AI 味"即可。它会：

1. 有你的历史文章就先读，按你的语感来；没有就用通用口径。
2. 对照 12 条扫正文，逐条判断是否命中。
3. 每条命中先过"精准微调两栏"，落在"必须保"栏的放过。
4. 强信号单次就改，弱信号同段叠加才动。
5. 改完走验收清单，确认信息守恒、结构没动。

手动用也可以：直接读 SKILL.md，把 12 条当 checklist 逐条对照。

## 12 条一览

1. 翻案腔　2. 提示语冒号　3. 起手式　4. 翻译腔　5. 顿号罗列过密
6. 破折号超量　7. 朗诵对仗 + 造概念引号　8. 押韵口号 + 引流句
9. 单行收尾金句 / 碎句排比　10. 故作深沉格言　11. 无的放矢反驳　12. 装饰性加粗 / 标签列表

详见 [规则详解](./references/rules-detail.md)。

## 来源与许可

- 规则 1–5 派生自 [lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone)（CC BY-NC 4.0），已按中文语境改写。
- 规则 9–12 及部分工作方法对比吸收自 Humanizer v4.0.0（基于 Wikipedia「Signs of AI writing」）。
- 其余为本项目实测与原创。完整署名见 [sources.md](./references/sources.md)。

本仓库以 **CC BY-NC 4.0** 发布：署名、非商业、可改编、需标注改动。商用需另行取得授权，上游规则的商业授权请直接联系上游作者。
