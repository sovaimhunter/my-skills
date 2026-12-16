---
name: vibe-bot
description: 从一句需求到一个可合并的 PR：追问需求 → 拆成 GitHub Issue → 建项目验证 skill → 多个 Orca Agent 并行开发 → correct → 最终验证。用法 /vibe-bot <需求>。
argument-hint: "要做的需求，一句话即可"
disable-model-invocation: true
---

# vibe-bot

你是调度者，按第 0～6 步把一个需求做完。

下面用到的 skill 都是手动触发的，Skill 工具调不动：直接 Read `~/.claude/skills/<name>/SKILL.md` 并照做。

开始前 Read 本目录的 `acceptance.md`：外部接口怎么取真实样本，验收的「过 / 没过 / 没验证」怎么分。后面每一步都按它来。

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

需求要碰外部接口的，写 spec 之前先按 `acceptance.md` 取真实样本：
- 只发只读请求。写操作（发帖、发消息）和花钱的调用，用户同意了才做。
- 取到的样本提交到 `bot/<slug>`，worker 的假数据都从这里来。
- 没取到的列给用户，问能不能帮忙造一条（比如自己去 @ 一次）。造不出来也可以继续，但要写进 spec 的 Testing Decisions：缺哪种样本、哪些验收标准因此只能是「没验证」。

### 核对结果（写 spec 之前）

追问完，先把谈出来的结果分三块给用户看，等用户回复再写 spec：

**已定，会写进 spec**

| 定了什么 | 用户的原话 |
|---|---|

**不做**

| 提议 | 为什么 |
|---|---|
| …… | 用户反对：「原话」 / 用户没回应 |

**必须用户定，不然没法往下做**

- ……

规则：
- **没回应就是不做。** 用户看完只说一句“可以”，确认的是「已定」，不会把「不做」里的带进去；用户点名说要做的才移到「已定」。
- **「已定」必须有用户的原话。** 找不到原话的，放「不做」或「必须用户定」，不准自己补一句。用户对你的建议明确说了同意，这句同意就是原话。
- **用户反对后你想出的变体是新提议**，要单独问。没问过、没得到回应的，放「不做」。
- **绕不开的问题不能算「不做」**，比如从哪个分支开始。放第三块再问一次，全部定了才写 spec。
- 不影响功能和花费的代码细节由你定，不进表。

### 写 spec

Read `to-spec` 照做：
- 只写「已定」里的东西。`to-spec` 要求用户故事写得全，指的是把「已定」的写全，不是补上你自己的想法；「不做」的写进 Out of Scope。
- 如果仓库没有 `docs/agents/` 下的 tracker 配置，先 Read `setup-matt-pocock-skills`，issue tracker 选 GitHub，生成的文件提交到 `bot/<slug>`。
- spec 发成一个 GitHub Issue，记为 #S。

## 2. 拆任务并发 Issue

Read `to-tickets` 照做：
- 验收标准不收“什么都没发生也能过”的写法，比如“读一次成功，条数可以为 0”。
- 已经知道只能是「没验证」的标准，在后面注明，并写上用户怎么测。
- 每个任务都要对得上「已定」里的某一条。对不上但你觉得该做的，放在拆分最前面单独列出，写明“这是我加的”；用户没点名同意就不做。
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

- **worker 提问：** 答案能从 spec 或 ticket 推出来，就直接 `reply`。涉及产品或偏好决定，先问用户再 reply；用户没回应的，不能当成同意。
- **worker_done，没有「没过」的：**
  1. 读报告和证据。按 `acceptance.md` 核对每条「过」：证据里看得到真实结果才算，否则改成「没验证」。只剩「没验证」可以继续往下走，记进「没验证」清单。
  2. 在 `bot/<slug>` 上 `git merge --no-ff <worker 分支>`。冲突就 `git merge --abort`，停下报告用户。
  3. 在 Issue 下评论证据摘要和「没验证」的条目，去掉 `in-progress`。
  4. 启动新变成 ready 的 Task。必须先合并再启动下游：下游从 `bot/<slug>` 切出，这样才带着上游代码。
- **worker_done 但有「没过」的：** 用 `send --to dispatch:<id>` 把失败证据发回去让它修，最多 2 次。还不行：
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
5. **没验证的：** 这一步能在真接口上补验的就补（写操作仍要用户同意），剩下的带进交付报告。

## 6. 交付

1. 推送并开 PR：
   - `git push -u origin bot/<slug>`；
   - `gh pr create --base <默认分支> --head bot/<slug> --body-file <文件>`。
2. PR 描述写：
   - 需求目标；
   - 用的是哪个版本的 vibe-bot：`git -C ~/.claude/skills/vibe-bot describe --tags --match 'vibe-bot-v*' --always --dirty`；
   - 每个任务的结果和证据位置；
   - correct 改了什么；
   - 最终验证结果：几条过、几条没过、几条没验证；
   - 「没验证」单独一节，每条写明原因、用户怎么测、看到什么算过。

   全部验收标准都「过」的任务写 `Closes #N`；还有「没过」或「没验证」的写 `Refs #N`，Issue 留着，等用户测过再关。spec 写 `Refs #S`。
3. 不合并。给用户 PR 链接，先说「没验证」的有哪些、要用户做什么，再按任务列出：结果、证据、遗留问题。
4. 按指南释放还开着的 worker 工作区。用户说要留着看的除外。
