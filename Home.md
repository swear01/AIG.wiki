# AIG Improve on GPU

`aig` 是一個在 GPU 上執行的組合邏輯最佳化工具。它讀入一張 AIG（And-Inverter Graph，用 AIGER 格式存檔），執行 `balance`、`rewrite`、`refactor`、`resub`、`fraig` 等最佳化指令，再寫出功能等價、AND 更少或深度更淺的 AIG。PI／PO 的順序與對應保持不變。

沒有 GPU、而且電路最多 20 個輸入時，用另一個獨立的程式 [`aig-search`](CPU-Search)。以下講的是 `aig`。

幾個基本想法：

- **`aig` 需要 CUDA。** 圖與檢查點常駐 GPU。`fraig` 的 SAT 求解，以及 `rewire` 的 window 選取與重建使用 CPU。
- **依目標選流程。** 先跑 `resyn2rs` 取得基準，再用檢查點[比較降低深度和減少 AND 的兩條路線](Usage#用同一個起點比較兩條流程)。可單獨執行一個 pass，也能使用多輪指令與具名流程。
- **深度和 AND 數一樣重要。** 每條指令都受全圖深度上限 `--max-depth` 約束，結果不會比上限深。
- **方便程式驅動。** 互動模式的逐行協定、`stats` 回報的指令時間、便宜的檢查點，讓外部程式（包括 LLM）可以一條條試指令、比較、退回。工具本身不呼叫 LLM。

## 快速開始

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
cat > flow.aigs <<'END'
read in.aig
resyn2rs
stats
write out.aig
END
build/aig -f flow.aigs
```

`resyn2rs` 依序執行 13 個 pass，每一步都不增加深度。每條指令結束時印一行 `ok`；`stats` 會先印一行 `ands=… depth=… pis=… pos=… last_ms=…`。

接下來可以[從同一個起點比較兩條流程](Usage#用同一個起點比較兩條流程)，或看[怎麼挑指令](Command-Reference#怎麼挑指令)。

## 文件導覽

wiki 分成五部分，左側欄有完整目錄。

| 部分 | 內容 | 頁面 |
| --- | --- | --- |
| 開始使用 | 建置、第一次執行 | [建置與安裝](Build-and-Install) |
| 使用指南 | 指令列、腳本、逐行協定、深度上限、讓程式或 LLM 驅動 | [使用方式](Usage)、[LLM 介面](LLM-Interface)、[小型電路的 CPU 搜尋](CPU-Search) |
| 指令參考 | 每個指令做什麼、選項、對 AND 和深度的影響 | [指令總覽](Command-Reference) 與各指令頁 |
| 內部設計 | 不讀程式碼也能懂的實作說明 | [架構](Architecture)、[各 pass 的做法](Architecture-Passes) |
| 效能 | 量測方法、等價驗證、目前與 ABC、CULS-fast 的對照 | [效能量測與結果](Benchmarks) |

精確的規格在 repo 的 [docs/architecture.md](https://github.com/swear01/AIG/blob/main/docs/architecture.md)。wiki 若和規格或 `main` 上的程式不一致，以規格和程式為準。
