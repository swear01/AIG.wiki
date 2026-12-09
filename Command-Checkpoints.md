# checkpoint、restore、discard、checkpoints

```text
checkpoint <name>
restore <name>
discard <name>
checkpoints
```

**後端：** CPU 與 GPU。CPU 存主機上的完整複本；GPU 存裝置上的差異紀錄。

這組指令讓 LLM 或腳本在同一個 session 裡試錯：存下目前的圖，試一串指令，不好就退回去。

| 指令 | 作用 |
| --- | --- |
| `checkpoint NAME` | 以名稱記住目前的圖。名稱已存在時改指目前的圖。 |
| `restore NAME` | 讓這個檢查點成為目前的圖，與記住時逐位元相同。檢查點保留，可以重複還原。名稱不存在時回報 `no checkpoint named 'NAME'`。 |
| `discard NAME` | 刪除檢查點。名稱不存在時回報錯誤。 |
| `checkpoints` | 每個檢查點一行，最後一行是總計。 |

成功的 `read` 清除所有檢查點，因為新圖的 PI 可能不同。

## `checkpoints` 的輸出

```text
checkpoint name=<N> ands=<N> depth=<N> bytes=<B> storage=live|delta|full
checkpoints count=<K> bytes=<B> graph_bytes=<B>
```

| 欄位 | 意義 |
| --- | --- |
| `bytes` | 這個檢查點自己的紀錄大小。 |
| `storage=live` | 它就是目前的圖，不佔額外空間。 |
| `storage=delta` | 存成相對於相鄰版本的差異紀錄（GPU）。 |
| `storage=full` | 完整複本（CPU，或沒有可共用結構時）。 |
| 總計 `bytes` | 所有紀錄的總和，含沒有名稱但仍被需要的中間版本。 |
| `graph_bytes` | 目前的圖完整複製一份的大小（每節點 8 bytes 加每個 PO 4 bytes）。 |

實例（GPU，b19 跑完 resyn2 後 `checkpoint r`，再跑 `rewrite -d`）：

```text
checkpoint name=r ands=125611 depth=119 bytes=307408 storage=delta
checkpoints count=1 bytes=307408 graph_bytes=1142592
```

這個檢查點只佔完整複本的 27%。

## GPU 的差異檢查點

- 版本組成一棵樹，根是目前的圖。`checkpoint` 只替根加上名稱，不複製任何東西。
- 有檢查點存在時，每個 pass 發布新圖後，舊圖改存成「如何從新圖重建舊圖」的差異紀錄。
- `restore` 沿樹走到目標，逐步重建並驗證 64-bit 檢查和，樹的方向跟著目前的圖翻轉。
- 沒有任何檢查點時，pass 完全不做額外工作，時間和顯存峰值不變。

紀錄大小取決於 pass 改了多少結構。`balance` 和 `rewrite -z` 幾乎重組全圖，紀錄接近完整複本；`resub`、`refactor`、`rewrite -d`、`fraig` 的紀錄小得多。在 RTX 4090 的 resyn2 暖鏈上，每條指令前都取檢查點時，紀錄總和是同數量完整複本的 27%–58%，鏈時間多 3%–10%；還原一步 0.3–6 ms，跨九個版本 4–190 ms（2026-12-09 的量測）。

細節見 [架構](Architecture#差異檢查點) 和規格的 [檢查點](https://github.com/swear01/AIG/blob/main/docs/architecture.md#檢查點) 一節。

## 典型用法

```text
read in.aig
checkpoint input
balance
rewrite
refactor
stats
checkpoint a
rewrite -z
refactor -z
stats
# 比 a 差就退回
restore a
resub -K 8 -N 2
stats
discard input
```
