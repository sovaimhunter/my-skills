任务：实现 GitHub Issue #<N>「<标题>」，仓库 <owner/repo>。总需求见 #<S>。

开始前：
- `gh issue view <N> --comments` 读完这个任务，`gh issue view <S>` 读总 spec。
- 确认你的分支已包含这些上游任务的代码：<上游 Issue 编号和分支，或“无”>。用 `git log --oneline` 能看到对应提交才算。不包含就 ask 协调者，不要自己去合并。
- Read `.claude/skills/verify-<app>/SKILL.md`，以及它 `features/` 下和本任务有关的文件。
- Read `~/.claude/skills/vibe-bot/acceptance.md`。任务要碰外部接口，就先找到仓库里的真实样本：<样本文件路径，或“不碰外部接口”，或“缺：……”>。缺样本又能只读取到的，先取再写代码；取不到就照样写，相关标准报「没验证」。

步骤，顺序不能换：
1. 先写验证。
   - Read `~/.claude/skills/tdd/SKILL.md`。
   - 测试放在 spec 里定好的 seam 上，这一步不用再问用户。seam 不清楚就 ask 协调者。
   - 假数据只从真实样本改值，不照着自己要写的代码编。
   - 每条验收标准写一个测试。测试覆盖不到的界面行为，写成 verify-<app> 的驱动步骤。
   - 运行，确认它们现在都失败，而且失败原因正是功能还没做。
2. 写代码，一次只做一条验收标准，直到第 1 步的验证全部通过。
3. 跑项目自己的检查命令（lint、typecheck、test）。
4. 按 verify-<app> 跑一遍：
   1. Launch
   2. Doctor
   3. 驱动本任务的功能
   4. 收证据，放到它指定的位置
   5. Cleanup，然后确认证据还在
5. 提交到你自己的分支，并 `git push -u origin HEAD`。不要开 PR，不要合并到别的分支。
6. 在 Issue #<N> 下评论：做了什么、测试和验证结果、证据位置。评论内容先写文件，再用 `--body-file` 发。

可以改：
- 实现这个任务需要的代码和测试；
- 新增功能时，`.claude/skills/verify-<app>/features/` 下本功能的文件。

不要改：
- 其他任务的范围；
- lint、类型、CI 配置；
- CLAUDE.md、AGENTS.md；
- `verify-<app>/SKILL.md` 本身。

觉得这些需要改，就写进报告，协调者会在 correct 阶段统一处理。

完成后 worker_done，报告这些：
- 分支名和提交；
- 每条验收标准的结果：过、没过或没验证，按 `acceptance.md` 分。没过写原因；没验证写原因、用户怎么测、看到什么算过；
- 证据路径；
- 过程中反复出错、返工的地方（协调者跑 correct 要用）。

没过、没验证都照实报告，不要写成「全过」。不准为了通过把测试或验证改弱。
