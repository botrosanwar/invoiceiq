# How an invoice travels through a company, and where it goes wrong

This document explains how a supplier invoice moves through a company, from the purchase request to the accounting entry, and where mistakes such as duplicates and wrong totals enter the process. It also defines the invoice fields that InvoiceIQ extracts and the problems it flags. It is the domain background for the rest of the project.

## Procure to Pay (P2P) process explained

**1. Receive and approve purchase request (P.R)**

* The employee asks to buy something with its description and quantity
* The purchasing employee receives the request

**2. Invite quotes from various vendors (suppliers)**

* Company receives multiple quotes from various vendors and choose the best one

**3. Issue a purchase order (P.O)**

* Company formally orders from supplier

**4. Receive goods/services from the supplier**

* The goods are inspected in accordance with the purchase order issued by the company
* Company confirms it received the goods/services
* Prepare a goods receipt note (GRN) having the record of goods entering the organization
* A report on quality is prepared (only if the goods are accepted)
* If goods are rejected, they are sent back through a material return note (MRN)

**5. Send supplier invoice to the accounts payable department**

* Supplier asks to be paid
* The invoice includes all the details such as description, quantity, price, date of delivery, and other things (*see invoice section*)

**6. Process the invoice**

* Before entering the data, first it has to be matched with all the documents (does invoice = PO = receipt?)
* If not matched, usually the invoice is put on hold and the accounts payable team contacts the supplier or the buyer to resolve it

**7. Approve the payment**

* Once the payment is approved, it is released on the due date set by the payment terms
* Release the payment to the vendor, and money leaves the bank

**8. Accounting entry**

* Recorded in the general ledger (ERP system)

## What is on an invoice?

An **invoice** generally includes

* **Identification details** (seller and buyer info, invoice number, dates)
* **Itemized goods or services** (descriptions, quantities, unit prices, line totals)
* **Payment totals** (subtotal, taxes, discounts, total due)
* **Payment instructions** (terms, methods, and notes)

### Identification & Tracking Details

* **Document label**: The word 'Invoice' clearly at the top
* **Unique invoice number**: A sequential or unique tracking ID (such as INV-2026-0042)
* **Seller information**: Business/legal name, logo, billing/mailing address, phone, email, and tax registration ID (if applicable)
* **Buyer information**: Client or company name, billing address, contact person, and buyer tax ID (when required)
* **Dates**: Issue date (when the invoice is created) and payment due date
* **Reference numbers**: Purchase order (PO) number, order number, customer ID, or project/contract number

### Itemized Goods or Services

* **Item code or SKU**: Product ID or service code
* **Description**: Clear explanation of each product or service provided, including service dates or milestones if relevant
* **Quantity or hours**: Number of units, items, or billable hours
* **Unit price or rate**: Cost per item or hourly/project rate
* **Line total**: Quantity multiplied by unit price for that specific line

### Payment totals

* **Subtotal**: Combined total of all line items before taxes, shipping, or discounts
* **Discounts or credits**: Agreed-upon reductions, promo discounts, deposits already paid, or credit notes
* **Additional fees**: Shipping, freight, delivery, handling, or customization charges
* **Taxes**: Applicable sales tax, VAT, or GST rate and calculated tax amount (plus tax-exempt notes if relevant)
* **Total amount due**: Final balance owed, along with the currency (e.g., USD, EUR, EGP).

### Payment instructions

* **Payment terms**: When payment is expected (e.g., Due on receipt, Net 15, Net 30) and any late-fee or early-payment terms
* **Payment methods & instructions**: Accepted ways to pay (bank transfer/IBAN, credit card, check, online payment link, check mailing address)
* **Notes or terms**: Thank-you message, warranty/return details, or legal/tax remarks (such as reverse-charge notes for cross-border B2B)

## Fields InvoiceIQ extracts (v1)

| Field          | What it is                                                               | Why it matters to the project                                                                        |
| -------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Vendor name    | The supplier who issued the invoice                                      | Tracking vendor history for future deals, and a duplicate-detection signal along with invoice number |
| Invoice number | The unique ID                                                            | Used to detect duplicates                                                                            |
| Invoice date   | The invoice issue date                                                   | Used to calculate the payment due date and to spot duplicates                                        |
| Currency       | e.g., EGP, USD                                                           | Needed to compare amounts correctly and to catch mismatched currencies                               |
| Subtotal       | Total of all line items before any taxes or extra fees                   | Used to verify the total: subtotal + tax + fees − discounts                                         |
| Tax            | The applicable taxes or VAT                                              | Used to check the tax amount and the total                                                           |
| Total          | The total amount due after apply any fees or discounts (the paid amount) | The final amount owed. It is checked against subtotal + tax + fees − discounts                      |

## Common Invoicing Issues

1. **Duplicate invoices**: It happens when the same bill enters the accounts payable more than once. This could happen due to multiple reasons such as data entry typos or duplicate vendor profiles. The company pays the same invoice twice and then has to recover the money from the vendor.
2. **Arithmetic errors**: The totals do not add up, or an agreed discount was not applied.
3. **Mismatch with the PO or receipt**: The mismatch could be in wrong price, quantity, or billing for goods never received.
4. **Fraud**: A fake invoice, or a copy of a real invoice with different bank details.

## Where this project fits

### What the project does

* **Reading the invoice**: extract the fields from the image or PDF into structured data (JSON).
* **Storing the data**: save the extracted records in a database. This is the project's own storage, not an ERP.
* **Flagging problems**: spotting any problem could exist in the invoice
  * **Duplicate invoices**: same vendor, similar total, and similar date, even if the number differs.
  * **Arithmetic errors**: totals that don't add up.
  * **Missing fields**: required fields that could not be found.

### What the project does not do

* **Approving invoices**: the project only reads invoices and flags possible errors, but a human reviewer makes the final approval.
* **Three-way matching against a PO or GRN**: it only checks the invoice against itself (do the totals add up?) and against other invoices (is it a duplicate?)
* **Paying invoices**: any money transfer process is out of the scope of this project.
* **Integration with a real ERP**: the project doesn't provide an integration with a real ERP system.

## Sources

* [What is the Procure-to-Pay (P2P) process?], The Procurement Life, [youtu.be/sYq0mzVEzB4?si=eaaDNE0T4uQjmo8o](https://youtu.be/sYq0mzVEzB4?si=eaaDNE0T4uQjmo8o)
* [Understanding Accounts Payable (AP) with Examples and How to Record AP], Investopedia, [www.investopedia.com/terms/a/accountspayable.asp](https://www.investopedia.com/terms/a/accountspayable.asp)
