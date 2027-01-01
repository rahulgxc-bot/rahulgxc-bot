# I find spreadsheet errors and build reports that update with your data

A total that looks wrong. A report someone rebuilds by hand every week. An old Excel file nobody trusts. Tell me which one you have, and you get the price before any work starts.

### [Ask for work](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?template=project-request.yml)

The form is a public GitHub issue and needs a free GitHub account. Describe the problem with made-up details, and do not attach real files.

<picture>
  <source media="(max-width: 600px)" srcset="assets/sheet-check-mobile.png">
  <img src="assets/sheet-check.png" width="100%" alt="Sample sheet with made-up sales for five channels. The Online row, 6,750, is highlighted because the total skips it. Total shown: 44,750 from SUM(B2:B5). Corrected total: 51,500 from SUM(B2:B6). Difference: 6,750, equal to the skipped row.">
</picture>

**Sample:** the total stops one row early and shows 44,750. With the Online row counted, it is 51,500. The missing 6,750 is that row. [Get this workbook](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/skipped-row.xlsx) and check it.

## Work you can test

### Find the cell that breaks a total

The sheet looks fine, but the number at the bottom is wrong. My scanner lists the cells to look at and says why.

<picture>
  <source media="(max-width: 600px)" srcset="assets/scanner-result-mobile.png">
  <img src="assets/scanner-result.png" width="608" alt="Scanner result for skipped-row.xlsx: 1 to fix. Cell B7, range stops early. The range ends at B5, but the next row holds a number of the same kind.">
</picture>

**Check it:** [open the scanner](https://rahulgxc-bot.github.io/excel-crime-lab/#scanner) and choose the sample workbook above. It flags cell B7, "Range stops early". Files stay in your browser.

Part of Excel Crime Lab, a game about real spreadsheet disasters. Built with JavaScript and SheetJS. [Source code](https://github.com/rahulgxc-bot/excel-crime-lab)

### Replace a report you rebuild by hand

The same sales get added up again for every store and month. Here you choose a store, and every figure and chart follows.

<picture>
  <source media="(max-width: 600px)" srcset="assets/sales-dashboard-mobile.png">
  <img src="assets/sales-dashboard.png" width="100%" alt="Sales dashboard sample filtered to the Park Street store: 517 bills, sales of 10,78,891 rupees, profit of 3,96,751 rupees and a margin of 36.8%, with sales and profit by month.">
</picture>

**Check it:** [open the live sample](https://rahulgxc-bot.github.io/rahulgxc-bot/) and set Store to Park Street. You should see 517 bills and sales of Rs 10,78,891. The 1,500 bills are made up.

Prefer plain Excel? Add a row to [this income and expense workbook](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/income-expense-dashboard.xlsx) and its monthly totals update, with no macros. The live page is built with JavaScript, the workbook with Excel formulas. [Source code](https://github.com/rahulgxc-bot/rahulgxc-bot/tree/main/docs)

### See what an old Excel file still carries

You are about to send an old `.xls` file. It may hold hidden sheets, names, and numbers copied from other files.

<picture>
  <source media="(max-width: 600px)" srcset="assets/old-file-scan-mobile.png">
  <img src="assets/old-file-scan.png" width="100%" alt="Excess Baggage scanning a made-up toy shop file drawn as an X-rayed suitcase. The list starts with 23 values from other files, 64 rows behind a pivot table and 2 hidden sheets.">
</picture>

**Check it:** [open Excess Baggage](https://rahulgxc-bot.github.io/excess-baggage/). The made-up toy shop file loads by itself and shows 23 values from other files and 2 hidden sheets. Files stay in your browser.

Built with JavaScript and no other libraries. [Source code and tests](https://github.com/rahulgxc-bot/excess-baggage)

## Fixes other projects have merged

- **[calamine](https://github.com/tafia/calamine)**, the Rust reader for Excel files: formulas in old `.xls` files that were wrong or missing now read correctly ([#896](https://github.com/tafia/calamine/pull/896), [#897](https://github.com/tafia/calamine/pull/897), [#902](https://github.com/tafia/calamine/pull/902))
- **[PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet)**, the PHP library for Excel files: old workbooks with many text boxes open again ([#5305](https://github.com/PHPOffice/PhpSpreadsheet/pull/5305))
- **[ofinTech Desk](https://github.com/OfinTech/ofinTech-Desk)**: reads old `.xls` workbooks, and amounts in lakh and crore ([#202](https://github.com/OfinTech/ofinTech-Desk/pull/202), [#276](https://github.com/OfinTech/ofinTech-Desk/pull/276))
- **[Oply](https://github.com/oply-dev/oply)**: PDF tables to Excel, and an invoice maker ([#81](https://github.com/oply-dev/oply/pull/81), [#80](https://github.com/oply-dev/oply/pull/80))
- **[DoxDock](https://github.com/mithun-srinivas/DoxDock)**: Excel to PDF ([#257](https://github.com/mithun-srinivas/DoxDock/pull/257))
- **[cvMaker](https://github.com/Tibab222/cvMaker)**: a resume template that recolours from one accent value ([#208](https://github.com/Tibab222/cvMaker/pull/208))

<details>
<summary>More merged work, and fixes waiting for review</summary>

- **[Simple Invoicing](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software)**: clearer e-way bill messages and labels ([#1923](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software/pull/1923), [#1925](https://github.com/nikhilb2/simple-invoicing-free-gst-billing-software/pull/1925))
- **[Reelkit Studio](https://github.com/thedestructorrrr/reelkit-studio)** and **[AuraPPH Triveni](https://github.com/AuraPPH/aurapph-triveni-backend)**: Hindi versions and plain-language docs ([#46](https://github.com/thedestructorrrr/reelkit-studio/pull/46), [#28](https://github.com/AuraPPH/aurapph-triveni-backend/pull/28), [#29](https://github.com/AuraPPH/aurapph-triveni-backend/pull/29))
- **Waiting for review:** lakh and crore formats in [Docling](https://github.com/docling-project/docling) ([#6250](https://github.com/docling-project/docling/pull/6250))

</details>

I work with Claude, an AI tool, and test each fix before I send it.

## Other work

I also read bills into Excel and make booking sheets, floor plans, websites, invites and resumes. See all services in [English](https://github.com/rahulgxc-bot/rahulgxc-bot/blob/main/SERVICES.md), [हिंदी](https://github.com/rahulgxc-bot/rahulgxc-bot/blob/main/README.hi.md) or [Hinglish](https://github.com/rahulgxc-bot/rahulgxc-bot/blob/main/README.hinglish.md), or the [BillSaaf bill checker](https://github.com/rahulgxc-bot/rahulgxc-bot/blob/main/SERVICES.md#billsaaf-my-gst-bill-checker).
