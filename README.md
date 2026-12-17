# ISPD2026_benchmarks

[ISPD 2026 Post-Placement Buffering and Sizing Contest](https://github.com/ABKGroup/ISPD26-Contest)（UCSD、復旦大學、POSTECH 主辦）的官方測資。題目是在 detailed placement 完成後做 buffering 和 gate sizing：在 PDN、placement 阻擋區、固定 macro 和 I/O 等實際限制下改善時序、修正 ERC 違規（max capacitance、max slew、max fanout），評分還會計入功耗、cell 位移、global routing 壅塞和執行時間。測資用 ASAP7 7nm 製程和 7.5T 多 VT 元件庫，共 12 個設計（8 個公開、4 個賽後公開的 hidden），規模從約 1.5 萬到 140 萬個 instance。

12 個測資檔是 2026-12-17 從[官方測資下載頁](https://vlsicad.ucsd.edu/ISPD26-Contest/ispd26.html)取得；ASAP7 平台檔、比賽說明 PDF 和 `LICENSE` 取自[官方 GitHub repo](https://github.com/ABKGroup/ISPD26-Contest)（`main` 分支 commit `f7b29d2`，2026-05-03）。內容都沒有修改。超過 49 MiB 的檔案切成分割檔，用一般 git 存放，clone 時不需要 Git LFS。

## 測資

| 檔案（`Benchmarks/` 底下） | 類別 | 時脈週期／utilization | instance 數 | 說明 | 大小 |
|---|---|---|---|---|---|
| `aes_cipher_top.tar.gz` | 公開 | 250 ps／0.40 | 14,635 | 沒有 macro | 0.90 MB |
| `aes_cipher_top_v2.tar.gz` | 公開 | 200 ps／0.40 | 15,291 | 沒有 macro，加了 soft placement blockage | 0.94 MB |
| `jpeg_encoder.tar.gz` | 公開 | 350 ps／0.70 | 44,217 | 沒有 macro | 2.70 MB |
| `jpeg_encoder_v2.tar.gz` | 公開 | 450 ps／0.65 | 54,644 | 沒有 macro，加了 soft placement blockage | 3.32 MB |
| `ariane.tar.gz` | 公開 | 900 ps／0.30 | 132,952 | 有 SRAM macro | 9.58 MB |
| `ariane_v2.tar.gz` | 公開 | 950 ps／0.45 | 195,113 | 有 SRAM macro，加了 soft placement blockage | 12.51 MB |
| `bsg_chip.tar.gz.part00`～`.part01` | 公開 | 1200 ps／0.30 | 901,950 | 有 SRAM macro | 67.70 MB |
| `bsg_chip_v2.tar.gz.part00`～`.part01` | 公開 | 1300 ps／0.50 | 1,378,521 | 有 SRAM macro，加了 soft placement blockage | 95.23 MB |
| `ariane_h1.tar.gz` | hidden | 800 ps／0.60 | 129,452 | 有 SRAM macro | 6.05 MB |
| `ariane_h2.tar.gz` | hidden | 850 ps／0.50 | 141,162 | 有 SRAM macro | 6.53 MB |
| `bsg_chip_h1.tar.gz` | hidden | 1150 ps／0.50 | 889,215 | 有 SRAM macro | 43.05 MB |
| `bsg_chip_h2.tar.gz` | hidden | 1250 ps／0.50 | 844,180 | 有 SRAM macro | 41.76 MB |

instance 數是 DEF 裡 COMPONENTS 的數量，包含 tap cell 等實體元件。12 個檔共 290,252,999 bytes，解壓後約 3.87 GB（最大的 `bsg_chip_v2` 約 1.48 GB）。

每個檔解壓後是 `<設計>/TCP_<時脈週期>_UTIL_<utilization>/` 資料夾，裡面有：

- `contest.def`：detailed placement 後已合法化的擺放，含固定的 I/O、macro、PDN 和阻擋區
- `contest.v`：拿掉 buffer 的 gate-level netlist（只保留 ORFS 流程加的 I/O buffer）
- `contest.sdc`：時脈週期、I/O delay 等時序限制
- `node.csv`：每個 instance 和 I/O 的名稱、master、類型和左下角座標（µm），只有公開測資有
- `nets.csv`：每條 net 連到哪些腳位，只有公開測資有

### 官方合併包

官方下載頁另外有兩個合併包。我核對過內容和上面的個別檔完全相同，所以沒有重複存放：

| 官方檔案 | 大小（bytes） | SHA-256 | 內容 |
|---|---|---|---|
| `ISPD26_public_Benchmarks.tar.gz` | 192,865,839 | `4c10cdaeefd69bb7b99558aa1ba17e45ab1f02ae1d46d598350bbe045ae6ffd0` | 直接包著 8 個公開設計的資料夾，40 個檔案和 8 個個別檔逐一相同 |
| `ISPD26_hidden_Benchmarks.tar.gz` | 78,067,387 | `a5441bbb433cbe563d59eeefcd2c05c1bed61cf35a523e4f3713caef4b9e499f` | 包著 4 個 hidden 個別檔本身，和單獨下載的檔逐位元相同（官方頁面上這個連結的文字誤寫成 public） |

## 平台檔與文件

`Platform/ASAP7/` 的路徑和官方 repo 相同，共 42 個檔、約 140 MB：

- `lef/`：tech LEF、L／R／SL 三種 VT 的 7.5T 元件 LEF，以及 11 個 SRAM／fakeram macro 的 LEF
- `lib/`：TT corner 的 NLDM liberty（AO、OA、INVBUF、SEQ、SIMPLE 五類 × LVT／RVT／SLVT），以及 SRAM／fakeram 的 lib
- `util/setRC.tcl`：各金屬層和 via 的 RC 設定

`docs/ISPD26_contest_description.pdf` 是比賽說明，有題目、輸入輸出格式、評分方式和測資表。

授權：官方 GitHub repo 是 BSD-3-Clause，`LICENSE` 是原文（Copyright (c) 2025, ABKGroup）；tech LEF 和元件庫的 LEF、lib 檔開頭另有 ASAP7 自己的 BSD-3-Clause 授權（SRAM／fakeram 的檔沒有）。官方測資下載頁沒有寫授權條款。

`SHA256SUMS` 列出每個檔案（`bsg_chip`、`bsg_chip_v2` 是合併後的檔）的 SHA-256。

## 還原

```bash
git clone https://github.com/chihyu-wang-tsmc/ISPD2026_benchmarks && cd ISPD2026_benchmarks
for f in bsg_chip bsg_chip_v2; do cat Benchmarks/$f.tar.gz.part* > Benchmarks/$f.tar.gz && rm Benchmarks/$f.tar.gz.part*; done
sha256sum -c SHA256SUMS
cd Benchmarks && for f in *.tar.gz; do tar -xzf "$f"; done
```

Windows 可以用 `copy /b Benchmarks\bsg_chip.tar.gz.part00+Benchmarks\bsg_chip.tar.gz.part01 Benchmarks\bsg_chip.tar.gz` 合併（`bsg_chip_v2` 同樣做法），再用內建的 `tar -xzf` 解壓。

解壓後的路徑和官方 repo 一樣是 `Benchmarks/<設計>/TCP_…/`，平台檔也在同樣的 `Platform/ASAP7/`，所以官方評分腳本只要把 `TOP_PROJ_DIR` 指到這個 repo 就能找到檔案。官方只附了 4 個原始設計的評分腳本，執行時要用官方 Docker 裡的 OpenROAD。

## 沒有收錄的檔案

官方 GitHub repo 裡的評分腳本（`scripts/`）、等價性檢查（`equiv_check/`）、Docker 環境（`docker/`），以及 OpenROAD submodule（[sakundu/OpenROAD](https://github.com/sakundu/OpenROAD) 的 `ispd26` 分支）都是程式，沒有放進來，需要時請到[官方 repo](https://github.com/ABKGroup/ISPD26-Contest) 取得。比賽排行榜也在官方 repo 的 README。

## 相關

- Kahng et al., "Invited: Post-Placement Buffering and Sizing Contest," ISPD 2026（比賽說明論文）
- 總索引：[eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)
