# 台股市場資訊視覺化與投資決策輔助

課程：專業排版與設計；班級：資管3a；座號：17；學號：413620286；姓名：郭宜庭。

## 檔案

- `main.tex`：以 MDPI ACS 範本為基礎的中文論文。
- `Definitions/`：MDPI 類別與相關檔案。為支援本課程版面，類別中的頁首圖改用校徽。
- `Figures/`：圖一、圖二的淡江大學校徽。
- `main.pdf`：編譯成果。
- `history.bundle`：打包時附上的 Git 版本紀錄，可用 `git clone history.bundle` 還原。

王曉明及其 `example.invalid` 信箱為排版示例，並非真實組員資料。

## 在 VS Code 編譯

安裝可使用 XeLaTeX 的 TeX Live 或 MiKTeX，以及 Microsoft JhengHei 字型。開啟本資料夾，使用 LaTeX Workshop 的 XeLaTeX 配方編譯 `main.tex`；也可在終端機執行兩次 `xelatex main.tex`，讓目錄與交叉參照更新。程式碼行號由 listings 套件自動產生；論文右側行號已關閉。

本次 PDF 以 Tectonic 的 XeTeX 引擎編譯。為支援中文與課程版面，類別檔停用 microtype，並在主檔覆寫期刊頁首頁尾。

## 資料來源

市場表格依期末考題提供的數值編排。校徽取自[淡江大學校園素材庫](https://photo.tku.edu.tw/pic.cshtml?no=71C577E15C3D8C83)。MDPI 範本取自[官方 LaTeX 頁面](https://www.mdpi.com/authors/latex)。
