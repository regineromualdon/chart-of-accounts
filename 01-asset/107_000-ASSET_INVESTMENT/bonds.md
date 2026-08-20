> [Preset Accounts](../../README.md) > [Asset Accounts](../README.md)

# Bonds

Normal Balance: **DEBIT**

## Description
**Bonds** refers to the fixed-income securities issued by corporations, governments, or entities to borrow money from investors in exchange for regular interest payments. While generally considered less risky than stocks, the level of risk associated with bonds can vary depending on factors such as the creditworthiness of the issuer and prevailing market conditions.

Investors who purchase bonds essentially lend money to the issuer and receive regular interest payments, usually quarterly or semi-annually, based on a fixed interest rate known as the coupon rate. Some bonds may have variable interest rates that adjust periodically.

Upon maturity, the issuer returns the principal amount to the investor. **Bonds** can be bought and sold on the secondary market before maturity, providing liquidity to investors. The price of a bond on the secondary market can fluctuate based on changes in interest rates, credit quality, and other factors, impacting the total return experienced by investors.

Overall, **Bonds** are suitable for investors with a medium risk appetite seeking regular income and potential capital appreciation.

## Sample Entry

**NOTE:** All numerical values in the examples provided below are rounded up to the nearest whole number for simplification purposes. However, it's important to note that decimals are commonly used and accepted in accounting practices.

**NOTE:** All examples uses 360-day convention.

A business purchases a newly issued bond with a 5-year tenor and a coupon rate of 8% paid quarterly.

**NOTE:** This example uses accrual accounting to record both the interest to be received and the taxes to be paid from the interest received from the purchased bond.

**NOTE:** This is a three-step process.
- **Step 1:** Record the bond purchased at face value.
- **Step 2:** Record the total interest to be received from the bond.
- **Step 3:** Record the taxes to be paid upon receiving the interest as a liability.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Bonds                        |  100,000 |          |
|  Cash                        |          |  100,000 |
|                              |          |          |
| Interest Receivable          |   40,000 |          |
|  Interest Revenue            |          |   40,000 |
|                              |          |          |
| Income Tax Expense           |    8,000 |          |
|  Income Tax Payable          |          |    8,000 |
```

**Effect, Step 1:**
- Bonds account increased by 100,000.
- Cash account decreased by 100,000.

**Effect, Step 2:**
- Interest Receivable account increased by 40,000.
- Interest Revenue account increased by 40,000.

**Effect, Step 3:**
- Income Tax Expense account increased by 8,000.
- Income Tax Payable account increased by 8,000.

<br>

A business receives interest payment from the purchased bond.

**NOTE:** This example assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a two-step process.
- **Step 1:** Record the periodic interest payment received.
- **Step 2:** Record the taxes deducted from the interest received.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |    2,000 |          |
|  Interest Receivable         |          |    2,000 |
|                              |          |          |
| Income Tax Payable           |      400 |          |
|  Cash                        |          |      400 |
```

**Effect, Step 1:**
- Cash account increased by 2,000.
- Interest Receivable account decreased by 2,000.

**Effect, Step 2:**
- Income Tax Payable account decreased by 400.
- Cash account decreased by 400.

<br>

A business receives the final interest payment and the face value of the bond upon its maturity.

**NOTE:** This example assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a three-step process.
- **Step 1:** Record the periodic interest payment received.
- **Step 2:** Record the taxes deducted from the interest received.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |    2,000 |          |
|  Interest Receivable         |          |    2,000 |
|                              |          |          |
| Income Tax Payable           |      400 |          |
|  Cash                        |          |      400 |
|                              |          |          |
| Cash                         |  100,000 |          |
|  Bonds                       |          |  100,000 |
```

**Effect, Step 1:**
- Cash account increased by 2,000.
- Interest Receivable account decreased by 2,000.

**Effect, Step 2:**
- Income Tax Payable account decreased by 400.
- Cash account decreased by 400.

**Effect, Step 3:**
- Cash account increased by 100,000.
- Bonds account decreased by 100,000.

<br>

A business urgently needs additional cash, decides to sell their previously purchased bond 2 years before its maturity. They were able to sell the bond 60 days after receiving its periodic interest payment.

**NOTE:** This example assumes that the price of the bond remains the same as when it was purchased, which was at its face value.

**NOTE:** This example also assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a five-step process.
- **Step 1:** Record the cash received from the sale of the bond, which is at face value.
- **Step 2:** Record the accrued interest received from the bond.
- **Step 3:** Record the taxes deducted from the accrued interest received.
- **Step 4:** Post an entry that reverses the remaining interest that was supposed to be earned from the bond. Do take note that the bond only has seven periodic interest payments left after the sale.
- **Step 5:** Post an entry that reverses the outstanding taxes to be deducted from the remaining interest supposed to be earned.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |  100,000 |          |
|  Bonds                       |          |  100,000 |
|                              |          |          |
| Cash                         |    1,333 |          |
|  Interest Receivable         |          |    1,333 |
|                              |          |          |
| Income Tax Payable           |      267 |          |
|  Cash                        |          |      267 |
|                              |          |          |
| Interest Revenue             |   14,000 |          |
|  Interest Receivable         |          |   14,000 |
|                              |          |          |
| Income Tax Payable           |    2,800 |          |
|  Income Tax Expense          |          |    2,800 |
```

**Effect, Step 1:**
- Cash account increased by 100,000.
- Bonds account decreased by 100,000.

**Effect, Step 2:**
- Cash account increased by 1,333.
- Interest Receivable account decreased by 1,333.

**Effect, Step 3:**
- Income Tax Payable account decreased by 267.
- Cash account decreased by 267.

**Effect, Step 4:**
- Interest Revenue account decreased by 14,000.
- Interest Receivable account decreased by 14,000.

**Effect, Step 5:**
- Income Tax Payable account decreased by 2,800.
- Income Tax Expense account decreased by 2,800.

<br>

A business capitalizes on the demand for the bond they just purchased and decides to sell it for a higher price, 2 years before its maturity. They were able to sell the bond 60 days after receiving its periodic interest payment.

**NOTE:** This example assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a five-step process.
- **Step 1:** Record the cash received from the sale of the bond, calculated as the sum between the purchase price of the bond (face value) and the incurred capital gain.
- **Step 2:** Record the accrued interest received from the bond.
- **Step 3:** Record the taxes deducted from the accrued interest received.
- **Step 4:** Post an entry that reverses the remaining interest that was supposed to be earned from the bond. Do take note that the bond only has seven periodic interest payments left after the sale.
- **Step 5:** Post an entry that reverses the outstanding taxes to be deducted from the remaining interest supposed to be earned.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |  110,000 |          |
|  Bonds                       |          |  100,000 |
|  Capital Gain                |          |   10,000 |
|                              |          |          |
| Cash                         |    1,333 |          |
|  Interest Receivable         |          |    1,333 |
|                              |          |          |
| Income Tax Payable           |      267 |          |
|  Cash                        |          |      267 |
|                              |          |          |
| Interest Revenue             |   14,000 |          |
|  Interest Receivable         |          |   14,000 |
|                              |          |          |
| Income Tax Payable           |    2,800 |          |
|  Income Tax Expense          |          |    2,800 |
```

**Effect, Step 1:**
- Cash account increased by 110,000.
- Bonds account decreased by 100,000.
- Capital Gain account increased by 10,000.

**Effect, Step 2:**
- Cash account increased by 1,333.
- Interest Receivable account decreased by 1,333.

**Effect, Step 3:**
- Income Tax Payable account decreased by 267.
- Cash account decreased by 267.

**Effect, Step 4:**
- Interest Revenue account decreased by 14,000.
- Interest Receivable account decreased by 14,000.

**Effect, Step 5:**
- Income Tax Payable account decreased by 2,800.
- Income Tax Expense account decreased by 2,800.

<br>

A business facing financial troubles decides to sell their previously purchased bond despite low demand. They sold it below its original purchase price 2 years before its maturity, just 60 days after receiving its periodic interest payment.

**NOTE:** This example assumes that accrual accounting was used to record both the interest to be received and the taxes to be paid from the interest received.

**NOTE:** This is a five-step process.
- **Step 1:** Record the cash received from the sale of the bond, calculated as the difference between the purchase price of the bond (face value) and the incurred capital loss.
- **Step 2:** Record the accrued interest received from the bond.
- **Step 3:** Record the taxes deducted from the accrued interest received.
- **Step 4:** Post an entry that reverses the remaining interest that was supposed to be earned from the bond. Do take note that the bond only has seven periodic interest payments left after the sale.
- **Step 5:** Post an entry that reverses the outstanding taxes to be deducted from the remaining interest supposed to be earned.

```
| Description                  | Debit    | Credit   |
|------------------------------|----------|----------|
| Cash                         |   90,000 |          |
|  Capital Loss                |   10,000 |          |
|  Bonds                       |          |  100,000 |
|                              |          |          |
| Cash                         |    1,333 |          |
|  Interest Receivable         |          |    1,333 |
|                              |          |          |
| Income Tax Payable           |      267 |          |
|  Cash                        |          |      267 |
|                              |          |          |
| Interest Revenue             |   14,000 |          |
|  Interest Receivable         |          |   14,000 |
|                              |          |          |
| Income Tax Payable           |    2,800 |          |
|  Income Tax Expense          |          |    2,800 |
```

**Effect, Step 1:**
- Cash account increased by 90,000.
- Capital Loss account increased by 10,000.
- Bonds account decreased by 100,000.

**Effect, Step 2:**
- Cash account increased by 1,333.
- Interest Receivable account decreased by 1,333.

**Effect, Step 3:**
- Income Tax Payable account decreased by 267.
- Cash account decreased by 267.

**Effect, Step 4:**
- Interest Revenue account decreased by 14,000.
- Interest Receivable account decreased by 14,000.

**Effect, Step 5:**
- Income Tax Payable account decreased by 2,800.
- Income Tax Expense account decreased by 2,800.

## See Also
- [Bonds | Investor.gov](https://www.investor.gov/introduction-investing/investing-basics/investment-products/bonds-or-fixed-income-products/bonds)
- [Bond Definition: What Are Bonds? | Forbes Advisor](https://www.forbes.com/advisor/investing/what-is-a-bond/)
- [Bond: Financial Meaning With Examples and How They Are Priced | Investopedia](https://www.investopedia.com/terms/b/bond.asp)
- [Types of Bonds and How They Work | Investopedia](https://www.investopedia.com/financial-edge/0312/the-basics-of-bonds.aspx)
