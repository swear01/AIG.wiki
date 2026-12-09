# 效能與結果

除非另外註明，本頁數字都在 2026-12-10 用 `main` `f16e69a` 量測。環境是 RTX 4090、CUDA 13.5、Release 建置、`--backend gpu`。

## 圖集

公開的大型組合 AIG，都已經過 ABC `strash`。循序電路已切開 latch，Q／D 成為組合 PI／PO。D 是每個 pass 的 `--max-depth`，取原始輸入的深度。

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

完整圖集另有 leon3、leon2、leon3mp、6s281b35、6s322rb646、ridecore、vga_lcd、b18、des_perf、b17 等圖。以上十張是每次量測都跑的代表組，涵蓋寬圖（MtM）、極深窄圖（oski、6s163）和中小型設計。

## resyn2：與 ABC 對照

流程是 [resyn2 的 10 步](Command-resyn2rs#resyn2腳本)，每步都帶 `--max-depth D`。

- **時間：** 暖跑時間，指同一程序第二次 `read` 之後整條鏈的引擎時間（各步 `last_ms` 的和），3 次取中位數。
- **AND、深度：** 3 次的中位數。GPU 結果不完全可重現，範圍見下方說明。
- **ABC 基準：** 同一台機器上，單執行緒 ABC 跑 `strash` 之後的 `resyn2`，取 ABC `time` 的時間（2026-12-07 量測）。

| 圖 | `aig` AND | ABC AND | ΔAND | `aig` 深度 | ABC 深度 | `aig` 暖跑 | ABC | 加速 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 6s299b685-comb | 3,736,465 | 3,770,755 | **−0.91%** | 43 | 41 | 0.420 s | 162.5 s | 387× |
| 6s163-comb | 692,797 | 710,210 | **−2.45%** | **486** | 613 | 0.304 s | 104.1 s | 343× |
| leon3_opt | 953,600 | 957,328 | **−0.39%** | 51 | 51 | 0.192 s | 28.8 s | 150× |
| oski15a08b00s-comb | 777,264 | 781,089 | **−0.49%** | **554** | 1,213 | 0.531 s | 29.1 s | 55× |
| netcard | 536,913 | 537,061 | −0.03% | 30 | 31 | 0.111 s | 16.5 s | 149× |
| b19 | 125,573 | 124,404 | +0.94% | 121 | 118 | 0.075 s | 4.1 s | 55× |
| ethernet | 43,539 | 43,549 | −0.02% | 26 | 26 | 0.026 s | 1.7 s | 64× |

三張 MtM 大圖上，ABC `resyn2` 40 分鐘內都沒跑完，因此改和 CULS-fast（同一台機器上的 GPU 工具）對照：

| 圖 | `aig` AND | CULS-fast AND | ΔAND | `aig` 深度 | CULS-fast 深度 | `aig` 暖跑 | CULS-fast 暖跑\* |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| twentythree | 16,920,705 | 17,037,349 | −0.68% | 69 | 68 | 2.07 s | 6.03 s |
| twenty | 15,084,837 | 15,192,914 | −0.71% | 65 | 65 | 1.89 s | 5.40 s |
| sixteen | 11,772,377 | 11,856,560 | −0.71% | 66 | 69 | 1.51 s | 4.40 s |

\* CULS-fast 的時間是 2026-12-07 的量測（`abcs resyn2`，暖跑差分估計），不是同一輪交錯量的。

### 怎麼解讀

- **AND：** 10 張圖中 9 張不多於 ABC 或 CULS-fast。b19 多 0.94%，深度也多 3 層，是目前品質上主要的落後。
- **深度：** 深窄圖遠比 ABC 淺（oski 554 對 1,213，6s163 486 對 613）。6s299 和 b19 比 ABC 深 2–3 層。
- **速度：** 所有圖都超過 10 倍 ABC 的目標，在 55–387 倍之間。所有圖也都比 CULS-fast 快。
- **可重現性：** GPU pass 不保證可重現。3 次之間，大圖的 AND 差異在 0.01% 以內，深度差 0–2 層；oski 的深度在 550–558 之間。
- **冷跑：** 第一次 `read` 之後的同一條鏈比暖跑多 0.1–0.3 s，主要是 CUDA 初始化和第一次配置。

### twenty 的每步時間與效果

暖跑，3 次中位數。

| 步 | 指令 | ms | AND | 深度 |
| --- | --- | ---: | ---: | ---: |
| 0 | `read` | | 20,732,893 | 162 |
| 1 | `balance` | 156.2 | 15,541,263 | 94 |
| 2 | `rewrite` | 305.5 | 15,360,436 | 90 |
| 3 | `refactor` | 191.8 | 15,339,788 | 88 |
| 4 | `balance` | 45.3 | 15,296,512 | 88 |
| 5 | `rewrite` | 254.3 | 15,271,216 | 88 |
| 6 | `rewrite -z` | 286.8 | 15,246,627 | 75 |
| 7 | `balance` | 48.2 | 15,179,760 | 68 |
| 8 | `refactor -z` | 251.5 | 15,171,640 | 68 |
| 9 | `rewrite -z` | 301.4 | 15,104,668 | 69 |
| 10 | `balance` | 50.9 | 15,084,837 | 65 |

### 顯存

2026-12-07 用 NVML 量測的 resyn2 峰值（扣掉啟動前的基線）：

| 圖 | 峰值 |
| --- | --- |
| twentythree | 約 6.3 GiB |
| twenty | 約 5.3 GiB |
| sixteen | 約 4.5 GiB |
| 6s299b685-comb | 5.3–6.5 GiB（有雙峰） |
| 其他圖 | 1.4–2.9 GiB |

CULS-fast 在同樣的圖上是 11.7–17.6 GiB。降低顯存是進行中的工作，這些數字之後可能更新。

## 單一指令的效果

在 resyn2 的結果上再跑一次各指令的效果和時間，逐圖數字見各指令頁：

- [balance](Command-balance)
- [rewrite](Command-rewrite)
- [refactor](Command-refactor)
- [resub](Command-resub)
- [fraig](Command-fraig)
- [resyn2rs](Command-resyn2rs)

摘要見 [指令參考](Command-Reference#典型效果與成本)。

## LLM 流程探索

外部 harness 讓 LLM（Sonnet）透過 MCP 工具操作同一個 `aig` session。條件：引擎時間預算 15 s、30 回合、150 條指令。每張圖跑 3 次，結果都通過 `&cec`。這是 2026-12-10、[#118](https://github.com/swear01/AIG/pull/118) 的量測。

| 圖 | resyn2 | LLM 探索（3 次平均） | 最好的一次 |
| --- | --- | --- | --- |
| 6s163-comb | 約 692.8k AND／487 | 572,289（−17%） | 558,413／458 |
| b19 | 約 125.6k／120 | 115,115（−8.3%） | 114,844／110 |
| ethernet | 約 43.5k／26 | 42,589（−2.1%） | 42,577／26 |
| leon3_opt | 約 953.6k／50 | 947,771（−0.6%） | 947,144／50 |

目標是深度不超過 resyn2 的深度 T、AND 最少。每次的 T 會變，因為 resyn2 本身不完全可重現。用同樣的總預算比較時，一個長 session 在 6s163 和 b19 上勝過取 3 個短 session 的最佳，在 leon3_opt 和 ethernet 上持平。

## 驗證等價

只認 ABC 的等價檢查。必須有一整行以 `Networks are equivalent` 開頭；ABC 的結束碼不能當判斷依據。

```sh
# 大圖：&cec，依位置配對 PI／PO
abc -q "&r original.aig; &cec optimized.aig"
# 小圖或測試：cec -n
abc -q "cec -n original.aig optimized.aig"
```

`main` `f16e69a` 的 resyn2 加一輪 `fraig` 輸出，`&cec` 結果：

| 圖 | 輸出 AND／深度 | `&cec` | 時間 |
| --- | --- | --- | --- |
| b19 | 124,327／122 | Networks are equivalent | 41 s |
| ethernet | 43,445／26 | Networks are equivalent | 0.8 s |
| netcard | 536,807／29 | Networks are equivalent | 18 s |
| 6s163-comb | 678,414／480 | Networks are equivalent | 87 s |
| leon3_opt | 953,137／51 | Networks are equivalent | 92 s |
| oski15a08b00s-comb | 776,921／542 | Networks are equivalent | 560 s |

`&cec` 在 15M AND 的圖上約要 34 分鐘；`cec -n` 在 0.5M AND 以上可能幾十分鐘都跑不完。

## 重現

量測腳本的骨架：每張圖開一個 `aig --backend gpu` 程序，跑兩次 `read` 加 resyn2，每步後面接 `stats`，把第二次各步的 `last_ms` 加總。

```sh
D=162; G=twenty.aig
{
  for rep in 1 2; do
    echo "read $G"
    for s in balance rewrite refactor balance rewrite "rewrite -z" balance "refactor -z" "rewrite -z" balance; do
      echo "$s --max-depth $D"; echo stats
    done
  done
} | flock /tmp/gpu.lock timeout 600 aig --backend gpu | grep '^ands=' | tail -10
```

共用 GPU 時用 `flock` 排隊，並用 `timeout` 避免卡住的程序一直佔著鎖。比較兩個版本時逐圖交錯跑，每版至少 3 次，取中位數。
