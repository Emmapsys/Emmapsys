# Pennylane API v2 - Practical Examples

All examples use environment variable `$PENNYLANE_API_KEY`.

---

## Verify Authentication

```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/me" | jq .
```

---

## Customers

### List all customers
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customers?limit=50" | jq .
```

### Search customer by name
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customers?filter=%5B%7B%22field%22%3A%22name%22%2C%22operator%22%3A%22eq%22%2C%22value%22%3A%22ACME%20Corp%22%7D%5D" | jq .
```

Filter decoded: `[{"field":"name","operator":"eq","value":"ACME Corp"}]`

### Create a company customer
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ACME Corp",
    "emails": ["billing@acme.com"],
    "external_reference": "ACME_001",
    "payment_conditions": "30_days",
    "billing_address": {
      "address": "123 Rue de Paris",
      "postal_code": "75001",
      "city": "Paris",
      "country": "FR"
    }
  }' \
  "https://app.pennylane.com/api/external/v2/company_customers" | jq .
```

### Create an individual customer
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "first_name": "Jean",
    "last_name": "Dupont",
    "emails": ["jean.dupont@email.com"],
    "billing_address": {
      "address": "45 Avenue Victor Hugo",
      "postal_code": "69002",
      "city": "Lyon",
      "country": "FR"
    }
  }' \
  "https://app.pennylane.com/api/external/v2/individual_customers" | jq .
```

---

## Customer Invoices

### List all invoices
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customer_invoices?limit=50" | jq .
```

### List unpaid invoices
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customer_invoices?filter=%5B%7B%22field%22%3A%22status%22%2C%22operator%22%3A%22eq%22%2C%22value%22%3A%22finalized%22%7D%5D" | jq .
```

Filter decoded: `[{"field":"status","operator":"eq","value":"finalized"}]`

### Create a simple invoice (draft)
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 123,
    "date": "2025-10-01",
    "deadline": "2025-10-31",
    "draft": true,
    "invoice_lines": [
      {
        "label": "Consulting services",
        "quantity": 2,
        "unit": "hour",
        "raw_currency_unit_price": "100.00",
        "vat_rate": "FR_200"
      }
    ]
  }' \
  "https://app.pennylane.com/api/external/v2/customer_invoices" | jq .
```

### Create an invoice with multiple lines
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 123,
    "date": "2025-10-01",
    "deadline": "2025-10-31",
    "draft": true,
    "external_reference": "INV-ACME-2025-001",
    "invoice_lines": [
      {
        "label": "Web development",
        "quantity": 5,
        "unit": "day",
        "raw_currency_unit_price": "500.00",
        "vat_rate": "FR_200"
      },
      {
        "label": "Hosting setup",
        "quantity": 1,
        "unit": "piece",
        "raw_currency_unit_price": "200.00",
        "vat_rate": "FR_200"
      },
      {
        "label": "Domain name (1 year)",
        "quantity": 1,
        "unit": "piece",
        "raw_currency_unit_price": "15.00",
        "vat_rate": "FR_200"
      }
    ]
  }' \
  "https://app.pennylane.com/api/external/v2/customer_invoices" | jq .
```

### Create an invoice with product references
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 123,
    "date": "2025-10-01",
    "deadline": "2025-10-31",
    "draft": true,
    "invoice_lines": [
      {
        "product_id": 456,
        "quantity": 3,
        "unit": "piece",
        "raw_currency_unit_price": "50.00",
        "vat_rate": "FR_200"
      }
    ]
  }' \
  "https://app.pennylane.com/api/external/v2/customer_invoices" | jq .
```

### Finalize an invoice (irreversible)
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customer_invoices/456/finalize" | jq .
```

### Send invoice by email
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "recipients": ["billing@acme.com"]
  }' \
  "https://app.pennylane.com/api/external/v2/customer_invoices/456/send_by_email" | jq .
```

### Mark invoice as paid
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customer_invoices/456/mark_as_paid" | jq .
```

---

## Suppliers

### List suppliers
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/suppliers?limit=50" | jq .
```

### Create a supplier
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Office Supplies Inc",
    "emails": ["invoices@officesupplies.com"],
    "external_reference": "SUP_001",
    "address": {
      "address": "10 Rue du Commerce",
      "postal_code": "75015",
      "city": "Paris",
      "country": "FR"
    }
  }' \
  "https://app.pennylane.com/api/external/v2/company_suppliers" | jq .
```

---

## Supplier Invoices

### List supplier invoices
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/supplier_invoices?limit=50" | jq .
```

---

## Products

### List products
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/products?limit=50" | jq .
```

### Create a product
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "label": "Consulting 1h",
    "description": "One hour of consulting services",
    "unit": "hour",
    "raw_currency_unit_price": "100.00",
    "vat_rate": "FR_200",
    "currency": "EUR"
  }' \
  "https://app.pennylane.com/api/external/v2/products" | jq .
```

---

## Ledger Accounts

### List chart of accounts
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/ledger_accounts?limit=100" | jq .
```

### Find accounts starting with 411 (customer receivables)
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/ledger_accounts?filter=%5B%7B%22field%22%3A%22number%22%2C%22operator%22%3A%22start_with%22%2C%22value%22%3A%22411%22%7D%5D" | jq .
```

Filter decoded: `[{"field":"number","operator":"start_with","value":"411"}]`

### Find revenue accounts (class 7)
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/ledger_accounts?filter=%5B%7B%22field%22%3A%22number%22%2C%22operator%22%3A%22start_with%22%2C%22value%22%3A%227%22%7D%5D" | jq .
```

---

## Ledger Entries

### List recent entries
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/ledger_entries?limit=50" | jq .
```

### Create a journal entry
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "date": "2025-10-01",
    "journal_id": 1,
    "ledger_entry_lines": [
      {
        "ledger_account_id": 50,
        "debit": "1000.00",
        "credit": "0.00",
        "label": "Client payment received"
      },
      {
        "ledger_account_id": 60,
        "debit": "0.00",
        "credit": "1000.00",
        "label": "Client payment received"
      }
    ]
  }' \
  "https://app.pennylane.com/api/external/v2/ledger_entries" | jq .
```

---

## Transactions

### List bank transactions
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/transactions?limit=50" | jq .
```

### Match a transaction to a customer invoice
```bash
curl -s -X POST \
  -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_id": 789
  }' \
  "https://app.pennylane.com/api/external/v2/customer_invoices/456/matched_transactions" | jq .
```

---

## Bank Accounts

### List bank accounts
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/bank_accounts" | jq .
```

---

## Enums

### Get all VAT rates
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/vat_rates" | jq .
```

### Get all units
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/units" | jq .
```

### Get all currencies
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/currencies" | jq .
```

### Get all countries
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/enums/countries" | jq .
```

---

## Pagination Example

### Iterate through all customers
```bash
# First page
RESPONSE=$(curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/customers?limit=100")
echo "$RESPONSE" | jq '.items'

# Check if more pages exist
HAS_MORE=$(echo "$RESPONSE" | jq -r '.has_more')
CURSOR=$(echo "$RESPONSE" | jq -r '.next_cursor')

# Next page (if has_more is true)
if [ "$HAS_MORE" = "true" ]; then
  curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
    "https://app.pennylane.com/api/external/v2/customers?limit=100&cursor=$CURSOR" | jq '.items'
fi
```

---

## Changelogs

### Track recent customer invoice changes
```bash
curl -s -H "Authorization: Bearer $PENNYLANE_API_KEY" \
  "https://app.pennylane.com/api/external/v2/changelogs/customer_invoices" | jq .
```

Note: Changelog data is available for a 7-day window only.
