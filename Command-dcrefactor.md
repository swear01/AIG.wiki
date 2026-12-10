# dcrefactor

```text
dcrefactor [-N 2..12] [-S 6..16] [-z] [-l] [--max-depth D]
```

## 做什麼

和 [`refactor`](Command-refactor) 一樣，對每個節點圈出最多 `-N` 個輸入的區域，重新因式分解。差別是：這些輸入在圖中有些取值組合根本不會出現（例如 `a&b` 為 1 時 `a|b` 一定是 1），`dcrefactor` 把這些組合當 don't-care，只要求新接法在會出現的組合上和原節點相同，因此常能用更少的 AND。節點在圖中的函數不變，輸出一定等價。

哪些組合不會出現，是從區域的輸入再往下圈一塊最多 `-S` 個輸入的窗口，窮舉這些輸入的所有取值模擬出來的，不用 SAT。

| 選項 | 意義 |
| --- | --- |
| `-N N` | 區域的輸入數上限，2–12，預設 10。 |
| `-S S` | 證明用的窗口輸入數上限，6–16，預設 12。越大找到的 don't-care 越多，時間約隨 2^S 成長。 |
| `-z` | 也接受不省 AND 的替換。 |
| `-l` | 允許根變深（仍受全圖上限約束）。預設全圖深度不得超過本輪開始時的深度。 |
| `--max-depth D` | 全圖深度上限。 |

## 效果

- 單獨跑一次，比 `refactor` 多省一點 AND，時間是 `refactor` 的數倍。
- 在 keep-best 迴圈裡和 `resyn2rs` 交替（`resyn2rs; dcrefactor -z`），同樣的時間內比多跑幾次 `resyn2rs` 省更多 AND，深度不變或更淺。
- `-S 10` 較快，`-S 14` 偶爾多省一些。

## 怎麼做

窗口怎麼長、怎麼分組模擬、怎麼在 don't-care 區間內求 ISOP，見 [各 pass 的做法：dcrefactor](Architecture-Passes#dcrefactor)。
