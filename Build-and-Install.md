# 建置與安裝

`aig` 只有一種建置：CUDA 建置，在 Linux 上執行。沒有 GPU 時可以只建 `aig-search`，見[只建 CPU 搜尋](#只建-cpu-搜尋)。

## 需要什麼

- 一張 NVIDIA GPU 和 CUDA Toolkit 13.5（`nvcc` 版本須為 13.5.x，其他版本設定時失敗）。找不到 `nvcc` 時設定步驟直接失敗。
- 支援 C++23 的編譯器。建置預設尋找 GCC 16.2 以上版本，因為程式用到的 C++23 功能在它上面測過；`nvcc` 用同一個編譯器當 host compiler。
- CMake 3.28 以上和 Ninja。
- OpenMP（設定時必須找得到）。跑 `tools/explore` 的測試需要 Python 3。

其他依賴（命令列解析用的 CLI11、`fraig` 的 SAT 求解用的 CaDiCaL）在設定時由 CMake 自動下載，版本固定。

## 建置

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
```

結果是 `build/aig`。

常用的 CMake 選項：

| 選項 | 用途 |
| --- | --- |
| `CMAKE_CUDA_ARCHITECTURES` | GPU 架構，預設 `89`（RTX 40 系列）；設了環境變數 `CUDAARCHS` 時以它為準。依你的顯示卡設定。 |
| `CMAKE_CXX_COMPILER` | 指定編譯器。 |
| `AIG_ALLOW_OTHER_COMPILER` | 允許 GCC 16 以外的編譯器，不保證可用。 |
| `AIG_WERROR` | 把警告當錯誤。 |

建置依序在 `CUDA_HOME`、`CUDA_PATH` 下的 `bin`、`PATH`、`/usr/local/cuda-13.5`、`/usr/local/cuda` 找 `nvcc`；都不在時，設定 `CUDACXX`（或 `-DCMAKE_CUDA_COMPILER`）指向它。

## 只建 CPU 搜尋

```sh
cmake -S . -B build-cpu -G Ninja -DAIG_CPU_ONLY=ON -DCMAKE_BUILD_TYPE=Release
ninja -C build-cpu
```

結果是 `build-cpu/src/search/aig-search`（用法見 [CPU-Search](CPU-Search)）和主機端測試。不需要 CUDA，也不下載依賴。預設針對這台機器的指令集編譯；要給別台機器用時加 `-DAIG_SEARCH_NATIVE=OFF`，會慢一些。

## 測試

```sh
ctest --test-dir build --output-on-failure
```

測試涵蓋 AIGER 讀寫、規範化、cut、選擇、提交、各 pass、逐行協定、檢查點，以及 `tools/explore` 的 driver 和 MCP server。

測試依領域分組：

- 主機端：AIGER 讀寫、規範化、NPN 子圖庫與 `test_resub`（配對剪枝對照完整列舉）。
- CPU 搜尋：`search_test` 逐步檢查等價、深度、面積與重現性，`search_cli_test` 檢查命令列。
- 需要 GPU（`test_gpu_*`）：分析、`rewrite`、`refactor`、`resub`、`fraig`、`rewrite -d`／`cover`、`rewire`、選擇與追加回合、檢查點，每個 pass 都和主機端的參考實作或等價檢查對照。
- 命令列：`command_loop_test` 以假引擎檢查逐行協定，包括 `resyn2rs` 的 13 步順序、自動選擇扇出層數、逐步限制深度，以及中途失敗時列出的已提交步驟，也涵蓋呼叫 `resyn2rs` 的具名流程；`aig_binary_test` 與 `refactor_test` 跑真正的 `aig` 執行檔。
- `wiki_command_help`：確認 `tools/wiki/command-help.sh` 能從各指令的 `-h` 產生 `Command-Help` 頁。
- `explore_driver_test`：`tools/explore` 的 driver 與 MCP server。

需要 GPU 的測試在沒有 CUDA 裝置的機器上回報為略過（skipped），其餘照常執行，所以沒有 GPU 的機器也能建置並跑不需要裝置的測試。

有些測試用外部的 [ABC](https://github.com/berkeley-abc/abc) 檢查輸出和輸入是否等價。ABC 不是 `aig` 的依賴，也不是建置的輸入：測試在執行時找環境變數 `AIG_ABC` 指定的執行檔，沒有就找 `PATH` 上的 `abc`；都找不到時這些測試回報為略過。

## 互動使用

`aig` 不內建行編輯。需要歷史紀錄時用 `rlwrap aig`。用法見 [使用方式](Usage)。
