# rewrite

```text
rewrite [-z] [--rounds N] [--max-depth D]
rewrite -d [--relax L] [--rounds N] [-v] [--max-depth D]
```

**後端：** `rewrite` 和 `rewrite -z` 在 CPU 與 GPU 都有；`rewrite -d` 只有 GPU。`-z` 和 `-d` 不能同時使用，`--relax` 和 `-v` 只能搭配 `-d`。

## rewrite：DAG-aware 局部改寫

對每個節點列舉最多 8 個 4 輸入 cut，查 NPN 分類後的子圖庫（ABC 的 222 個類別，GPU 另合併 CULS-fast 的子圖），看能不能用更少的 AND 實作同一個函數。gain 是 MFFC（只屬於這個節點、替換後可回收的 AND）的大小減去需要新建的 AND；新子圖若命中圖上已有的節點就算重用，不計成本。

和 ABC 的差別：ABC 逐節點立即套用；`aig` 讓整批候選讀同一份快照，再以衝突規則選出互不干擾的替換，一次提交。

| 旗標 | 意義 |
| --- | --- |
| `-z`, `--zero-gain` | 也接受 gain = 0 的替換（同 ABC `rewrite -z`）。不減少 AND，但會重排結構，讓後續的 pass 找到新的機會。GPU 會略過延遲超出根的時間餘裕的零增益候選。 |
| `--rounds N` | 同一條指令最多做 N 輪（預設 1）。`0` 表示做到某一輪不再減少 AND 為止。 |
| `--max-depth D` | 全圖深度上限。候選的新根層數超過 required level 就拒絕。 |

CUDA 的正增益 `rewrite` 在首批提交後，會對這批改到的區域追加回合，直到某一回合不再減少 AND；追加回合只收不讓根變深的替換。

### 典型效果

- 從原始輸入出發（`balance` 之後的第一個 `rewrite`）：6s163-comb −50%（1.63M → 0.81M），netcard −32%，ethernet −24%，b19 −17%，twenty −1.2%。
- 在 resyn2 之後再跑：再省 0.01%–0.4%。
- `-z` 本身幾乎不省 AND，深度可能在上限內升高很多（oski +100 層）。它的價值在後面：resyn2 的 `rewrite -z → balance → refactor -z → rewrite -z` 這一段同時壓低 AND 和深度。

### 成本

GPU：twenty（15M AND）約 250–330 ms，3.7M AND 約 50–90 ms，1M AND 以下多為 2–25 ms。6s163 從原始輸入的第一個 `rewrite` 較貴（約 150 ms），因為那一輪要提交大量替換。

## rewrite -d：降低深度

做法同 ABC `&if -g -K 4`（SOP balancing，Mishchenko 等，ICCAD 2011）。每個節點的候選是原本的 AND，或某個 4 輸入 cut 的函數寫成不冗餘的積之和、再建成「先接最早到的兩個訊號」的平衡樹。每輪先算出能達到的最淺深度，再用兩種覆蓋（從輸出往下的「需求覆蓋」、從輸入往上的「回收覆蓋」）各估一次 AND 數，提交較少的那個。

| 旗標 | 意義 |
| --- | --- |
| `--relax L` | 目標深度 = 可達到的最佳深度 + L，且不高於輸入深度。預設 0。放寬一兩層通常少改很多節點、少花 AND。 |
| `--rounds N` | 預設 1；`0` 表示做到深度不再下降。4 輸入 cut 一輪只看得到四個葉子，深鏈要多輪才能壓平。 |
| `-v` | 指令結束時每輪印一行 `rewrite -d: round=… ands=…->… depth=…->… best=… target=… cost_required=… cost_recovered=… cover=… rebuilt=… select_ms=… commit_ms=… total_ms=…`。 |

這個指令不在任何預設流程裡。常見用法：先跑 resyn2，再 `rewrite -d` 降深度，然後用新深度當 `--max-depth` 再跑一次 resyn2 收回 AND。

### 典型效果

在 resyn2 的結果上：深度降 20%–40%（twenty 65 → 49，6s163 487 → 349，oski 558 → 365，b19 123 → 96），AND 通常只多 0.1% 以內，深窄圖多 2%–3%（6s163 +2.8%，b19 +3.2%）。

### 成本

約為一次 `rewrite`：大圖 0.5–0.8 倍（twenty 153 ms），深窄圖約 3 倍（b19 25 ms），因為每層的合併與評估是一條依賴鏈。

## 逐圖數字

格子是「ΔAND／Δ深度／時間」，相對於 resyn2 之後的圖，在 RTX 4090 上量測（main `f16e69a`，`--max-depth` 取輸入深度）。

| 圖 | resyn2 後 AND／深度 | `rewrite` | `rewrite -z` | `rewrite -d` | `rewrite -d --relax 2` |
| --- | --- | --- | --- | --- | --- |
| twenty | 15,084,373／65 | -0.13%／+0／270.4 ms | -0.16%／+3／310.4 ms | +0.04%／-16／153.2 ms | +0.01%／-14／152.9 ms |
| 6s299b685-comb | 3,736,510／43 | -0.03%／+0／53.4 ms | -0.05%／+1／47.5 ms | +0.10%／-16／37.7 ms | +0.01%／-14／38.1 ms |
| 6s163-comb | 692,888／487 | -0.43%／+0／25.1 ms | -0.43%／-1／24.7 ms | +2.80%／-138／84.8 ms | +2.80%／-136／86.0 ms |
| oski15a08b00s-comb | 777,246／558 | -0.02%／+0／20.8 ms | -0.02%／+100／19.5 ms | +0.28%／-193／51.7 ms | +0.28%／-191／52.2 ms |
| leon3_opt | 953,583／50 | -0.04%／+1／15.9 ms | -0.05%／+4／18.1 ms | +0.06%／-10／15.7 ms | +0.04%／-8／15.5 ms |
| netcard | 536,883／30 | -0.01%／+0／8.9 ms | -0.02%／+5／7.5 ms | -0.14%／-8／8.1 ms | +0.02%／-6／7.8 ms |
| b19 | 125,660／123 | -0.41%／-2／7.8 ms | -0.42%／-5／6.4 ms | +3.17%／-27／25.1 ms | +2.55%／-25／24.1 ms |
| ethernet | 43,557／26 | -0.05%／+0／1.8 ms | -0.06%／+5／1.6 ms | +0.12%／-6／3.6 ms | +0.02%／-4／3.7 ms |

細節見規格的 [第一階段：`rewrite`](https://github.com/swear01/AIG/blob/main/docs/architecture.md#第一階段rewrite) 與 [`rewrite -d`](https://github.com/swear01/AIG/blob/main/docs/architecture.md#rewrite--d)。
