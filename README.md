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
### Amended Return Filed:
- **977 (amended return filed) + 971 (routed/notice [AC 010 or AC 012–015]) [+ 976 (duplicate return)]** 
    - $\rightarrow$ **[570 (freeze/hold) + 971 review/AC 044]** 
    - $\rightarrow$ **290/291 (general tax change ie assessed/abated) or 300/301 (exam or audit dept tax change)**
    - $\rightarrow$ 971 (adjustment notice, e.g., CP21)
    - $\rightarrow$ **[610/670 (payment)] / [846 (refund out)]**

### **Automated Underreporter (`AUR`)
- **922 / 971 (AUR flag or notice, e.g., AC 089 / -F freeze)**
- $\rightarrow$ **[570 (hold/pause)]** + 971 (notice/action)
- $\rightarrow$ **290 (tax added) / 300 (exam tax added)** or **571 / 291 (hold released / tax abated)**

### How to Read It Fast

* **922 / 971 first:** Signals AUR activity, a notice, or an AUR freeze marker (such as **AC 089** with the **`-F`** freeze).
* **[570] in the middle:** Optional pause/hold while the mismatch or notice response is handled.
* **End branch:** **290** (or **300** if exam-related) means extra tax was assessed; **571** or **291** means a hold lifted or tax was abated.

Keep it in your head as: **922/971 (AUR + freeze/notice) $\rightarrow$ [570 hold] $\rightarrow$ 290/300 (tax up) or 571/291 (cleared/abated)**.
