### Payment
- **610 (660 - 670)**
    - 610: with Return  // 611 - Reversal of a bounced
    - 660: Estimated    // 661
    - 670: Subsequent   // 671

### Penalty & Interest
- **Debit:** the charge, **Credit**: cancelation/abatement if you get wavied
  
| Category | Description | Assessment(Debit)/Abatement(Credit)|
|---|---|---|
| Penalty | Failure to File (FTF) – Delinquency Penalty | 166/ 167 |
| Penalty | Estimated Tax Penalty (Computer-Generated) | 176/177 |
| Penalty | Estimated Tax Penalty (Manual/self assessed) | 170/171 |
| Penalty | Failure to Pay (FTP)(Tax owed is not paid by the due date) | 276/277 |
| Interest | Interest Assessed | 196/197(rarely reduced)|

### Payment & Credit Codes Quick Reference
- **430:** **Estimated Tax Declaration** (linked to estimated tax / Form 1040-ES processing)
- 610 (660-670)
    - **610:** **Remittance with Return** (paid when filing return)
    - **660:** **Estimated Tax Payment** (quarterly/estimated credit)
    - **670:** **Subsequent Payment** (payment after return/initial posting; can include levies)
- **386:** **Clearance of Overpayment** (small overpayment cleared, typically under $1.00)
- **716:** **Generated Overpayment Credit From Prior Period** (computer-generated carryforward credit from prior year)
- **760:** **Substantiated Credit Payment Allowance** (proven payment that missed Master File)
- **766:** **Generated Refundable Credit Allowance** [EIC/fuel tax](— refundable credit applied to module (or reverses a Treasury offset when paired with an offset trace number)
       - **CRN 262:** **Premium Tax Credit** [Credit Reference Number]
       - **CRN 336:** **Additional Child Tax Credit**
    - 767: Reverses a previously posted **TC 766** credit allowance.
    - 768: Separate transaction code for **Earned Income Credit** rather than a CRN under TC 766.
- 336: **Interest on Deficiency / Examination** (interest assessed on additional tax/deficiency)
- 386: **Clearance of Overpayment** (small overpayment cleared, typically under $1.00)

### Credits & Withholdings
- 806 (826 - 836)
    - 806: **Tax Withhelding Credit/Excess FICA** (withholding and excess FICA claimed on return)
    - 826: **Overpayment Transferred** (credit moved out to another tax balance). Auto pay off an outstanding debt in a different tax year(paired with Credit code 706)
    - 836: **Credit Elect Applied to Next Period** (overpayment elected as credit forward to next tax period)
- **846:** **Refund of Overpayment** (refund issued)
    - 841: **Cancelled Refund / Returned Refund** (refund canceled, returned, or reversed)
 
--------------------
When an **amended return** (such as Form 1040-X) is processed on an IRS account, it typically shows up as a **sequence of codes** rather than just one code:

### 1. Filing & Routing Codes (Usually Appear First)

* **TC 977 (Amended Return Filed):** Shows the amended return posted to the module (any dollar figure beside it is typically a remittance received with the filing, not the tax change itself).
* **TC 971 (Miscellaneous Action / Notice):** Often appears on the same date as **TC 977** to show the amended return or claim was routed for processing (or can pair with routing Action Codes like **AC 010** or **AC 012–015**).
* **TC 976 (Duplicate Return):** Sometimes appears instead of or alongside **977** when a subsequent return is logged against a period that already has a return on file.
* **Freeze / Hold Codes (such as TC 570):** May appear while the return or adjustment is held for review.

### 2. Adjustment / Decision Codes (Appear After Processing)

Posting **TC 977** alone does not change the tax liability—watch for an adjustment code next:

* **TC 290 (Additional Tax Assessed):** Adds tax (a `$0.00` TC 290 can mean a review closed with no extra tax added or a claim disallowed).
* **TC 291 (Abatement of Prior Tax Assessment):** Reduces previously assessed tax (posts as a negative amount).
* **TC 300 / TC 301:** Examination/audit tax assessment or abatement, when examination is involved.

### 3. Outcome Codes (Follow the Adjustment)

* **TC 971 (Notice):** Often follows an adjustment to show a notice (such as a CP21-series adjustment notice) was issued.
* **TC 846 (Refund Issued):** Appears if the processed amendment results in an overpayment refund.
* **Payment / Credit Codes (such as TC 670 or TC 610):** Appear if a payment was made with or after the filing.

### Quick Mental Shortcut

**977 (received/routed)** $\rightarrow$ **290/291 (tax changed or abated)** $\rightarrow$ **846 (refund out)** (if overpaid).

Good catch—**TC 976** (duplicate return) and **TC 971 with review Action Codes** (such as **AC 044** for CP05/CP05A review notices) were left out of the short arrow chain.

Here is the fuller amended-return arrow chain with those included:

- **977 (amended return filed) + 971 (routed/notice [AC 010 or AC 012–015]) [+ 976 (duplicate return)]** 
    - $\rightarrow$ **[570 (freeze/hold) + 971 review/AC 044]** 
    - $\rightarrow$ **290/291 (general tax change ie assessed/abated) or 300/301 (exam or audit dept tax change)**
    - $\rightarrow$ 971 (adjustment notice, e.g., CP21)
    - $\rightarrow$ **[610/670 (payment)] / [846 (refund out)]**

### What Those Extra Pieces Mean in the Chain

* **971 with 977:** Logs routing or notice handling when the amended return posts (often with routing Action Codes like **AC 010** or **AC 012–015**).
* **976:** Flags a duplicate return when another return posts for a period that already has a return on file.
* **570 + 971 (review/AC 044):** Shows a processing or review hold paired with a review notice (such as CP05 / CP05A).

### Quick Tip on TC 716

* **716 vs. 710:** **716** is the computer-generated prior-period overpayment credit applied forward (for enumerated forms in Doc 6209), whereas **710** is the manual version.
