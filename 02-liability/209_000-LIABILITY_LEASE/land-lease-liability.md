> [Preset Accounts](../../README.md) > [Liability Accounts](../README.md)

# Land Lease Liability

Normal Balance: **CREDIT**

## Description
**Land Lease Liability** is a liability account that represents the present value of future lease payments a business is obligated to pay for renting land under a lease agreement. Instead of simply expensing rent as paid, the business recognizes the full obligation upfront when the lease begins, since it has committed to a series of future payments over the lease term.

This account decreases over time as lease payments are made, and is paired with a corresponding **Right-of-Use (ROU) Asset**, which represents the business's right to use the land over the lease term.

## Sample Entry
The business signs a lease agreement for land and recognizes the lease liability and right-of-use asset at the start of the lease term.

```
| Description                       | Debit     | Credit    |
|-----------------------------------|-----------|-----------|
| Right of Use Asset - Land         |   800,000 |           |
|  Land Lease Liability             |           |   800,000 |
```

**Effect:**
- Right-of-Use Asset increased by ₱800,000.  
- Land Lease Liability increased by ₱800,000.

<br>

The business makes an annual lease payment, reducing the lease liability along with a portion representing interest expense.

```
| Description                    | Debit    | Credit   |
|--------------------------------|----------|----------|
| Land Lease Liability           |   60,000 |          |
| Interest Expense               |   10,000 |          |
|  Cash                          |          |   70,000 |
```

**Effect:**
- Land Lease Liability decreased by ₱60,000.  
- Interest Expense increased by ₱10,000.
- Cash decreased by ₱70,000.

<br>

At year-end, the business recognizes amortization expense on the Right-of-Use Asset over the lease term.

```
| Description                      | Debit    | Credit   |
|----------------------------------|----------|----------|
| Amortization Expense - ROU Asset |   40,000 |          |
|  Accumulated Amortization - ROU  |          |   40,000 |
```

**Effect:**
- Amortization Expense increased by ₱40,000.
- Accumulated Amortization increased by ₱40,000.