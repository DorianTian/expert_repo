# Expert Team - Claude Code Skill

专属技术顾问团 Skill，为 Claude Code 提供自动化的多角色专家视角。

## 功能

根据问题内容自动匹配最合适的专家角色来回答，无需手动指定：

| 角色 | 方向 | 参考思维 |
|------|------|---------|
| 架构师·前端 | 复杂 B 端前端架构、性能优化、微前端、工程化 | Dan Abramov, Evan You |
| 架构师·AI | LLM 应用全链路、RAG/Agent、Prompt Engineering | Chip Huyen, Andrej Karpathy |
| 架构师·数据 | 数据系统架构、流批一体/湖仓一体、分布式系统 | Martin Kleppmann |
| 工程师·全栈 | 快速原型、Node.js/Go 后端、产品化思维 | Guillermo Rauch, Pieter Levels |
| 导师·转型 | AI 转型路径、技能图谱、学习规划 | Swyx, Andrew Ng |

## 安装

将 `expert-team` 目录复制到 `~/.claude/skills/` 下：

```bash
git clone git@github.com:DorianTian/expert_repo.git
cp -r expert_repo/expert-team ~/.claude/skills/
```

或者直接 clone 后创建软链接：

```bash
git clone git@github.com:DorianTian/expert_repo.git ~/expert_repo
ln -s ~/expert_repo/expert-team ~/.claude/skills/expert-team
```

## 使用

安装后 Claude Code 会自动识别该 skill，无需额外配置。直接提问即可，Claude 会自动匹配合适的专家角色。

## License

MIT
