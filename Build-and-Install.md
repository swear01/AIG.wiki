# 建置與安裝

`aig` 只有一種建置：CUDA 建置，在 Linux 上執行。

## 需要什麼

- 一張 NVIDIA GPU 和 CUDA Toolkit 13.5。設定時會檢查 `nvcc` 的版本；找不到 `nvcc` 時設定步驟直接失敗，沒有不含 CUDA 的建置。
- 支援 C++23 的編譯器。建置預設尋找 GCC 16.2 以上版本，因為程式用到的 C++23 功能在它上面測過；`nvcc` 用同一個編譯器當 host compiler。
- CMake 3.28 以上和 Ninja。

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
| `CMAKE_CUDA_ARCHITECTURES` | GPU 架構，預設 `89`（RTX 40 系列）。依你的顯示卡設定。 |
| `CMAKE_CXX_COMPILER` | 指定編譯器。 |
| `AIG_ALLOW_OTHER_COMPILER` | 允許 GCC 16 以外的編譯器，不保證可用。 |
| `AIG_WERROR` | 把警告當錯誤。 |

建置依序在 `PATH`、`CUDA_HOME`、`CUDA_PATH`、`/usr/local/cuda-13.5`、`/usr/local/cuda` 找 `nvcc`；都不在時，設定 `CUDACXX` 指向它。

## 測試

```sh
ctest --test-dir build --output-on-failure
```

測試涵蓋 AIGER 讀寫、規範化、cut、選擇、提交、各 pass、逐行協定、檢查點，以及 `tools/explore` 的 driver 和 MCP server。

`test_gpu_analysis` 檢查同一個輸入被多次引用時的扇出數和深度。`test_gpu_rewrite` 測試 64 葉和 65 葉的平衡樹排序分界。`test_gpu_sopbalance` 涵蓋最後一個 warp 只有一個節點的長鏈，以及 5 葉和 6 葉模式下的短 cut。

`command_loop_test` 檢查 `resyn2rs` 的 13 步順序、自動選擇扇出層數、明訂 `-F 0`、逐步限制深度，以及中途失敗時列出的已提交步驟。測試也涵蓋具名流程呼叫 `resyn2rs` 的情況。

`test_resub` 比對配對剪枝與完整列舉的結果，並檢查 cut 葉子的順序。`test_gpu_resub` 涵蓋混合真值表寬度和 32、33 條 AND 扇出邊的掃描邊界，也檢查寬視窗搜尋沒有候選時能否沿用結果，以及改變圖或選項後是否重新搜尋。另有測例確認追加回合沒改圖時，下一次搜尋仍按完整的反向層數檢查深度。

`test_gpu_followup` 涵蓋多個輸出以不同相位引用同一個根的情況，檢查重接與重建使用者索引後的輸出函數，也確認延後建索引時再次列根能找出變動的節點。根節點排序測試會逐項比對完整分組和尾組的結果，確認同鍵的根保留輸入順序。

需要 GPU 的測試在沒有 CUDA 裝置的機器上回報為略過（skipped），其餘照常執行，所以沒有 GPU 的機器也能建置並跑不需要裝置的測試。

有些測試用外部的 [ABC](https://github.com/berkeley-abc/abc) 檢查輸出和輸入是否等價。ABC 不是 `aig` 的依賴，也不是建置的輸入：測試在執行時找環境變數 `AIG_ABC` 指定的執行檔，沒有就找 `PATH` 上的 `abc`；都找不到時這些測試回報為略過。

## 互動使用

`aig` 不內建行編輯。需要歷史紀錄時用 `rlwrap aig`。用法見 [使用方式](Usage)。
