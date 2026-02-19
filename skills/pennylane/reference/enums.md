# Pennylane API v2 - Enum Values

> **Note**: The API v2 does not provide enum endpoints. These values are maintained manually based on the official Pennylane documentation. Currencies follow ISO 4217, country codes follow ISO 3166-1 alpha-2.

---

## VAT Rates

### France
| Code | Rate | Description |
|------|------|-------------|
| `FR_200` | 20% | Standard rate |
| `FR_100` | 10% | Reduced rate (restaurants, transport, renovation) |
| `FR_55` | 5.5% | Reduced rate (food, books, energy) |
| `FR_21` | 2.1% | Super-reduced rate (press, medicine) |
| `FR_85` | 8.5% | Specific rate |
| `FR_200_construction` | 20% | Construction - standard |
| `FR_100_construction` | 10% | Construction - reduced |
| `FR_85_construction` | 8.5% | Construction - specific |

### Belgium
| Code | Rate |
|------|------|
| `BE_210` | 21% |
| `BE_120` | 12% |
| `BE_60` | 6% |

### Germany
| Code | Rate |
|------|------|
| `DE_190` | 19% |
| `DE_70` | 7% |

### Spain
| Code | Rate |
|------|------|
| `ES_210` | 21% |
| `ES_100` | 10% |
| `ES_70` | 7% |
| `ES_40` | 4% |

### Italy
| Code | Rate |
|------|------|
| `IT_220` | 22% |
| `IT_100` | 10% |
| `IT_50` | 5% |
| `IT_40` | 4% |

### Netherlands
| Code | Rate |
|------|------|
| `NL_210` | 21% |
| `NL_90` | 9% |

### Portugal
| Code | Rate |
|------|------|
| `PT_230` | 23% |
| `PT_130` | 13% |
| `PT_60` | 6% |

### Switzerland
| Code | Rate |
|------|------|
| `CH_81` | 8.1% |
| `CH_38` | 3.8% |
| `CH_26` | 2.6% |
| `CH_77` | 7.7% (old) |
| `CH_37` | 3.7% (old) |
| `CH_25` | 2.5% (old) |

### United Kingdom
| Code | Rate |
|------|------|
| `GB_200` | 20% |
| `GB_50` | 5% |

### Other EU countries
| Code | Rate | Country |
|------|------|---------|
| `AT_200` | 20% | Austria |
| `AT_130` | 13% | Austria |
| `AT_100` | 10% | Austria |
| `BG_200` | 20% | Bulgaria |
| `BG_90` | 9% | Bulgaria |
| `CY_190` | 19% | Cyprus |
| `CY_90` | 9% | Cyprus |
| `CY_50` | 5% | Cyprus |
| `CZ_210` | 21% | Czech Republic |
| `CZ_150` | 15% | Czech Republic |
| `CZ_120` | 12% | Czech Republic |
| `CZ_100` | 10% | Czech Republic |
| `DK_250` | 25% | Denmark |
| `EE_240` | 24% | Estonia |
| `EE_220` | 22% | Estonia |
| `EE_200` | 20% | Estonia |
| `EE_90` | 9% | Estonia |
| `FI_255` | 25.5% | Finland |
| `FI_240` | 24% | Finland |
| `FI_140` | 14% | Finland |
| `FI_100` | 10% | Finland |
| `GR_240` | 24% | Greece |
| `GR_130` | 13% | Greece |
| `GR_60` | 6% | Greece |
| `HR_250` | 25% | Croatia |
| `HR_130` | 13% | Croatia |
| `HR_50` | 5% | Croatia |
| `HU_270` | 27% | Hungary |
| `HU_180` | 18% | Hungary |
| `HU_50` | 5% | Hungary |
| `IE_230` | 23% | Ireland |
| `IE_135` | 13.5% | Ireland |
| `IE_90` | 9% | Ireland |
| `IE_48` | 4.8% | Ireland |
| `LT_210` | 21% | Lithuania |
| `LT_120` | 12% | Lithuania |
| `LT_90` | 9% | Lithuania |
| `LT_50` | 5% | Lithuania |
| `LU_170` | 17% | Luxembourg |
| `LU_140` | 14% | Luxembourg |
| `LU_80` | 8% | Luxembourg |
| `LU_30` | 3% | Luxembourg |
| `LV_210` | 21% | Latvia |
| `LV_120` | 12% | Latvia |
| `LV_50` | 5% | Latvia |
| `MT_180` | 18% | Malta |
| `MT_70` | 7% | Malta |
| `MT_50` | 5% | Malta |
| `NO_250` | 25% | Norway |
| `NO_150` | 15% | Norway |
| `NO_120` | 12% | Norway |
| `PL_230` | 23% | Poland |
| `PL_80` | 8% | Poland |
| `PL_50` | 5% | Poland |
| `RO_190` | 19% | Romania |
| `RO_90` | 9% | Romania |
| `RO_50` | 5% | Romania |
| `SE_250` | 25% | Sweden |
| `SE_120` | 12% | Sweden |
| `SE_60` | 6% | Sweden |
| `SI_220` | 22% | Slovenia |
| `SI_95` | 9.5% | Slovenia |
| `SI_50` | 5% | Slovenia |
| `SK_230` | 23% | Slovakia |
| `SK_200` | 20% | Slovakia |
| `SK_100` | 10% | Slovakia |
| `SK_50` | 5% | Slovakia |

### Monaco
| Code | Rate |
|------|------|
| `MC_200` | 20% |
| `MC_100` | 10% |
| `MC_85` | 8.5% |
| `MC_55` | 5.5% |
| `MC_21` | 2.1% |
| `MC_09` | 0.9% |

### Special categories
| Code | Description |
|------|-------------|
| `exempt` | Tax exempt |
| `extracom` | Extra-EU (export) |
| `intracom_21` | Intra-EU at 2.1% |
| `intracom_55` | Intra-EU at 5.5% |
| `intracom_85` | Intra-EU at 8.5% |
| `intracom_100` | Intra-EU at 10% |
| `crossborder` | Cross-border |
| `mixed` | Mixed VAT rates |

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

---

## Currencies

Standard ISO 4217 codes. Common values:

| Code | Currency |
|------|----------|
| `EUR` | Euro |
| `USD` | US Dollar |
| `GBP` | British Pound |
| `CHF` | Swiss Franc |
| `CAD` | Canadian Dollar |
| `AUD` | Australian Dollar |
| `JPY` | Japanese Yen |
| `SEK` | Swedish Krona |
| `NOK` | Norwegian Krone |
| `DKK` | Danish Krone |
| `PLN` | Polish Zloty |
| `CZK` | Czech Koruna |
| `HUF` | Hungarian Forint |
| `RON` | Romanian Leu |
| `BGN` | Bulgarian Lev |
| `HRK` | Croatian Kuna |
| `MAD` | Moroccan Dirham |
| `TND` | Tunisian Dinar |
| `XOF` | CFA Franc (West Africa) |
| `XAF` | CFA Franc (Central Africa) |
| `CNY` | Chinese Yuan |
| `INR` | Indian Rupee |
| `BRL` | Brazilian Real |

The API accepts 160+ ISO 4217 currency codes.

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

## Payment Statuses

| Status | Description |
|--------|-------------|
| `to_be_processed` | Awaiting processing |
| `to_be_paid` | Awaiting payment |
| `partially_paid` | Partially paid |
| `payment_error` | Payment error |
| `payment_scheduled` | Payment scheduled |
| `payment_in_progress` | Payment in progress |
| `payment_emitted` | Payment emitted |
| `payment_found` | Payment found |
| `paid_offline` | Paid offline |
| `fully_paid` | Fully paid |

---

## Invoice Statuses

| Status | Description |
|--------|-------------|
| `draft` | Draft, can be edited |
| `finalized` | Finalized, cannot be edited |
| `paid` | Marked as paid |
| `cancelled` | Cancelled |

---

## Accounting Statuses

| Status | Description |
|--------|-------------|
| `draft` | Draft entry |
| `archived` | Archived |
| `entry` | Posted entry |
| `validation_needed` | Needs validation |
| `complete` | Complete |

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
