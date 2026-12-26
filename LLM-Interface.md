# LLM 介面

## 原則

**`aig` 本身不呼叫任何 LLM。** 它提供一個對 LLM 友善的介面，讓外部的 LLM 代理一條一條下指令、看結果、決定下一步：

- **逐行協定：** 每條指令剛好回一行 `ok` 或 `error: <訊息>`。
- **單步與流程。** 可以逐步評估，也可以用一條指令執行多個 pass。
- **`stats` 的 `last_ms`：** 前一條指令的引擎時間。
- **差異檢查點：** 便宜到可以每一步都存。
- **MCP server 和 Python driver：** 把上述介面包成工具。

repo 可以說明 LLM 該怎麼用這個工具，例如本頁的建議指示。實際呼叫 LLM 的程式（啟動模型、送提示、管理預算和續跑）放在 repo 外。

## 為什麼需要 MCP

`aig` 是一般的 CLI，自己寫腳本或互動操作時用不到 MCP。`tools/explore/` 的 MCP server 是選用的一層，替 LLM 處理直接用 shell 時的三個問題：

- **狀態。** 每次呼叫都重開程序的話，GPU 上的圖和檢查點就沒了。server 讓同一個 `aig` 程序一直開著。
- **限制。** server 檢查深度上限，並計算時間、指令數和工具呼叫數。
- **最佳結果。** server 自動保存目前最好的圖和對應的指令序列。

## 為什麼要讓 LLM 組流程

可先用 `resyn2rs` 取得基準。它固定跑 13 步，預設依第一次 `resub` 和接續的 `rewrite` 各省下多少 AND，決定後三次 `resub` 的扇出搜尋層數。代理可依圖的特性搭配其他指令。

- 深窄圖適合先降深度，再用多出來的深度餘裕省 AND。
- 有大量功能重複的圖，`fraig` 很有效。
- 有些圖在 `resub -N 2` 上收益最大。

專案原本的目標，就是讓 LLM 在固定的時間預算內試出比 resyn2 更好的流程。代理可用檢查點建立分支，逐條量測指令的時間。

## 層次

| 層 | 在哪裡 | 做什麼 |
| --- | --- | --- |
| 引擎 | `aig` 互動模式 | 逐行協定、最佳化指令、`stats`、檢查點 |
| driver | `tools/explore/aigdriver.py` | 包一個 `aig` 程序：送指令、解析回應、逾時即終止、每條指令各拿一次 GPU 鎖、JSONL trace、記錄流程、`replay()` 重播成 `aig -f` 腳本 |
| MCP server | `tools/explore/mcp_server.py` | 不依賴 SDK 的 MCP stdio server，把 driver 包成工具，維護最佳狀態與預算 |
| 外部 runner | 工具之外 | 啟動 LLM、送提示、預算用完前請它繼續、最後驗證結果 |

## 協定重點

完整規則見 [使用方式](Usage#逐行協定)。對代理最重要的幾點：

- 讀到 `ok` 或 `error:` 開頭的行，就代表這條指令結束。
- 不要送空白行或 `#` 註解，因為它們沒有回應。
- 單一 pass 失敗時可以直接再試別的指令。`resyn2rs` 和具名流程會保留失敗前已完成的步驟，driver 逐步記錄這些指令。
- 每個改圖的指令後面接 `stats`，取得 AND、深度和這條指令的 `last_ms`。
- 一個 session 只用一個程序。GPU 快照、分析和檢查點都留在這個程序裡；重開程序要重新 `read`。

## MCP 工具

`mcp_server.py` 提供這些工具：

| 工具 | 參數 | 回應 |
| --- | --- | --- |
| `run` | `commands`：1–20 條會改圖的最佳化指令 | 依序執行，遇到第一個錯誤就停。每條回報 AND、深度相對前一狀態的變化和引擎時間，例如 `refactor -z -N 12 -> ands=612000 (-1234) depth=460 (+2) 45.1ms *best*`。最後附最佳狀態、剩餘預算（含已用百分比）和進度。預算用完時回 `STOP`。 |
| `status` | | 目前狀態、流程長度、最佳狀態、剩餘預算、進度，以及檢查點樹 |
| `checkpoint` | `name` | 存下目前的圖，回應檢查點樹和記憶體 |
| `restore` | `name` | 回到檢查點，不計引擎預算 |
| `discard` | `name` | 刪除檢查點 |
| `show_flow` | `which`：`current` 或 `best` | 產生目前（或最佳）狀態的指令序列 |
| `write` | `name` | 把目前的圖寫成 `NAME.aig` |

保留名稱：

- `input` 是原始輸入。
- `best` 是目前最佳狀態，由 server 自動更新。LLM 可以還原它，但不能覆寫或刪除。
- `_current` 是內部暫存。

`run` 沒寫 `--max-depth` 時，server 會補上這次實驗的深度上限；明確寫了但超過上限的指令會被拒絕，不送到引擎。檢查點名稱只能用英數字、`_`、`-`、`.`，不以 `-` 開頭，和引擎相同。

- 輸入圖符合深度目標時，一開始就存成 `best`，所以還沒改善前也能還原或匯出最佳狀態；不符合時，第一個符合的狀態才成為 `best`。
- 工具參數依 `inputSchema` 檢查（型別、必填、列舉、名稱格式、`run` 的 1–20 條）。參數錯誤、指令被拒絕或失敗時，回應帶 `isError: true`，仍附上已執行指令的逐條結果。
- `resyn2rs` 或具名流程中途失敗時，引擎以 `committed` 行列出的已完成步驟逐條記入流程，回應註明圖已改變。失敗的指令若改了圖卻沒有列出 `committed` 行，流程就無法重播，driver 當成引擎崩潰處理。
- `write` 不能使用最佳狀態匯出檔的名稱 `best_state`。
- 格式錯誤的 JSON-RPC 訊息（例如不是物件）得到該請求的錯誤回應，session 繼續。

server 另外寫出幾個檔案：

- `trace.jsonl`：每條指令的結果、AND、深度、引擎時間、鎖等待和檢查點記憶體。
- `best.json`：最佳流程。
- `progress.json`：預算用量。

外部 runner 可以透過設定中的 unix socket，要求 server 在 LLM 結束前把最佳狀態寫成 AIGER。

## 檢查點流程

1. 讀入後先 `checkpoint input`（MCP server 會自動做）。
2. 每找到一個值得分支的狀態就存一個檢查點，例如 `after_r2`。
3. 從同一個檢查點試不同的指令序列，用 `stats` 比較。
4. 不好就 `restore`，好的狀態留下來。
5. 不用的檢查點 `discard`，釋放顯存。

檢查點多數只存差異，不划算時存完整複本。`resub`、`refactor`、`fraig` 之後的紀錄很小，`balance`、`rewrite -z` 之後則接近完整複本。`checkpoints` 會列出各自佔多少。

## 目標

預設目標是**在深度上限 T 之內，AND 數最少**；AND 相同時取深度較淺者。

- **深度是一級指標。** 超過 T 的狀態不算數，不論 AND 多少。
- T 通常取 resyn2 跑出的深度，這樣結果可以直接和 resyn2 比。
- 每個 pass 的 `--max-depth` 可以比 T 寬（例如原始輸入的深度），讓中途的狀態暫時變深，最後再壓回 T 以內。
- 另一個可選的目標是 AND × 深度（`adp`），同樣受 T 約束。

## 給 LLM 代理的建議指示

下面是可直接放進系統提示的英文版本，內容與目前 `main` 的指令一致。完整版本（含起始提示和續跑訊息）見 `tools/explore/LLM_GUIDE.md`：

```text
You are optimizing an And-Inverter Graph with a GPU logic-synthesis engine, through tools.
Each `run` call executes engine commands on the current graph and reports
ands/depth/time. Every command accepts --max-depth N (default: the run's cap); a pass never
exceeds it.
- balance [-l]: rebuild AND trees for depth.
- rewrite [-z] [--rounds N]: 4-input cut rewriting with a precomputed library; -z accepts
  zero-gain moves (perturbs structure for later passes).
- rewrite -d [-K 4..6] [-C 2..16] [--relax L] [--rounds N]: depth-oriented SOP balancing (like ABC &if -g); lowers depth, usually costs ANDs. -K 5 or 6 uses wider cuts (often shallower, slower); -C, only with -K 5 or 6, is the number of cuts kept per node.
- cover: rebuild the whole graph from a 4-input cut cover with the fewest cuts (within the
  depth limit); grows the graph on its own, a kick: follow with resyn2rs; fraig; resyn2rs and
  keep it only if ANDs drop.
- refactor [-z] [-N 2..12]: cone collapse + ISOP factoring (default 10 leaves).
- dcrefactor [-z] [-N 2..12] [-S 6..16]: refactor that treats leaf-value combinations the graph never produces as don't-cares (proven by exhaustively simulating a window of S leaves, cut leaves included; a cut with S or more leaves is factored exactly). Try alternating it with resyn2rs.
- resub [-K 4..12] [-N 0..2] [-F 0..9] [-z]: Boolean resubstitution with up to N new ANDs;
  -F adds observability don't-cares.
- rewire [-K 6..16] [-N 3..2048] [-I I] [-M M] [-C 1..64] [-S S] [-T SEC]: adds redundant fanins inside windows, then removes the ones no longer needed; fewer ANDs, no node gets deeper. -I is the number of rounds (default 10). The first round gains the most and the full command is much slower than one resub, so try -I 1 first. -T starts no new round after SEC seconds.
- fraig [-K K] [-N N] [-W W] [-C N] [--rounds N]: merge proven functionally equivalent nodes.
- resyn2rs [-F 0..9] runs 13 passes, including four resub -N 2 passes. The first uses two
  fanout levels. If it removes more ANDs than the following rewrite, the last three use
  three levels. Otherwise they keep two. Explicit -F fixes the level count for all four
  passes. Use -F 0 to disable observability don't-cares.
- Each named flow runs as one command. Every resyn2rs without -F adapts to its current input.
  kick3 begins with resyn2rs -F 3 and runs three rounds of depth restructuring and area recovery.
  qualrs runs resyn2rs, fraig, rewrite -d --relax 1 and two more resyn2rs.
  depthrs runs resyn2rs, rewrite -d --rounds 0 and resyn2rs.
  cleanrs runs resyn2rs, refactor, rewrite -z and balance.
  polish runs resyn2rs -F 2, resub -K 12 -N 2 -F 4, rewrite -z, refactor -z -N 12 and
  resub -K 10 -N 2 -F 2 -z. Repeat while ANDs fall.
Use reported engine times to estimate the cost of each flow.
Lowering depth below the limit early can open room for area moves later,
because passes may use slack up to --max-depth (refactor and dcrefactor only with -l). --max-depth above the limit is rejected.
Objective: fewest ANDs with depth <= T; ties go to lower depth. States deeper than T do not count.
Use checkpoint/restore to branch: try an idea, compare, go back. Batch several commands per
`run` call. Keep going until the budget says STOP.
```

實驗中有效的做法：

- 先跑一次 resyn2 當基準，記下 AND、深度和時間。
- 試「降深度再省面積」：`rewrite -d` 把深度壓到 T 以下，再用多出來的餘裕跑 `rewrite -z`、`refactor -z`、`resub -N 2`。
- `fraig` 在功能重複多的圖上收益大，可以在流程中後段插入。
- 一個長 session 比多個短 session 取最佳更好。LLM 提早說「完成」時，只要預算還有就請它繼續。

## 這個工具不做的事

- 不呼叫 LLM，不決定流程。流程由外部的人、腳本或 LLM 決定。
- 不保證 GPU pass 可重現。同一流程重播，可能差幾個 AND 或一兩層深度，甚至超過偏緊的 `--max-depth` 而失敗。所以要保存探索時的**實際狀態**（例如 `best` 檢查點寫出的 AIGER），不能只存流程再重播。
- 不自己驗證等價。正確性由構造保證；交付前仍應用 ABC `&cec` 驗證，見 [效能量測與結果](Benchmarks#驗證等價)。
- 不管預算。時間、指令數、費用上限由 runner 負責；引擎只回報 `last_ms`。
- 不處理循序電路或其他表示（LUT、BDD）。

## 外部 runner

外部的 runner 會跑 resyn2 基準，啟動無頭 LLM，只給它上述 MCP 工具，不帶其他設定。它在預算用完前會請 LLM 繼續，最後取「保存的最佳狀態」和「流程重播」中較好的一個，用 `&cec` 驗證。runner 不在 repo 裡，可以接不同的模型供應商；它和 repo 的介面（MCP 設定欄位、`progress.json`、控制 socket、建議提示）寫在 `tools/explore/LLM_GUIDE.md` 和 `tools/explore/README.md`。
