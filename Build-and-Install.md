# 建置與安裝

只支援 Linux。所有 C++ 與 CUDA host code 用 GCC 16.2 編譯，CUDA kernel 用 `nvcc`。

## 需求

| 項目 | 版本 | 說明 |
| --- | --- | --- |
| GCC | 16.2 | CMake 會在 `PATH` 找 `g++-16`。其他編譯器要加 `-DAIG_ALLOW_OTHER_COMPILER=ON`，不保證可用。 |
| CMake | ≥ 3.28 | 建議搭配 Ninja。 |
| CUDA Toolkit | 13.5 | 只有 GPU 建置需要。CUDA 13.4 起才支援 GCC 16 當 host compiler。`nvcc` 不在 `PATH` 時設 `CUDACXX`。 |
| GPU | 預設 `sm_89`（RTX 4090） | 其他架構用 `-DCMAKE_CUDA_ARCHITECTURES=<arch>`。 |
| ABC | `abc` 執行檔 | 只有 CEC 測試需要。不在 `PATH` 時用 `-DABC_EXECUTABLE=<path>` 指定。 |

CLI11 v2.7.2 和 CaDiCaL rel-3.1.0（只編 `fraig` 用的 citten）由 CMake FetchContent 依固定雜湊下載。引擎和 `aig` 執行檔沒有 Python 依賴；`tools/explore` 的 Python 測試只在找到 Python 3 時註冊。

## CPU 建置

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

CPU 建置只有 `--backend cpu`，沒有 `fraig` 和 `rewrite -d`。

## CUDA 建置

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DAIG_ENABLE_CUDA=ON
cmake --build build
```

建置結果是 `build/aig`。同一個執行檔可用 `--backend cpu` 或 `--backend gpu`，預設是 `cpu`。

## CMake 選項

| 選項 | 預設 | 用途 |
| --- | --- | --- |
| `AIG_ENABLE_CUDA` | `OFF` | 建置 GPU 後端、GPU 測試，以及 `fraig` 的 SAT 階段。 |
| `CMAKE_CUDA_ARCHITECTURES` | `89` | CUDA 目標架構。 |
| `ABC_EXECUTABLE` | 在 `PATH` 找 `abc` | ABC 執行檔路徑。CEC 測試找不到 ABC 時算失敗，不算略過。 |
| `AIG_ENABLE_CEC_TESTS` | `ON` | 只給沒有 ABC 的 CI 關閉。 |
| `AIG_WERROR` | `OFF` | 把警告當錯誤。CI 開啟。 |
| `AIG_ALLOW_OTHER_COMPILER` | `OFF` | 允許 GCC 16.2 以外的編譯器。 |

## 測試

```sh
ctest --test-dir build --output-on-failure
```

每個測試是一支小型 C++ 執行檔，失敗時回傳非零值，不使用測試框架。CUDA 建置另外包含 `test_gpu_*`。CEC 測試用 ABC 驗證輸出等價，規則見 [開發](Development#驗證規則)。

GitHub Actions 的 CI 只跑 CPU 建置，在 conda-forge 的 GCC 16.2 上以 `-DAIG_WERROR=ON -DAIG_ENABLE_CEC_TESTS=OFF` 執行。GPU 測試和 CEC 測試要在有 GPU 和 ABC 的機器上自己跑。

## 互動使用

`aig` 不內建行編輯。需要歷史紀錄時用 `rlwrap aig --backend gpu`。
