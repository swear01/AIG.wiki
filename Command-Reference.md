# 指令總覽

每個指令的 `-h` 原文見 [指令說明（自動產生）](Command-Help)。指令的輸入輸出格式見 [使用方式](Usage)。

## 指令

| 指令 | 選項 | 做什麼 |
| --- | --- | --- |
| [`read`](Command-IO) | `<input.aig>` | 讀入組合 AIGER（`.aig` 或 `.aag`），清除所有檢查點 |
| [`write`](Command-IO) | `<output.aig>` | 把目前的圖寫成 binary AIGER |
| [`stats`](Command-IO) | | 印出 AND 數、深度、PI／PO 數和前一條指令的時間 |
| [`run`](Command-IO) | | 保留給指令佇列；目前直接回 `ok` |
| [`balance`](Command-balance) | `[-l] [--max-depth D]` | 重新配對 AND 樹，降低深度 |
| [`rewrite`](Command-rewrite) | `[-z] [--rounds N] [--max-depth D]` | 用 4 輸入 cut 和預先算好的子圖庫做局部改寫，減少 AND |
| [`rewrite -d`](Command-rewrite#rewrite--d降低深度) | `[--relax L] [--rounds N] [-v] [--max-depth D]` | 用積之和的平衡樹重建，降低深度 |
| [`cover`](Command-cover) | `[-v] [--max-depth D]` | 用 cut 數最少的 4 輸入覆蓋重建整張圖；單獨用會增加 AND，是 keep-best 迴圈裡的擾動步驟 |
| [`refactor`](Command-refactor) | `[-N 2..12] [-z] [-l] [--max-depth D]` | 把較大的 cut 摺成真值表，重新因式分解 |
| [`dcrefactor`](Command-dcrefactor) | `[-N 2..12] [-S 6..16] [-z] [-l] [--max-depth D]` | 同 `refactor`，但把 cut 輸入不會出現的取值組合當 don't-care |
| [`resub`](Command-resub) | `[-K 4..12] [-N 0..2] [-F 0..9] [-z] [-l] [--max-depth D]` | 用圖上已有的訊號重新表示節點 |
| [`rewire`](Command-rewire) | `[-K 6..16] [-N] [-F] [-G] [-L] [-I] [-M] [-P] [-C] [-S] [-T SEC] [-v] [--max-depth D]` | windowed 冗餘加入與移除（對應 ABC `rewire`），不增加任何節點的層數 |
| [`fraig`](Command-fraig) | `[-K] [-N] [-W] [-C] [--rounds N] [-v] [--max-depth D]` | 合併經證明功能相同（或互補、恆為常數）的節點 |
| [`checkpoint`](Command-Checkpoints) | `<name>` | 以名稱記住目前的圖 |
| [`restore`](Command-Checkpoints) | `<name>` | 回到某個檢查點 |
| [`discard`](Command-Checkpoints) | `<name>` | 刪除檢查點 |
| [`checkpoints`](Command-Checkpoints) | | 列出檢查點和各自佔用的記憶體 |
| `rewrite_pair` | `[--max-depth D] [--max-candidates N]` | 雙輸出聯合改寫，已暫緩；目前回報 `rewrite_pair is not implemented` |

## 別名

別名可以是單一指令的簡寫，也可以代表一串指令。下表列出各流程的執行順序。

| 名稱 | 用途 | 等於 |
| --- | --- | --- |
| `b` | `balance` 的簡寫 | `balance`，選項相同 |
| `resyn2rs [-F 0..9] [--max-depth D]` | 標準流程，依 ABC 的順序跑 18 步，預設 `-F 0` | `b`、`resub -K 6`、`rewrite`、`resub -K 6 -N 2`、`refactor`、`resub -K 8`、`b`、`resub -K 8 -N 2`、`rewrite`、`resub -K 10`、`rewrite -z`、`resub -K 10 -N 2`、`b`、`resub -K 12`、`refactor -z`、`resub -K 12 -N 2`、`rewrite -z`、`b` |
| `resyn2rs --compact [-F 0..9] [--max-depth D]` | 精簡流程，跑 13 步，四次 `resub` 都用 `-N 2` | `b`、`resub -K 6 -N 2`、`rewrite`、`refactor`、`b`、`resub -K 8 -N 2`、`rewrite -z`、`resub -K 10 -N 2`、`b`、`refactor -z`、`resub -K 12 -N 2`、`rewrite -z`、`b` |
| `kick3 [--max-depth D]` | 具名流程，AND 最少：在 `resyn2rs -F 3` 之後做三輪「擾動再回收」，時間比 `resyn2rs` 長很多 | `resyn2rs -F 3`，接著兩輪 `rewrite -d --relax 4`；`resyn2rs -F 3`；`refactor -z -N 6`；`resub -z -K 6`；`resyn2rs -F 3`；`fraig`；`resyn2rs -F 3`；`rewrite -z`；`refactor -z`；`rewrite -z`；`resyn2rs -F 3`，最後一輪 `rewrite -d --relax 2`；`resyn2rs -F 3`；`refactor -z -N 6`；`resub -z -K 6`；`resyn2rs -F 3`；`fraig`；`resyn2rs -F 3`。完整步驟用 `kick3 -h` 查。 |
| `qualrs [--max-depth D]` | 具名流程，AND 和深度都比 `resyn2rs` 少 | `resyn2rs`；`fraig`；`rewrite -d --relax 1`；`resyn2rs`；`resyn2rs` |
| `depthrs [--max-depth D]` | 具名流程，深度最低，通常多花一些 AND | `resyn2rs`；`rewrite -d --rounds 0`；`resyn2rs` |
| `cleanrs [--max-depth D]` | 具名流程，幾乎不加時間地比 `resyn2rs` 再省一些 AND | `resyn2rs`；`refactor`；`rewrite -z`；`balance` |
| `polish [--max-depth D]` | 具名流程，給已經最佳化、深度已定的圖在同一深度內再省 AND；重複執行到 AND 不再減少 | `resyn2rs -F 2`；`resub -K 12 -N 2 -F 4`；`rewrite -z`；`refactor -z -N 12`；`resub -K 10 -N 2 -F 2 -z` |
| resyn2（腳本，不是指令） | ABC 的標準流程，也是這個專案比較品質和速度的基準 | `balance`；`rewrite`；`refactor`；`balance`；`rewrite`；`rewrite -z`；`balance`；`refactor -z`；`rewrite -z`；`balance`。比較時每一步都帶同一個 `--max-depth D`，D 通常取原始輸入的深度。 |

兩種 `resyn2rs` 都把明訂的 `-F` 套用到每個 [`resub`](Command-resub)。省略 `-F` 時，`--compact` 的第一次 `resub` 往扇出方向看兩層。若它比緊接的 `rewrite` 省下更多 AND，後三次就改看三層。平手或 `rewrite` 省得更多時，仍看兩層。

`resyn2rs` 的 `--max-depth D` 適用於每一步。省略時，每一步都以該步開始時的深度為上限。執行步驟或讀取統計資料失敗時，已完成的步驟會保留，錯誤訊息前的 `committed` 行會列出各步實際使用的選項。見[兩種流程的比較範例](Usage#比較標準與精簡流程)。

具名流程（`kick3`、`qualrs`、`depthrs`、`cleanrs`、`polish`）的 `--max-depth` 用於每一步；省略時每一步以它開始時的深度為上限（`resyn2rs` 步驟照它自己的規則逐步保層），`polish` 則以整條流程開始時的深度為每一步的上限，所以流程不會增加深度。任何一步失敗就停下，已完成的步驟保留，並在錯誤標記前各印一行 `committed <指令>`（失敗的步驟是 `resyn2rs` 時，接著列出它自己完成的 pass）。`-h` 列出展開後的步驟。

## 怎麼挑指令

| 想要 | 試這些 |
| --- | --- |
| 降低深度 | `balance`；要降更多時用 `rewrite -d`，它通常會多花一些 AND |
| 減少 AND | `rewrite`、`refactor`、`resub`；從原始輸入出發時第一輪效果最大。反覆迭代時在 `resyn2rs` 之間插入 `dcrefactor -z` |
| 跳出局部最佳 | `rewrite -z`、`refactor -z`：AND 不變，但改變結構，讓下一條指令找到新機會；`cover` 重組得更多，接 `resyn2rs; fraig; resyn2rs`，AND 較少才保留 |
| 合併功能重複的邏輯 | `fraig`，其他指令都做不到這件事 |
| 一條標準流程 | resyn2 腳本或 `resyn2rs`，見 [別名](#別名) |
| 更好的起點 | 具名流程：AND 最少用 `kick3`，AND 和深度一起降用 `qualrs`，深度最低用 `depthrs`，便宜地多省一點用 `cleanrs`；已最佳化的圖在同一深度內再省 AND 用 `polish` |

已經最佳化過的圖，再跑一次單一指令通常只再省很少的 AND；深度有餘裕時（先用 `rewrite -d` 降下來，或放寬 `--max-depth`），面積指令才有更多空間。

## 共通規則

- **回合與流程。** 一條指令可以執行單一 pass 或整條流程。`rewrite`、`fraig` 的 `--rounds N` 在同一條指令內重複最多 N 輪；`fraig` 預設做到某一輪沒有合併為止。`rewrite`、`refactor` 和 `resub` 在第一批提交後，還能對改動過的區域追加回合。原理見 [架構](Architecture#一個-pass-怎麼進行)。
- **深度上限。** 單獨執行最佳化指令時，省略 `--max-depth` 通常採用 `max(讀入時的深度, 目前深度)`。`resyn2rs` 與具名流程的逐步上限見[別名](#別名)，其他限制見[使用方式](Usage#深度上限---max-depth)。
- **增益。** 預設只接受減少 AND 的替換。`-z` 也接受零增益替換。
- **`-l` 在各指令的意思不同**，沿用 ABC 或 CULS-fast：`balance -l` 放寬共用配對的搜尋層數；`refactor -l` 允許根變深（仍受全圖上限約束）；`resub -l` 則**禁止**根變深。
- **失敗不改圖。** 指令失敗時不發布結果。多步的 `resyn2rs` 與具名流程例外：失敗前已提交的步驟保留，並以 `committed` 行列出。
- **執行環境。** 最佳化需要 CUDA。`fraig` 的 SAT 求解與 `rewire` 的 window 選取和重建使用 CPU。`aig -t` 只限制 SAT 的執行緒數。

各指令在實際圖上的效果與時間見 [效能量測與結果](Benchmarks)。
