# content-skills

自媒体内容创作的 5 个 Skill，放在一个仓库里，每个 Skill 单独一个文件夹。

来源：小红书 Athena 的 AI 百宝箱《自媒体内容创作者必备的 5 个 Skill》

## 这 5 个是什么

按做一篇内容的顺序：

1. `skills/agent-reach/` — 前期调研 / 信息搜索
   跨平台搜公开信息，先看全网在聊什么、用户在问什么，再决定写什么。
   上游：https://github.com/Panniantong/Agent-Reach

2. `skills/dbskill/` — 选题筛选 / 诊断判断
   从热点里挑真正值得写、适合自己账号的选题。
   上游：https://github.com/dontbesilent2025/dbskill

3. `skills/khazix-writer/` — 写口播稿 / 正文
   把素材写成有风格的完整初稿。
   上游：https://github.com/KKKKhazix/khazix-skills（Skill 名：khazix-writer）

4. `skills/guizang-social-card-skill/` — 做封面图 / 信息图
   把文字变成小红书卡片、信息图、公众号封面。
   上游：https://github.com/op7418/guizang-social-card-skill

5. `skills/nuwa-skill/` — 沉淀个人表达风格
   把自己的说话方式沉淀成可复用的表达风格。
   上游：https://github.com/alchaincyf/nuwa-skill

## 怎么用

一次只用一个。不要 5 个一起读。

在 Codex 里用的时候，把路径写清楚，例如：

先读 skills/khazix-writer/SKILL.md，再按里面说的做。
只读这一个，不要读其他 Skill。

## 文件夹结构

```
content-skills/
├── README.md
└── skills/
    ├── agent-reach/
    ├── dbskill/
    ├── khazix-writer/
    ├── guizang-social-card-skill/
    └── nuwa-skill/
```

每个文件夹里放那个 Skill 原来的全部内容（SKILL.md 加上它自己的 references / scripts / assets 等），整包保留，不要只拷一个 SKILL.md。

## 注意

- khazix-writer 是卡兹克个人的写作口吻，nuwa-skill 是沉淀你自己的表达风格，这两个不要同时叫，会互相抢风格。
- Agent Reach、dbskill、guizang-social-card-skill 不只是文字，光读 MD 不一定能完整跑起来，第一次用先拿一个小任务试一下。
- 这个仓库现在是空结构，5 个文件夹里还没有放 Skill 的正式内容，放进去之后再用。
