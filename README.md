# my-skills

我自己写的 Claude Code skill。从别处装的不放这里。

| skill | 做什么 |
|---|---|
| [vibe-bot](vibe-bot/SKILL.md) | 从一句需求到一个可合并的 PR：追问需求、拆 Issue、多个 Agent 并行开发、最终验证 |

## 为什么做 vibe-bot

这学期的一门课讲声明式编程，课上问了一个问题：Vibe Coding 是不是就是声明式编程，只不过换成了自然语言？

确实很像。写 SQL 时，我只说要哪些数据，怎么找交给数据库；Vibe Coding 时，我只说想要什么，代码交给 AI 写。

但有一点不同：**SQL 的黑箱可信，AI 的不可信。** 数据库的执行过程验证了几十年，AI 写的代码没有这样的保证。如果一直不管，代码会变成一个越来越大的黑箱，大到让人不想再去看。

所以「说要什么」之外，还要补上两样东西：

1. **把需求说清楚**，不让 AI 猜；
2. **能验证结果**，不靠 AI 自己说「做完了」。

Potato 和 [Matt Pocock](https://www.youtube.com/@mattpocockuk) 推荐的一些 skill 正好各管其中一段：追问需求、拆任务、先写验证、事后纠错。不过它们都要手动触发，一个一个来。vibe-bot 把它们串成一条流程：我说一句需求，中间回答问题、批准拆分，最后拿到一个可以审查的 PR。

## vibe-bot 怎么组成

```mermaid
flowchart LR
    A[一句需求] --> B[追问清楚] --> C[拆成 Issue] --> D[搭好验证] --> E[多个 Agent<br/>并行开发] --> F[纠错 + 最终验证] --> G[一个 PR]
```

| 步骤 | 做什么 | 用到的 skill | 要我做什么 |
|---|---|---|---|
| 0 预检 | 检查环境，切出单独的分支 | | |
| 1 追问需求 | 问到每条验收标准都能被观察到，写成 spec；要碰外部接口的，先取真实样本 | `grilling`、`to-spec` | 回答问题 |
| 2 拆任务 | 拆成能独立完成的 Issue，标出先后依赖 | `to-tickets` | 批准拆分 |
| 3 搭验证 | 给项目做一个能启动、操作、收集证据的验证 skill，每个项目只做一次 | `create-verification-skill` | |
| 4 并行开发 | 每个任务派给一个 worker，最多同时 4 个，先写验证再写代码 | `tdd` | 定产品上的取舍 |
| 5 纠错和验证 | 把反复出的错用代码堵住，再从头验证一遍 | `correct` | |
| 6 交付 | 开 PR，写明哪些过、哪些没过、哪些没验证 | | 测没验证的，决定合不合并 |

它自己只有三个文件：

- [`SKILL.md`](vibe-bot/SKILL.md)：调度者的流程，就是上面这 7 步。
- [`worker-spec.md`](vibe-bot/worker-spec.md)：发给每个 worker 的任务书。
- [`acceptance.md`](vibe-bot/acceptance.md)：什么才算「过」，调度者和 worker 都照它判断。

**它不会自己合并 PR，** 最后这一步留给人。

### 它也会出错

我用 v1 做过一个贴吧问答 bot，报告写着「全过」，上线后却接连出错：测试用的假数据是照着代码编的，代码猜错了接口，测试也跟着猜错。

所以 v2 加了 `acceptance.md`：先取真实样本再写代码，没在真实环境里见过的只能写「没验证」。完整经过在 [#1](https://github.com/sovaimhunter/my-skills/issues/1) 和 [#2](https://github.com/sovaimhunter/my-skills/pull/2)。

## 安装

```bash
git clone https://github.com/sovaimhunter/my-skills.git ~/Desktop/my-skills
ln -s ~/Desktop/my-skills/vibe-bot ~/.claude/skills/vibe-bot
```

vibe-bot 要在 [Orca](https://github.com/stablyai/orca) 里跑，由它来开多个 Agent。还要另外装这些 skill：`grilling`、`to-spec`、`to-tickets`、`setup-matt-pocock-skills`、`create-verification-skill`、`tdd`、`correct`。

装好后输入 `/vibe-bot <一句需求>`。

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
