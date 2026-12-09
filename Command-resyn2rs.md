# resyn2 與 resyn2rs

## resyn2（腳本）

`aig` 沒有 `resyn2` 指令；resyn2 是 10 個單輪指令組成的腳本，和 ABC 的 `resyn2` 同序：

```text
balance --max-depth D
rewrite --max-depth D
refactor --max-depth D
balance --max-depth D
rewrite --max-depth D
rewrite -z --max-depth D
balance --max-depth D
refactor -z --max-depth D
rewrite -z --max-depth D
balance --max-depth D
```

D 用原始輸入的深度。這是專案驗收品質和速度的基準流程，結果見 [效能與結果](Benchmarks)。

## resyn2rs（指令）

```text
resyn2rs [-F 0..9] [--max-depth D]
```

**後端：** CPU 與 GPU，依 `--backend`。

一條指令依 ABC `resyn2rs` 的順序立即執行 18 個 pass：

```text
b → resub -K 6 → rewrite → resub -K 6 -N 2 → refactor → resub -K 8 → b → resub -K 8 -N 2 →
rewrite → resub -K 10 → rewrite -z → resub -K 10 -N 2 → b → resub -K 12 → refactor -z →
resub -K 12 -N 2 → rewrite -z → b
```

| 旗標 | 意義 |
| --- | --- |
| `--max-depth D` | 用於每一個 pass。 |
| `-F F` | 用於每一個 `resub`（預設 0，不用 don't-care）。 |

任何一步失敗，指令就停下並回報錯誤；已提交的前幾步保留。

## 典型效果與成本

從原始輸入跑 `resyn2rs`（暖跑，`--max-depth` 取輸入深度），和 resyn2 比較：

| 圖 | resyn2 AND／深度／時間 | `resyn2rs` AND／深度／時間 |
| --- | --- | --- |
| 6s163-comb | 692,797／486／0.30 s | 686,432（−0.9%）／494／0.55 s |
| leon3_opt | 953,600／51／0.19 s | 952,304（−0.1%）／54／0.99 s |
| netcard | 536,913／30／0.11 s | 536,267（−0.1%）／31／0.59 s |
| b19 | 125,573／121／0.075 s | 121,560（−3.2%）／125／0.20 s |

`resyn2rs` 的 AND 較少，但會用到更多深度餘裕（仍在上限內），時間是 resyn2 的 2–5 倍，主要花在 `-K 10`、`-K 12` 的 `resub`。專案以 resyn2 為驗收基準，`resyn2rs` 只作參考。

在 resyn2 之後再跑一次 `resyn2rs`：AND 再少 0.1%–4.3%（b19 最多），深度在上限內 −4 到 +4。這時的成本是 resyn2 的 1.3–5.6 倍：twenty 5.2 s，6s163 0.41 s，b19 0.16 s。

格子是「ΔAND／Δ深度／時間」，相對於 resyn2 之後的圖，在 RTX 4090 上量測（main `f16e69a`，`--max-depth` 取輸入深度）。

| 圖 | resyn2 後 AND／深度 | `resyn2rs` |
| --- | --- | --- |
| twenty | 15,084,373／65 | -0.52%／+0／5,183.2 ms |
| 6s299b685-comb | 3,736,510／43 | -0.25%／+1／997.2 ms |
| 6s163-comb | 692,888／487 | -2.10%／-2／407.1 ms |
| oski15a08b00s-comb | 777,246／558 | -0.08%／-4／1,456.1 ms |
| leon3_opt | 953,583／50 | -0.35%／+4／1,057.9 ms |
| netcard | 536,883／30 | -0.17%／+1／626.3 ms |
| b19 | 125,660／123 | -4.27%／-1／164.6 ms |
| ethernet | 43,557／26 | -0.81%／+0／100.9 ms |

### 取樣篩選加見證列之後（[#122](https://github.com/swear01/AIG/pull/122)）

2026-12-10 交錯量測，main `f16e69a` 對 #122 `8b7ce9e`，3 次中位數。格子是「AND／深度／時間」：

| 圖 | resyn2 之後 main | resyn2 之後 #122 | 從輸入 main | 從輸入 #122 |
| --- | --- | --- | --- | --- |
| twenty | 15,006,423／65／5,323.2 ms | 15,006,368／66／4,090.9 ms | 15,075,693／65／5,458.6 ms | 15,075,731／66／4,327.6 ms |
| 6s299b685-comb | 3,727,252／44／984.0 ms | 3,727,455／44／940.7 ms | 3,725,161／44／1,057.7 ms | 3,725,152／44／1,013.5 ms |
| 6s163-comb | 678,469／483／421.1 ms | 679,117／483／428.0 ms | 685,352／489／605.0 ms | 686,349／492／613.1 ms |
| oski15a08b00s-comb | 776,731／555／1,456.8 ms | 776,693／547／1,412.9 ms | 776,976／548／1,772.3 ms | 776,946／558／1,687.8 ms |
| leon3_opt | 950,336／54／1,035.1 ms | 950,499／54／851.5 ms | 952,251／54／1,052.2 ms | 952,281／54／878.7 ms |
| netcard | 535,967／31／618.5 ms | 535,956／31／473.3 ms | 536,252／31／626.2 ms | 536,228／31／484.2 ms |
| b19 | 120,309／124／164.0 ms | 120,286／122／160.9 ms | 121,522／127／210.7 ms | 121,526／125／211.3 ms |
| ethernet | 43,177／28／92.0 ms | 43,165／27／103.3 ms | 43,232／26／105.2 ms | 43,251／26／110.1 ms |

時間在 twenty、leon3_opt、netcard 上少 17–24%，其他圖在 −5% 到 +12% 之間（ethernet 最多）。AND 差異在 ±0.15% 以內，都在深度上限內。
