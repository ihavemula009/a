### Payment
- **610 (660 - 670)**
    - 610: with Return  // 611 - Reversal of a bounced
    - 660: Estimated    // 661
    - 670: Subsequent   // 671
||with Return |Estimated |Subsequent|
|---    |---         |---       | ---|
|    **Payment**  |**610**         |(**660**       |**670**)|
|Reversal of a bounced|661       |661      |671|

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



### Quick Tip on TC 716

* **716 vs. 710:** **716** is the computer-generated prior-period overpayment credit applied forward (for enumerated forms in Doc 6209), whereas **710** is the manual version.
