# vault — encrypted system backups (append-only)

Encrypted weekly snapshots of a private trading-research workspace. Contents are unreadable without the key.
Branch/tag deletion and force-push are blocked by repository rulesets; the backup server only holds a push-only deploy key.

## RESTORE 恢复步骤
1. 从私有仓库 farewell9922/vault-key 取得 `age-backup-key.txt`，在新服务器保存为 `key.txt`；安装 `age`、`git`。
2. `git clone https://github.com/farewell9922/vault.git && cd vault`
3. 合并切片并解密：
   `for f in snapshots/*/*.age.part000; do [ -e "$f" ] && cat "${f%.part000}".part* > "${f%.part000}"; done`
   `for f in snapshots/*/*.age; do age -d -i key.txt -o "${f%.age}" "$f"; done`
4. 代码与研究：按时间顺序导入各快照的 `dev-git.bundle`（第一份完整，之后为增量）：
   `git init ws && cd ws && for b in ../snapshots/*/dev-git.bundle; do git fetch -q "$b" 'refs/heads/*:refs/remotes/b/*'; done && git checkout -b main b/main`
5. 账本：最新快照的 `ledgers.tar.gz`；配置：`config.tar.gz`（systemd 单元、crontab、运行副本、AI 记忆）。
6. 密钥（交易所、Telegram、GitHub 令牌）不在备份里，需重新配置。然后让 AI 先读 CLAUDE.md 与记忆即可恢复工作。
