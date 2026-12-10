# rewrite

```text
rewrite [-z] [--rounds N] [--max-depth D]
rewrite -d [--relax L] [--rounds N] [-v] [--max-depth D]
```

`-z` 和 `-d` 不能同時使用；`--relax` 和 `-v` 只能搭配 `-d`。

## rewrite：局部改寫

對每個節點看它下方最多 4 個輸入的小區塊（cut），算出這塊的函數，再從預先算好的子圖庫裡找同一個函數更省的接法。能省下 AND 就替換。

| 選項 | 意義 |
| --- | --- |
| `-z`, `--zero-gain` | 也接受不省 AND 的替換（同 ABC `rewrite -z`）。AND 不變，但結構改了，讓後續的指令找到新的機會。 |
| `--rounds N` | 同一條指令最多做 N 輪（預設 1）；`0` 表示做到某一輪不再減少 AND。 |
| `--max-depth D` | 全圖深度上限。 |

### 效果

- 從原始輸入出發的第一個 `rewrite` 常能省下可觀的 AND；在已最佳化的圖上再跑，只再省一點。
- 正增益的 `rewrite` 不讓深度超過上限，通常也不讓它變深。
- `-z` 本身幾乎不省 AND，深度可能在上限內明顯升高。它的價值在後面：resyn2 的 `rewrite -z → balance → refactor -z → rewrite -z` 這一段同時壓低 AND 和深度。

## rewrite -d：降低深度

做法同 ABC `&if -g -K 4`（SOP balancing）。每個節點可以保持原樣，或把某個 4 輸入 cut 的函數寫成積之和，再建成「先接最早到的兩個訊號」的平衡樹。每輪先算出能達到的最淺深度，再挑一組替換，用盡量少的 AND 達到它。

| 選項 | 意義 |
| --- | --- |
| `--relax L` | 目標深度 = 可達到的最淺深度 + L，且不高於輸入深度。預設 0。放寬一兩層，通常改的節點少很多、多花的 AND 也少。 |
| `--rounds N` | 預設 1；`0` 表示做到深度不再下降。一輪只看 4 個葉子，深鏈要多輪才能壓平。 |
| `-v` | 結束時每輪印一行 `rewrite -d: round=…`，列出 AND、深度、目標、兩種覆蓋的 AND 估計和各段時間。 |

### 效果

- 深度明顯下降；深而窄的圖降得最多。
- AND 通常略增，深而窄的圖增加較多。
- 不在任何預設流程裡。常見用法：先跑 resyn2，再 `rewrite -d` 降深度，然後用新的深度當 `--max-depth` 再跑一次 resyn2，把 AND 收回來。

## 怎麼做

子圖庫、gain 的算法、`-z` 的深度餘裕檢查，以及 `-d` 的到達時間和兩種覆蓋，見 [各 pass 的做法：rewrite](Architecture-Passes#rewrite) 和 [rewrite -d](Architecture-Passes#rewrite--d)。
