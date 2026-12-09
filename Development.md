# 開發

## 測試

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DAIG_ENABLE_CUDA=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

| 類別 | 測試 | 內容 |
| --- | --- | --- |
| 核心 | `aig.core`、`aig.aiger`、`aig.aiger_fixtures`、`aig.canon` | SoA 圖、AIGER 讀寫、規範順序與冪等 |
| 子圖庫 | `rwr_lib_test` | 65,536 個真值表的 NPN 類別、排列、相位與 ABC 一致 |
| CPU pass | `test_analysis`、`test_cuts`、`test_select`、`test_commit`、`test_rewrite`、`test_resub`、`refactor_test`、`eval.candidate` | 分析、cut、選擇、提交、各 pass |
| CLI | `command_loop_test`、`aig_binary_test`、`graph_engine_test` | 逐行協定、執行檔、引擎 |
| CEC | `cec_wrapper`、`cec_self_test`、`graph_engine_cec_test` | 用 ABC 驗證輸出等價，也測 CEC 包裝本身 |
| GPU | `test_gpu_*`、`gpu_followup_b19`、`gpu_checkpoint_b19` | 各 GPU pass、選擇、深圖、追加回合、檢查點 |
| 工具 | `explore_driver_test` | driver 與 MCP server，用假的 `aig`，不需要 LLM 或 GPU |

每個測試是一支小型 C++ 執行檔，失敗時回傳非零值。新演算法先加一個最小重現 fixture，再以短迭代合入。

CI 只跑 CPU 建置（GCC 16.2，`-DAIG_WERROR=ON`，不跑 CEC）。改到 GPU 程式時，要在有 GPU 的機器上自己跑 CUDA 建置與 `test_gpu_*`，並對改到的路徑跑 `compute-sanitizer`（memcheck、racecheck，必要時 initcheck）。

## 驗證規則

**等價只認 CEC。** AND 數、深度、測試通過都不能代替等價檢查。

- 測試用 ABC 的 `cec -n a.aig b.aig`，依位置配對 PI／PO，因為 `aig` 輸出的 AIGER 不含 symbol。
- 大圖用 `abc -q "&r original.aig; &cec optimized.aig"`。`cec -n` 在 0.5M AND 以上可能要幾十分鐘以上，`&cec` 通常幾秒到幾十秒（15M AND 的圖約 34 分鐘）。
- **只有某一整行以 `Networks are equivalent` 開頭才算通過。**
  - ABC 在讀檔失敗、不等價時，結束碼都是 0。
  - ABC 的指令回顯和讀檔錯誤也可能含這個字串，例如檔名就叫 `Networks are equivalent.aig`。
  - 逾時、未判定、找不到 ABC，都算失敗，不算略過。
- 每份輸出另外要滿足：無環、每個 pass 都不超過 `--max-depth`、規範化冪等（`canon(canon(G)) == canon(G)`）。
- 不要求 CPU 單核、多核和 GPU 的輸出逐位元相同，也不要求 GPU 的結果可重現。

## 量測規則

- 品質與速度一律在公開大圖集上判斷，圖集與 D 值見 [效能與結果](Benchmarks)。
- 方法：暖跑。同一程序第二次 `read` 之後跑整條鏈，計指令時間。冷跑另記。每個 pass 都明確傳入同一個 `--max-depth D`。
- 每次比較都要報 **AND、深度、時間和顯存峰值**；不能只報其中一項。
- GPU 是共用的。每個 GPU 工作都包成 `flock <共用鎖檔> timeout <秒> …`，避免實驗版卡住時一直佔著鎖。
- 新舊版本逐圖交錯量測，至少 3 輪，取中位數。任一張圖慢超過 3% 要重跑確認；確認變慢就要解釋或修正。
- 量完刪除大型暫存：實驗 binary、nsys／ncu trace、完整 sanitizer 日誌、中間 AIG。只留報告、小型紀錄和重現腳本。

## 設計規則

這些規則來自過去的決策，理由見 [決策紀錄](Decision-Log)。

- **不設依大小或形狀的門檻。** 不加只在某個 AND 數、深度或寬度以上才啟用的最佳化，也不用門檻掩蓋某張圖的退步。改成對所有圖都有效的統一演算法。只換配置策略、不改結果的記憶體門檻可以接受，但要寫明。
- **不做預設關閉的選項。** 實際只跑一條流程，沒人會打開的選項只是多出來的程式碼。功能要嘛在所有圖上夠快夠好、預設開啟，要嘛繼續改進。
- **GPU 後端全部在 GPU 上。** `--backend gpu` 下不得因為圖大小、參數範圍或形狀改走 CPU，也不得在 GPU 記憶體不足時退回 CPU。唯一的例外是 `fraig` 的 SAT 階段，它必須充分平行化。`--backend cpu` 是獨立的參考實作，不受這條限制。
- **深度是一級指標。** 每個 pass 守住 `--max-depth`。報告一律附深度。
- **引擎不含 LLM。** LLM 相關的程式只能是介面（driver、MCP server）或說明，呼叫 LLM 的 harness 放在 repo 外。
- **單輪指令。** 引擎每條指令只做一個 pass（或明確的 `--rounds`）。流程與時間預算由外部決定。

## PR 與 review 流程

1. 從 `main` 開分支，每個 task 用獨立的 worktree。
2. 先在本機跑相關測試；改到 GPU 就跑 CUDA 建置、GPU 測試和 sanitizer；改到結果就照上面的規則量測。
3. 開 ready（非 draft）PR，說明改了什麼、量測數字（AND、深度、時間、顯存）和驗證結果。
4. 每次 push 之後，在最新的 head 上觸發 bot review：
   - repo 擁有者留言 `@claude review`（或加上 `claude-review` 標籤），會觸發 `.github/workflows/claude.yml`；
   - 不可用時改用 `/gemini review`。
5. 修正可行的意見，直到最新的 head 通過 review，才由維護者合併。
6. 改到 CLI、行為或結果的 PR，要同時更新 wiki（見下節）。

## Wiki 維護

wiki 描述「工具現在是什麼、怎麼用」，必須跟著 `main` 走。規則寫在 repo 的 `AGENTS.md`：

| 改了什麼 | 要更新的頁面 |
| --- | --- |
| 指令、旗標、預設值、輸出格式 | [指令參考](Command-Reference) 與該指令的頁面；重新產生 [指令說明（自動產生）](Command-Help) |
| 協定、`stats`、檢查點、driver 或 MCP 工具 | [使用方式](Usage)、[LLM 介面](LLM-Interface)、[檢查點指令](Command-Checkpoints) |
| 品質或速度（AND、深度、時間、顯存） | [效能與結果](Benchmarks)，以及受影響的指令頁 |
| 建置需求、CMake 選項、測試 | [建置與安裝](Build-and-Install)、本頁 |
| 重大設計決策 | [決策紀錄](Decision-Log) |

指令說明頁可以自動產生：

```sh
tools/wiki/command-help.sh build/aig > Command-Help.md
```

wiki 是獨立的 git repo（`https://github.com/swear01/AIG.wiki.git`），可以直接 clone、修改、push。wiki 是公開的，不要寫入個人資訊、帳號、金鑰、機器名稱或本機路徑。
