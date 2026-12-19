# Receipt row scanner

Take one photo of several Longo's receipts on your phone and get spreadsheet rows to paste into Excel:

| Date | TYC card | Barcode (13 digits) | Subtotal | Trs # | Lane |
|---|---|---|---|---|---|

- Receipts are read by Claude through the Anthropic API. Open **Settings** on the page, paste your API key (from console.anthropic.com), and save it. The key stays in your browser's local storage and is sent only to `api.anthropic.com`.
- **Copy rows** copies tab-separated text, so pasting into the first cell in Excel fills all six columns.
- A row is highlighted when the barcode doesn't contain the lane and Trs number, or when the handwritten card number was hard to read. You can tap any cell to fix it.

It's a single static `index.html`, served with GitHub Pages.
