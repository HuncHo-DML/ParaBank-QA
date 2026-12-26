# ParaBank QA: manual testing project

Manual testing of [ParaBank](https://parabank.parasoft.com/parabank/index.htm), a public demo banking site by Parasoft. I did not build the application. This repository holds my testing work only.

## Scope

Registration, login, account opening, fund transfers, bill payment, transaction history and logout, tested against 8 practice requirements (R1 to R8). These are not Parasoft's official rules.

Out of scope: loan requests, API testing, automation, security testing and load testing.

## Results of the first test round

| Test cases | Passed | Failed | Defects |
| --- | --- | --- | --- |
| 39 | 30 | 9 | 9 |

All defects are open. Retest and regression are still to be done.

## Defects (logged in Linear)

| ID | Test case | Defect | Severity |
| --- | --- | --- | --- |
| DML-15 | TC19 | Transfer above the available balance is accepted | Critical |
| DML-17 | TC21 | Negative transfer amount is accepted | Critical |
| DML-18 | TC26 | Overdrawing transfer leaves the source account negative | Critical |
| DML-22 | TC39 | Accounts Overview opens by its address after logout | Critical |
| DML-19 | TC33 | Completed transfer is missing from account history | High |
| DML-20 | TC34 | Bill payment is missing from account history | High |
| DML-14 | TC06 | First name containing only spaces is accepted | Medium |
| DML-16 | TC20 | Transfer of 0 is accepted | Medium |
| DML-21 | TC38 | Account menu displays after pressing Back following logout | Medium |

## Environment and tools

- Windows 11 PC
- Linear for defect tracking

## Files

- `docs/ParaBank-QA.pdf`: requirements, test plan, test cases, results, screenshots and defect sheet
