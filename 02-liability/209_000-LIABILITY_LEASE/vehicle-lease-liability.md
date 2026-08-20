> [Preset Accounts](../../README.md) > [Liability Accounts](../README.md)

# Vehicle Lease Liability

Normal Balance: **CREDIT**

## Description
**Vehicle Lease Liability** is a liability account that represents the present value of future lease payments a business is obligated to pay for renting a vehicle under a lease agreement. Instead of simply expensing rent as paid, the business recognizes the full obligation upfront when the lease begins, since it has committed to a series of future payments over the lease term.

This account decreases over time as lease payments are made, and is paired with a corresponding **Right-of-Use (ROU) Asset**, which represents the business's right to use the vehicle over the lease term.

## Sample Entry

The business signs a lease agreement for a company vehicle and recognizes the lease liability and right-of-use asset at the start of the lease term.

```
| Description                       | Debit     | Credit    |
|-----------------------------------|-----------|-----------|
| Right of Use Asset - Vehicle      |   120,000 |           |
|  Vehicle Lease Liability          |           |   120,000 |
```

**Effect:**
- Right-of-Use Asset increased by ₱120,000.  
- Vehicle Lease Liability increased by ₱120,000.

<br>

The business makes a monthly lease payment, reducing the lease liability along with a portion representing interest expense.

```
| Description                    | Debit    | Credit   |
|--------------------------------|----------|----------|
| Vehicle Lease Liability        |    9,000 |          |
| Interest Expense               |    1,000 |          |
|  Cash                          |          |   10,000 |
```

**Effect:**
- Vehicle Lease Liability decreased by ₱9,000.
- Interest Expense increased by ₱1,000.
- Cash decreased by ₱10,000.

<br>

At year-end, the business recognizes amortization expense on the Right-of-Use Asset over the lease term.

```
| Description                      | Debit    | Credit   |
|----------------------------------|----------|----------|
| Amortization Expense - ROU Asset |   15,000 |          |
|  Accumulated Amortization - ROU  |          |   15,000 |
```

**Effect:**
- Amortization Expense increased by ₱15,000.
- Accumulated Amortization increased by ₱15,000.