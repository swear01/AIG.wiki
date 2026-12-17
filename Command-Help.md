# 指令說明（自動產生）

這一頁由 `tools/wiki/command-help.sh` 從 `aig` 執行檔產生，內容是每個指令 `-h` 的原文。不要手動修改；旗標變動時重新產生。

產生時的原始碼 commit 為 `cd90b40`。各指令的白話說明見 [指令總覽](Command-Reference)。

每個指令一節；只代表其他指令的名稱列在最後的「別名」一節。

## aig

```text
AIG optimizer


aig [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
  -f,     --file TEXT         Run commands from a script (batch mode)
  -t,     --threads UINT:POSITIVE 
                              Maximum CPU threads of the fraig SAT stage (default: all
                              available)
```

## read

```text
Read a combinational AIGER file


read [OPTIONS] input


POSITIONALS:
  input TEXT REQUIRED         Input .aig/.aag file

OPTIONS:
  -h,     --help              Print this help message and exit
```

## rewrite

```text
One round of single-output rewriting


rewrite [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit
          --rounds UINT       Rounds in this command (default 1; 0 = until no AND is removed,
                              or with -d until
                              the depth no longer drops)
  -z,     --zero-gain Excludes: --depth 
                              Also accept replacements that remove no AND (ABC rewrite -z)
  -d,     --depth Excludes: --zero-gain 
                              Lower the depth instead: balanced sums of products over 4- to
                              6-input cuts (ABC if -g)
          --relax UINT Needs: --depth 
                              With -d: levels allowed above the best depth the restructuring
                              reaches (default 0)
  -K UINT:UINT in [4 - 6] Needs: --depth 
                              With -d: leaves of a cut, 4 to 6 (default 4; ABC if -g -K)
  -C UINT:UINT in [2 - 16] Needs: --depth 
                              With -d -K 5|6: cuts a node keeps, its own AND included, 2 to 16
                              (default 8; ABC if -C)
  -v Needs: --depth           With -d: print the counts and times of every round when the
                              command ends
```

## rewrite_pair

```text
One round of two-output joint rewriting


rewrite_pair [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit
          --max-candidates UINT 
                              Total candidate budget
```

## cover

```text
Rebuild the graph from a 4-input cut cover with the fewest cuts under the depth
limit


cover [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit
  -v                          Print the counts and times when the command ends
```

## balance

別名：`b`

```text
Rebalance AND trees


balance [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit
  -l                          Allow sharing across levels within the global depth limit
```

## refactor

```text
Factor single-output cuts


refactor [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
  -N UINT:UINT in [2 - 12]    Maximum cut leaves (2 to 12, default 10)
          --max-depth UINT    Global logic depth limit
  -z                          Also accept replacements that remove no AND
  -l                          Allow depth growth within the global limit
```

## dcrefactor

```text
Factor single-output cuts over their satisfiability don't-cares


dcrefactor [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
  -N UINT:UINT in [2 - 12]    Maximum cut leaves (2 to 12, default 10)
  -S UINT:UINT in [6 - 16]    Leaves of the window that proves which leaf values occur, cut
                              leaves included
                              (6 to 16, default 12; a cut with S or more leaves is factored
                              exactly)
          --max-depth UINT    Global logic depth limit
  -z                          Also accept replacements that remove no AND
  -l                          Allow depth growth within the global limit
```

## run

```text
Execute queued rewrites


run [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
```

## stats

```text
Report AND count and depth


stats [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
```

## write

```text
Write the current AIG as binary AIGER


write [OPTIONS] output


POSITIONALS:
  output TEXT REQUIRED        Output .aig file

OPTIONS:
  -h,     --help              Print this help message and exit
```

## resub

```text
One round of Boolean resubstitution


resub [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
  -K UINT:INT in [4 - 12]     Maximum cut leaves (4 to 12, default 8)
  -N UINT:INT in [0 - 2]      Maximum added ANDs (0 to 2, default 1)
          --max-depth UINT    Global logic depth limit
  -z,     --zero-gain         Also accept replacements with zero AND gain
  -l                          Also forbid increasing the level of any replaced root
  -F UINT:INT in [0 - 9]      Fanout levels of observability don't-cares (0 to 9, default 0 =
                              none)
```

## fraig

```text
Merge functionally equivalent nodes, each merge proven


fraig [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
  -K UINT:INT in [2 - 16]     Leaf limit of a proof window (2 to 16, default 16)
  -N UINT:INT in [1 - 1024]   ANDs a window may expand (1 to 1024, default 256)
  -W UINT:INT in [1 - 4096]   Random simulation words per round (1 to 4096, default 64)
          --rounds UINT       Rounds in this command (default 0 = until a round proves no
                              merge)
  -C UINT:UINT in [0 - 1073741824] 
                              Conflict limit of the CPU SAT stage for the pairs the device
                              leaves open;
                              calls start at a tenth of it (default 100000; 0 = no SAT stage)
          --max-depth UINT    Global logic depth limit
  -v                          Print the counts and times of every round when the command ends
```

## rewire

```text
Windowed redundancy addition and removal: add fanins that the window's care
set allows, then drop every fanin it no longer needs


rewire [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
  -K UINT:INT in [6 - 16]     Leaf limit of a window (6 to 16, default 11)
  -N UINT:INT in [3 - 2048]   ANDs a window may hold (3 to 2048, default 96)
  -F UINT:INT in [2 - 12]     Fanin limit of a multi-input AND (2 to 12, default 8)
  -G UINT:INT in [0 - 8]      Fanins added to one node per move (0 to 8, default 4)
  -L UINT                     Only add fanins within this many edges of the node (default 0 =
                              whole window; larger than the window is capped at the window)
  -I UINT                     Window rounds (default 10)
  -M UINT                     Move limit per window and round (default 2000)
  -P UINT                     Stop a chain after P times its supernodes of rejected moves in a
                              row (default 20; 0 = always run all M moves)
  -C UINT:INT in [1 - 64]     Independent chains per window, best kept (1 to 64, default 1)
  -S UINT                     Random seed (default 1)
  -T FLOAT                    Start no round after this many seconds (default 0 = no limit)
          --max-depth UINT    Global logic depth limit
  -v                          Print the counts and times of every round when the command ends
```

## checkpoint

```text
Remember the current graph under a name


checkpoint [OPTIONS] name


POSITIONALS:
  name TEXT REQUIRED          Checkpoint name: letters, digits, '_', '-' and '.', not starting
                              with '-'

OPTIONS:
  -h,     --help              Print this help message and exit
```

## restore

```text
Make a checkpoint the current graph


restore [OPTIONS] name


POSITIONALS:
  name TEXT REQUIRED          Checkpoint name: letters, digits, '_', '-' and '.', not starting
                              with '-'

OPTIONS:
  -h,     --help              Print this help message and exit
```

## discard

```text
Forget a checkpoint


discard [OPTIONS] name


POSITIONALS:
  name TEXT REQUIRED          Checkpoint name: letters, digits, '_', '-' and '.', not starting
                              with '-'

OPTIONS:
  -h,     --help              Print this help message and exit
```

## checkpoints

```text
List checkpoints and their memory


checkpoints [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
```

## 別名

別名可代表另一個指令，或依序執行多個指令。

| 別名 | 等於 |
| --- | --- |
| `b` | `balance` |

### resyn2rs

指令順序與選項見 [指令總覽](Command-Reference#別名)。

```text
Run the balance, rewrite, refactor and resubstitution sequence


resyn2rs [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --compact           Run 13 passes with resub -N 2. Unless -F is given, start at -F 2
                              and switch to -F 3 if the first resub removes more ANDs than the
                              following rewrite
          --max-depth UINT    Global logic depth limit for every pass (default: the depth each
                              pass starts from)
  -F UINT:INT in [0 - 9]      Fix observability don't-care levels for every resub (0 to 9,
                              default 0 without --compact)
```

### kick3

指令順序與選項見 [指令總覽](Command-Reference#別名)。

```text
resyn2rs, then three rounds of depth kick, area recovery and fraig: fewest ANDs


kick3 [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit for every step (default: the depth each
                              step starts from)

Steps: resyn2rs -F 3; rewrite -d --relax 4; resyn2rs -F 3; refactor -z -N 6;
resub -z -K 6; resyn2rs -F 3; fraig; resyn2rs -F 3; rewrite -z; refactor -z;
rewrite -z; resyn2rs -F 3; rewrite -d --relax 4; resyn2rs -F 3; refactor -z -N
6; resub -z -K 6; resyn2rs -F 3; fraig; resyn2rs -F 3; rewrite -z; refactor -z;
rewrite -z; resyn2rs -F 3; rewrite -d --relax 2; resyn2rs -F 3; refactor -z -N
6; resub -z -K 6; resyn2rs -F 3; fraig; resyn2rs -F 3
```

### qualrs

指令順序與選項見 [指令總覽](Command-Reference#別名)。

```text
resyn2rs, fraig, a depth kick and two more resyn2rs: fewer ANDs and levels


qualrs [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit for every step (default: the depth each
                              step starts from)

Steps: resyn2rs; fraig; rewrite -d --relax 1; resyn2rs; resyn2rs
```

### depthrs

指令順序與選項見 [指令總覽](Command-Reference#別名)。

```text
resyn2rs, depth restructuring until the depth stops dropping, then resyn2rs


depthrs [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit for every step (default: the depth each
                              step starts from)

Steps: resyn2rs; rewrite -d --rounds 0; resyn2rs
```

### cleanrs

指令順序與選項見 [指令總覽](Command-Reference#別名)。

```text
resyn2rs followed by a cheap sharing cleanup


cleanrs [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit for every step (default: the depth each
                              step starts from)

Steps: resyn2rs; refactor; rewrite -z; balance
```

### polish

指令順序與選項見 [指令總覽](Command-Reference#別名)。

```text
Area polish within the depth the flow starts from; rerun it until ANDs stop
falling


polish [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --max-depth UINT    Global logic depth limit for every step (default: the depth the
                              flow starts from)

Steps: resyn2rs -F 2; resub -K 12 -N 2 -F 4; rewrite -z; refactor -z -N 12;
resub -K 10 -N 2 -F 2 -z
```
