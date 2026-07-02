# Upstream Remote

此專案 fork 自原作者倉庫,已設定 `upstream` remote 以便同步更新或取用其分支。

## Remote 設定

```bash
git remote add upstream https://github.com/Wcc723/claude-code-operator-dashboard.git
```

查詢目前 remote:

```bash
git remote -v
# origin    https://github.com/KennyKang7012/claude-code-operator-dashboard.git (fetch/push)
# upstream  https://github.com/Wcc723/claude-code-operator-dashboard.git (fetch/push)
```

## 常用操作

抓取 upstream 最新內容:

```bash
git fetch upstream
```

同步 main 分支(rebase 到 upstream/main):

```bash
git checkout main
git rebase upstream/main
```

## 抓取原作者其他分支的完整過程

以下記錄實際操作步驟,情境是這個 repo 一開始只有 `origin` 這個 remote(指向自己的 fork),要把原作者倉庫(`Wcc723/claude-code-operator-dashboard`)裡的其他分支抓過來。

### 1. 確認目前只有 origin

```bash
git remote -v
# origin  https://github.com/KennyKang7012/claude-code-operator-dashboard.git (fetch)
# origin  https://github.com/KennyKang7012/claude-code-operator-dashboard.git (push)
```

### 2. 新增 upstream remote,指向原作者倉庫

```bash
git remote add upstream https://github.com/Wcc723/claude-code-operator-dashboard.git
```

### 3. Fetch upstream 抓取所有分支

```bash
git fetch upstream
# From https://github.com/Wcc723/claude-code-operator-dashboard
#  * [new branch]      debug/perf-trace                    -> upstream/debug/perf-trace
#  * [new branch]      feat/skills-subdir-sessions-pulse    -> upstream/feat/skills-subdir-sessions-pulse
#  * [new branch]      main                                 -> upstream/main
```

### 4. 確認抓到的分支

```bash
git branch -r
#   origin/HEAD -> origin/main
#   origin/main
#   upstream/HEAD -> upstream/main
#   upstream/debug/perf-trace
#   upstream/feat/skills-subdir-sessions-pulse
#   upstream/main
```

發現原作者除了 `main` 之外還有兩個分支:`debug/perf-trace`、`feat/skills-subdir-sessions-pulse`。

### 5a. 只想在本地檢視/切換,不推到 fork

以 upstream 的分支為基礎建立同名本地分支:

```bash
git checkout -b debug/perf-trace upstream/debug/perf-trace
git checkout -b feat/skills-subdir-sessions-pulse upstream/feat/skills-subdir-sessions-pulse
```

執行後這兩個分支會追蹤 `upstream`,可以在本地切換查看,但不會影響到自己 fork 上的內容。

### 5b. 想同時把這些分支也推到自己 fork 的 GitHub 上

在 5a 建立好本地分支之後,直接推到 `origin`(自己的 fork):

```bash
git push origin debug/perf-trace
git push origin feat/skills-subdir-sessions-pulse
```

> 也可以用 `git push -u origin debug/perf-trace feat/skills-subdir-sessions-pulse` 一次推兩個分支,並讓本地分支改追蹤 `origin` 而非 `upstream`。

### 執行結果

```bash
git push -u origin debug/perf-trace feat/skills-subdir-sessions-pulse
# To https://github.com/KennyKang7012/claude-code-operator-dashboard.git
#  * [new branch]      debug/perf-trace -> debug/perf-trace
#  * [new branch]      feat/skills-subdir-sessions-pulse -> feat/skills-subdir-sessions-pulse
# branch 'debug/perf-trace' set up to track 'origin/debug/perf-trace'.
# branch 'feat/skills-subdir-sessions-pulse' set up to track 'origin/feat/skills-subdir-sessions-pulse'.
```

## 已同步的分支

以下分支已從 upstream 抓取並推到 origin(自己的 fork):

- `debug/perf-trace`
- `feat/skills-subdir-sessions-pulse`(已透過 PR #1 merge 進 main)
