# 小型電路的 CPU 搜尋

`aig-search` 是獨立於 `aig` 的執行檔，不需要 GPU。它適合最多 20 個輸入、幾十到幾千個 AND 的電路，從一張以上功能相同的 AIGER 出發，找出整條深度對 AND 數的前緣。

## 使用

```sh
aig-search --out front --cpu 600 --threads 4 --seed 1 start*.aig
```

每個深度寫一個 `front/<深度>.aig`，stdout 每行是 `<深度> <AND 數> <檔名>`。只列出比所有更淺的電路都小的電路。起點的功能不同時會報錯。

| 選項 | 用途 |
| --- | --- |
| `--cpu S`、`--wall S` | 用掉 S 秒 CPU 或經過 S 秒後停止。 |
| `--epochs N` | 交換 N 次後停止。以上三項至少要給一項。 |
| `--threads N` | 執行緒數，預設 1。 |
| `--seed N` | 亂數種子，預設 1。 |
| `--max-depth N` | 不以更深的電路為目標，預設 64。全部都更深時，先往這個深度靠近。 |
| `--epoch-ms X` | 每個執行緒兩次交換之間的估計工作量，預設 500。 |
| `--set NAME=X` | 修改一個搜尋參數。`--settings` 列出名稱與預設值。 |

起點越多樣越好，可以放同一個函數的不同架構。

## 重現

相同的起點、選項和種子，加上 `--epochs` 指定同樣的交換次數，結果逐位元相同。用 `--cpu` 或 `--wall` 停止時，交換次數印在 stderr 的 `epochs`。

## 內部做法

候選先在一小份樣式上篩選，再用全部輸入樣式核對；寫檔前重新模擬一次。改寫方式、時間分配與多執行緒的交換見[架構規格](https://github.com/swear01/AIG/blob/main/docs/architecture.md#cpu-小型電路搜尋)。
