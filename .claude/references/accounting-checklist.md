# Accounting Checklist

> Standards for documenting GL accounting entries, fee structures, and transaction history labels.

---

## GL Journal Entry Template

When a feature involves fees or financial transactions, document the GL entries using this format:

### Journal Entry Table

| Description | Dr Account Name | Cr Account Name | Dr Code | Cr Code | Amount |
|-------------|-----------------|-----------------|---------|---------|--------|
| [Entry 1 description] | [Debit account] | [Credit account] | [Code] | [Code] | [Amount] |
| [Entry 2 description] | [Debit account] | [Credit account] | [Code] | [Code] | [Amount] |

### Common Account Types

| Account Type | Purpose | Example Code Pattern |
|--------------|---------|---------------------|
| **Deposit Account - Customer** | User's CASA balance | 4211XXXXXX |
| **Account Payable - Suspend** | Temporary holding | 4599XXXXXX |
| **Fee & Commission Income** | Revenue recognition | 7110XXXXXX |
| **Tax Liability - VAT** | VAT payable | 4531XXXXXX |

---

## VAT Handling (Vietnam)

### Standard VAT Rate
- **Rate:** 10%
- **Calculation:** Fee Amount / 1.1 = Base Fee, Fee Amount - Base Fee = VAT

### Fee Breakdown Example

| Component | Calculation | Example (55K total) |
|-----------|-------------|---------------------|
| Total Fee (incl. VAT) | User pays | 55,000 VND |
| Base Fee | Total / 1.1 | 50,000 VND |
| VAT (10%) | Total - Base | 5,000 VND |

### Display to User
Always show "gồm thuế GTGT" (includes VAT) when displaying total fee:
```
Phí yêu cầu (gồm thuế GTGT): 55.000 đ
```

---

## Transaction History Labels

### Label Requirements

| Field | Standard | Example |
|-------|----------|---------|
| **Nội dung** (Description) | "Phí [action] [product name]" | "Phí tạo yêu cầu chuyển tiền GlobalX" |
| **Loại giao dịch** (Type) | Match description | "Phí tạo yêu cầu chuyển tiền GlobalX" |
| **Amount** | Negative for debits | -55,000 đ |
| **Status** | Vietnamese | Thành công / Thất bại / Đang xử lý |

### Naming Convention

```
Phí [verb] [noun] [product]

Examples:
- Phí tạo yêu cầu chuyển tiền GlobalX
- Phí giao dịch nhận tiền quốc tế
- Phí rút tiền ATM
```

---

## Documentation Checklist

When adding a fee-based feature, ensure you document:

### In Spec Document

- [ ] Fee amount and calculation formula
- [ ] VAT breakdown (if applicable)
- [ ] GL journal entries table
- [ ] Transaction history display format
- [ ] Error handling for insufficient balance

### In Story Document

- [ ] Story for GL accounting entries posting
- [ ] Story for transaction history entry format
- [ ] Acceptance criteria for fee deduction flow
- [ ] Balance check logic (before/after)

### For Finance/Accounting Team

- [ ] Confirm GL account codes
- [ ] Confirm suspense account usage
- [ ] Confirm VAT treatment
- [ ] Confirm reconciliation requirements

---

## Common Patterns

### Fee Deduction Flow

```
1. Check user balance >= fee amount
2. IF insufficient → show error modal, STOP
3. Deduct fee from CASA
4. Post GL journal entries (atomic)
5. Create transaction history entry
6. Proceed with main action
```

### Three-Entry Pattern (Fee with VAT)

```
Entry 1: User CASA → Suspense (total fee)
Entry 2: Suspense → Fee Income (base fee)
Entry 3: Suspense → VAT Payable (VAT amount)
```

### Two-Entry Pattern (Simple Fee, no VAT)

```
Entry 1: User CASA → Fee Income (full amount)
```

---

## Example: Request Creation Fee

**Fee Structure:**
- Creation Fee: 55,000 VND (50K + 5K VAT)

**GL Entries:**

| Description | Dr Account | Cr Account | Dr Code | Cr Code | Amount |
|-------------|------------|------------|---------|---------|--------|
| Fee to Suspense | Deposit Account - Customer | Account Payable - Suspend - X-border | 4211110000 | 4599XXXXXX | 55,000 |
| Fee Income | Account Payable - Suspend - X-border | Fee & Commission Income - X-border | 4599XXXXXX | 7110160000 | 50,000 |
| VAT Payable | Account Payable - Suspend - X-border | Tax Liability - VAT | 4599XXXXXX | 4531010000 | 5,000 |

**Transaction History:**
- Nội dung: "Phí tạo yêu cầu chuyển tiền GlobalX"
- Amount: -55,000 đ
- Status: Thành công

---

## Reference

- Vietnam VAT Law: Standard rate 10%
- VAS (Vietnam Accounting Standards) for journal entry format
- VPBank GL chart of accounts (internal reference)
