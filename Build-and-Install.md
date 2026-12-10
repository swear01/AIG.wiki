# 建置與安裝

`aig` 只有一種建置：CUDA 建置，在 Linux 上執行。

## 需要什麼

- 一張 NVIDIA GPU 和 CUDA Toolkit。
- 支援 C++23 的編譯器。建置預設尋找 GCC 16，因為程式用到的 C++23 功能在它上面測過；CUDA Toolkit 要能用這個編譯器當 host compiler（GCC 16 需要 CUDA 13.4 以後的版本）。
- CMake 和 Ninja。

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
| `CMAKE_CUDA_ARCHITECTURES` | GPU 架構，例如 `89`（RTX 40 系列）。依你的顯示卡設定。 |
| `CMAKE_CXX_COMPILER` | 指定編譯器。 |
| `AIG_ALLOW_OTHER_COMPILER` | 允許 GCC 16 以外的編譯器，不保證可用。 |
| `AIG_WERROR` | 把警告當錯誤。 |

`nvcc` 不在 `PATH` 時，設定 `CUDACXX` 指向它。

## 測試

```sh
ctest --test-dir build --output-on-failure
```

每個測試是一支小型 C++ 執行檔，失敗時回傳非零值，不使用測試框架。測試涵蓋 AIGER 讀寫、規範化、cut、選擇、提交、各 pass、逐行協定、檢查點，以及 `tools/explore` 的 driver 和 MCP server。

有些測試用外部的 [ABC](https://github.com/berkeley-abc/abc) 檢查輸出和輸入是否等價。ABC 不是 `aig` 的依賴：找不到 `abc` 時這些測試自動略過。要跑它們，把 `abc` 放進 `PATH`，或用 `-DABC_EXECUTABLE=<路徑>` 指定。

## 互動使用

`aig` 不內建行編輯。需要歷史紀錄時用 `rlwrap aig`。用法見 [使用方式](Usage)。
