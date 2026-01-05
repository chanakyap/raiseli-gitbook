Funding dates for Raiseli ORIGINATED loans versus IMPORTED loans

ORIGINATED on RAISELI:  
a) Funding  date is the date the ADMIN changes the project's syndication status from "Escrow" to "Funded"  
b) However, the note PDF field:  "Original Issue Date" uses the Closing Date pulled from the Salesforce Loan object when it creates the Note PDF;  this was done so ADMIN would have control over the date in case it needed to be adjusted, however, it also creates the responsibility for ADMIN to have correct dates inputted into the SF loan object BEFORE closing a loan on the Raiseli platform

c) If the note closing date is to be adjusted for any reason. then we can edit the closing date in the SF Loan OBJECT and update the cache.  

 IMPORTED LOANS:

Close Date is the date the loan was imported into Raiseli and does not update. 

\------------------------------------------------------------------------------------------------ 

GS comments taken from Slack: ". We can internally distinguish Raiseli vs imported loans... so we can update from SF loan object close date with a fresh pull for the Raiseli platform loans and NOT do so for the imported loans. However, for the imported loans, it assumes that the imported date will certainly be the close date for good, can't be changed again. What this means is, from the imported date onward, it becomes formally a Raiseli loan for all payments, earnings, etc. I believe this is precisely what is desired without needing to ever adjust from external inputs."  (Ref Dec 2018 / BH # 1300)