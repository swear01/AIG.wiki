# 指令參考

所有指令都在 `main` 的執行檔上核對過。各指令的完整說明可用 `<指令> -h` 取得，輸出格式見 [使用方式](Usage)。

## 總表

| 指令 | 旗標 | 做什麼 | 後端 |
| --- | --- | --- | --- |
| [`read`](Command-IO) | `<input.aig>` | 讀入組合 AIGER（`.aig` 或 `.aag`），清除所有檢查點 | 兩者 |
| [`write`](Command-IO) | `<output.aig>` | 把目前的圖寫成 binary AIGER | 兩者 |
| [`stats`](Command-IO) | | 印出 AND 數、深度、PI／PO 數和前一條指令的時間 | 兩者 |
| [`run`](Command-IO) | | 執行排隊的工作；目前沒有佇列，直接回 `ok` | 兩者 |
| [`balance`、`b`](Command-balance) | `[-l] [--max-depth D]` | 重新平衡 AND 樹，以縮短深度為主 | 兩者 |
| [`rewrite`](Command-rewrite) | `[-z] [--rounds N] [--max-depth D]` | 用 4 輸入 cut 和預先算好的子圖庫做局部改寫 | 兩者 |
| [`rewrite -d`](Command-rewrite#rewrite--d降低深度) | `[--relax L] [--rounds N] [-v] [--max-depth D]` | 以 4 輸入 cut 的平衡積之和降低深度 | 只有 GPU |
| [`refactor`](Command-refactor) | `[-N 2..12] [-z] [-l] [--max-depth D]` | 把較大的 cut 摺成真值表，再做 ISOP 因式分解 | 兩者 |
| [`resub`](Command-resub) | `[-K 4..12] [-N 0..2] [-F 0..9] [-z] [-l] [--max-depth D]` | 布林 resubstitution：用圖上已有的訊號重新表示一個節點 | 兩者 |
| [`fraig`](Command-fraig) | `[-K] [-N] [-W] [-C] [--rounds N] [-v] [--max-depth D]` | 合併經證明功能相同（或互補、恆為常數）的節點 | 只有 GPU（SAT 在 CPU） |
| [`resyn2rs`](Command-resyn2rs) | `[-F F] [--max-depth D]` | 一條指令跑完 ABC `resyn2rs` 的 18 個 pass | 兩者 |
| [`checkpoint`](Command-Checkpoints) | `<name>` | 以名稱記住目前的圖 | 兩者 |
| [`restore`](Command-Checkpoints) | `<name>` | 回到某個檢查點 | 兩者 |
| [`discard`](Command-Checkpoints) | `<name>` | 刪除檢查點 | 兩者 |
| [`checkpoints`](Command-Checkpoints) | | 列出檢查點和各自佔用的記憶體 | 兩者 |
| `rewrite_pair` | `[--max-depth D] [--max-candidates N]` | 第二階段的雙輸出聯合改寫，已暫緩。目前回報 `rewrite_pair is not implemented`。 | — |

## 共通規則

- **一條指令一個 pass。** 每條改寫指令讀目前的圖，選出一批互不衝突的替換，一次提交。`rewrite`、`fraig`、`rewrite -d` 的 `--rounds N` 在同一條指令內重複 N 輪。CUDA 的正增益 `rewrite` 和 `refactor` 在首批提交後，會對改動過的區域追加回合，直到某一回合不再減少 AND。
- **深度上限。** 每個 pass 都受 `--max-depth` 約束，省略時是 `max(讀入時的深度, 目前深度)`，見 [使用方式](Usage#深度上限---max-depth)。
- **增益。** 預設只接受減少 AND 的替換。`-z` 也接受零增益替換：它不減少 AND，而是改變結構，讓下一個 pass 找到新的機會。
- **`-l` 在各指令的意思不同**，沿用 ABC 或 CULS-fast 的方向：`balance -l` 放寬共用配對的搜尋層數，`refactor -l` 允許根變深（仍受全圖上限約束），`resub -l` 則**禁止**根變深。
- **失敗不改圖。** 指令失敗時不發布結果，目前的圖維持上一次成功提交的版本。

## 典型效果與成本

下表是在 resyn2 的結果上**再跑一次**該指令的效果（RTX 4090，main `f16e69a`，`--max-depth` 取輸入深度）。在已經最佳化過的圖上，單一指令通常只再省 0.01%–0.5% 的 AND；從原始輸入出發時，第一個 `rewrite` 或 `refactor` 就能省下 10%–50%。各頁面列出逐圖的數字。

| 指令 | ΔAND（8 張圖中位數） | Δ深度（範圍） | twenty（15M AND） | 6s163（0.69M） | b19（0.13M） |
| --- | --- | --- | --- | --- | --- |
| `balance` | ≈ 0 | 0 | 61 ms | 7.5 ms | 2.6 ms |
| `rewrite` | −0.05% | −2 到 +1 | 270 ms | 25 ms | 7.8 ms |
| `rewrite -z` | −0.06% | −5 到 +100（在上限內變深） | 310 ms | 25 ms | 6.4 ms |
| `rewrite -d` | +0.11%（b19 +3.2%） | **−16 到 −193** | 153 ms | 85 ms | 25 ms |
| `refactor` | −0.04% | 0 | 210 ms | 30 ms | 12 ms |
| `refactor -z` | −0.04% | −2 到 0 | 273 ms | 18 ms | 5.9 ms |
| `resub` | −0.07%（b19 −2%） | 0 到 +3 | 212 ms | 22 ms | 5.9 ms |
| `resub -K 12 -N 2` | −0.09%（b19 −2.3%） | 0 到 +3 | 1,450 ms | 64 ms | 36 ms |
| `fraig` | −0.18%（6s163 −2.1%） | 0 到 −17 | 744 ms | 365 ms | 103 ms |
| `resyn2rs` | −0.43%（b19 −4.3%） | −4 到 +4 | 5,183 ms | 407 ms | 165 ms |

量測方法：每張圖先跑一次 resyn2（10 步），存成檢查點，再對每個指令 `restore` 後各跑兩次，取第二次的 `last_ms`。原始紀錄見 [效能與結果](Benchmarks#單一指令的效果)。

## 從 `-h` 產生的說明

[指令說明（自動產生）](Command-Help) 收錄每個指令 `-h` 的原文，由 repo 的 `tools/wiki/command-help.sh` 產生。旗標有變動時重新產生這一頁。
