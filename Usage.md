# 使用方式

```text
aig [-f SCRIPT] [-t N] [--backend cpu|gpu]
```

| 選項 | 意義 |
| --- | --- |
| `-f`, `--file SCRIPT` | 批次模式：依序執行腳本，遇到第一個錯誤就停，並以非零狀態退出。 |
| （不帶 `-f`） | 互動模式：從 stdin 逐行讀指令。錯誤後繼續等下一條；讀到 EOF 時，若曾有指令失敗就以非零狀態退出。 |
| `-t`, `--threads N` | CPU 執行緒上限，N 為正整數，預設用程序可用的所有 CPU。影響 CPU 後端的各 pass，以及 GPU 後端 `fraig` 的 SAT 階段。 |
| `--backend cpu\|gpu` | 在程序啟動時選定，預設 `cpu`。`gpu` 需要 CUDA 建置。 |
| `-h`, `--help` | 印出選項說明。 |

## 兩個後端

| | `--backend cpu` | `--backend gpu` |
| --- | --- | --- |
| 用途 | 單核與多核的參考實作 | 主要的最佳化後端 |
| 圖放在哪 | 主機記憶體 | 顯示卡；整個 session 都留在裝置上 |
| `balance`、`rewrite`、`rewrite -z`、`refactor`、`resub`、`resyn2rs` | 有 | 有 |
| `rewrite -d`、`fraig` | 沒有，回報 `rewrite -d requires --backend gpu`、`fraig requires --backend gpu` | 有 |
| 檢查點 | 主機上的完整複本 | 裝置上的差異紀錄 |

GPU 後端不會因為圖的大小、形狀或參數改走 CPU。唯一在 CPU 上跑的是 `fraig` 的 SAT 階段，它只處理 GPU 證明留下的少數候選對，並用全部 CPU 執行緒（或 `-t`）平行求解。兩個後端的輸出不要求逐位元相同，只要求等價、無環、守住深度上限。GPU 的 pass 也不保證每次執行結果相同。

## 腳本與指令格式

- 每行一條指令，第一個 token 是指令名稱，其餘是參數。
- 空白行和以 `#` 起頭的行會被略過，**不會**印出 `ok`。
- 參數以空白分隔。含空白的路徑用雙引號：`read "my dir/in.aig"`。
- 沒有 shell 跳脫，也沒有變數或迴圈。
- 每個指令都接受 `-h`，會印出它的說明，接著印 `ok`。

## 逐行協定

這是 LLM、腳本和其他程式驅動 `aig` 時要依賴的部分。

1. 每條指令結束時，stdout 剛好印一行結束標記：成功是 `ok`，失敗是 `error: <訊息>`。訊息一定在同一行。
2. 指令本身的輸出（例如 `stats`、`checkpoints`、`-v` 的報告）都在結束標記之前。
3. 印出結束標記後立即 flush stdout。讀取端只要讀到 `ok` 或 `error:` 開頭的行，就知道這條指令完成了。
4. 只有 stdin 是終端機時，才在 **stderr** 印提示字元 `aig> `。用管線驅動時 stdout 只有指令輸出和標記。
5. 錯誤不會改變目前的圖：失敗的 pass 不發布結果，已發布的圖保持可讀、可再試。
6. 尚未 `read` 時，其他指令都回報 `error: no AIG loaded`。
7. stdin 結束時，`aig` 先完成尚待提交的工作再退出，不另外印標記。收尾失敗時錯誤寫到 stderr，並以非零狀態退出。

實際的互動紀錄（GPU 後端，ethernet）：

```text
$ printf 'stats\nread ethernet.aig\nstats\nbalance --max-depth 5\ncheckpoint a\nrewrite\nstats\ncheckpoints\nrestore nope\n' \
    | aig --backend gpu; echo "exit=$?"
error: no AIG loaded
ok
ands=69684 depth=32 pis=10642 pos=10659 last_ms=3.356
ok
error: --max-depth 5 is below the current depth 32
ok
ok
ands=52964 depth=30 pis=10642 pos=10659 last_ms=14.829
ok
checkpoint name=a ands=69684 depth=32 bytes=375672 storage=delta
checkpoints count=1 bytes=375672 graph_bytes=551492
ok
error: no checkpoint named 'nope'
exit=1
```

`read` 的 `last_ms` 3.4 ms 是讀檔與上傳；`rewrite` 一輪 14.8 ms。退出碼是 1，因為途中有指令失敗。

`stats` 的格式固定是一行：

```text
ands=<N> depth=<N> pis=<N> pos=<N> last_ms=<ms>
```

`last_ms` 是**前一條**指令（含失敗的指令）從讀入到結束的牆鐘毫秒數，小數三位；第一條指令之前是 0。所以要量一個 pass 的時間，就在它後面接 `stats`。

`checkpoints` 的格式見 [檢查點指令](Command-Checkpoints)。

## 深度上限 `--max-depth`

所有改寫指令都接受 `--max-depth D`，D 是全圖的邏輯層數上限（PI 和常數為第 0 層）。

- 省略時，D 取 `max(最近一次 read 的深度, 目前深度)`。所以放寬過一次之後，不帶參數的指令仍能執行。
- 指定值只對這一條指令有效，不會延續到後面的指令。要持續放寬，每條都要指定。
- 指定值小於目前深度時，指令回報錯誤，不執行。
- 候選先用快照上的 required level 過濾，提交後再以實際 PO 深度驗證。超過上限時，引擎丟掉造成超限的替換、重建，不會發布超限的圖。

要比較品質時，對每個 pass 都明確傳入同一個 D，例如原始輸入的深度。

## 例子

批次跑 resyn2，並在每步後量時間：

```text
read in.aig
balance --max-depth 162
stats
rewrite --max-depth 162
stats
...
write out.aig
```

互動驅動（Python）：

```python
import subprocess
p = subprocess.Popen(["aig", "--backend", "gpu"], stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True)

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

不要送空白行或註解行給互動程序，因為它們沒有回應，讀取端會一直等。repo 內的 `tools/explore/aigdriver.py` 是完整的驅動程式，加上逾時、trace 和檢查點，見 [LLM 介面](LLM-Interface)。
