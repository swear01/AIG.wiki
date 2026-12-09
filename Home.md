# AIG Improve on GPU

`aig` 是一個組合 AIG（And-Inverter Graph）→ AIG 的邏輯最佳化工具，以 C++23 和 CUDA 寫成。它讀入 AIGER，執行 `balance`、`rewrite`、`refactor`、`resub`、`fraig` 等單輪最佳化指令，輸出功能等價的 AIGER，並保留 PI／PO 的順序與對應。

設計重點：

- **GPU 常駐。** `--backend gpu` 下，圖在整個 session 內留在顯示卡上。分析、候選評估、衝突選擇和提交都在裝置上完成。唯一的例外是 `fraig` 的 SAT 階段，它在 CPU 上多執行緒執行。
- **單輪指令。** 每條指令只跑一輪（或 `--rounds` 指定的輪數）。要跑什麼流程、跑多久，由外部決定。
- **深度是一級指標。** 每個 pass 都受全圖深度上限 `--max-depth` 約束，不會超過它。
- **給 LLM 用的介面，本身不呼叫 LLM。** 互動模式的逐行協定、`stats` 的 `last_ms` 和裝置上的差異檢查點，讓 LLM 可以一條條下指令、比較結果、退回去再試。詳見 [LLM 介面](LLM-Interface)。

## 目前狀態（2026-12）

- 可用的指令：`read`、`write`、`stats`、`balance`、`rewrite`（含 `-z`、`-d`）、`refactor`、`resub`（含 `-F` don't-care）、`fraig`、`resyn2rs`，以及 `checkpoint`／`restore`／`discard`／`checkpoints`。
- 品質：resyn2 流程在公開大圖上的 AND 數大致與 ABC 持平，深度多半更淺；只有 b19 的 AND 仍比 ABC 多（+0.9%）。速度在量測圖上比單執行緒 ABC 快數十到數百倍。數字見 [效能與結果](Benchmarks)。
- 研究問題：在 ABC 的品質下，對 1,000 AND 以上的圖達到單執行緒 ABC 的 10 倍以上，並快於 CULS-fast。下一步是讓 LLM 自行組合單輪指令，找出比固定 resyn2 腳本更好的流程。
- 尚未提供：`rewrite_pair`（多輸出聯合改寫）已暫緩，目前回報 `rewrite_pair is not implemented`；也還不支援 AIG 和其他表示（LUT、BDD）之間的轉換。

## 快速開始

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DAIG_ENABLE_CUDA=ON
cmake --build build
cat > flow.aigs <<'EOF'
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
EOF
build/aig --backend gpu -f flow.aigs
```

每條指令結束時印一行 `ok`；`stats` 會先印一行 `ands=… depth=… pis=… pos=… last_ms=…`。建置需求見 [建置與安裝](Build-and-Install)。

## 頁面

| 頁面 | 內容 |
| --- | --- |
| [建置與安裝](Build-and-Install) | 需求、CUDA 建置、CTest |
| [使用方式](Usage) | 批次與互動模式、`--backend`、`-t`、逐行協定、`--max-depth` |
| [指令參考](Command-Reference) | 各指令的旗標、作用、對 AND 與深度的影響、成本、後端 |
| [LLM 介面](LLM-Interface) | 協定、MCP 工具、檢查點流程、目標、給 LLM 的建議指示 |
| [架構](Architecture) | GPU 流程、常駐快照與提交、差異檢查點、fraig 的證明鏈 |
| [效能與結果](Benchmarks) | 量測圖集、與 ABC 對照的 AND、深度與時間、等價驗證 |
| [開發](Development) | 測試、驗證規則、PR 與 review 流程、設計規則、wiki 維護 |
| [決策紀錄](Decision-Log) | 主要設計決策的日期與理由 |

權威規格是 repo 的 [docs/architecture.md](https://github.com/swear01/AIG/blob/main/docs/architecture.md)。wiki 若和它或 `main` 上的程式不一致，以規格和程式為準，並請修正 wiki。
