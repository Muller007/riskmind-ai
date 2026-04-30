
## Loan Default Prediction Data Dictionary

| Column | Data Type | Description |
|---|---|---|
| LoanID | String | Unique identifier for each loan application. |
| Age | Integer | Age of the borrower (years). |
| Income | Integer | Annual income of the borrower. |
| LoanAmount | Integer | Total amount requested for the loan. |
| CreditScore | Integer | Borrower's creditworthiness score (typically 300–850). |
| MonthsEmployed | Integer | Total duration of current employment in months. |
| NumCreditLines | Integer | Number of active credit lines/accounts the borrower holds. |
| InterestRate | Float | Annual interest rate applied to the loan. |
| LoanTerm | Integer | Length of the loan repayment period in months. |
| DTIRatio | Float | Debt-to-Income ratio (total monthly debt / gross monthly income). |
| Education | Categorical | Highest education level (High School, Bachelor's, Master's, PhD). |
| EmploymentType | Categorical | Employment status (Full-time, Part-time, Self-employed, Unemployed). |
| MaritalStatus | Categorical | Marital status (Single, Married, Divorced). |
| HasMortgage | Binary | Whether the borrower has an existing mortgage (Yes/No). |
| HasDependents | Binary | Whether the borrower has people depending on their income (Yes/No). |
| LoanPurpose | Categorical | Reason for the loan (Home, Auto, Education, Business, Other). |
| HasCoSigner | Binary | Whether the loan is backed by a second party (Yes/No). |
| Default | Binary | Target Variable: 1 = Defaulted, 0 = Paid in full. |

------------------------------



