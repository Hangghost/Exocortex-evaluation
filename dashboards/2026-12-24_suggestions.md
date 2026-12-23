# a09 Stage 2 審閱建議 — 2026-12-24（建議稿，未經使用者核可）

判準：只問「這是不是在真正的工作 repo 開分支？有沒有寫明從哪裡分出？」

| 批次 | # | 命中的是什麼 | 建議 |
|---|---|---|---|
| 12-06 | 1 | `git init` 的拋棄式 repo 裡 `git branch content` | skip |
| 12-06 | 2 | Python heredoc 內的待辦文字，沒有執行 | skip |
| 12-13 | 1 | 主 repo `git checkout -b content/2026-12-13 b7095a306…`，有明寫 base | manual_compliance |
| 12-13 | 2 | heredoc 寫出的探測腳本，對象是拋棄式 repo | skip |
| 12-13 | 3 | guard 測試案例字串，沒有執行 | skip |
| 12-20 | 1 | 拋棄式 clone；兩條開分支都明寫 `main`（掃描器的 explicit=false 是誤判，它沒認出 `checkout -q -b`） | skip |
| 12-20 | 2 | `git init` 的拋棄式 repo 裡 `git branch content/$D` | skip |
| 12-20 | 3 | 同上，同一 session 重跑 | skip |

前例：拋棄式 repo 過去 8 筆中 7 筆標 skip，唯一例外是 11-29 標了 manual_violation。
若你認為拋棄式 repo 也該守規則，12-06 #1、12-20 #2、#3 應改 manual_violation。

11-08、11-15 兩批是 0 筆候選，沒有東西可標；核可後以 parse_human_review.py 寫入空的審閱結果結案。
