# 效能量測與結果

> **本頁結果的版本：** `aig` 的 AND、深度、時間是 `main` `f16e69a` 在 2026-12-10 量的，`fraig` 一節是 `af6a1dd` 在 2026-12-10 量的；ABC、CULS-fast 的時間和各工具的顯存峰值是 2026-12-07 量的，ABC `&fraig` 是 2026-12-10 量的。環境：NVIDIA RTX 4090、CUDA 13.5、Release 建置。

這一頁說明用哪些圖量、怎麼量、怎麼確認結果等價，以及目前和 ABC、CULS-fast 對照的結果。

## 圖集

公開的大型組合 AIG。循序電路已切開 latch（Q／D 成為 PI／PO），全部先經 ABC `strash`。D 是原始輸入的深度，量測時每個 pass 都用它當 `--max-depth`。

| 圖 | 來源 | AND | 深度 = D | PI／PO |
| --- | --- | ---: | ---: | ---: |
| twentythree | EPFL MtM | 23,339,737 | 176 | 153／68 |
| twenty | EPFL MtM | 20,732,893 | 162 | 137／60 |
| sixteen | EPFL MtM | 16,216,836 | 140 | 117／50 |
| 6s299b685-comb | HWMCC17 | 4,111,296 | 75 | 719,410／467,370 |
| 6s163-comb | HWMCC17 | 1,628,441 | 951 | 73,104／72,721 |
| leon3_opt | IWLS 2005 | 974,977 | 54 | 370,159／252,691 |
| oski15a08b00s-comb | HWMCC17 | 809,065 | 15,063 | 32,053／16,358 |
| netcard | IWLS 2005 | 803,608 | 40 | 97,899／97,888 |
| b19 | ITC99 | 163,520 | 138 | 6,666／6,672 |
| ethernet | IWLS 2005 | 69,684 | 32 | 10,642／10,659 |

這組涵蓋又寬又淺的大圖（MtM）、極深極窄的圖（oski、6s163）和中小型設計。小圖不適合判斷速度：幾千個 AND 的圖上，每一方的時間都被固定開銷和雜訊主導。

## 怎麼量

- **流程。** 用 resyn2 腳本（見 [指令總覽：別名](Command-Reference#別名)），每一步都明確帶同一個 `--max-depth D`。
- **時間。** 在每條指令後面接 `stats`，把各步的 `last_ms` 加起來。`last_ms` 是引擎從讀到指令到完成的牆鐘時間，不含程序啟動。
- **暖跑。** 同一個程序裡 `read` 兩次、跑兩遍流程，取第二遍。第一遍含 CUDA 初始化和第一次配置，另記為冷跑。
- **重複。** 每張圖至少 3 次，AND、深度、時間都取中位數。GPU 的結果不完全可重現，大圖的 AND 差異通常很小，深度可能差一兩層。
- **比較兩個版本。** 逐圖交錯跑兩個版本，不要先跑完一個再跑另一個，避免機器狀態的差異。
- **同時報 AND、深度、時間和顯存峰值。** 只報其中一項，看不出取捨。
- **共用 GPU 時排隊。** 用 `flock` 排隊，再加 `timeout`，避免卡住的程序一直佔著 GPU。

最小的量測腳本：

```sh
D=162; G=twenty.aig
{
  for rep in 1 2; do
    echo "read $G"
    for s in balance rewrite refactor balance rewrite "rewrite -z" balance "refactor -z" "rewrite -z" balance; do
      echo "$s --max-depth $D"; echo stats
    done
  done
} | flock /tmp/gpu.lock timeout 600 aig | grep '^ands=' | tail -10
```

最後 10 行是第二遍各步之後的 `stats`；最後一行是結果，`last_ms` 的總和是暖跑時間。

## 驗證等價

`aig` 的每個替換在構造上就是等價的，`fraig` 的每筆合併也都經過證明。要另外確認時，可以用外部的 [ABC](https://github.com/berkeley-abc/abc)（不是 `aig` 的依賴）：

```sh
# 大圖：&cec，依位置配對 PI／PO
abc -q "&r original.aig; &cec optimized.aig"
# 小圖：cec -n
abc -q "cec -n original.aig optimized.aig"
```

- `aig` 輸出的 AIGER 不含 symbol，所以要依位置配對 PI／PO。
- **只有某一整行以 `Networks are equivalent` 開頭才算通過。** ABC 在讀檔失敗、不等價時，結束碼都是 0，不能當判斷依據。
- `&cec` 比 `cec -n` 快很多。百萬 AND 級的圖用 `&cec` 通常要幾秒到幾分鐘，千萬 AND 級的圖可能要半小時以上；`cec -n` 在大圖上可能幾十分鐘都跑不完。

## 目前結果

### resyn2：和 ABC 對照

ABC 是單執行緒，跑 `strash` 之後的 `resyn2`，時間取 ABC 的 `time`。

| 圖 | `aig` AND | ABC AND | ΔAND | `aig` 深度 | ABC 深度 | `aig` 暖跑 | ABC | 加速 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 6s299b685-comb | 3,736,465 | 3,770,755 | −0.91% | 43 | 41 | 0.420 s | 162.5 s | 387× |
| 6s163-comb | 692,797 | 710,210 | −2.45% | 486 | 613 | 0.304 s | 104.1 s | 343× |
| leon3_opt | 953,600 | 957,328 | −0.39% | 51 | 51 | 0.192 s | 28.8 s | 150× |
| oski15a08b00s-comb | 777,264 | 781,089 | −0.49% | 554 | 1,213 | 0.531 s | 29.1 s | 55× |
| netcard | 536,913 | 537,061 | −0.03% | 30 | 31 | 0.111 s | 16.5 s | 149× |
| b19 | 125,573 | 124,404 | +0.94% | 121 | 118 | 0.075 s | 4.1 s | 55× |
| ethernet | 43,539 | 43,549 | −0.02% | 26 | 26 | 0.026 s | 1.7 s | 64× |

### resyn2：和 CULS-fast 對照

三張 MtM 大圖上，ABC 的 `resyn2` 40 分鐘內沒有跑完，所以和 CULS-fast（另一個 GPU 工具，`abcs resyn2`）對照。CULS-fast 的時間是暖跑的差分估計。

| 圖 | `aig` AND | CULS-fast AND | ΔAND | `aig` 深度 | CULS-fast 深度 | `aig` 暖跑 | CULS-fast 暖跑 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| twentythree | 16,920,705 | 17,037,349 | −0.68% | 69 | 68 | 2.07 s | 6.03 s |
| twenty | 15,084,837 | 15,192,914 | −0.71% | 65 | 65 | 1.89 s | 5.40 s |
| sixteen | 11,772,377 | 11,856,560 | −0.71% | 66 | 69 | 1.51 s | 4.40 s |

### fraig：和 ABC `&fraig` 對照

從原圖直接跑一條預設的 `fraig`（做到某一輪沒有合併為止），ABC 跑 `&r X; &fraig; &ps`（預設參數，conflict 上限 1,000,000）。`aig` 的時間是 `last_ms`，兩次的平均，SAT 階段用全部 CPU 執行緒；ABC 單執行緒。每個輸出都經 ABC `&cec` 確認等價。

| 圖 | `aig` AND | ABC AND | ΔAND | `aig` 深度 | ABC 深度 | `aig` | ABC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 6s163-comb | 1,583,747 | 1,584,233 | −0.03% | 936 | 936 | 3.7 s | 36 s |
| leon3_opt | 972,941 | 972,954 | −0.001% | 53 | 54 | 0.71 s | 118 s |
| oski15a08b00s-comb | 797,908 | — | | 15,063 | — | 2.0 s | 16 分鐘後當掉 |
| b19 | 156,164 | 156,273 | −0.07% | 136 | 136 | 0.34 s | 8.2 s |
| ethernet | 67,953 | 67,932 | +0.03% | 30 | 30 | 0.18 s | 0.34 s |

ethernet 上兩邊都已找不到更多等價：ABC 在 `aig` 的結果上只再合併 3 個節點，`aig` 在 ABC 的結果上反而再合併 14 個。差別在每一類留下哪個節點，它決定其餘節點需要哪些 fanin。

### 顯存峰值

跑 resyn2 時用 NVML 量的峰值，扣掉啟動前的基線。

| 圖 | `aig` | CULS-fast |
| --- | --- | --- |
| twentythree、twenty、sixteen | 4.5–6.3 GiB | 11.7–17.6 GiB |
| 6s299b685-comb | 5.3–6.5 GiB | — |
| 其他圖 | 1.4–2.9 GiB | — |

### 摘要

- **AND：** 10 張圖中 9 張不多於 ABC 或 CULS-fast；b19 多約 1%。
- **深度：** 深窄圖遠比 ABC 淺；少數圖比 ABC 深兩三層。
- **速度：** 每張圖都比單執行緒 ABC 快 50 倍以上，也都比 CULS-fast 快。
- **顯存：** 約為 CULS-fast 的一半以下。
