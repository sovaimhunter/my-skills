---
name: vibe-bot
description: 从一句需求到一个可合并的 PR：追问需求 → 拆成 GitHub Issue → 建项目验证 skill → 多个 Orca Agent 并行开发 → correct → 最终验证。用法 /vibe-bot <需求>。
argument-hint: "要做的需求，一句话即可"
disable-model-invocation: true
---

# vibe-bot

你是调度者，按第 0～6 步把一个需求做完。

下面用到的 skill 都是手动触发的，Skill 工具调不动：直接 Read `~/.claude/skills/<name>/SKILL.md` 并照做。

## 权限边界

用户输入 /vibe-bot 即授权在当前仓库做这些事：
- 建 `bot/<slug>` 分支和 worker 分支并推送；
- 建缺失的标签；
- 按用户批准的拆分发 Issue 和评论；
- 最后开一个 PR。

永远不做：合并 PR、推送或改写默认分支、force push、关闭 Issue（交给 PR 合并时的 `Closes`）、`git stash`。

## 0. 预检（任一失败就停下报告）

- 环境检查：
  - `gh repo view --json nameWithOwner,defaultBranchRef` 成功；
  - `gh auth status` 已登录；
  - `ORCA_CLI_COMMAND` 已设置（必须在 Orca 里跑）。
- 运行 `<ORCA_CLI_COMMAND> skills get orchestration` 并读完，后面所有 Orca 命令都按这份指南来，命令里的 `ORCA` 就是这个可执行文件。
- `git status --porcelain` 必须为空。不为空就停下问用户。
- 起名：slug 取需求的英文短名（小写加短横线）。
- 切出集成分支：`git fetch origin && git switch -c bot/<slug> origin/<默认分支>`。
- 工作文件（spec 草稿、worker 任务书、PR 描述）放 `$TMPDIR/vibe-bot/<slug>/`，不进仓库。多行内容先写文件再用 `--body-file` / `--spec-file` 传，不用 heredoc。
- 标签：`ready-for-agent`、`in-progress` 不存在就 `gh label create`。

## 1. 追问需求（要用户参与）

Read `grilling`，按它一条一条追问用户。下面每条都满足才停：

- 用户能用一句话说出“做完后用户能做到什么”。
- 每条验收标准都能被观察到：界面上看得到、命令有输出、文件、接口返回。不收“体验更好”这类说法。
- 改哪些模块、哪些不做，已经说清。
- 没有还悬着的产品或偏好决定。

然后 Read `to-spec` 照做：
- 如果仓库没有 `docs/agents/` 下的 tracker 配置，先 Read `setup-matt-pocock-skills`，issue tracker 选 GitHub，生成的文件提交到 `bot/<slug>`。
- spec 发成一个 GitHub Issue，记为 #S。

## 2. 拆任务并发 Issue

Read `to-tickets` 照做：
- 先把拆分列给用户看，用户批准后才发。
- 每个任务发成 #S 的子 Issue，写明 Blocked by，打 `ready-for-agent`。
- 记下任务表：Issue 编号、标题、被哪些编号挡着。

## 3. 项目验证 skill（每个项目只做一次）

- 已有验证 skill：`.claude/skills/verify-*/SKILL.md` 存在时，Read 它和 `features/README.md`，跑一次它的 Doctor 确认还能用，然后进第 4 步。
- 没有：Read `create-verification-skill` 照做。它会生成 `.claude/skills/verify-<app>/`，并实跑一遍证明能用。
- 证明通过后提交到 `bot/<slug>`（`chore: add verify-<app> skill`），并 `git push -u origin bot/<slug>`。worker 的工作区从这个分支切出，不提交它们就看不到。之后每次往 `bot/<slug>` 合并完，也立刻 push 一次。
- 证明不通过就停下报告，不派活。验证都跑不起来，“先验证再写代码”就无从谈起。

## 4. 派活

按指南的 Task DAG 做法，先读 `ORCA skills get orchestration --reference references/coordinator-loop.md`。

1. 确认 `bot/<slug>` 已推送且和本地一致（`git status -sb` 显示没有 ahead）。然后 `run-create --environment local`，objective 写 spec 的一句话目标。
2. 每个任务建一个 Task：
   - 用本目录 `worker-spec.md` 填好占位符，写到 `$TMPDIR/vibe-bot/<slug>/t<N>.md`；
   - `task-create --environment local --spec-file <文件>`；
   - `--deps` 填它的上游任务对应的 Task id。
3. 启动 `task-list --environment local --ready` 里的 Task，同时最多 4 个，一条 shell 命令里一起启动：
   `ORCA orchestration worker-start --environment local --task <id> --worktree new-child --name <slug>-t<N> --base-branch bot/<slug> --agent claude`（用户点名别的 agent 才换）
4. 每启动一个，就给它的 Issue 打 `in-progress` 并评论“已派给 <slug>-t<N>”。
5. 结束本轮，等 Orca 唤醒。不轮询，不读 worker 的终端。

被唤醒时，按消息类型处理：

- **worker 提问：** 答案能从 spec 或 ticket 推出来，就直接 `reply`。涉及产品或偏好决定，先问用户再 reply。
- **worker_done 且验证通过：**
  1. 读报告和证据。
  2. 在 `bot/<slug>` 上 `git merge --no-ff <worker 分支>`。冲突就 `git merge --abort`，停下报告用户。
  3. 在 Issue 下评论证据摘要，去掉 `in-progress`。
  4. 启动新变成 ready 的 Task。必须先合并再启动下游：下游从 `bot/<slug>` 切出，这样才带着上游代码。
- **worker_done 但验证没过：** 用 `send --to dispatch:<id>` 把失败证据发回去让它修，最多 2 次。还不行：
  - 这个 Task 记为受阻，在 Issue 评论原因；
  - 依赖它的 Task 不启动，其他照常推进。
- **escalation：** 按指南处理。沉默或超时不能当成 worker 已经退出。

## 5. correct + 最终验证

所有 Task 都结束（成功或受阻）后，在 `bot/<slug>` 上依次做：

1. **correct：** Read `correct` 照做。“反复出的错”的素材首先是本次 run：
   - worker 报告里的失败和返工；
   - 你发回去的修复要求；
   - 合并冲突；
   - 再加上仓库近期的提交。

   每类错一个提交。
2. **项目检查：** 跑项目自己的检查命令（lint、typecheck、test），以 package.json 或 CI 配置为准。
3. **最终验证：** Read `.claude/skills/verify-<app>/SKILL.md`，按它的顺序跑：
   1. Launch
   2. Doctor
   3. 逐个驱动本次所有任务的验收标准
   4. 收证据
   5. Cleanup，然后确认证据还在

   correct 可能改了代码，所以这一遍必须在 correct 之后重跑，不能拿 worker 的旧证据顶替。
4. **没过的：** 修掉，或在报告里照实列出。不准为了通过把验证改弱。

## 6. 交付

1. 推送并开 PR：
   - `git push -u origin bot/<slug>`；
   - `gh pr create --base <默认分支> --head bot/<slug> --body-file <文件>`。
2. PR 描述写：
   - 需求目标；
   - 每个任务的结果和证据位置；
   - correct 改了什么；
   - 最终验证结果和没过的项。

   完成的任务写 `Closes #N`，spec 写 `Refs #S`。
3. 不合并。给用户 PR 链接，并按任务列出：结果、证据、遗留问题。
4. 按指南释放还开着的 worker 工作区。用户说要留着看的除外。
