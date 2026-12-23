![ComPDF Solutions](Images/ComPDF-Comprehensive%20PDF%20Solutions.png)

[English](README.md) | [繁體中文](README_TW.md) | [简体中文](README_CN.md)

# ComPDF Generation SDK for .NET

[ComPDF Generation SDK for .NET](https://www.compdf.com/zh-tw/pdf-sdk/pdf-generation?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw) 是 KDAN 生態系的一部分，讓您可以在 Windows 與 Linux 的 .NET 應用程式中產生 PDF 文件，支援 HTML、帶 JSON 資料的 HTML 範本、郵件檔案（EML / MSG）以及程式化文件版面。

> - 如果您覺得 ComPDF Generation SDK for .NET 有幫助，歡迎在 GitHub 上給我們一個 ⭐ **Star**，幫助我們持續成長與改進。
> - 有任何問題或想法？歡迎透過 [Issues](https://github.com/ComPDFKit/compdf-generation-sdk-netcore/issues) 告訴我們。

本儲存庫包含 SDK 程式庫、NuGet 套件、API 參考手冊，以及 17 個可直接執行的範例專案（`ComPDF Generation for .NET Core/Samples/`）。

若使用 .NET Framework，請使用 [ComPDF Generation SDK for Windows](https://github.com/ComPDFKit/compdf-generation-sdk-windows)。

<p align="center">
  <a href="#為什麼選擇-compdf-generation-sdk-for-net">為什麼選擇 ComPDF Generation SDK for .NET</a> •
  <a href="#功能特色">功能特色</a> •
  <a href="#環境需求">環境需求</a> •
  <a href="#安裝">安裝</a> •
  <a href="#初始化">初始化</a> •
  <a href="#基本用法">基本用法</a> •
  <a href="#執行範例專案">執行範例專案</a> •
  <a href="#免費試用與授權">免費試用與授權</a> •
  <a href="#技術支援">技術支援</a> •
  <a href="#更新日誌">更新日誌</a> •
  <a href="#授權">授權</a>
</p>

## 為什麼選擇 ComPDF Generation SDK for .NET

- **商業授權，無 AGPL 合規負擔**：建置閉源應用程式與企業解決方案，無需承擔 AGPL 原始碼揭露義務。
- **HTML 範本與 JSON 資料產生**：使用結構化 JSON 資料填入 HTML 範本，產生個人化發票、報告等業務文件，無需在應用程式中自行拼接 HTML。
- **一個 SDK 完成產生與處理**：將 PDF 產生與 ComPDFKit 的合併、頁面組織、浮水印、加密、壓縮及文件資訊管理等功能結合，產生後無需再引入其他供應商。
- **適用於不同工作流程的產生方式**：支援從 HTML、帶 JSON 資料的 HTML 範本、郵件檔案（EML / MSG）產生 PDF，也可透過程式化版面 API 建立文件，並彈性設定頁面尺寸、頁邊距、字型、頁首、頁尾及頁碼。
- **支援本機產生，提供 30 天免費試用**：文件在您自己的處理程序中於本機產生，Windows 與 Linux 使用同一套 C# API。在自己的應用程式中評估真實的產生效果後，再選擇合適的商業授權。

## 功能特色

### HTML 與範本產生

- 將 HTML 字串、檔案或資料流轉換為 PDF 文件。
- 使用 JSON 資料動態填入 HTML 範本，並轉譯為 PDF。
- 設定頁面尺寸、頁邊距、基礎 URI 及字型。
- 加入獨立的 HTML 頁首與頁尾，自動填入頁碼、總頁數、標題及日期，並可選擇略過封面頁。
- 依據標題產生 PDF 書籤，並可透過回呼載入圖片、樣式表及字型。
- 使用自訂字型與系統字型。

### 郵件轉 PDF

- 將 EML 與 Outlook MSG 郵件檔案轉換為 PDF。
- 在產生的文件中包含郵件標頭、正文內容及附件清單。
- 將郵件匯出為 HTML，並讀取正文資源與附件。
- 為郵件輸出自訂頁面尺寸、頁邊距、頁首與頁尾。

### 版面產生

- 透過程式碼建置包含文字、段落、表格、清單、圖片、連結、註腳等元素的 PDF 文件。
- 控制區塊與行內版面、分頁與分節，以及絕對定位。
- 套用可重複使用的樣式、外邊距、內距、框線、圓角、背景及字型。
- 自動分頁並重新排版內容，包括跨頁重複的表頭與表尾。
- 將 HTML 片段與透過程式碼建立的元素一起排版。
- 直接儲存至檔案或資料流，或匯出為 `CPDFDocument` 以便進一步處理。

### 座標繪製

- 在 PDF 頁面的指定座標位置放置版面元素與文字。
- 使用隨附的 ComPDFKit PDF SDK 畫布 API 繪製文字、圖片、路徑、漸層及連結。

## 環境需求

- .NET 5 至 .NET 10、.NET Core 2.1 或 .NET Standard 2.0
- **Windows x64**：Windows 10 或 11，以及 [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) 2015–2022（x64）
- **Linux x64**：glibc 2.29 以上、GLIBCXX_3.4.26 以上（例如 Ubuntu 20.04+、Debian 11+），以及 `libfontconfig1`

在 Linux 上還需要安裝所產生語言的字型，例如中文可以安裝 `fonts-noto-cjk`：

```bash
sudo apt-get install -y libfontconfig1 fonts-noto-cjk
```

## 安裝

安裝 NuGet 套件：

```bash
dotnet add package ComPDF_Generation.NetCore --version 2.0.0
```

NuGet 會同時安裝 [`ComPDFKit.NetCore`](https://www.nuget.org/packages/ComPDFKit.NetCore) 3.4.0 以上版本，即提供授權驗證與 PDF 處理能力的 ComPDFKit PDF SDK。原生程式庫會自動複製至輸出目錄。

若不使用 NuGet，請將 `ComPDF Generation for .NET Core/Lib/<目標框架>` 中的 `ComPDFGeneration.dll` 與 `ComPDFKit.NET.dll` 加入專案參考，並將 `Lib` 中的原生程式庫（Windows 為兩個 `.dll`，Linux 為兩個 `.so`）複製至程式所在目錄。

## 初始化

在呼叫任何產生 API 之前，請先完成一次 SDK 初始化。請將 License 檔案 `license_key_dotnet.xml` 加入專案，並設定為複製至輸出目錄：

```csharp
using System;
using System.IO;
using ComPDF.PDFGeneration;
using ComPDFKit.NativeMethod;

if (!CPDFGeneration.LoadNativeLibrary() || !CPDFSDKVerifier.LoadNativeLibrary())
    throw new InvalidOperationException("Cannot load the native libraries.");

string licensePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "license_key_dotnet.xml");
LicenseErrorCode code = CPDFSDKVerifier.LicenseVerify(licensePath);
if (code != LicenseErrorCode.E_LICENSE_SUCCESS)
    throw new InvalidOperationException("License verification failed: " + code);
```

License 是為應用程式 ID 簽發的，應用程式 ID 即您的應用程式的組件名稱。前往 [ComPDF Portal](https://www.compdf.com/zh-tw/compdf-portal/signin?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw) 註冊帳號並產生 30 天試用 License。

## 基本用法

> **注意：** PDF 產生屬於 CPU/IO 密集型操作，在具有使用者介面的應用程式中，請於背景執行緒呼叫。

### 1. HTML 轉 PDF

```csharp
using System;
using System.IO;
using ComPDF.PDFGeneration;

string html = "<html><body><h1>Hello ComPDF</h1><p>Generated from HTML.</p></body></html>";

using (CConverterProperties properties = new CConverterProperties())
using (FileStream output = File.Create("html.pdf"))
{
    properties.SetPageSize(new CSize { Width = 595, Height = 842 });  // A4, in points
    properties.SetPageMargins(new CPageMargins { Top = 32, Right = 32, Bottom = 32, Left = 32 });  // CSS pixels

    CErrorCode result = CHtmlConverter.ConvertToPdf(html, output, properties);
    if (result != CErrorCode.HTML_CONVERTER_SUCCESS)
        Console.WriteLine("Conversion failed: " + result);
}
```

### 2. HTML 範本 + JSON 轉 PDF

```csharp
using System;
using System.IO;
using ComPDF.PDFGeneration;

string templateHtml = "<html><body><h1>Invoice #{{ invoice_no }}</h1><p>Customer: {{ customer }}</p></body></html>";
string jsonData = "{\"invoice_no\": \"INV-2026-001\", \"customer\": \"ComPDF Inc.\"}";

using (FileStream output = File.Create("invoice.pdf"))
{
    CErrorCode result = CHtmlConverter.RenderAndConvertToPdf(templateHtml, jsonData, output);
    if (result != CErrorCode.HTML_CONVERTER_SUCCESS)
        Console.WriteLine("Conversion failed: " + result);
}
```

### 3. 郵件檔案（EML / MSG）轉 PDF

```csharp
using System;
using System.IO;
using ComPDF.PDFGeneration.EmailToPdf;

CEmailOptions options = new CEmailOptions
{
    Flags = CEmailFlags.EMAIL_INCLUDE_HEADERS | CEmailFlags.EMAIL_INCLUDE_ATTACHMENT_LIST
};

// EMAIL_FORMAT_AUTO detects whether the file is EML or MSG
using (FileStream input = File.OpenRead("message.eml"))
using (FileStream output = File.Create("email.pdf"))
using (CEmailResult result = CEmailConverter.ConvertToPdf(
    input, output, CEmailFormat.EMAIL_FORMAT_AUTO, options))
{
    CEmailStatus status = result.GetStatus();
    if (status != CEmailStatus.EMAIL_SUCCESS && status != CEmailStatus.EMAIL_SUCCESS_WITH_WARNINGS)
        Console.WriteLine("Conversion failed: " + status);
}
```

### 4. 程式化文件版面轉 PDF

```csharp
using ComPDF.PDFGeneration.Kernel.Colors;
using ComPDF.PDFGeneration.Kernel.Geom;
using ComPDF.PDFGeneration.Kernel.Pdf;
using ComPDF.PDFGeneration.Layout;
using ComPDF.PDFGeneration.Layout.Borders;
using ComPDF.PDFGeneration.Layout.Element;
using ComPDF.PDFGeneration.Layout.Properties;

using (CPdfWriter writer = new CPdfWriter("report.pdf"))
using (CDocument document = new CDocument(writer, CPageSize.A4))
{
    document.SetMargins(36, 36, 36, 36);
    document.SetFontSize(11).SetFontColor(new CDeviceRgb(30, 41, 59));

    document.Add(new CParagraph("Quarterly Report")
        .SetFontSize(18)
        .SetFontColor(new CDeviceRgb(26, 86, 219))
        .SimulateBold()
        .SetMarginBottom(12));

    document.Add(new CDiv()
        .SetBackgroundColor(new CDeviceRgb(248, 250, 252))
        .SetBorder(new CSolidBorder(new CDeviceRgb(203, 213, 225), 0.8f))
        .SetBorderRadius(new CBorderRadius(6))
        .SetPaddings(10, 12, 10, 12)
        .SetMarginBottom(12)
        .Add(new CParagraph("Built programmatically with the ComPDF Layout API.")));

    CTable table = new CTable(CUnitValue.CreatePercentArray(new float[] { 40, 60 })).UseAllAvailableWidth();
    table.AddHeaderCell(new CCell().Add(new CParagraph("Item").SimulateBold()));
    table.AddHeaderCell(new CCell().Add(new CParagraph("Status").SimulateBold()));
    table.AddCell("HTML / Email / Layout");
    table.AddCell("Ready");
    document.Add(table);

    document.Close();  // lays out the content and writes the PDF
}
```

### 5. 座標定位產生 PDF

PDF 座標系以點（point，`1 pt = 1/72 英吋`）為單位，原點 `(0, 0)` 位於頁面左下角。

```csharp
using System;
using ComPDF.PDFGeneration.Kernel.Colors;
using ComPDF.PDFGeneration.Kernel.Geom;
using ComPDF.PDFGeneration.Kernel.Pdf;
using ComPDF.PDFGeneration.Layout;
using ComPDF.PDFGeneration.Layout.Borders;
using ComPDF.PDFGeneration.Layout.Element;
using ComPDF.PDFGeneration.Layout.Properties;

using (CPdfWriter writer = new CPdfWriter("positioned.pdf"))
using (CDocument document = new CDocument(writer, CPageSize.A4))
{
    // Place a block at fixed coordinates (page 1, left = 72pt, bottom = 700pt, width = 220pt)
    document.Add(new CDiv()
        .SetFixedPosition(1, 72, 700, 220)
        .SetBorder(new CSolidBorder(new CDeviceRgb(203, 213, 225), 0.8f))
        .SetPaddings(8, 10, 8, 10)
        .Add(new CParagraph("Invoice #INV-2026-001").SimulateBold())
        .Add(new CParagraph("Date: 2026-12-22")));

    // Draw aligned text at exact coordinates (e.g. centered diagonal watermark)
    CParagraph watermark = new CParagraph("CONFIDENTIAL")
        .SetFontSize(36)
        .SetFontColor(new CDeviceRgb(203, 213, 225))
        .SimulateBold();
    document.ShowTextAligned(watermark, 297.5f, 421, 1,
        CTextAlignment.CENTER, CVerticalAlignment.MIDDLE, (float)(35 * Math.PI / 180));

    document.Close();
}
```

### 6. 使用 PDF SDK 處理產生結果

將產生的文件匯出為 `CPDFDocument`，即可使用 ComPDFKit PDF SDK 進行合併、加入浮水印、加密或編輯，無需儲存中間檔案。HTML 與郵件也可以透過 `ConvertToCPDFDocument` 以相同方式匯出。

```csharp
using ComPDF.PDFGeneration.Kernel.Geom;
using ComPDF.PDFGeneration.Layout;
using ComPDF.PDFGeneration.Layout.Element;
using ComPDFKit.PDFDocument;

// Without a CPdfWriter, the document can be exported as a CPDFDocument
using (CDocument layout = new CDocument(CPageSize.A4))
{
    layout.Add(new CParagraph("Ready for further processing"));

    CPDFDocument document = layout.ToCPDFDocument();
    try
    {
        CPDFInfo info = document.GetInfo();
        info.Title = "Quarterly Report";
        document.SetInfo(info);
        document.WriteToFilePath("processed.pdf");
    }
    finally
    {
        document.Release();
    }
}
```

## 執行範例專案

1. 複製本儲存庫：
   
   ```bash
   git clone https://github.com/ComPDFKit/compdf-generation-sdk-netcore.git
   cd compdf-generation-sdk-netcore
   ```

2. 將 License 檔案放置於 `ComPDF Generation for .NET Core/Samples/license_key_dotnet.xml`。所有範例的組件名稱都是 `Samples_ComPDFKit`，License 需要為該應用程式 ID 簽發。

3. 使用 **Visual Studio** 開啟 `ComPDF Generation for .NET Core/Samples/Samples.sln` 並執行範例，或使用命令列（.NET 8 SDK 以上版本）：
   
   ```bash
   cd "ComPDF Generation for .NET Core/Samples/CreateParagraph"
   dotnet run
   ```
   
   在 Linux 上，請先將 `.so` 檔案複製至輸出目錄再執行：
   
   ```bash
   dotnet build
   cp ../../Lib/*.so bin/Debug/net8.0/
   dotnet run --no-build
   ```

產生的 PDF 儲存於執行檔所在目錄的 `Output` 資料夾中。

## 免費試用與授權

ComPDF Generation SDK for .NET 提供 **30 天免費試用**，方便您在自身的應用程式中評估其 PDF 產生能力。

開始使用：

1. [註冊帳號](https://www.compdf.com/zh-tw/compdf-portal/signin?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw)，取得免費 License 並完成設定。
   ![ComPDF 取得試用 License](Images/ComPDF-Get-Trial-License.png)
2. 適合個人試用、功能驗證及工作流程測試。
3. 如需企業部署或商業合作，請聯絡[銷售團隊](https://www.compdf.com/zh-tw/contact-sales?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw)。

這降低了使用門檻，讓您更容易在決定是否深入業務使用之前，測試真實的 PDF 產生效果。

## 技術支援

ComPDF 擁有專業的研發團隊，提供完善的技術文件與開發指南，並在您回報問題時快速回應。

- 詳細資訊請造訪[開發文件](https://www.compdf.com/guides/pdf-sdk/dotnet-core/pdf-generation?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw)頁面。
- API 參考手冊請查看本儲存庫中的 [`api_reference_dotnetcore.chm`](./ComPDF%20Generation%20for%20.NET%20Core/api_reference_dotnetcore.chm)。
- 如需技術協助，請聯絡[技術支援](https://www.compdf.com/zh-tw/support?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw)。
- 如需客製化部署或取得準確報價，請聯絡我們的[銷售團隊](https://www.compdf.com/zh-tw/contact-sales?utm_source=github_generation-sdk-netcore&utm_medium=referral&utm_campaign=github_generation-sdk-netcore&ref_platform_id=github_compdf_tw)。

## 更新日誌

透過[更新日誌](./ComPDF%20Generation%20for%20.NET%20Core/release_notes.txt)掌握最新改進。

## 授權

SDK 授權與第三方聲明：[`legal.txt`](./ComPDF%20Generation%20for%20.NET%20Core/legal.txt)
