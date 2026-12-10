# cover

```text
cover [-v] [--max-depth D]
```

## 做什麼

把整張圖映射成 4 輸入 cut 的覆蓋，使 cut 數最少、深度不超過上限，再用每個 cut 的函數重建整張圖。每個 cut 取符合它的需求時間、AND 最少的結構：原本的 AND、平衡的積之和，或 4 輸入 NPN 子圖庫裡的結構。

單獨使用時 AND 會**增加**：這條指令刻意重組大部分結構，是「擾動」步驟。它的用法是 keep-best 迴圈：

```text
cover
resyn2rs
fraig
resyn2rs
```

AND 比迴圈開始前少才保留（用 `checkpoint`／`restore` 回到較好的圖），再從保留的圖重複。同樣的迴圈不加 `cover` 時，`resyn2rs` 很快就找不到新的改進；從重組過的圖出發，常能收斂到更少的 AND，而且深度不超過上限，往往還更低。

| 選項 | 範圍與預設 | 意義 |
| --- | --- | --- |
| `-v` | | 結束時印一行 `cover: …`，列出 AND 數、深度、上限、覆蓋的 cut 數（`luts`）、重建的節點數和時間。 |
| `--max-depth D` | | 深度上限；省略時同其他指令。輸入深度超過上限時拒絕。 |

同一張圖跑兩次，結果可能略有不同（見 [各 pass 的做法](Architecture-Passes#cover)）。
