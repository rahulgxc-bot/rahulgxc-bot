# BillSaaf · From invoice scans to checked Excel reports

**Which bills need a second look before you close the month?**

I'm Rahul, a data analyst. I built BillSaaf to help finance teams catch duplicate invoices, mismatched totals and hard-to-read figures before they reach a spreadsheet.

[See an example](#three-invoices-one-review-queue) · [Ask about a custom workflow](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?title=Invoice%20workflow%20enquiry) · [Share feedback](https://github.com/rahulgxc-bot/rahulgxc-bot/issues)

## Three invoices, one review queue

Imagine these three files arrive in the same batch. The second is a scan of the first, and the third has a ₹90 discrepancy.

| Sample file | Invoice | Base + GST | Printed total | Review decision |
|:---|:---|---:|---:|:---|
| PDF | A-104 | ₹10,000 + ₹1,800 | ₹11,800 | **Matches** |
| Scan | A-104 | ₹10,000 + ₹1,800 | ₹11,800 | **Hold** · Possible duplicate |
| PDF | A-105 | ₹5,000 + ₹900 | ₹5,990 | **Check** · Expected ₹5,900 |

The reviewer can focus on two questions. Is A-104 a resubmission? Why does A-105 show ₹5,990? This is an illustrative example using fictional amounts.

## How BillSaaf works

1. **Read a batch** of PDF invoices and use OCR for scanned pages.
2. **Check the figures** against invoice totals and GST lines. Flag invalid GSTINs and hold possible duplicates for review.
3. **Review uncertain values** before relying on them. A person resolves unclear entries.
4. **Export the results** as an Excel summary and a PDF report.

> **Tested on 42 synthetic invoices.** In that sample, the Excel and PDF totals matched the on-screen totals to the paisa. Performance on real client documents has yet to be measured.

## Work with me

I build tools for invoice processing, Excel reporting and recurring data checks. If your team retypes the same fields every month, [describe your workflow](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?title=Invoice%20workflow%20enquiry) with three details.

- **Input** — scanned pages, digital PDFs or a mix
- **Volume** — approximate number of invoices per month
- **Output** — spreadsheet columns or checks you need

GitHub issues are public. Please use fictional examples and leave out real invoices, tax IDs, bank details and contact information.
