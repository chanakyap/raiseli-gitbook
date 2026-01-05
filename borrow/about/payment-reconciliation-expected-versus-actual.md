Objective:  

When the administrator uploads or pulls the borrower payment information up into the Raiseli Servicing>Project Payments table before he/she distributes the money to the investors, it is most helpful for the administrator to be alerted if:   
i) the actual borrower payment is NOT equal to the expected borrower payment and/or  
ii) the actual service fee is NOT matching the expected service fee, and/or  
iii) the UPB dollar amount post-payment differs from the UPB dollar amount in the Raiseli database, .     
  
Business Rules for Payment Reconciliation

**1) Matching the Expected Payment**: If the actual gross borrower payment presented in the Servicing>Project Payment table is not equal to the expected monthly payment, then that specific line entry is highlighted in a warning yellow color indicating that the administrator needs to determine "why" there is a discrepancy and if that discrepancy is correct or incorrect. 

The actual gross borrower payment is the sum of   
a) Principal paid   
2) Interest paid   
3) Other paid (if any,) 

**2)Matching the Service Fee:**  If the actual service fee associated with the project is not equal to the expected monthly service fee, the line in the Project payments table will also present shaded in the warning yellow color.  

**3)** **Checking the UPB $ value**:  If the UPB dollar value post-payment differs from the UPB dollar value in the Raiseli database, then the line entry will be shaded in the error "red" color.  This flags the Administrator that he/she must figure out why there is a discrepancy.  
  
**Note:**  All three of the above rules are in place regardless of how the borrower information was sourced:  --via FCI ACH Notification (pdf) or via the manual payment form, or from the multiple payment upload using excel template.   _(See the background section below for more info on how the borrower payment information is brought into the Project Payment table for distribution to investors)_   
    
**Things to keep in mind  
A)** Yellow or red warning notification does not prevent the administrator from distributing the payment line entry. 

  
**B)**  A "coincidence" where the sum of Principal, Interest, and Other may equal the expected payment erroneously.  For example, the expected payment is $5633.33 and the expected entries are  
Principal = $0  
Interest = $5633.33  
Other = $0  
BUT the Actual payment , by coincidence is Principal = 0; Interest = $5603.00 and Other = $30.33.  The sums will match but only by coincidence.   It could happen but is an outlier situation.  GS says dev can go more granular in another sprint, but a decision is needed if it's worth it.     
  
**C)** When the admin is completing a "Manual Entry", typically the service fee is NOT entered on a separate line (as it would in the FCI ACH Notification pdf).  Therefore if the line is rendered "yellow", because of a mismatch, the administrator won't know if the culprit was the Service Fee failed to match OR if the Payment failed to match.    
  
**Background:**    
Borrower Payments can be uploaded to the Raiseli System for distribution in three different workflows:  

  
**1)** Via **FCI ACH Notification (pdf)** where the Raiseli system reads the pdf in Box; then pulls the information into the  Admin>Servicing>Project Payments table for distribution to the noteholders.  This is the most frequent means of borrower payment distribution.    FCI notifications present the Gross Payment on 1 line entry and use a separate line entry for the Service Fee.   
![2022-02-22_Sample_FCI_ACH_Borrower_Payment_Notification.png](https://help.raiseli.com/hc/article_attachments/4466911163540/2022-02-22_Sample_FCI_ACH_Borrower_Payment_Notification.png)

**2)** Via the Admin **Manual Payment form** found at Admin>Servicing>Project Payment > Single Manual Payment form.   Typically, when Admin enters a manual payment, they will include Principal, Interest, Service Fee, and Other all on one line, unlike #1 above, which presents the Service fee in a separate line entry.    
![2022-02-22_Single_Manual_Payment_form.png](https://help.raiseli.com/hc/article_attachments/4466911237780/2022-02-22_Single_Manual_Payment_form.png)  
  
**3)** Via the **Multiple Entry Spreadsheet Template.**   This template contains the same information as the FCI ACH notification, except for the UPB.   Admin can add entries replicating the FCI ACH notification OR Admin could combine the service fee line with the borrower payment line.   
  
![2022-02-22_Layout_of_Multiple_Payment_Template.png](https://help.raiseli.com/hc/article_attachments/4466917369620/2022-02-22_Layout_of_Multiple_Payment_Template.png)