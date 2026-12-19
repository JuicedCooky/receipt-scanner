# Receipt row scanner

Take one photo of several Longo's receipts or handwritten slips on your phone and get spreadsheet rows to paste into Excel:

| Date | TYC card | Barcode (13 digits) | Subtotal | Trs # | Lane |
|---|---|---|---|---|---|

- Receipts are read by Claude through the Anthropic API. Open **Settings** on the page, paste your API key (from console.anthropic.com), and save it. The key stays in your browser's local storage and is sent only to `api.anthropic.com`.
- **Download Excel** saves an .xlsx (card numbers and Trs # kept as text so leading zeros stay, real dates, $ subtotals, a Check column and a total).
- **Copy rows** copies tab-separated text, so pasting into the first cell in Excel fills all six columns.
- Paste your existing table (from Excel) into the **Paste your existing table** box or straight into any grid cell; scans are added below it.
- Duplicate rows (same barcode, or identical rows) are highlighted yellow; **Remove duplicates** keeps the first copy, and **Undo** brings them back.
- A row is highlighted when the barcode doesn't contain the lane and Trs number, or when the handwritten card number was hard to read. You can tap any cell to fix it.

It's a single static `index.html`, served with GitHub Pages.

## Sync across devices

Open **Sync across devices (GitHub)** on the page to save the sheet as a JSON file in a GitHub repo, so every device sees the same rows.

1. Create a **private** repo, e.g. `receipt-data`, with "Add a README" ticked (card numbers should not go in a public repo).
2. Create a fine-grained token at github.com/settings/personal-access-tokens: *Only select repositories* → that repo; *Contents: Read and write*.
3. On each device, paste the token, check the repo and file path, and tap **Connect & sync**.

Changes upload a few seconds after you make them, and the page pulls the latest copy when you open or return to it. If two devices change the sheet at the same time, their changes are merged.
