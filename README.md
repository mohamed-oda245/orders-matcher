# Orders matcher

A browser-only tool for a small shop that keeps orders in a sheet and money in a bank statement.
Paste both side by side and it shows which orders actually got paid, which ones still have no money
against them, and which statement lines have no order behind them. Arabic interface, right to left.
No upload, no signup, no server: the matching runs in the page.

**Live:** https://mohamed-oda245.github.io/orders-matcher/

**Demo:** https://mohamed-oda245.github.io/orders-matcher/?demo=1 loads the invented sample rows and
runs the match on open, so you can see the output without pasting anything.

**The sample rows are invented.** Eight orders and eight statement lines, made up to show the output
shape. They are not a client's numbers and not a real result.

## How it decides a match

- The amount has to be the same. The sign is ignored, so 420 and -420 read as the same amount.
- The dates have to be within 3 days of each other. If one side has no date at all, the amount alone
  decides and the row is still reported.
- Each statement line is used once. If several lines could pay the same order, the one with the
  nearest date wins.
- Unmatched orders and unmatched statement lines are listed separately, with their totals and the
  difference between the two sides.
- If an unmatched order and an unmatched statement line are within 10% of each other, both are
  flagged as worth a look. They are not counted as matched.

## How to use it

Paste the order export into the first box and the statement into the second, then press طابِق.
Both boxes accept tab or comma separated rows, with or without a header row, and Arabic or Latin
digits. Column headers in Arabic or English are recognised (`المبلغ`, `amount`, `total`; `التاريخ`,
`date`; `المنتج`, `product`; `رقم الطلب`, `order_id`). Paste a header line and it is used; paste
without one and the amount and date columns are guessed from the values.

## What it does not do

- It does not know the currency. The numbers come out exactly as they are in your file, so set the
  currency yourself.
- It does not match on the customer name or the invoice number, because bank statements usually do
  not carry either. The match is amount and date only.
- Repeated amounts on close dates can be ambiguous. It picks the nearest date and tells you to look
  at the row yourself.
- A statement line that pays several orders in one transfer will not match them, and neither will a
  part payment.
- Nothing is saved and nothing is sent. Close the page and the data is gone.
- There are no automated tests. It is one HTML file; the matching logic is exported so it can also
  be run outside the page, which is how it was checked.

Built by the5vs as a free tool, not a quote and not a service request.

## Licence

MIT, Copyright (c) 2026 Mohamed Ouda. See [LICENSE](LICENSE).

The licence covers this page and its matching logic. It does not cover your own order and bank
files: those never leave the browser, nothing is uploaded, and no copy of them is stored in this
repository. The sample rows shipped in the page are invented products with no people, accounts or
real amounts in them.

Live demo: https://mohamed-oda245.github.io/orders-matcher/
