# read、write、stats、run

## `read <input.aig>`

讀入組合 AIGER。接受 binary `.aig` 和 ASCII `.aag`。

- latch 數必須為 0。AIGER 1.9 的 B、C、J、F 欄位不為 0 時回報錯誤。循序電路要先切開 latch（例如 ABC 的 `comb`）。
- symbol 表和註解會被略過，PI／PO 只按順序對應。
- 讀入後整張圖轉成規範順序（照 ABC `Gia_ManRehash` 加 `Gia_ManCleanup` 的做法），所以 `stats` 看到的 AND 數可能比檔頭少。
- 成功的 `read` 清除舊圖和**所有檢查點**，因為新圖的 PI 可能不同。失敗的 `read` 保留兩者。
- `--max-depth` 省略時的預設值，取自最近一次 `read` 的深度。
- GPU 後端在 `read` 時上傳圖；第一條 GPU 指令另含約 0.2 s 的 CUDA 初始化。

## `write <output.aig>`

把目前的圖寫成 binary AIGER，不含 symbol 和註解。PI／PO 的順序與 `read` 時相同。GPU 後端從裝置上的最新快照讀回。

## `stats`

```text
ands=<N> depth=<N> pis=<N> pos=<N> last_ms=<ms>
```

`last_ms` 是前一條指令的牆鐘毫秒數，含失敗的指令。`stats` 讀的是提交時算好的摘要，不重新走訪圖，幾乎不花時間。

## `run`

為第二階段的指令佇列保留。目前每條指令都立即執行，沒有佇列，`run` 直接回 `ok`。

## 例子

```text
read in.aig
stats
write out.aig
```
