# AIG Improve on GPU

`aig` 是一個在 GPU 上執行的組合邏輯最佳化工具。它讀入一張 AIG（And-Inverter Graph，用 AIGER 格式存檔），執行 `balance`、`rewrite`、`refactor`、`resub`、`fraig` 等最佳化指令，再寫出功能等價、AND 更少或深度更淺的 AIG。PI／PO 的順序與對應保持不變。

幾個基本想法：

- **圖一直留在 GPU 上。** 從 `read` 到 `write`，分析、產生候選、選擇和提交都在顯示卡上完成。唯一的例外是 `fraig` 的 SAT 階段，它在 CPU 上多執行緒執行。
- **一條指令做一件事。** 每條最佳化指令只跑一輪。要跑哪些指令、跑多久，由使用者、腳本或外部的 LLM 決定。
- **深度和 AND 數一樣重要。** 每條指令都受全圖深度上限 `--max-depth` 約束，結果不會比上限深。
- **方便程式驅動。** 互動模式的逐行協定、`stats` 回報的指令時間、便宜的檢查點，讓外部程式（包括 LLM）可以一條條試指令、比較、退回。工具本身不呼叫 LLM。

## 快速開始

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
cat > flow.aigs <<'END'
read in.aig
balance
rewrite
refactor
balance
rewrite
rewrite -z
balance
refactor -z
rewrite -z
balance
stats
write out.aig
END
build/aig -f flow.aigs
```

這個腳本就是 ABC 的 resyn2 流程。每條指令結束時印一行 `ok`；`stats` 會先印一行 `ands=… depth=… pis=… pos=… last_ms=…`。

## 文件導覽

wiki 分成五部分，左側欄有完整目錄。

| 部分 | 內容 | 頁面 |
| --- | --- | --- |
| 開始使用 | 建置、第一次執行 | [建置與安裝](Build-and-Install) |
| 使用指南 | 指令列、腳本、逐行協定、深度上限、讓程式或 LLM 驅動 | [使用方式](Usage)、[LLM 介面](LLM-Interface) |
| 指令參考 | 每個指令做什麼、選項、對 AND 和深度的影響 | [指令總覽](Command-Reference) 與各指令頁 |
| 內部設計 | 不讀程式碼也能懂的實作說明 | [架構](Architecture)、[各 pass 的做法](Architecture-Passes) |
| 效能 | 量測方法、等價驗證、目前與 ABC、CULS-fast 的對照 | [效能量測與結果](Benchmarks) |

精確的規格在 repo 的 [docs/architecture.md](https://github.com/swear01/AIG/blob/main/docs/architecture.md)。wiki 若和規格或 `main` 上的程式不一致，以規格和程式為準。
