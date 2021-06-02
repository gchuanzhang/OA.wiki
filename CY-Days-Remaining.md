### CY Days Remaining
#### Description:
###### - To calculate the number of days remaining CY.
###### - Used in Max Risk calculator.
#### Code:
###### CY Days Remaining = CALCULATE(COUNT('Calendar'[Date]), 'Calendar'[Date] > TODAY(), 'Calendar'[Fiscal Year] = 2021)