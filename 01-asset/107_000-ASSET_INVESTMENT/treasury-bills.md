> [Preset Accounts](../../README.md) > [Asset Accounts](../README.md)

# Treasury Bills

Normal Balance: **DEBIT**

## Description
**Treasury Bills (T-Bills)** refers to the short-term debt obligations issued by the government to finance various spending needs. **T-Bills** typically have a maturity of one year or less and are considered one of the safest investments because they are backed by the full faith and credit of the government.

**Treasury Bills** are sold at a discount to their face value and do not pay periodic interest like conventional bonds or other fixed-income securities. Instead, investors earn interest from the difference between the purchase price and the face value when the **T-Bill** matures.

Additionally, **Treasury Bills** offer liquidity to investors as they can be sold prior to maturity on the secondary market.

**NOTE: Treasury Bills** are classified as **_“held-to-maturity”_** securities, which means they are purchased to be owned until maturity. Therefore, it is **NOT** common to record any **Unrealized Capital [Gains](../../03.Equity/399000.x-other-equities/399000.xx-unrealized-capital-gain.md) or [Losses](../../03.Equity/399000.x-other-equities/399000.xx-unrealized-capital-loss.md)** for **Treasury Bills**.

## Sample Entry

**NOTE:** All numerical values in the examples provided below are rounded up to the nearest whole number for simplification purposes. However, it's important to note that decimals are commonly used and accepted in accounting practices.

A business purchases a newly issued 364-days treasury bill at a 5% discount rate.

**NOTE:** This example uses accrual accounting in recording the difference between the face value and purchase price of the treasury bill which serves as the interest to be earned by the investor upon maturity of the treasury bill, along with the taxes to be paid for the interest received.

**NOTE:** This is a three-step process.
- **Step 1:** Record the treasury bill purchased at the discounted value.
- **Step 2:** Record the difference between the face value and purchase value as the interest to be received.
- **Step 3:** Record the taxes to be paid upon receiving the interest as a liability.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Treasury Bills               |    9,519 |          |
|  Cash                        |          |    9,519 |
|                              |          |          |
| Interest Receivable          |      481 |          |
|  Interest Revenue            |          |      481 |
|                              |          |          |
| Income Tax Expense           |       96 |          |
|  Income Tax Payable          |          |       96 |
```

**Effect, Step 1:**
- Treasury Bills account increased by 9,519.
- Cash account decreased by 9,519.

**Effect, Step 2:**
- Interest Receivable account increased by 481.
- Interest Revenue account increased by 481.

**Effect, Step 3:**
- Income Tax Expense account increased by 96.
- Income Tax Payable account increased by 96.

<br>

A business received the entire face value of their treasury bill investment upon its maturity.

**NOTE:** This example assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a three-step process.
- **Step 1:** Record the cash received upon maturity, representing the invested amount or purchase price of the treasury bill.
- **Step 2:** Record the interest received from the treasury bill, calculated as the difference between its face value and the purchase price.
- **Step 3:** Record the taxes deducted from the interest received.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |    9,519 |          |
|  Treasury Bills              |          |    9,519 |
|                              |          |          |
| Cash                         |      481 |          |
|  Interest Receivable         |          |      481 |
|                              |          |          |
| Income Tax Payable           |       96 |          |
|  Cash                        |          |       96 |
```

**Effect, Step 1:**
- Cash account increased by 9,519.
- Treasury Bills account decreased by 9,519.

**Effect, Step 2:**
- Cash account increased by 481.
- Interest Receivable account decreased by 481.

**Effect, Step 3:**
- Income Tax Payable account decreased by 96.
- Cash account decreased by 96.

<br>

A business needs additional capital and decides to sell their treasury bill 180 days before its maturity.

**NOTE:** This example assumes that the discount rate for the treasury bill sold remains consistent with the rate at which it was purchased. Therefore, any excess received from the sale is considered as interest earned and not **[Capital Gain](../../04.Revenue/499000.x-other-revenue/499000.xx-capital-gain.md)**.

**NOTE:** This example also assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a five-step process.
- **Step 1:** Record the cash received from the sale of the treasury bill, representing the original purchase price of the treasury bill.
- **Step 2:** Record the partial interest received from the treasury bill, calculated as the difference between the sell price and the original purchase price.
- **Step 3:** Record the taxes deducted from the partial interest received.
- **Step 4:** Post an entry that reverses the remaining interest that was supposed to be earned from the treasury bill.
- **Step 5:** Post an entry that reverses the outstanding taxes to be deducted from the remaining interest supposed to be earned.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |    9,519 |          |
|  Treasury Bills              |          |    9,519 |
|                              |          |          |
| Cash                         |      237 |          |
|  Interest Receivable         |          |      237 |
|                              |          |          |
| Income Tax Payable           |       47 |          |
|  Cash                        |          |       47 |
|                              |          |          |
| Interest Revenue             |      244 |          |
|  Interest Receivable         |          |      244 |
|                              |          |          |
| Income Tax Payable           |       49 |          |
|  Income Tax Expense          |          |       49 |
```

**Effect, Step 1:**
- Cash account increased by 9,519.
- Treasury Bills account decreased by 9,519.

**Effect, Step 2:**
- Cash account increased by 237.
- Interest Receivable account decreased by 237.

**Effect, Step 3:**
- Income Tax Payable account decreased by 47.
- Cash account decreased by 47.

**Effect, Step 4:**
- Interest Revenue account decreased by 244.
- Interest Receivable account decreased by 244.

**Effect, Step 5:**
- Income Tax Payable account decreased by 49.
- Income Tax Expense account decreased by 49.

<br>

A business capitalizes on the declining interest rates and decides to sell its existing treasury bill at a discounted rate of 3%, down from the original purchase rate of 5%, 180 days before its maturity.

**NOTE:** This example assumes that the discount rate for the treasury bill sold is lower compared to when it was purchased. Therefore, any excess amount on top of the partial interest received is considered as **[Capital Gain](../../04.Revenue/499000.x-other-revenue/499000.xx-capital-gain.md)**.

**NOTE:** This example also assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a seven-step process.
- **Step 1:** Record the cash received from the sale of the treasury bill, calculated as the sum of the original purchase price of the treasury bill and the capital gain.
- **Step 2:** Record the taxes deducted from the capital gain.
- **Step 3:** Record the partial interest received from the treasury bill, which represents the accrued interest.
- **Step 4:** Record the taxes deducted from the partial interest received.
- **Step 5:** Post an entry that reverses the remaining interest that was supposed to be earned from the treasury bill.
- **Step 6:** Post an entry that reverses the outstanding taxes to be deducted from the remaining interest supposed to be earned.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |    9,596 |          |
|  Treasury Bills              |          |    9,519 |
|  Capital Gain                |          |       77 |
|                              |          |          |
| Income Tax Expense           |       15 |          |
|  Cash                        |          |       15 |
|                              |          |          |
| Cash                         |      256 |          |
|  Interest Receivable         |          |      256 |
|                              |          |          |
| Income Tax Payable           |       51 |          |
|  Cash                        |          |       51 |
|                              |          |          |
| Interest Revenue             |      225 |          |
|  Interest Receivable         |          |      225 |
|                              |          |          |
| Income Tax Payable           |       45 |          |
|  Income Tax Expense          |          |       45 |
```

**Effect, Step 1:**
- Cash account increased by 9,596.
- Treasury Bills account decreased by 9,519.
- Capital Gain account increased by 77.

**Effect, Step 2:**
- Income Tax Expense account increased by 15.
- Cash account decreased by 15.

**Effect, Step 3:**
- Cash account increased by 256.
- Interest Receivable account decreased by 256.

**Effect, Step 4:**
- Income Tax Payable decreased by 51.
- Cash account decreased by 51.

**Effect, Step 5:**
- Interest Revenue account decreased by 225.
- Interest Receivable account decreased by 225.

**Effect, Step 6:**
- Income Tax Payable account decreased by 45.
- Income Tax Expense account decreased by 45.

<br>

A business facing cash problems decides to sell their treasury bill, purchased at a 5% discount rate, 180 days before its maturity. Because of prevailing high interest rates, they were able to sell it at a discount rate of 7%.

**NOTE:** This example assumes that the discount rate for the treasury bill sold is higher compared to when it was purchased. Therefore, any losses inccured from the sale of the treasury bill is considered as **[Capital Loss](../../04.Revenue/499000.x-other-revenue/499000.xx-capital-loss.md)**.

**NOTE:** This example also assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a five-step process.
- **Step 1:** Record the cash received from the sale of the treasury bill, calculated as the difference between the original purchase price of the treasury bill and the capital loss.
- **Step 2:** Record the partial interest received from the treasury bill, which represents the accrued interest.
- **Step 3:** Record the taxes deducted from the partial interest received.
- **Step 4:** Post an entry that reverses the remaining interest that was supposed to be earned from the treasury bill.
- **Step 5:** Post an entry that reverses the outstanding taxes to be deducted from the remaining interest supposed to be earned.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |    9,406 |          |
| Capital Loss                 |      113 |          |
|  Treasury Bills              |          |    9,519 |
|                              |          |          |
| Cash                         |      256 |          |
|  Interest Receivables        |          |      256 |
|                              |          |          |
| Income Tax Payable           |       51 |          |
|  Cash                        |          |       51 |
|                              |          |          |
| Interest Revenue             |      225 |          |
|  Interest Receivable         |          |      225 |
|                              |          |          |
| Income Tax Payable           |       45 |          |
|  Income Tax Expense          |          |       45 |
```

**Effect, Step 1:**
- Cash account increased by 9,406.
- Capital Loss account increased by 113.
- Treasury Bills account decreased by 9,519.

**Effect, Step 2:**
- Cash account increased by 256.
- Interest Receivable account decreased by 256.

**Effect, Step 3:**
- Income Tax Payable decreased by 51.
- Cash account decreased by 51.

**Effect, Step 4:**
- Interest Revenue account decreased by 225.
- Interest Receivable account decreased by 225.

**Effect, Step 5:**
- Income Tax Payable account decreased by 45.
- Income Tax Expense account decreased by 45.

## See Also
- [Treasury Bills (T-Bills): What You Need to Know to Invest | Investopedia](https://www.investopedia.com/terms/t/treasurybill.asp)
- [Treasury Bills - Guide to Understanding How T-Bills Work | Corporate Finance Institute](https://corporatefinanceinstitute.com/resources/fixed-income/treasury-bills-t-bills/)
