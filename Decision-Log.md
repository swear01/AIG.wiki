# 決策紀錄

主要設計決策，依日期排列。PR 連結到 `swear01/AIG`。新的重大決策請加在最後。

| 日期 | 決策 | 理由 | 出處 |
| --- | --- | --- | --- |
| 2026-11-30 | 首版只做組合 AIG → AIG，讀寫 AIGER，保留 PI／PO 順序。AIG 和其他表示的轉換留到下一階段。 | 先把一套改寫語意做到能和 ABC、CULS-fast 對照。 | [#7](https://github.com/swear01/AIG/pull/7) |
| 2026-11-30 | 只支援 Linux；C++23、GCC 16.2、`nvcc`；CLI 用 CLI11。引擎、測試、benchmark 都用 C++，不引入 Python 執行期依賴。 | 一套工具鏈，CPU 與 GPU 共用同一份 host 程式碼。 | [#1](https://github.com/swear01/AIG/pull/1)、[#6](https://github.com/swear01/AIG/pull/6)、[#10](https://github.com/swear01/AIG/pull/10) |
| 2026-11-30 | 一個 `aig` 執行檔，批次與互動模式共用指令表；每條指令回一行 `ok`／`error:`。 | 讓 AI 能用管線維持同一個程序，逐條下指令。 | [#9](https://github.com/swear01/AIG/pull/9)、[#20](https://github.com/swear01/AIG/pull/20) |
| 2026-12-02 | 不要求 CPU 單核、多核、GPU 的輸出逐位元相同，只要求等價、無環、守住深度上限。 | 決定性限制會犧牲速度和品質，例如某條重用規則讓 int2float 的候選從 55 降到 34。 | [#34](https://github.com/swear01/AIG/pull/34) |
| 2026-12-02 | 第二階段 `rewrite_pair`（雙輸出聯合改寫）暫緩；改加 `rewrite -z`。 | 原型量測顯示，在 ABC resyn2 之後，聯合改寫只再省 58 個 AND（約 0.01%），`-z` 的收益約是它的 3 倍。 | [#32](https://github.com/swear01/AIG/pull/32) |
| 2026-12-02 | `--max-depth` 是全圖深度上限，只對該條指令有效；超限時只丟掉造成超限的替換。 | 讓每個 pass 都能在同一個 D 下和 ABC 對照，又不浪費合法的替換。 | [#33](https://github.com/swear01/AIG/pull/33)、[#41](https://github.com/swear01/AIG/pull/41) |
| 2026-12-03 | 研究問題定案：整條 resyn2 達到 ABC 品質；1,000 AND 以上的圖要比單執行緒 ABC 快 10 倍以上，更小的圖不慢於 ABC；並快於 CULS-fast。`resyn2rs` 只作參考。 | CULS-fast 已能在大圖上比 ABC 快很多，只比 ABC 快不夠新；次毫秒級的小圖談 10 倍沒有意義。 | [#49](https://github.com/swear01/AIG/pull/49)、[#59](https://github.com/swear01/AIG/pull/59) |
| 2026-12-03 | 結束 `rewrite` 的細部調校，轉做 `balance`、`refactor`、`resub`。 | 剩下的差距是小圖的固定成本，收益低。 | [#50](https://github.com/swear01/AIG/pull/50)–[#56](https://github.com/swear01/AIG/pull/56) |
| 2026-12-04 | 速度改在公開的大型 AIG 上判斷（IWLS 2005、ITC99、HWMCC、EPFL MtM），不用自行複製放大的圖。 | 1k–5k AND 的圖上 ABC 的時間被雜訊主導；真實大設計才是可信的證據。 | [效能與結果](Benchmarks) |
| 2026-12-07 | 深度是一級指標，每次比較都要報深度。GPU `rewrite` 對所有圖使用合併的 ABC＋CULS 子圖庫和重用限制。 | GPU resyn2 曾比 CULS-fast 深 20–30 層；改用合併子圖庫後，大圖深度從 88–100 降到 66–74。 | [#87](https://github.com/swear01/AIG/pull/87)、[#88](https://github.com/swear01/AIG/pull/88) |
| 2026-12-07 | 不設依圖大小或形狀的門檻，移除既有的整圖分派條件，改用統一演算法。 | 一個沒量過的 8M AND 門檻讓 10 張量測圖中的 7 張拿不到深度改善（oski 1,204 層對 CULS 714 層）；逐圖調參不是方法。 | [#89](https://github.com/swear01/AIG/pull/89)、[#102](https://github.com/swear01/AIG/pull/102) |
| 2026-12-07 | `--backend gpu` 全部在 GPU 上：移除小圖走 CPU、GPU 記憶體不足時退回 CPU、深窄圖在主機分析與提交這三條路線。 | 一條沒人注意的 CPU 路線曾讓大圖的 resyn2rs 比 resyn2 慢 20 倍。 | [#93](https://github.com/swear01/AIG/pull/93)、[#96](https://github.com/swear01/AIG/pull/96)、[#99](https://github.com/swear01/AIG/pull/99) |
| 2026-12-07 | 衝突選擇做到某一波沒有新的勝出者為止，結果等於依排名逐一貪婪挑選。 | 固定波數會漏掉被落選者擋住的候選。 | [#98](https://github.com/swear01/AIG/pull/98) |
| 2026-12-08 | CUDA 的正增益 `rewrite`、`refactor` 首批提交後，對改動過的區域追加回合，直到不再減少 AND。 | 補回「整批讀同一快照」相對 ABC 逐節點更新所失去的機會，且只處理改過的地方。 | [#105](https://github.com/swear01/AIG/pull/105) |
| 2026-12-08 | 加入 GPU `fraig`：每筆合併都要先證明。 | 其他 pass 都不會合併結構不同但功能相同的節點。 | [#108](https://github.com/swear01/AIG/pull/108) |
| 2026-12-09 | `fraig` 可以把 GPU 證明不了的少數候選對交給 CPU 多執行緒 SAT；這是 GPU 後端唯一的 CPU 階段。SAT 預設開啟，必須充分平行化。 | 前提是夠快。只跑一條流程，預設關閉的選項沒有價值。 | [#113](https://github.com/swear01/AIG/pull/113)、[#117](https://github.com/swear01/AIG/pull/117) |
| 2026-12-09 | 加入 `resub -F`（observability don't-care），並加上專屬的衝突規則。 | 少了這條規則，b19 上的 `-K 12 -N 0 -F 3` 會輸出不等價的圖。 | [#109](https://github.com/swear01/AIG/pull/109) |
| 2026-12-09 | 加入降深度的 SOP balancing，命名為 `rewrite -d`（原名 `sopbalance`），不放進任何預設流程。 | 提供 LLM 一個「先降深度再省面積」的積木；去掉被支配的 cut 後，6s163 的深度和 ABC 相同（364 → 350）。 | [#110](https://github.com/swear01/AIG/pull/110)、[#111](https://github.com/swear01/AIG/pull/111)、[#112](https://github.com/swear01/AIG/pull/112) |
| 2026-12-09 | 專案目標是讓 LLM 組合單輪指令、探索流程，不由人手調一條固定流程。 | 這是專案一開始的期望；新 pass 是給探索用的積木。 | [LLM 介面](LLM-Interface) |
| 2026-12-09 | 檢查點存成裝置上的差異紀錄，不存整張圖；`stats` 加上 `last_ms`。 | LLM 探索要能便宜地分支和退回，並量到每條指令的引擎時間。 | [#115](https://github.com/swear01/AIG/pull/115)、[#116](https://github.com/swear01/AIG/pull/116) |
| 2026-12-10 | 探索結果取「保存的最佳狀態」和「流程重播」中較好的一個；LLM 提早結束時，只要預算還有就請它繼續。 | GPU pass 不可重現，重播可能超過深度上限；一個長 session 比多個短 session 取最佳更好。 | [#118](https://github.com/swear01/AIG/pull/118) |
| 2026-12-10 | `aig` 本身不含 LLM 呼叫，只提供介面（協定、單輪指令、差異檢查點、`last_ms`、MCP server、driver）。呼叫 LLM 的 harness 移到 repo 外。 | 引擎與實驗用的 LLM 設定分開；repo 只描述 LLM 該怎麼使用工具。 | [LLM 介面](LLM-Interface) |
| 2026-12-10 | 建立 GitHub wiki；改到 CLI、行為或結果的 PR 必須同時更新 wiki。 | 讓使用者隨時知道工具現在是什麼、怎麼用。 | [開發](Development#wiki-維護) |
| 2026-12-10 | `fraig` 的 SAT 階段在反例證明會往下層層否證時，先用完整 CaDiCaL 解一類最高的候選（類別頭），用它的反例取消其餘候選；何時解類別頭由該類已量到的成本決定，不設大小門檻。 | oski15a08b00s-comb 上一類 14,993 個候選從下往上逐一否證，cone 越來越深，近八成因編碼上限而未定；類別頭一次呼叫就否證全部，fraig 從 9.8 s 降到 1.1 s。 | [#121](https://github.com/swear01/AIG/pull/121) |
