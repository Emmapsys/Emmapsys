# Pennylane API v2 - Endpoint Reference

Base URL: `https://app.pennylane.com/api/external/v2`

All endpoints require `Authorization: Bearer $PENNYLANE_API_KEY` header.

---

## Authentication

### GET /me
Verify authentication and retrieve current user/company info.

**Response:**
```json
{
  "id": 12345,
  "email": "user@company.com",
  "role": "customer"
}
```

---

## Customers

### GET /customers
List all customers (company and individual).

**Scope:** `customers:readonly` or `customers:all`

**Query params:**
- `limit` (1-100, default 20)
- `cursor` (pagination token)
- `filter` (JSON array)
- `sort` (field name, prefix `-` for descending)

**Filter fields:** `id`, `name`, `external_reference`, `emails`

**Response item fields:**
```json
{
  "id": 123,
  "type": "company",
  "name": "ACME Corp",
  "emails": ["billing@acme.com"],
  "phone": "+33612345678",
  "external_reference": "ACME_001",
  "billing_address": {
    "address": "123 Rue de Paris",
    "postal_code": "75001",
    "city": "Paris",
    "country": "FR"
  },
  "delivery_address": { ... },
  "billing_iban": "FR7630006000011234567890189",
  "vat_number": "FR12345678901",
  "payment_conditions": "upon_receipt",
  "created_at": "2025-01-15T10:30:00Z",
  "updated_at": "2025-01-15T10:30:00Z"
}
```

### GET /customers/{id}
Retrieve a single customer by ID.

### POST /company_customers
Create a company customer.

**Scope:** `customers:all`

**Required fields:**
- `name` (string) - Company name

**Optional fields:**
- `emails` (array of strings)
- `phone` (string)
- `external_reference` (string) - Your internal reference
- `vat_number` (string)
- `payment_conditions` (string) - `upon_receipt`, `custom`, `15_days`, `30_days`, `45_days`, `60_days`
- `billing_address` (object) - `address`, `postal_code`, `city`, `country` (ISO alpha-2)
- `delivery_address` (object) - same structure as billing_address
- `billing_iban` (string)

### POST /individual_customers
Create an individual customer.

**Required fields:**
- `first_name` (string)
- `last_name` (string)

**Optional fields:** same as company customer (except `name` replaced by `first_name`/`last_name`)

### PUT /customers/{id}
Update a customer. Send only fields to update.

---

## Suppliers

### GET /suppliers
List all suppliers.

**Scope:** `suppliers:readonly` or `suppliers:all`

**Query params:** same as customers (`limit`, `cursor`, `filter`, `sort`)

**Filter fields:** `id`, `name`, `external_reference`

### GET /suppliers/{id}
Retrieve a single supplier.

### POST /company_suppliers
Create a company supplier.

**Required fields:**
- `name` (string)

**Optional fields:**
- `emails` (array)
- `phone` (string)
- `external_reference` (string)
- `vat_number` (string)
- `address` (object) - `address`, `postal_code`, `city`, `country`
- `iban` (string)

### POST /individual_suppliers
Create an individual supplier.

**Required fields:**
- `first_name` (string)
- `last_name` (string)

### PUT /suppliers/{id}
Update a supplier.

---

## Customer Invoices

### GET /customer_invoices
List customer invoices and credit notes.

**Scope:** `customer_invoices:readonly` or `customer_invoices:all`

**Query params:** `limit` (1-100), `cursor`, `filter`, `sort`

**Filter fields:** `id`, `invoice_number`, `status`, `date`, `customer_id`, `external_reference`

**Response item fields:**
```json
{
  "id": 456,
  "invoice_number": "FA-2025-001",
  "status": "draft",
  "date": "2025-10-01",
  "deadline": "2025-10-31",
  "currency": "EUR",
  "currency_amount_before_tax": "200.00",
  "currency_tax": "40.00",
  "currency_amount": "240.00",
  "customer": { "id": 123, "name": "ACME Corp" },
  "invoice_lines": [
    {
      "id": 789,
      "label": "Consulting",
      "quantity": 2,
      "unit": "hour",
      "raw_currency_unit_price": "100.00",
      "vat_rate": "FR_200",
      "currency_amount_before_tax": "200.00",
      "currency_tax": "40.00",
      "currency_amount": "240.00"
    }
  ],
  "external_reference": "INV-ACME-001",
  "created_at": "2025-10-01T08:00:00Z",
  "updated_at": "2025-10-01T08:00:00Z"
}
```

### GET /customer_invoices/{id}
Retrieve a single customer invoice.

### POST /customer_invoices
Create a draft or finalized customer invoice or credit note.

**Scope:** `customer_invoices:all`

**Required fields:**
- `customer_id` (integer)
- `date` (string, YYYY-MM-DD)
- `deadline` (string, YYYY-MM-DD)
- `invoice_lines` (array)

**Optional fields:**
- `draft` (boolean, default true) - Set to `false` to finalize immediately
- `currency` (string, default "EUR")
- `external_reference` (string)
- `customer_invoice_template_id` (integer)
- `special_mention` (string) - Custom text on invoice

**Invoice line fields:**
- `label` (string) - Description (or use `product_id` instead)
- `product_id` (integer) - Reference a product
- `quantity` (number)
- `unit` (string) - `piece`, `hour`, `day`, `kg`, `meter`, `liter`, `package`
- `raw_currency_unit_price` (string) - Unit price as string
- `vat_rate` (string) - e.g. `FR_200`, `exempt`
- `ledger_account_id` (integer) - Accounting account

### PUT /customer_invoices/{id}
Update a draft invoice. Cannot update finalized invoices.

### POST /customer_invoices/{id}/finalize
Finalize a draft invoice. **Irreversible.**

### POST /customer_invoices/{id}/send_by_email
Send invoice by email.

**Body:**
```json
{
  "recipients": ["billing@acme.com"]
}
```

### POST /customer_invoices/{id}/mark_as_paid
Mark an invoice as paid.

### GET /customer_invoices/{id}/matched_transactions
List transactions matched to this invoice.

### POST /customer_invoices/{id}/matched_transactions
Match a transaction to this invoice.

**Body:**
```json
{
  "transaction_id": 789
}
```

---

## Supplier Invoices

### GET /supplier_invoices
List supplier invoices.

**Scope:** `supplier_invoices:readonly` or `supplier_invoices:all`

**Query params:** `limit` (1-100), `cursor`, `filter`, `sort`

**Filter fields:** `id`, `status`, `date`, `supplier_id`

### GET /supplier_invoices/{id}
Retrieve a single supplier invoice.

### POST /supplier_invoices/import
Import a supplier invoice (from PDF or data).

**Scope:** `supplier_invoices:all`

### GET /supplier_invoices/{id}/matched_transactions
List matched transactions.

### POST /supplier_invoices/{id}/matched_transactions
Match a transaction to a supplier invoice.

---

## Products

### GET /products
List products.

**Scope:** `products:readonly` or `products:all`

**Query params:** `limit` (1-100), `cursor`, `filter`, `sort`

**Response item fields:**
```json
{
  "id": 101,
  "label": "Consulting 1h",
  "description": "One hour of consulting",
  "unit": "hour",
  "raw_currency_unit_price": "100.00",
  "vat_rate": "FR_200",
  "currency": "EUR",
  "ledger_account_id": 50,
  "enabled": true,
  "created_at": "2025-01-01T00:00:00Z"
}
```

### GET /products/{id}
Retrieve a single product.

### POST /products
Create a product.

**Scope:** `products:all`

**Required fields:**
- `label` (string)
- `raw_currency_unit_price` (string) - Price as string
- `vat_rate` (string)

**Optional fields:**
- `description` (string)
- `unit` (string)
- `currency` (string, default "EUR")
- `ledger_account_id` (integer)

### PUT /products/{id}
Update a product.

---

## Quotes

### GET /quotes
List quotes.

**Scope:** `quotes:readonly` or `quotes:all`

**Query params:** `limit`, `cursor`, `filter`, `sort`

### GET /quotes/{id}
Retrieve a single quote.

### POST /quotes
Create a quote.

**Scope:** `quotes:all`

**Structure:** Similar to customer invoices with `customer_id`, `date`, `deadline`, `quote_lines`.

### PUT /quotes/{id}
Update a quote.

### DELETE /quotes/{id}
Delete a quote.

### POST /quotes/{id}/convert_to_invoice
Convert a quote to a customer invoice.

---

## Ledger Accounts

> **Required header** (until April 8, 2026): `-H "X-Use-2026-API-Changes: true"` for cursor-based pagination.

### GET /ledger_accounts
List chart of accounts.

**Scope:** `ledger_accounts:readonly` or `ledger_accounts:all` (or legacy `ledger`)

**Query params:** `limit` (1-1000), `cursor`, `filter`, `sort`

**Filter fields:**
- `id` - operators: `eq`, `in`, `lt`, `gt`, `lteq`, `gteq`, `not_eq`, `not_in`
- `number` - operators: `start_with`, `eq`, `in`
- `enabled` - operator: `eq`

**Response item fields:**
```json
{
  "id": 50,
  "number": "706100",
  "label": "Prestations de services",
  "vat_rate": "FR_200",
  "country_alpha2": "FR",
  "enabled": true,
  "type": "revenue",
  "letterable": false,
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z"
}
```

### GET /ledger_accounts/{id}
Retrieve a single account.

### POST /ledger_accounts
Create a ledger account.

**Note:** Accounts with numbers starting with `401` auto-create suppliers, `411` auto-create customers.

### PUT /ledger_accounts/{id}
Update a ledger account.

---

## Ledger Entries

> **Required header** (until April 8, 2026): `-H "X-Use-2026-API-Changes: true"` for cursor-based pagination.

### GET /ledger_entries
List journal entries.

**Scope:** `ledger` or `ledger_entries:readonly`

**Query params:** `limit`, `cursor`, `filter`, `sort`

**Filter fields:** `id`, `date`, `journal_id`

### GET /ledger_entries/{id}
Retrieve a single ledger entry.

### POST /ledger_entries
Create a journal entry with balanced debit/credit lines.

**Scope:** `ledger` or `ledger_entries:all`

**Body:**
```json
{
  "date": "2025-10-01",
  "journal_id": 1,
  "ledger_entry_lines": [
    {
      "ledger_account_id": 50,
      "debit": "100.00",
      "credit": "0.00",
      "label": "Service revenue"
    },
    {
      "ledger_account_id": 60,
      "debit": "0.00",
      "credit": "100.00",
      "label": "Client receivable"
    }
  ]
}
```

**Important:** Total debits must equal total credits.

---

## Journals

> **Required header** (until April 8, 2026): `-H "X-Use-2026-API-Changes: true"` for cursor-based pagination.

### GET /journals
List journals.

**Scope:** `ledger`

### GET /journals/{id}
Retrieve a single journal.

### POST /journals
Create a journal.

---

## Transactions

### GET /transactions
List bank transactions.

**Scope:** `transactions:readonly` or `transactions:all`

**Query params:** `limit` (1-100), `cursor`, `filter`, `sort`

### GET /transactions/{id}
Retrieve a single transaction.

---

## Bank Accounts

### GET /bank_accounts
List bank accounts.

**Scope:** `bank_accounts:readonly`

### GET /bank_accounts/{id}
Retrieve a single bank account.

---

## Categories (Analytics)

### GET /category_groups
List analytical category groups.

### GET /category_groups/{id}
Retrieve a category group.

### POST /category_groups
Create a category group.

### PUT /category_groups/{id}
Update a category group.

### GET /categories
List categories.

**Scope:** `categories:readonly` or `categories:all`

### GET /categories/{id}
Retrieve a category.

### POST /categories
Create a category.

### PUT /categories/{id}
Update a category.

### DELETE /categories/{id}
Delete a category.

---

## File Attachments

### GET /ledger_attachments/{id}
Retrieve a file attachment.

**Scope:** `file_attachments:readonly` or `file_attachments:all`

### POST /ledger_attachments
Upload a file.

**Scope:** `file_attachments:all`

**Content-Type:** `multipart/form-data`

---

## Changelogs

### GET /changelogs/customer_invoices
Track changes to customer invoices (7-day window).

### GET /changelogs/supplier_invoices
Track changes to supplier invoices.

### GET /changelogs/products
Track changes to products.

### GET /changelogs/ledger_entry_lines
Track changes to ledger entry lines.

**Query params:** `start_date` (YYYY-MM-DD), `cursor`

---

## Billing Subscriptions

### GET /billing_subscriptions
List recurring billing subscriptions.

**Scope:** `billing_subscriptions:readonly` or `billing_subscriptions:all`

### GET /billing_subscriptions/{id}
Retrieve a subscription.

### POST /billing_subscriptions
Create a subscription.

### PUT /billing_subscriptions/{id}
Update a subscription.

---

## Commercial Documents

### GET /commercial_documents
List commercial documents (shipping orders, purchase orders, proformas).

**Scope:** `commercial_documents:readonly` or `commercial_documents:all`

### POST /commercial_documents
Create a commercial document.

---

## Exports

### POST /exports/fec
Generate FEC (Fichier des Ecritures Comptables) export.

**Scope:** `exports:fec`

### POST /exports/analytical_general_ledger
Generate analytical general ledger export.

**Scope:** `exports:agl`

---

## Fiscal Years

> **Required header** (until April 8, 2026): `-H "X-Use-2026-API-Changes: true"` for cursor-based pagination.

### GET /fiscal_years
List fiscal years.

**Scope:** `fiscal_years:readonly`
