> 本專案為 [trpl-zh-cn](https://github.com/KaiserY/trpl-zh-cn) 的繁體中文自動化翻譯版本,
> 原文版權歸屬 Rust 中文社區(MIT License)。翻譯內容由 OpenCC 自動轉換產生,可能有未校對之處。

---

# Rust 程式設計語言（2024 edition）繁體中文版

![Build Status](https://github.com/KaiserY/trpl-zh-cn/workflows/CI/badge.svg)

## 狀態

- 本譯本對應 Rust 2024 Edition。

PS:

- 對照原始碼位置：[https://github.com/rust-lang/book/tree/main/src][source]
- 注意原始碼 `src` 目錄一般會比 [https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/) 要新，如果遇到衝突建議對照 `src` 目錄。
- 每章翻譯開頭都帶有官方連結和 commit hash 的註釋，若發現與官方不一致，歡迎 Issue 或 PR

[source]: https://github.com/rust-lang/book/tree/main/src

## 校對

部分章節採用 Codex 輔助校對。提示詞可參考 [proofreading_prompt.md](proofreading_prompt.md)

## 靜態頁面構建與文件撰寫

### 構建

你可以將本 mdbook 構建成一系列靜態 html 頁面。這裡我們採用 [mdbook](https://rust-lang.github.io/mdBook/index.html) 打包出靜態網頁。在這之前，你需要安裝 [Rust](https://www.rust-lang.org/zh-CN/)。

全域性安裝 mdbook

```bash
cargo install mdbook
```

cd 到專案目錄，然後開始構建。構建好的靜態文件會出現在 "./book/html" 中

```bash
mdbook build
```

構建網頁版時，mdBook 會透過 Cargo 執行[兩個預處理器](packages/mdbook-trpl)。首次構建需要下載 Rust 依賴。它們只處理排版，譯文直接寫在 `src/*.md` 中。

本地預覽時，可以執行以下命令啟動 HTTP 伺服器。

```bash
mdbook serve
```

### 同步英文原版

保留每章開頭的原文連結。校對時從連結中的提交開始檢視上游差異，校對完成後再更新連結。示例沿用原版的 `<Listing>`、`number` 和 `file-name`，只翻譯 `caption` 的內容。保留示例中的程式碼、引用路徑、錨點和編譯選項。例如：

````markdown
<Listing number="1-1" file-name="main.rs" caption="一個列印 `Hello, world!` 的程式">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>
````

示例編號和檔名字首由各輸出格式自動新增。無需手寫 `<figure class="listing">`、檔名或示例說明的 HTML。正文插圖和表格繼續沿用原版的標記。原文中以 `> Note: ` 開頭的提示寫作 `> 注意：`，帶標題的旁註保留 Markdown 引用和標題層級。

### 測試

CI 使用 Rust 1.99.1 和 mdBook 0.5.4。第十七章的示例依賴和原版同步的 [trpl](packages/trpl) 配套庫。在倉庫根目錄執行以下命令可以復現 CI 的示例測試。

```bash
cargo +1.99.1 test --locked --manifest-path packages/mdbook-trpl/Cargo.toml
cargo +1.99.1 test --locked --manifest-path packages/trpl/Cargo.toml
cargo +1.99.1 test --locked --manifest-path epub-builder/Cargo.toml
cargo +1.99.1 build --locked --manifest-path packages/trpl/Cargo.toml
RUSTUP_TOOLCHAIN=1.99.1 mdbook test --library-path packages/trpl/target/debug/deps
```

如果英文原版在相鄰的 `../book` 目錄中，還可以逐章比對目錄順序、示例編號、檔名和程式碼引用。測試只讀取兩個倉庫的檔案。若英文原版存放在其他目錄，請將環境變數 `TRPL_UPSTREAM` 設為其絕對路徑。

```bash
cargo test --locked --manifest-path packages/mdbook-trpl/Cargo.toml --test book -- --include-ignored
```

## 社群資源

- Rust 語言中文社群：<https://rustcc.cn/>
- Rust 程式語言社群 1 群，群號：303838735（已滿，只能內部邀請）
- Rust 程式語言社群 2 群，群號：813448660

## PDF

[Rust 程式設計語言 簡體中文版.pdf](https://kaisery.github.io/trpl-zh-cn/Rust%20%E7%A8%8B%E5%BA%8F%E8%AE%BE%E8%AE%A1%E8%AF%AD%E8%A8%80%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%E7%89%88.pdf)

- 由 [mdbook-typst-pdf](https://github.com/KaiserY/mdbook-typst-pdf) 生成，有任何問題歡迎 issue 或 PR
- 本地構建 PDF 需要 `mdbook-typst-pdf` 0.8.0 或更高版本和 [模板](custom-template.typ) 中使用的 Noto 字型。只構建 HTML 時可以跳過 PDF 渲染器。

## EPUB

你可以使用專案中提供的 Rust 構建工具將本書編譯為 EPUB 電子書。

在此之前，請確保您的系統已安裝了 [Pandoc](https://pandoc.org/)。

在專案根目錄下，執行以下命令開始編譯：

```bash
cargo run --release --manifest-path epub-builder/Cargo.toml
```

編譯成功後，會在根目錄下生成 `rust_programming_language.epub`。

## GitBook

本翻譯主要採用 [mdBook](https://github.com/rust-lang-nursery/mdBook) 格式。同時支援 [GitBook](https://github.com/GitbookIO/gitbook)，但會缺失部分功能，如一些程式碼沒有語法高亮。

本翻譯加速檢視站點有：

- 深圳站點：<http://120.78.128.153/rustbook>

[GitBook.com](https://www.gitbook.com/) 地址：<https://kaisery.github.io/trpl-zh-cn/>
