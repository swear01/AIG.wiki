# fraig

```text
fraig [-K 2..16] [-N 1..1024] [-W 1..4096] [-C N] [--rounds N] [-v] [--max-depth D]
```

**後端：** 只有 GPU。CPU 後端回報 `fraig requires --backend gpu`。整個 pass 在裝置上執行，只有 SAT 階段在 CPU 執行緒上跑。

## 做什麼

找出功能相同、互為反相或恆為常數的節點，**證明之後**把它們併成一個。結構雜湊只認得 fanin 相同的 AND，所以 `balance`、`rewrite`、`refactor`、`resub` 都不會合併結構不同但功能相同的節點；`fraig` 補上這一塊。

每一輪：

1. **模擬分類。** 用隨機輸入（加上之前找到的反例）模擬全圖，把簽章相同的節點分成一類。每類中（層數，ID）最小的節點當代表，其他是候選。代表不比候選深，所以合併不會讓深度增加，也不會成環。
2. **先否證。** 用新的隨機輸入或沿 cone 往 PI 推出的一組值，把其實不同的候選先剔掉。
3. **window 證明。** 剩下的候選和代表共用一個 window（最多 `-K` 個葉子、展開 `-N` 個 AND），列舉葉子的全部 2^K 種取值。兩邊全部相同就是證明。
4. **SAT。** window 證不了的候選交給 CPU 上的 SAT solver（CaDiCaL 附帶的 citten），所有 CPU 執行緒平行求解，每次呼叫的 conflict 上限是 `-C`。UNSAT 是全域證明，SAT 給出真正的 PI 反例。
5. **提交。** 只有證明成立的候選被合併。被否證的候選把反例留給下一輪的模擬。

| 旗標 | 範圍與預設 | 意義 |
| --- | --- | --- |
| `-K` | 2–16，預設 16 | window 最多幾個葉子。證明要列舉 2^K 組值。 |
| `-N` | 1–1024，預設 256 | 一個 window 最多展開幾個 AND。 |
| `-W` | 1–4096，預設 64 | 每輪的隨機模擬 word 數（每 word 64 組輸入），向上取整到 8 的倍數。 |
| `-C` | 0–2^30，預設 1000 | 一次 SAT 呼叫的 conflict 上限。`0` 表示不做 SAT 階段。 |
| `--rounds` | 預設 1 | 輪數。`0` 表示做到某一輪既沒有證出合併、也沒有新的反例為止。 |
| `-v` | | 每輪印一行 `fraig: round=…`，列出 AND 數、候選數、證明／否證／未定數、SAT 計數、合併數和各階段時間。 |
| `--max-depth D` | | 輸入深度超過上限時拒絕。提交後的深度高於上限或高於本輪開始時的深度就回報錯誤。 |

正確性只來自兩種證明：window 的窮舉，以及 SAT 的 UNSAT。模擬和反例只決定要試哪些候選。合併哪些節點不受執行緒數和排程影響，只有碰到 conflict 上限的候選可能因時序不同而有差異。演算法的白話說明見 [架構](Architecture#fraig-的證明鏈)。

## 典型效果

在 resyn2 之後跑一輪：

- 多數圖再省 0.03%–0.2%，6s163-comb 省 2.1%，b19 省 1%。
- 深度不增加，常常還變淺（oski −17，6s163 −6）。
- SAT 階段貢獻明顯：6s163 用 `-C 0` 只省 0.3%，開 SAT 省 2.1%；b19 是 0.46% 和 1%。

`--rounds 0` 在 b19 上做 9 輪（第 4 輪起已無合併），總共 299 ms，AND 125,611 → 124,158。

## 成本

GPU 部分便宜，SAT 部分取決於未定候選的數量：twenty 一輪 744 ms（`-C 0` 471 ms），6s163 365 ms（`-C 0` 20 ms），b19 103 ms（`-C 0` 11 ms）。SAT 用全部 CPU 執行緒，可用 `aig -t N` 限制。

格子是「ΔAND／Δ深度／時間」，相對於 resyn2 之後的圖，在 RTX 4090 上量測（main `f16e69a`，`--max-depth` 取輸入深度）。

| 圖 | resyn2 後 AND／深度 | `fraig` | `fraig -C 0` |
| --- | --- | --- | --- |
| twenty | 15,084,373／65 | -0.43%／+0／744.4 ms | -0.43%／+0／470.6 ms |
| 6s299b685-comb | 3,736,510／43 | -0.18%／+0／232.1 ms | -0.09%／+0／67.2 ms |
| 6s163-comb | 692,888／487 | -2.08%／-6／364.6 ms | -0.30%／+0／20.2 ms |
| oski15a08b00s-comb | 777,246／558 | -0.05%／-17／467.2 ms | -0.02%／+0／21.9 ms |
| leon3_opt | 953,583／50 | -0.06%／-2／509.0 ms | -0.04%／+0／34.2 ms |
| netcard | 536,883／30 | -0.03%／-1／68.2 ms | -0.02%／-1／19.5 ms |
| b19 | 125,660／123 | -0.99%／+0／103.4 ms | -0.46%／+0／11.1 ms |
| ethernet | 43,557／26 | -0.17%／+0／3.5 ms | -0.17%／+0／2.4 ms |

## `-v` 範例（b19，resyn2 之後）

```text
fraig: round=1 ands=125611->124391 candidates=25086 proved=313 refuted=8409 unknown=16364 pre_refuted=7808 patterns=6843 justified=7391 split=8403 sat_calls=7118 sat_proved=561 sat_refuted=6554 sat_open=3 sat_waves=6 sat_cancelled=119 sat_patterns=6554 merged=874 simulate_ms=3.80609 classes_ms=0.1576 pre_ms=5.80244 prove_ms=4.16235 sat_ms=82.2121 refine_ms=23.2518 commit_ms=0.667733 total_ms=120.278
```

細節見規格的 [`fraig`](https://github.com/swear01/AIG/blob/main/docs/architecture.md#fraig) 一節。
