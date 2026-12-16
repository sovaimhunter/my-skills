# my-skills

我自己写的 Claude Code skill。从别处装的不放这里。

| skill | 做什么 |
|---|---|
| [vibe-bot](vibe-bot/SKILL.md) | 从一句需求到一个可合并的 PR：追问需求、拆 Issue、多个 Agent 并行开发、最终验证 |

`vibe-bot` 要在 [Orca](https://github.com/stablyai/orca) 里跑，还会读 `grilling`、`to-spec`、`to-tickets`、`tdd`、`correct`、`create-verification-skill` 等别的 skill，需要另外装。

## 安装

```bash
git clone https://github.com/sovaimhunter/my-skills.git ~/Desktop/my-skills
ln -s ~/Desktop/my-skills/vibe-bot ~/.claude/skills/vibe-bot
```

`~/.claude/skills` 里是链接，所以这个目录**要一直停在 `main`**：切到哪个分支，用的就是哪个版本。

## 怎么改一个 skill

1. 提 Issue：写清哪次出了什么错、想改哪条规则。
2. 在另一个目录里改，不影响正在用的版本：
   ```bash
   git worktree add ../my-skills-wt/<分支名> -b <分支名> origin/main
   ```
3. 提 PR，看过逐行改动再合并。
4. 合并后更新并打版本号：
   ```bash
   git pull
   git tag -a vibe-bot-v<N> -m "vibe-bot v<N>：<改了什么>"
   git push origin vibe-bot-v<N>
   ```

退回旧版：`git revert` 那次合并，再照上面提 PR。
