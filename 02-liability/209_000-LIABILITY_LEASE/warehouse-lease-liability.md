> [Preset Accounts](../../README.md) > [Liability Accounts](../README.md)

# Warehouse Lease Liability

Normal Balance: **CREDIT**

## Description
**Warehouse Lease Liability** is a liability account that represents the present value of future lease payments a business is obligated to pay for renting warehouse space under a lease agreement. Instead of simply expensing rent as paid, the business recognizes the full obligation upfront when the lease begins, since it has committed to a series of future payments over the lease term.

This account decreases over time as lease payments are made, and is paired with a corresponding **Right-of-Use (ROU) Asset**, which represents the business's right to use the warehouse over the lease term.

## Sample Entry

The business signs a lease agreement for warehouse space and recognizes the lease liability and right-of-use asset at the start of the lease term.

```
| Description                       | Debit     | Credit    |
|-----------------------------------|-----------|-----------|
| Right of Use Asset - Warehouse    |   500,000 |           |
|  Warehouse Lease Liability        |           |   500,000 |
```

**Effect:**
- Right-of-Use Asset increased by ₱500,000.
- Warehouse Lease Liability increased by ₱500,000.

<br>

The business makes a monthly lease payment, reducing the lease liability along with a portion representing interest expense.

```
| Description                    | Debit    | Credit   |
|--------------------------------|----------|----------| 
| Warehouse Lease Liability      |   35,000 |          |
| Interest Expense               |    5,000 |          |
|  Cash                          |          |   40,000 |
```

**Effect:**
- Warehouse Lease Liability decreased by ₱35,000.
- Interest Expense increased by ₱5,000.
- Cash decreased by ₱40,000.

<br>

At year-end, the business recognizes amortization expense on the Right-of-Use Asset over the lease term.

```
| Description                      | Debit    | Credit   |
|----------------------------------|----------|----------|
| Amortization Expense - ROU Asset |   50,000 |          |
|  Accumulated Amortization - ROU  |          |   50,000 |
```

**Effect:**
- Amortization Expense increased by ₱50,000.
- Accumulated Amortization increased by ₱50,000.
