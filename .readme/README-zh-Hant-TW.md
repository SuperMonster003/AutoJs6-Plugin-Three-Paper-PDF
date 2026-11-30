<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-three-paper-pdf-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>讀取, 算繪, 合併, 分割, 產生, 壓縮與加密 PDF 檔案, 可填寫表單與加上浮水印, 內建檢視器與檔案管理員入口</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF?color=534BAE&label=License"/></a>
  </p>
</div>

******

### 語言 (Languages)

******

目前 README.md 支援以下語言:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-zh-Hant-HK.md)
- 繁體中文 (台灣) [zh-Hant-TW] # 目前
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-ru.md)
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/.readme/README-ar.md)

******

### 簡介

******

3-Paper PDF 是 AutoJs6 的 PDF 外掛, 也是不安裝 AutoJs6 也能單獨使用的 PDF 工具箱與檢視器. 它可以讀取 PDF 的資訊, 文字, 大綱與內嵌圖片, 將頁面算繪為圖片; 可以合併, 分割, 擷取, 刪除, 重排與旋轉頁面; 可以將圖片, 文字或 HTML 產生為 PDF, 並為文件加密或解密. 1.1.0 起還可以讀取與填寫表單, 加上浮水印, 頁碼與頁首頁尾, 藉助 OCR 外掛產生可搜尋 PDF, 壓縮檔案大小, 以及修改文件屬性與書籤.

處理在外掛內以 Android 系統的 `PdfRenderer` 與純 Java 的 PDFBox-Android 完成, AutoJs6 主程式因此保持精簡. AutoJs6 指令碼透過全域模組 `pdf` 使用這些功能, Node.js Runtime 與 Bun Runtime 外掛中的指令碼也可以使用; 指令碼傳入的路徑由 AutoJs6 開啟後交給外掛, 外掛處理指令碼檔案不需要儲存權限. 外掛內建檢視器, 可以從啟動器, AutoJs6 的檔案管理員, 其他應用程式的 "開啟方式" 或指令碼 (`pdf.view`) 開啟.

> AutoJs6 指令碼的 `pdf` 模組與檔案管理員入口需要 AutoJs6 6.8.1 (內部版本號 6641) 或更新版本, 較舊的 AutoJs6 會在外掛中心將本外掛顯示為不相容; 工具箱與檢視器不依賴 AutoJs6, 可以單獨使用.

******

### 功能亮點

******

- 讀取: 頁數, 頁面尺寸, 中繼資料, 加密狀態與權限; 依頁擷取文字與大綱 (書籤); 搜尋文字並傳回頁碼與位置; 列出並匯出內嵌圖片.
- 算繪: 將頁面算繪為 `Image` 物件或 PNG / JPEG / WebP 檔案, 預設 144 dpi, 也可以依 dpi, 縮放比例或目標寬高指定.
- 頁面操作: 合併 (保留書籤), 分割, 擷取, 刪除, 重排與旋轉頁面; 頁碼從 1 開始, 範圍寫作 `'1-3,5,8-'`.
- 產生: 圖片轉 PDF (JPEG 直接嵌入, 不重新編碼), 文字轉 PDF (可指定字型), HTML 轉 PDF (不載入遠端網址).
- 加密: 以密碼開啟加密文件, 以 AES-256 加密並設定權限, 移除加密.
- 表單: 列出表單欄位 (文字方塊, 核取方塊, 選項按鈕, 下拉式方塊與清單方塊) 及其目前的值, 依欄位名稱填寫, 可選擇平面化為一般頁面內容; `pdf.info` 傳回表單欄位數.
- 浮水印與頁碼: 加上文字或圖片浮水印, 頁碼, 頁首與頁尾, 可以設定位置, 旋轉, 不透明度, 並排與套用的頁面; 文字中可用 `{page}`, `{total}`, `{date}` 與 `{name}` 預留位置.
- 可搜尋 PDF: 藉助 OCR 外掛辨識掃描頁並寫入不可見的文字層, 之後可以搜尋, 選取與複製文字, 再次讀取文字也不必重新辨識; 指令碼自行辨識的結果可以用 `pdf.addTextLayer` 寫入.
- 壓縮: 依設定的解析度與品質重新編碼內嵌圖片, 壓縮未壓縮的資料串流, 可選擇移除中繼資料; 提供 low / medium / high 三種預設, 也可以自訂數值, 結果列出壓縮前後的大小.
- 文件屬性與書籤: 修改標題, 作者, 主旨, 關鍵字與建立程式; 讀出書籤 (大綱) 修改後寫回, 或全部清除.
- 檢視器: 連續捲動, 雙指縮放, 縮圖, 大綱, 搜尋醒目提示, 跳頁, 密碼輸入, 夜間模式與全螢幕閱讀; 其他應用程式可以用 "開啟方式" 或分享將 PDF 交給它; 指令碼可以開啟檢視器並接收翻頁與關閉事件.
- 工具箱: 合併, 分割, 轉圖片, 圖片轉 PDF, 加密, 解密, 擷取文字, 頁面整理, 加上浮水印, 加上頁碼 (兩者都附可翻頁的單頁預覽), 壓縮, 填寫表單與文件屬性 13 項工具, 浮水印, 頁碼與壓縮可以自訂數值; 工作在背景依序執行, 通知欄顯示進度; 結果頁可以將這次處理寫成 Rhino, Node.js 或 Bun 指令碼; 最近的檔案也會記住用系統檔案選擇器開啟的檔案與各工具處理過的 PDF, 檔案瀏覽器頂端的 "最近使用" 可以直接選取它們, 瀏覽器從上次選取檔案的資料夾開始.
- AutoJs6 檔案管理員: 輕觸 PDF 即在外掛檢視器中開啟, 壓縮檔內不超過 512 MiB 的 PDF 也能直接開啟; 選單提供合併, 分割, 壓縮, 轉圖片, 加上浮水印, 擷取文字, 加密與移除密碼, 也可以藉助 OCR 外掛產生可搜尋 PDF.
- OCR: `pdf.text(path, { ocr: true })` 借助已安裝的 OCR 外掛 (ML Kit OCR, Paddle OCR 或 Rapid OCR) 辨識沒有文字層的掃描頁.
- Node.js 與 Bun: Node.js Runtime 2.2.0 與 Bun Runtime 0.23.0 起提供相同的 `pdf` 模組, 方法傳回 Promise, 可以用 `signal` 或 `timeoutMs` 中止呼叫.

******

### 使用方法

******

1. 從 [Releases](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/releases) 下載 APK 並安裝. 所有 ABI 共用一個安裝套件.
2. 如需在 AutoJs6 指令碼或檔案管理員中使用, 請將 AutoJs6 升級到 6.8.1 (內部版本號 6641) 或更新版本, 並確認外掛中心中本外掛已啟用.
3. 如需使用外掛內建的工具箱, 開啟外掛並依提示授予所有檔案存取權限; 指令碼操作不需要此權限.

> 外掛支援 Android 7.0 (API 24) 以上的裝置. PDF 處理全部使用系統 API 與純 Java 程式庫, 唯一的原生程式庫來自 Jetpack Compose, 已依 16 KB 記憶體分頁對齊, 因此所有 ABI 共用一個安裝套件.

******

### 相容性

******

- Android 7.0 (API 24) 以上, 所有 ABI 共用一個安裝套件; 工具箱與檢視器不依賴 AutoJs6.
- AutoJs6 指令碼與檔案管理員: 需要 AutoJs6 6.8.1 (內部版本號 6641) 或更新版本.
- 1.1.0 新增的指令碼方法 (表單, 浮水印與頁碼, 可搜尋 PDF, 壓縮, 文件屬性與書籤): 需要 AutoJs6 6.8.1 或更新版本與本外掛 1.1.0 或更新版本, Node.js Runtime 與 Bun Runtime 的版本需求與其他方法相同; 外掛仍為 1.0.x 時這些方法會回報 `UNSUPPORTED` 並提示到外掛中心更新, 不會寫出檔案, 其他方法照常可用.
- AutoJs6 封裝的應用程式: 需由 AutoJs6 6.8.1 (內部版本號 6641) 或更新版本封裝, 執行的裝置上需安裝本外掛; 封裝時自動加入 `org.autojs.plugin.pdf.permission.RUNTIME` 權限, 不需要修改 `project.json` (Node.js 專案需宣告 `files`, Bun 專案需宣告 `pdf.control`).
- Node.js: 需要 Node.js Runtime 外掛 2.2.0 以上, 以 `require('autojs6:pdf')` 載入; 專案在 `project.json` 的 `node.permissions` 中宣告 `files`, 寫入檔案另需 `files.write`, 辨識文字另需 `ocr`, 開啟檢視器另需 `ui`.
- Bun: 需要 Bun Runtime 外掛 0.23.0 以上 (Android 13 以上), 透過 `host.pdf` 使用; 在 Bun Runtime 的設定頁開啟 `pdf.control`, 辨識文字另需 `ocr.control`.
- OCR: 辨識掃描頁文字與產生可搜尋 PDF 需另外安裝 OCR 外掛 (ML Kit OCR, Paddle OCR 或 Rapid OCR); 未安裝時這兩項會回報 `OCR_UNAVAILABLE`, 其他功能不受影響.

各版本的執行需求與功能範圍:

| 項目 | 1.0.0 | 1.1.0 |
| --- | --- | --- |
| Android | 7.0 (API 24) 以上 | 7.0 (API 24) 以上 |
| AutoJs6 | 6.8.1 (內部版本號 6641) 以上 | 6.8.1 (內部版本號 6641) 以上 |
| Node.js Runtime | 2.2.0 以上 | 2.2.0 以上 |
| Bun Runtime | 0.23.0 以上 (Android 13 以上) | 0.23.0 以上 (Android 13 以上) |
| OCR 外掛 (選用) | 辨識掃描頁 | 辨識掃描頁, 產生可搜尋 PDF |
| 指令碼方法 | 讀取, 算繪, 頁面操作, 產生, 加密, OCR, 檢視器 | 另加表單, 浮水印與頁碼, 可搜尋 PDF, 壓縮, 文件屬性與書籤 |
| 工具箱 | 8 項工具 | 13 項工具, 可自訂數值, 可產生指令碼 |
| AutoJs6 檔案管理員選單 | 6 項 | 9 項 (另加壓縮, 加上浮水印, 產生可搜尋 PDF) |

******

### 腳本 API

******

AutoJs6 指令碼透過全域模組 `pdf` (也可寫作 `$pdf`) 使用這些功能 (完整說明見 [AutoJs6 文件 > PDF](https://docs.autojs6.com/#/pdf)):

```javascript
let info = pdf.info("./book.pdf");
console.log(info.pageCount, info.title);
let pages = pdf.text("./scan.pdf", { ocr: true });
let img = pdf.render("./book.pdf", 1, { dpi: 200 });
images.save(img, "./page-1.png");
img.recycle();

let doc = pdf.open("./book.pdf", { password: "1234" });
let hits = doc.search("AutoJs6");
doc.save("./book-first-3.pdf", { pages: "1-3", rotate: { pages: "2", degrees: 90 } });
doc.close();

pdf.mergeAsync(["./a.pdf", "./b.pdf"], "./ab.pdf", { onProgress: (p) => console.log(p.stage, p.percent) })
    .then((r) => console.log(r.path, r.pageCount));

pdf.fromImages(["./1.jpg", "./2.png"], "./album.pdf", { pageSize: "A4", fit: "contain", margin: 24 });
pdf.fromText(files.read("./notes.txt"), "./notes.pdf", { fontSize: 14 });
pdf.fromHtml("<h1>Report</h1><p>Hello</p>", "./report.pdf");
pdf.encrypt("./report.pdf", "./report-locked.pdf", { userPassword: "open", ownerPassword: "owner", permissions: { print: true, copy: false } });

// 1.1.0
pdf.fillForm("./form.pdf", "./form-filled.pdf", { "applicant.name": "AutoJs6", "applicant.agree": true }, { flatten: true });
pdf.watermark("./report.pdf", "./report-draft.pdf", { text: "DRAFT" });
pdf.stamp("./report.pdf", "./report-numbered.pdf", { pageNumbers: { format: "{page} / {total}" } });
pdf.compress("./photos.pdf", "./photos-small.pdf", { preset: "low" });
pdf.setInfo("./report.pdf", "./report-info.pdf", { title: "Report", author: "AutoJs6" });

let session = pdf.view("./book.pdf", { page: 5, search: "AutoJs6" });
session.on("page", (e) => console.log("page", e.page));
session.on("close", () => console.log("closed"));
```

Node.js 與 Bun 中同名方法傳回 Promise (Bun 透過 `host.pdf` 使用):

```javascript
"nodejs";
const pdf = require("autojs6:pdf");

(async () => {
    const { texts, pages } = await pdf.text("./book.pdf", { pages: "1-3" });
    console.log(pages, texts[0]);
    const merged = await pdf.merge(["./a.pdf", "./b.pdf"], "./ab.pdf", {
        displayNames: ["Part A", null],
        timeoutMs: 60000,
    });
    console.log(merged.path, merged.pageCount);
})();
```

- 便利方法 `pdf.info` / `pdf.text` / `pdf.render` / `pdf.merge` / `pdf.split` / `pdf.fromImages` 等每次自行開啟與關閉文件; `pdf.open(path, options)` 傳回 `PdfDocument`, 多次操作共用一次開啟, 每個指令碼最多同時開啟 8 份文件.
- 每個方法都有阻塞形式與傳回 Promise 的 `xxxAsync` 形式, 兩者參數與結果相同; 阻塞形式不能在 UI 執行緒呼叫 (回報 `INVALID_ARGUMENT`), 介面指令碼請用 `xxxAsync`; 寫入檔案的方法接受 `onProgress`, Promise 帶有 `cancel()`; 取消或停止指令碼時不會留下寫到一半的檔案.
- `pdf.merge` 的 `displayNames` 為每個輸入的書籤項目命名: `null` 取檔案名稱 (去掉 `.pdf`), 空白字串取該文件的標題 (沒有標題時為 `Document <n>`); 選項超過約 63 KiB 時回報 `LIMIT_EXCEEDED`, 不寫入輸出.
- `pdf.fromHtml` 預設執行頁面中的指令碼, `javaScript: false` 可關閉; 不載入任何外部內容, 網路請求以空內容回應並記入 `warnings`.
- 1.1.0 的寫出方法 (例如 `pdf.fillForm`, `pdf.stamp`, `pdf.compress`) 與其他寫出方法一樣可以省略輸出路徑 (或傳入 `null`), 結果寫到 `Documents/3-Paper PDF/`; `PdfDocument` 的同名方法沿用開啟時的密碼, 選項中不能再寫 `password`; 寫出檔案的結果另有與 `warnings` 一一對應的 `warningCodes`, 方便指令碼依代碼處理.
- `pdf.view(path, options)` 開啟檢視器並傳回 `PdfViewSession`, 可以監聽 `page` / `close` 事件, 呼叫 `goTo(page)`, `state()`, `close()`; AutoJs6 不在前景時 (Android 10 以上且沒有懸浮視窗權限) 回報 `UI_REQUIRES_FOREGROUND`.
- Node.js 與 Bun: 全部方法傳回 Promise; `signal` (AbortSignal) 與 `timeoutMs` 可中止呼叫, 皆以 `CANCELLED` 拒絕, 逾時的 `cause` 為 `TimeoutError`; `timeoutMs` 須為大於 0 且不超過 2147483647 的有限數, 小數無條件進位.
- 失敗時擲出 `PdfError`, 其 `code` 為穩定的錯誤碼, 例如 `PASSWORD_REQUIRED`, `WRONG_PASSWORD` 或 `PAGE_OUT_OF_RANGE`; `pdf.isAvailable()` 可以預先探測外掛是否可用.

******

### 常見問題

******

#### 不安裝 AutoJs6 能用嗎?

可以. 工具箱與檢視器都能單獨使用, 只有在指令碼中處理 PDF 時才需要 AutoJs6.

#### 為什麼外掛要申請所有檔案存取權限?

只有工具箱和從啟動器開啟的檢視器需要它, 用於讀寫你在畫面上選擇的檔案. 指令碼傳入的路徑由 AutoJs6 開啟後以檔案描述元交給外掛, 不需要外掛的儲存權限.

#### 外掛包含原生程式庫嗎?

PDF 處理不使用原生程式庫: 頁面算繪使用系統的 `PdfRenderer`, 其餘功能使用純 Java 的 PDFBox-Android. 安裝套件中唯一的原生程式庫是 Jetpack Compose 內建的 `libandroidx.graphics.path.so`.

#### 外掛中心為什麼顯示本外掛不相容?

本外掛的指令碼模組與檔案管理員入口需要 AutoJs6 6.8.1 (內部版本號 6641) 或更新版本. 升級 AutoJs6 後即可啟用; 在此之前工具箱與檢視器照常可用.

#### AutoJs6 檔案管理員能直接開啟壓縮檔內的 PDF 嗎?

可以. 壓縮檔內不超過 512 MiB 的 PDF 可以直接在外掛檢視器中開啟, 更大的請先解壓縮.

#### 最近的檔案中的檔案打不開怎麼辦?

用系統檔案選擇器開啟的檔案會保留讀取授權, 重新啟動後仍能直接開啟. 檔案被刪除, 移動或授權遭撤銷後, 輕觸該項目會顯示提示並將它從清單中移除, 請用 "開啟 PDF" 重新選擇.

#### 填寫的表單值在檢視器中為什麼看不到?

在 Android 14 及更早版本上, 外掛檢視器只有平面化後才會顯示填寫的值, 其他 PDF 應用程式不受影響. 需要在檢視器中查看時, 填寫時開啟平面化 (`flatten: true`, 或 "填寫表單" 工具中的 "平面化欄位"); 平面化後的欄位無法再編輯.

#### 壓縮後的檔案為什麼沒有變小?

壓縮主要是縮小內嵌圖片. 圖片已經夠小, 或是外掛不會重新編碼的類型 (例如 JPEG 2000, CMYK 或 1 位元圖片) 時效果有限; 結果不比原檔案小時仍會寫出, 並在結果中提示, 可以保留原檔案.

******

### 權限與安全

******

外掛在設計上盡量縮小權限範圍:

- 受保護的入口: 能力服務, 檔案管理員入口服務與啟用入口都受 AutoJs6 外掛權限 (`org.autojs.permission.PLUGIN`) 保護, 其他應用程式無法直接呼叫. 供 AutoJs6 封裝的應用程式使用的服務與檢視器入口需要 `org.autojs.plugin.pdf.permission.RUNTIME` 權限 (封裝時自動加入); 經這兩個入口開啟的文件與檢視器工作階段只允許建立它們的應用程式呼叫, 檔案同樣以檔案描述元傳入.
- 儲存空間: 指令碼的檔案以檔案描述元傳入, 外掛不需要為指令碼申請儲存權限; 所有檔案存取權限只用於工具箱與檢視器中你選擇的檔案.
- HTML 轉 PDF: 外掛不載入任何外部內容 (網路請求以空內容回應, 本機檔案與 `content:` 位址遭到封鎖, 頁面不能跳轉); 頁面中的指令碼可以用 `javaScript: false` 關閉.
- 最近的檔案: 用系統檔案選擇器開啟的檔案保留讀取授權, 以便下次直接開啟, 最多 20 個; 項目被擠出, 移除或清除時隨即釋放授權. 其他應用程式透過 "開啟方式" 或分享交來的檔案只有一次性授權, 不會進入最近的檔案.
- 網路與密碼: 網路只用於檢查更新; 文件密碼只在當次操作中使用, 外掛不會儲存.

******

### 引擎與相依性

******

頁面算繪使用 Android 系統的 `PdfRenderer`; 文字, 大綱, 圖片, 頁面操作與加密使用 [PDFBox-Android](https://github.com/TomRoush/PdfBox-Android) (Apache-2.0, 純 Java), 加密相依於 Bouncy Castle (MIT 式授權). PDF 處理不包含原生程式庫, 不使用 pdfium 或 MuPDF 等原生算繪程式庫.

******

### 外掛介面

******

以下資訊面向 AutoJs6 主程式與外掛開發者, 主程式透過這些識別碼發現外掛並完成能力協商:

```text
application id: io.github.supermonster003.autojs6.plugin.three.paper.pdf
plugin id: three-paper-pdf
engine: pdf
variant: default
info service: org.autojs.plugin.INFO (category three-paper-pdf)
capability service: org.autojs.plugin.PDF (category pdf)
file manager entry service: org.autojs.plugin.EXPLORER_ACTION (engine explorer-action)
viewer action: org.autojs.plugin.PDF_VIEWER_OPEN
wake action: org.autojs.plugin.action.WAKE
minimum host build: 6641
native libraries: libandroidx.graphics.path.so of Jetpack Compose only (arm64-v8a, armeabi-v7a, x86_64, x86; 16 KB aligned); a single APK for every ABI
```

******

### 開發路線圖

******

功能規劃, 設計決策與完成情況以可勾選清單維護在 ROADMAP.md 中. 未勾選的項目表示規劃意向, 不代表目前版本的能力.

- [檢視 ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/ROADMAP.md)

******

### 發行歷史

******

#### v1.1.1

_2026/12/01_

- `修復` 外掛外觀與系統深淺色不同時 (例如系統是淺色, 外掛跟隨 AutoJs6 使用深色), 冷啟動的啟動畫面會先按系統的深淺色顯示, 開啟後再跳成外掛的外觀. 現在外掛會把外觀告訴系統, 在 Android 12 以上從安裝後的第二次啟動起, 啟動畫面直接使用外掛的外觀 (Android 11 以下的啟動畫面仍按系統深淺色)

#### v1.1.0

_2026/11/22_

- `提示` 新增的指令碼方法與檔案管理員的 "產生可搜尋 PDF" 需要 AutoJs6 6.8.1 或更新版本, 在 Node.js 或 Bun 指令碼中使用另需 Node.js Runtime 2.2.0 或 Bun Runtime 0.23.0 或更新版本; 工具箱的新工具不依賴 AutoJs6
- `新增` pdf.forms 與 pdf.fillForm: 讀取表單欄位 (文字方塊, 核取方塊, 選項按鈕, 下拉式方塊, 清單方塊) 並依欄位名稱填寫, 可以平面化為一般頁面內容; pdf.info 新增表單欄位數
- `新增` pdf.watermark 與 pdf.stamp: 加上文字或圖片浮水印, 頁碼, 頁首與頁尾, 可設定位置, 旋轉, 不透明度, 並排與套用的頁面
- `新增` pdf.makeSearchable 藉助 OCR 外掛為掃描頁寫入不可見的文字層, 產生可以搜尋和複製文字的 PDF; pdf.addTextLayer 寫入指令碼自行辨識的結果
- `新增` pdf.compress 重新編碼內嵌圖片並壓縮資料串流, 可移除中繼資料, 提供 low / medium / high 三種預設, 也可以自訂解析度與品質; 結果列出壓縮前後的大小
- `新增` pdf.setInfo 修改標題, 作者, 主旨, 關鍵字與建立程式等文件屬性, pdf.setOutline 依 pdf.outline 傳回的結構改寫或清除書籤
- `新增` 新方法都有 Async 形式與 PdfDocument 的同名方法, 在 Node.js, Bun 與 AutoJs6 封裝的應用程式中同樣可用; 寫出檔案的結果另有 warningCodes, 方便指令碼依代碼處理提示
- `新增` 工具箱新增 "為 PDF 加上浮水印" (附單頁預覽), "加上頁碼", "壓縮 PDF", "填寫表單" 與 "文件屬性" 5 項工具, 共 13 項; 浮水印, 頁碼與壓縮除預設外也可以輸入自訂數值
- `新增` 浮水印與頁碼工具的單頁預覽可以翻到文件的任一頁, 預覽中的頁碼與總頁數隨所看的頁面變化, 與產生的結果相同; 不在所選頁碼範圍內的頁面依原樣顯示並註明
- `新增` 工具箱與檔案管理員動作的結果頁可以將這次處理寫成 Rhino, Node.js 或 Bun 指令碼, 並可 "複製指令碼", "儲存為 .js" 或 "在 AutoJs6 中開啟"; 指令碼中的密碼保留為 null, 需自行填寫
- `新增` AutoJs6 檔案管理員的 PDF 選單新增 "壓縮 PDF" 與 "為 PDF 加上浮水印", 結果儲存在原檔案旁; 另有藉助 OCR 外掛的 "產生可搜尋 PDF"
- `新增` 檢視器支援全螢幕閱讀: 輕觸頁面收起工具列時, 頁碼與系統狀態列, 導覽列一併隱藏 (從螢幕邊緣向內滑動可暫時顯示系統列), 再次輕觸即恢復; 設定頁新增 "檢視器" 區段, 可分別關閉 "全螢幕時隱藏頁碼" 與 "全螢幕時隱藏系統列"
- `修復` 部分系統字型下 (例如 ColorOS 15), pdf.fromText 產生的 PDF 中的部分連字號 (如 "3-Paper" 與 "A-B" 中的) 在擷取文字或搜尋時變成空字元
- `修復` 檢視器開啟文件時第一頁的頂端被頂端工具列遮住, 翻到最後一頁時末尾被縮圖列遮住; 現在頁面在文件兩端讓開工具列, 收起或顯示工具列時頁面不再移動
- `修復` 外觀跟隨 AutoJs6, 而系統的語言或夜間模式與 AutoJs6 不同時, 開啟外掛或在設定中變更外觀後, 介面偶爾先按系統的語言與夜間模式顯示一下 (例如閃過一次黑色背景) 再變回來
- `修復` 在設定中變更語言, 夜間模式或主題色後, 選擇對話方塊有時在重新整理後的畫面上停留約兩秒才消失
- `修復` 切換到其他應用程式 (例如查看產生的檔案) 期間外掛被系統結束後, 回到工具箱的工具時顯示空白的選項頁, 已選的檔案與結果都不見了; 現在會還原結果頁與已選的檔案, 加密的檔案需要重新輸入密碼; 檔案管理員動作也會還原結果頁
- `優化` 發行歷史頁改為按版本展開或收起: 收起時顯示日期與各類別的項目數, 展開後每個類別只標示一次, 可一次展開或收起全部, 開啟時展開最新版本; 頁面標題由 "版本記錄" 改為 "發行歷史", 副標題為外掛名稱, 設定頁 "關於" 區段與更新對話方塊中的入口也隨之改名
- `優化` 工具結果頁的處理提示改為依介面語言顯示, 先前只顯示英文
- `優化` 外掛中心中的使用說明重新撰寫, 分為開始使用, 主要功能, 在指令碼中使用, 執行需求與常見問題五部分
- `優化` 工具的結果頁與失敗頁按左上角的返回或系統返回鍵會回到選項頁, 已選的檔案與填寫的內容都會保留, 修改後可以再次產生, 新結果自動編號, 不會覆寫上一次的結果; 在選項頁再返回才離開工具
- `優化` 選取檔案更快: 檔案瀏覽器頂端列出 "最近使用" (即首頁的最近的檔案, 現在也包含用各工具處理過的 PDF), 點一下即可選取; 瀏覽器從上次選取檔案的資料夾開始, 各工具與首頁的 "開啟 PDF" 共用 (圖片另外記住)

#### v1.0.0

_2026/11/14_

- `提示` AutoJs6 指令碼的 pdf 模組與檔案管理員入口需要 AutoJs6 6.8.1 (內部版本號 6641) 或更新版本; 較舊的 AutoJs6 在外掛中心顯示本外掛不相容, 工具箱與檢視器仍可單獨使用
- `提示` 在 Node.js 或 Bun 指令碼中使用需要 Node.js Runtime 2.2.0 或 Bun Runtime 0.23.0 或更新版本
- `新增` AutoJs6 指令碼可以使用 pdf 模組 (也可寫作 $pdf): 讀取 PDF 的資訊, 文字, 大綱與圖片, 搜尋文字, 將頁面算繪為圖片, 合併, 分割, 擷取, 刪除, 重排與旋轉頁面, 以圖片, 文字或 HTML 產生 PDF, 以及加密與解密; 每個方法都有阻塞與 Async 兩種形式, 可以回報進度並取消
- `新增` pdf.text 的 ocr 選項借助已安裝的 OCR 外掛 (ML Kit OCR, Paddle OCR 或 Rapid OCR) 辨識沒有文字層的掃描頁
- `新增` pdf.view 在外掛檢視器中開啟 PDF, 指令碼可以接收翻頁與關閉事件, 也可以跳到指定頁或關閉檢視器
- `新增` Node.js 與 Bun 指令碼也能使用 pdf 模組, 方法傳回 Promise, 可以用 signal 或 timeoutMs 中止呼叫
- `新增` 由 AutoJs6 6.8.1 或更新版本封裝的應用程式也能使用 pdf 模組, 封裝時自動加入所需權限; 開啟的文件與檢視器工作階段只允許建立它們的應用程式呼叫
- `新增` 檢視器: 連續捲動, 雙指縮放, 縮圖, 大綱, 搜尋醒目提示, 跳頁, 密碼輸入與夜間模式; 可以從啟動器開啟, 也可以在其他應用程式中用 "開啟方式" 或分享交給本外掛
- `新增` AutoJs6 檔案管理員: 輕觸 PDF 即在外掛檢視器中開啟, 壓縮檔內不超過 512 MiB 的 PDF 也能直接開啟; 選單提供合併, 分割, 轉換為圖片, 擷取文字, 加密與移除密碼
- `新增` 首頁: 工具入口, 工作進度, 最近的檔案, 以及所有檔案存取權限的授權入口 (僅工具箱需要)
- `新增` 最近的檔案會記住用系統檔案選擇器開啟的檔案 (最多 20 個), 重新啟動後仍能直接開啟; 檔案已被刪除或無法存取時會顯示提示並從清單中移除
- `新增` 工具箱提供 8 項工具: 合併, 分割 (依頁碼範圍或每 n 頁), PDF 轉換為圖片 (解析度, 格式, 頁碼), 圖片轉換為 PDF (頁面大小, 方向, 邊界), 加密, 移除密碼, 擷取文字 (另存為 TXT), 以及透過縮圖旋轉, 刪除及重新排列頁面; 處理邏輯與檔案管理員入口相同
- `新增` 工具箱工作在前景服務中依序執行, 離開工具頁面後繼續執行; 通知欄顯示進度並可取消, 完成後可以在檢視器中開啟或分享結果
- `新增` 內建檔案瀏覽器, 可以多選檔案及新增資料夾; 也可以改用系統檔案選擇器
- `新增` 設定頁: 預設輸出資料夾 (Documents/3-Paper PDF), PDF 轉換為圖片的預設解析度, 語言, 夜間模式, 主題色, 啟動器圖示, 權限狀態, 發行歷史與檢查更新
- `新增` 檢查更新: 可在設定頁手動檢查, 也可以在開啟首頁時自動檢查 (每 12 小時最多一次); 版本資訊來自官方外掛索引
- `新增` 啟動器與外掛中心圖示各有亮暗兩套; 啟動器預設使用自適應自動圖示 (隨系統亮暗切換), 另已內建自適應亮色, 自適應暗色與透明背景三種樣式, 可以在設定頁切換
- `新增` 所有 ABI 共用一個 APK: PDF 處理不含原生程式庫, 唯一的原生程式庫來自 Jetpack Compose, 已依 16 KB 記憶體分頁對齊
- `新增` 10 種語言的 README, 外掛中心說明與更新日誌, 由 JSON 來源檔統一產生
- `相依性` 附加 PDFBox-Android 版本 2.0.27.0 (文字, 大綱, 圖片, 頁面操作與加密)
- `相依性` 附加 Jetpack Compose BOM 版本 2026.09.00 (外掛畫面)
- `相依性` 附加 Navigation Compose 版本 2.10.2
- `相依性` 附加 Material Color Utilities (MaterialKolor) 版本 4.1.1 (外掛畫面的主題色)
- `相依性` 附加 AndroidX Core KTX 版本 1.18.0

##### 更多發行歷史可參閱

* [CHANGELOG.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/app/src/main/assets/doc/CHANGELOG-zh-Hant-TW.md)

******

### 建置

******

本節面向希望從原始碼建置外掛的開發者.

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
.\gradlew.bat :app:appendDigestToReleasedFiles
py .python\generate_markdown.py --check
py .python\generate_third_party_notices.py --check
py .python\generate_icon_studio.py --check
py .python\check_repository.py
```

******

### 授權

******

專案程式碼採用 [Mozilla Public License 2.0](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/LICENSE). 第三方元件與資料的授權見第三方聲明.

- [第三方聲明 (THIRD_PARTY_NOTICES.md)](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Paper-PDF/blob/master/THIRD_PARTY_NOTICES.md)

******

### 相關連結

******

- AutoJs6 專案: https://github.com/SuperMonster003/AutoJs6
