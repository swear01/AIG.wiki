# 使用方式

```text
aig [-f SCRIPT] [-t N]
```

| 選項 | 意義 |
| --- | --- |
| `-f`, `--file SCRIPT` | 批次模式：依序執行腳本，遇到第一個錯誤就停，並以非零狀態退出。 |
| （不帶 `-f`） | 互動模式：從 stdin 逐行讀指令。出錯後繼續等下一條；讀到 EOF 時，若曾有指令失敗就以非零狀態退出。 |
| `-t`, `--threads N` | CPU 執行緒上限，預設用程序可用的所有 CPU（CPU affinity 允許的數目，`taskset` 會縮小它）；N 超過可用數目時也只用可用的。只影響 `fraig` 的 SAT 階段，其他工作（包括讀入後的規範化）都在 GPU 上。 |
| `-h`, `--help` | 印出選項說明。 |

所有指令都在 GPU 上執行。輸出保證和輸入等價、無環、不超過深度上限；但 GPU 的 pass 不保證每次結果完全相同，同一個流程跑兩次，可能差幾個 AND 或一兩層深度。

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

每條最佳化指令都接受 `--max-depth D`。D 是全圖的邏輯層數上限，PI 和常數在第 0 層。

- 省略時，D 取「最近一次 `read` 的深度」和「目前深度」中較大的一個。所以放寬過一次之後，不帶參數的指令仍能執行。
- 指定的值只對這一條指令有效，不會延續。要一直放寬，每條都要寫。
- 指定值小於目前深度時，指令回報錯誤，不執行。
- 結果一定不超過 D。實作方式見 [架構：深度控制](Architecture#深度控制)。

要比較不同流程時，每條指令都明確傳入同一個 D，例如原始輸入的深度。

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

## 一個 session 裡試不同的流程

用檢查點分支：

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
```

指令說明見 [檢查點](Command-Checkpoints)。
