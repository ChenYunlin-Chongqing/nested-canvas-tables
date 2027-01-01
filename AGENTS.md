# AGENTS.md — 本插件仓开发与发布约定

> agent 处理本仓前必读。完整规范：`~/.workbuddy/skills/obsidian-plugin-release/SKILL.md`

1. **分支**：主干开发——`main` 唯一长期分支；`feat/* fix/*` 短命分支，收尾合并回 main 后删除；tag 只打 main。
2. **提交**：`feat(域): 变更，升版 X.Y.Z` / `fix:` / `chore:` / `docs:` 等 Conventional Commits + 中文。
3. **升版**：`node ~/.workbuddy/skills/obsidian-plugin-release/scripts/bump.mjs <ver> [--min-app x]`，四处（manifest/package/versions/CHANGELOG）必须一致。
4. **发布**：`~/.workbuddy/skills/obsidian-plugin-release/scripts/release.sh <本仓路径>`（本仓若为 reminder-calendar 则走 tag→Actions，不用脚本）。
5. **同步**：收尾必 commit→push；发版后主库部署并重载核验；跑 `sync-audit.sh` 应全绿。
6. **禁改**：历史裸 tag 不重打；不绕开 git 直接改文件；交接给外部模型用 `git worktree`，禁止拷贝 .git。
7. 本会话产生的临时脚本一律放 /tmp，不进仓。
