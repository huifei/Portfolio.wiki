TransactionTypes

|ID  |Name                               |Type|
|--- |---------------------------------- |--- |
|1   |Cash In                            |0   |
|2   |Cash Out                           |0   |
|3   |Interest Income                    |0   |
|4   |Misc Income                        |0   |
|5   |Misc Charges                       |0   |
|6   |Buy (deduct from Cash balance)     |1   |
|7   |Sell (add to Cash balance)         |1   |
|8   |Cash Dividend (add to Cash balance)|1   |
|9   |Bonus Shares                       |1   |
|10  |Share Split                        |1   | 
|11  |Reverse Split (Consolidation)      |1   |
|12  |Shares In                          |1   |
|13  |Shares Out                         |1   |

Stocks

|ID |Code  | Name        | NoOfShare | Amount |
|---|------|------       |-----------|--------|
|1  |3379  |INSAS BERHAD |       7000| 2.000  | 
|2  |7214  |A-RANK BERHAD|        100| 2.000  |

Transactions

|ID|TransactionType|TransactionDate|StockName|NoOfShare|PricePerShare|Brokerage|ClearingFee|StampDuty|Charges|DividendPershare|Amount|
|--|---------------|---------------|---------|---------|-------------|---------|-----------|---------|-------|----------------|------|
|1 |Cash In        |01/01/2017     |NULL     |NULL     |NULL         |NULL     |NULL       |NULL     |NULL   | NULL|1010.00|