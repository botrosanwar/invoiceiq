# InvoiceIQ: Project Scope (v1)

## Goal

InvoiceIQ reads supplier invoices (scanned PDFs or images), extracts key fields into structured JSON, and flags likely problems such as duplicates and wrong totals. It is designed for the accounts payable team of any company that receives invoices from vendors.

## Input and output

**Input:** invoices as PDF or in image format

**Output:** a JSON object like this:

*Example 1: all fields found*

```JSON
{
  "vendor_name": "Acme Supplies Ltd",
  "invoice_number": "INV-2026-0042",
  "invoice_date": "2026-11-15",
  "currency": "USD",
  "subtotal": 1800.00,
  "tax": 252.00,
  "total": 2052.00,
  "flags": []
}
```

*Example 2: invoice number not found*

```JSON
{
  "vendor_name": "Acme Supplies Ltd",
  "invoice_number": null,
  "invoice_date": "2026-11-15",
  "currency": "USD",
  "subtotal": 1800.00,
  "tax": 252.00,
  "total": 2052.00,
  "flags": ["missing_field"]
}
```

## Fields extracted (v1)

| Field name     | Data type                   | Required? | Example           |
| -------------- | --------------------------- | --------- | ----------------- |
| Vendor name    | String                      | Yes       | Acme Supplies Ltd |
| Invoice number | String                      | Yes       | INV-2026-0042     |
| Invoice date   | Date (YYYY-MM-DD)           | Yes       | 2026-11-15        |
| Currency       | String (3-letter ISO code) | No        | USD               |
| Subtotal       | Decimal                     | No        | 1800.00           |
| Tax            | Decimal                     | No        | 252.00            |
| Total          | Decimal                     | Yes       | 2052.00           |

## Checks (v1)

| Flag               | Rule                                                                                                                                                                                          |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| total_mismatch     | **When** --> abs(total − (subtotal + tax)) > 0.01, while "0.01" is a tolerance in currency units, for rounding. Note that this check is skipped when subtotal, tax, or total is null. |
| possible_duplicate | * Same normalized vendor name, total within 0.01, and dates within 7 days<br />* Same normalized vendor name and invoice number with edit distance ≤ 1                                     |
| missing_field      | Flag when any of vendor name, invoice number, invoice date, or total is **null**                                                                                                        |

## Some definitions

* **Normalized (text):** lowercase, trim spaces, remove punctuation, and treat common suffixes such as "Ltd." and "Limited" as the same.
* **Normalized (values):** dates in `YYYY-MM-DD`, amounts as decimals with two digits after the point.
* **Edit distance:** the minimum number of single-character changes (insert, delete, replace) needed to turn one text into another. "INV-1042" to "INV-1042A" is 1.
* **Flag:** a flagged invoice goes to a human reviewer, and it is not rejected automatically.

## Success metrics

1. Average field-level F1 of at least 0.90 after normalization across vendor name, invoice number, invoice date, and total as a whole (not each field), measured on a held-out test set of 100 invoices. The fine-tuned model must also beat the OCR-and-rules baseline by at least 0.10 F1.  (provisional numbers).
2. Recall of at least 0.85 and precision ≥ 0.80 on 10 injected duplicates, including exact copies, copies with a different invoice number, and copies with a small typo in the vendor name. (provisional numbers)
3. Exact-match accuracy of the total (after normalization) of at least 0.95. This is a stricter target than the 0.90 average because amounts are the costliest field to get wrong
4. The total_mismatch check detects at least 99% of invoices with an injected arithmetic error.
5. The API returns a result in under 3 seconds per invoice on a CPU.

## Out of scope

* **Approving invoices**: the project only reads invoices and flags possible errors, but a human reviewer makes the final approval.
* **Three-way matching against a PO or GRN**: it only checks the invoice against itself (do the totals add up?) and against other invoices (is it a duplicate?)
* **Paying invoices**: any money transfer process is out of the scope of this project.
* **Integration with a real ERP**: the project doesn't provide an integration with a real ERP system.

## Known limitations

* English invoices only.
* Printed (not handwritten) invoices.
* The total_mismatch rule assumes total = subtotal + tax, so correct invoices that include shipping fees or discounts may be flagged wrongly.
* Line items are not extracted.
* The model is trained on public and synthetic data, so its performance on real-world invoice layouts is unknown.
* Single-page invoices only.
