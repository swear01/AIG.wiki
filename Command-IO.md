# read、write、stats、run

## `read <input.aig>`

讀入組合 AIGER，接受 binary `.aig` 和 ASCII `.aag`。

- latch 數必須為 0；AIGER 1.9 的 B、C、J、F 欄位不為 0 時回報錯誤。循序電路要先切開 latch（例如 ABC 的 `comb`）。
- symbol 表和註解會被略過，PI／PO 只按順序對應。
- 讀入後整張圖轉成規範形式（去掉重複結構和用不到的節點，見 [架構](Architecture#圖在-gpu-上長什麼樣子)），所以 `stats` 看到的 AND 數可能比檔頭少。
- 圖上傳到 GPU 後，拓撲順序和深度在 GPU 上檢查與計算。
- 成功的 `read` 清除舊圖和**所有檢查點**，因為新圖的 PI 可能不同。失敗的 `read` 保留兩者。
- `--max-depth` 省略時的預設值，取最近一次 `read` 的深度和目前深度中較大的一個。
- 第一條用到 GPU 的指令另含 CUDA 初始化的時間。

## `write <output.aig>`

把目前的圖從 GPU 讀回，寫成 binary AIGER，不含 symbol 和註解。PI／PO 的順序與 `read` 時相同。

一般檔案（經過 symlink 時是它指向的檔案）先寫到同一目錄、只有擁有者可讀寫的獨佔暫存檔，改名前設成原檔的權限（新檔用 umask 下的一般權限），完成後才改名覆蓋：寫入失敗（例如磁碟滿）時回報錯誤，原有的檔案保持完整，也不留下暫存檔。目的地是裝置或管線（例如 `/dev/stdout`）時直接寫入。

## `stats`

```text
ands=<N> depth=<N> pis=<N> pos=<N> last_ms=<ms>
```

`last_ms` 是前一條指令的牆鐘毫秒數，含失敗的指令。`stats` 讀提交時已算好的摘要，不重新走訪圖，幾乎不花時間。

## `run`

為指令佇列保留。目前每條指令都立即執行，`run` 直接回 `ok`。
