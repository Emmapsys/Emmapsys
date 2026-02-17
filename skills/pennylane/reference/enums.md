# Pennylane API v2 - Enum Values

Use `GET /enums/{type}` to retrieve the latest values from the API.

---

## VAT Rates

### France
| Code | Rate | Description |
|------|------|-------------|
| `FR_200` | 20% | Standard rate |
| `FR_100` | 10% | Reduced rate (restaurants, transport, renovation) |
| `FR_055` | 5.5% | Reduced rate (food, books, energy) |
| `FR_021` | 2.1% | Super-reduced rate (press, medicine) |

### Belgium
| Code | Rate |
|------|------|
| `BE_210` | 21% |
| `BE_120` | 12% |
| `BE_060` | 6% |

### Germany
| Code | Rate |
|------|------|
| `DE_190` | 19% |
| `DE_070` | 7% |

### Spain
| Code | Rate |
|------|------|
| `ES_210` | 21% |
| `ES_100` | 10% |
| `ES_040` | 4% |

### Italy
| Code | Rate |
|------|------|
| `IT_220` | 22% |
| `IT_100` | 10% |
| `IT_050` | 5% |
| `IT_040` | 4% |

### Other
| Code | Rate | Description |
|------|------|-------------|
| `exempt` | 0% | Tax exempt |
| `not_subject_to_vat` | 0% | Not subject to VAT |
| `reverse_charge` | 0% | Reverse charge (intra-EU) |

For the full list of all country VAT rates, call:
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/vat_rates" | jq .
```

---

## Units

| Code | Description |
|------|-------------|
| `piece` | Piece / unit |
| `hour` | Hour |
| `day` | Day |
| `meter` | Meter |
| `square_meter` | Square meter |
| `cubic_meter` | Cubic meter |
| `kilogram` | Kilogram |
| `liter` | Liter |
| `package` | Package |

For the full list:
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/units" | jq .
```

---

## Currencies

Common currencies:
| Code | Currency |
|------|----------|
| `EUR` | Euro |
| `USD` | US Dollar |
| `GBP` | British Pound |
| `CHF` | Swiss Franc |
| `CAD` | Canadian Dollar |
| `AUD` | Australian Dollar |
| `JPY` | Japanese Yen |

For the full list:
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/currencies" | jq .
```

---

## Payment Conditions

| Code | Description |
|------|-------------|
| `upon_receipt` | Due upon receipt |
| `custom` | Custom terms |
| `15_days` | Net 15 days |
| `30_days` | Net 30 days |
| `45_days` | Net 45 days |
| `60_days` | Net 60 days |
| `30_days_end_of_month` | 30 days end of month |
| `45_days_end_of_month` | 45 days end of month |
| `60_days_end_of_month` | 60 days end of month |

---

## Invoice Statuses

| Status | Description |
|--------|-------------|
| `draft` | Draft, can be edited |
| `finalized` | Finalized, cannot be edited |
| `paid` | Marked as paid |
| `cancelled` | Cancelled |

---

## Scopes

### Sales
| Scope | Access |
|-------|--------|
| `customers:readonly` | View customers |
| `customers:all` | Full customer management |
| `products:readonly` | View products |
| `products:all` | Full product management |
| `customer_invoices:readonly` | View invoices |
| `customer_invoices:all` | Full invoice management |
| `quotes:readonly` | View quotes |
| `quotes:all` | Full quote management |
| `e_invoices:all` | Import e-invoices |
| `billing_subscriptions:readonly` | View subscriptions |
| `billing_subscriptions:all` | Full subscription management |
| `commercial_documents:readonly` | View commercial docs |
| `commercial_documents:all` | Full commercial doc management |

### Purchases
| Scope | Access |
|-------|--------|
| `suppliers:readonly` | View suppliers |
| `suppliers:all` | Full supplier management |
| `supplier_invoices:readonly` | View supplier invoices |
| `supplier_invoices:all` | Full supplier invoice management |

### Accounting
| Scope | Access |
|-------|--------|
| `ledger` | Journals and ledger entries (legacy) |
| `ledger_accounts:readonly` | View chart of accounts |
| `ledger_accounts:all` | Full chart of accounts management |
| `trial_balance:readonly` | View trial balance |
| `exports:fec` | FEC export |
| `exports:agl` | Analytical general ledger export |
| `fiscal_years:readonly` | View fiscal years |

### Banking
| Scope | Access |
|-------|--------|
| `transactions:readonly` | View transactions |
| `bank_accounts:readonly` | View bank accounts |

### Other
| Scope | Access |
|-------|--------|
| `categories:readonly` | View categories |
| `categories:all` | Full category management |
| `file_attachments:readonly` | View attachments |
| `file_attachments:all` | Full attachment management |
