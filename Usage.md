# 使用方式

```text
aig [-f SCRIPT] [-t N]
```

| 選項 | 意義 |
| --- | --- |
| `-f`, `--file SCRIPT` | 批次模式：依序執行腳本，遇到第一個錯誤就停，並以非零狀態退出。 |
| （不帶 `-f`） | 互動模式：從 stdin 逐行讀指令。出錯後繼續等下一條；讀到 EOF 時，若曾有指令失敗就以非零狀態退出。 |
| `-t`, `--threads N` | CPU 執行緒上限，預設用程序可用的所有 CPU（CPU affinity 允許的數目，`taskset` 會縮小它）；N 超過可用數目時也只用可用的。只限制 `fraig` 的 SAT 階段。`rewire` 選取與重建 window 會用程序可用的 CPU，不受 `-t` 限制。 |
| `-h`, `--help` | 印出選項說明。 |

最佳化需要 CUDA。輸出保證和輸入等價、無環、不超過深度上限；但 GPU 的 pass 不保證每次結果完全相同，同一個流程跑兩次，可能差幾個 AND 或一兩層深度。

## 腳本格式

- 每行一條指令，第一個 token 是指令名稱，其餘是參數。
- 空白行和以 `#` 起頭的行會被略過，**不會**印出 `ok`。
- 參數以空白分隔；含空白的路徑用雙引號：`read "my dir/in.aig"`。
- 沒有變數、迴圈或 shell 跳脫。
- 每個指令都接受 `-h`，印出它的說明，接著印 `ok`。

指令清單見 [指令總覽](Command-Reference)。

## 逐行協定

腳本、LLM 和其他程式驅動 `aig` 時，依賴的就是這幾條規則：

1. 每條指令結束時，stdout 剛好印一行結束標記：成功是 `ok`，失敗是 `error: <訊息>`。訊息一定在同一行。
2. 指令本身的輸出（例如 `stats`、`checkpoints`、`-v` 的報告）都在結束標記之前。
3. 印出結束標記後立即 flush stdout。讀取端只要讀到 `ok` 或 `error:` 開頭的行，就知道這條指令完成了。
4. 只有 stdin 是終端機時，才在 **stderr** 印提示字元 `aig> `。用管線驅動時，stdout 只有指令輸出和標記。
5. 失敗的指令不改變目前的圖：上一次成功的結果保持可讀、可再試。唯一的例外是由多個 pass 組成的 `resyn2rs` 與具名流程：某一步失敗時，之前已提交的步驟保留，並在錯誤標記前各印一行 `committed <指令>`，例如 `committed balance --max-depth 7`；把這些指令依序單獨執行，就能重現目前的圖。
6. 還沒 `read` 時，`checkpoints` 回報空清單，其他指令都回報錯誤。
7. 路徑含空白時用雙引號括起，例如 `write "out dir/x.aig"`；沒有跳脫字元，所以路徑本身不能含雙引號。
8. stdin 結束時，`aig` 直接退出，不另外印標記。

一段互動的樣子：

```text
$ printf 'stats\nread in.aig\nstats\nbalance --max-depth 5\nrewrite\nstats\nrestore nope\n' | aig; echo "exit=$?"
error: no AIG loaded
ok
ands=69684 depth=32 pis=10642 pos=10659 last_ms=3.356
ok
error: --max-depth 5 is below the current depth 32
ok
ands=52964 depth=30 pis=10642 pos=10659 last_ms=14.829
ok
error: no checkpoint named 'nope'
exit=1
```

退出碼是 1，因為途中有指令失敗。

## `stats` 與計時

```text
ands=<N> depth=<N> pis=<N> pos=<N> last_ms=<ms>
```

`last_ms` 是**前一條**指令（含失敗的）從讀入到結束的牆鐘毫秒數；第一條指令之前是 0。要量某個 pass 的時間，就在它後面接 `stats`。完整的量測方法見 [效能量測與結果](Benchmarks#怎麼量)。

## 深度上限 `--max-depth`

最佳化指令接受 `--max-depth D`。D 是全圖的邏輯層數上限，PI 和常數在第 0 層。

- 省略時，D 取「最近一次 `read` 的深度」和「目前深度」中較大的一個。所以放寬過一次之後，不帶參數的指令仍能執行。
- 指定的值只對這一條指令有效，不會延續。要一直放寬，每條都要寫。
- 指定值小於目前深度時，指令回報錯誤，不執行。
- 結果一定不超過 D。實作方式見 [架構：深度控制](Architecture#深度控制)。

`resyn2rs` 省略 D 時，每一步都守住該步開始時的深度。`refactor` 和 `dcrefactor` 預設也守住當前深度，只有加 `-l` 才能用到較寬的上限。`resub -l` 則加上更嚴格的限制，連個別替換根都不能變深。

要比較固定深度預算下的面積，先確認兩條流程的起點都符合 D，再對每一步傳入相同的 D。

## 讓程式驅動 `aig`

保持一個互動程序開著，一條條送指令。Python 的最小例子：

```python
import subprocess
p = subprocess.Popen(["aig"], stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True)

def cmd(line):
    p.stdin.write(line + "\n"); p.stdin.flush()
    out = []
    while True:
        l = p.stdout.readline()
        if l == "":
            raise RuntimeError("aig exited")
        l = l.rstrip("\n")
        if l == "ok":
            return out
        if l.startswith("error: "):
            raise RuntimeError(l)
        out.append(l)

cmd("read in.aig")
cmd("rewrite -z")
print(cmd("stats"))   # ['ands=... depth=... pis=... pos=... last_ms=...']
```

不要送空白行或註解行給互動程序，它們沒有回應，讀取端會一直等。repo 的 `tools/explore/aigdriver.py` 是完整的 driver，加上逾時、trace 和檢查點，見 [LLM 介面](LLM-Interface)。

## 比較標準與精簡流程

想用較少步驟搜尋較小的圖時，可從同一份輸入比較 `resyn2rs` 和 `resyn2rs --compact`。下例用檢查點保留輸入，兩次 `stats` 各自量到一整條流程的時間。

```text
read in.aig
checkpoint input
resyn2rs
stats
restore input
resyn2rs --compact
stats
discard input
```

先看兩次 `depth` 是否符合目標，再比較 `ands` 和 `last_ms`。要保留兩個結果，可在兩次 `stats` 後分別加上 `write standard.aig` 和 `write compact.aig`。同名檔案會被覆寫。

標準流程跑 18 步，預設關閉可觀察性 don't-care 搜尋。精簡流程跑 13 步，會根據第一次 `resub` 和隨後 `rewrite` 的 AND 降幅決定後續搜尋範圍。要固定範圍可用 `resyn2rs --compact -F 3`，四次搜尋都看三層扇出。用 `-F 0` 可全部關閉。完整步驟見[指令總覽](Command-Reference#別名)。

## 用同一個起點比較兩條流程

先跑一次 `resyn2rs`，記下 AND 數和深度，再從同一張圖各試一次。下面腳本會寫出兩份候選檔，請先確認輸出檔名可以覆寫。

```text
read in.aig
resyn2rs
stats
checkpoint base
rewrite -d -K 6 -C 8 -v
resyn2rs
stats
write depth.aig
restore base
resub -K 8 -N 2
refactor -z
stats
write area.aig
discard base
```

- **深度優先**時看 `depth.aig`。`rewrite -d` 可能增加 AND，後面的 `resyn2rs` 嘗試收回面積。只想先快速試一次時，可把這行換成 `rewrite -d -v`。
- **面積優先**時看 `area.aig`。`resub` 可能用掉先前省下的深度。若要守住基準深度，請把第一行 `stats` 的 `depth` 數值帶入 `resub` 的 `--max-depth`。
- **選結果**時連基準一起比較。先排除超過目標深度的圖，再比 AND 數。腳本不會自動選優。要保留基準檔可在 `checkpoint base` 前加 `write base.aig`。

`stats` 只計前一條指令。要量每條路線的耗時，請在每個 pass 後面各放一個 `stats`，只加總最佳化指令的 `last_ms`。比較時先暖跑一次，再從相同檢查點重跑多次取中位數。若兩份 AIGER 位元組不同，可用 ABC 的 `cec in.aig depth.aig` 與 `cec in.aig area.aig` 分別對原始輸入驗證。

## 顯存有限時怎麼調

| 情境 | 可以先試 | 取捨 |
| --- | --- | --- |
| 降深度 | 先試 `rewrite -d`，需要更寬的 cut 再試 `rewrite -d -K 6 -C 4` | 每多保留一個 cut，`-K 5` 每個 AND 多用 24 bytes，`-K 6` 多用 32 bytes。降低 `-C` 會減少候選。 |
| 重接 window | 先用 `rewire -I 1 -C 1 -K 11 -v`，觀察單輪收益 | `-C` 是獨立搜尋鏈數。`-K` 增加一，最大真值表加倍。`-M` 和 `-I` 主要控制時間。 |
| 多個分支 | 用 `checkpoints` 查紀錄大小，用 `discard NAME` 放掉已不用的名稱 | 總計 `bytes` 只含檢查點紀錄，其他分支仍可能引用中間版本。 |
| 同時跑多條流程 | 減少同張卡上的常駐程序，優先在同一個程序內切換分支 | 每個程序都有 CUDA context 與工作區。即使命令輪流執行，常駐配置仍會重疊。 |

更多細節見[檢查點](Command-Checkpoints)與[各 pass 的做法](Architecture-Passes)。
