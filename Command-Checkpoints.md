# checkpoint、restore、discard、checkpoints

```text
checkpoint <name>
restore <name>
discard <name>
checkpoints
```

這組指令讓腳本或 LLM 在同一個 session 裡試錯：存下目前的圖，試一串指令，不好就退回去。

| 指令 | 作用 |
| --- | --- |
| `checkpoint NAME` | 以名稱記住目前的圖。名稱已存在時改指目前的圖。名稱只能用英數字、`_`、`-`、`.`，不以 `-` 開頭；其他名稱（例如含空白）在三個指令都回報錯誤。 |
| `restore NAME` | 讓這個檢查點成為目前的圖，和記住時逐位元相同。檢查點保留，可以重複還原。名稱不存在時回報 `no checkpoint named 'NAME'`。還原是全有或全無：途中失敗時，圖和所有檢查點回到還原前的樣子。 |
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
| `storage=delta` | 存成相對於相鄰版本的差異紀錄。 |
| `storage=full` | 完整複本（和相鄰版本沒有可共用的結構時）。 |
| 總計 `bytes` | 所有紀錄的總和，含沒有名稱但仍被需要的中間版本。 |
| `graph_bytes` | 目前的圖完整複製一份的大小（每節點 8 bytes 加每個 PO 4 bytes），可以拿來和 `bytes` 比。 |

## 花多少

- 檢查點存在 GPU 上，多數存成相對於相鄰版本的差異；差異不划算時存完整複本（`storage=full`）。
- 紀錄大小取決於中間的指令改了多少結構：`resub`、`refactor`、`rewrite -d`、`fraig` 之後的紀錄很小；`balance`、`rewrite -z` 幾乎重組全圖，紀錄接近完整複本。
- 沒有任何檢查點時，指令不做額外工作，時間和顯存都不受影響。
- 有檢查點時，每條指令多花一點時間建紀錄；`restore` 跨越的版本越多越久。

運作方式見 [架構：差異檢查點](Architecture#差異檢查點)。
