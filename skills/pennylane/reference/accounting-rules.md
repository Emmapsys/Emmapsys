# Accounting Rules Reference

<!-- rule_name: Règlement ANC N° 2014-03 - Plan Comptable Général -->
<!-- rule_version: Version consolidée au 1er janvier 2026 -->
<!-- source_url: https://www.anc.gouv.fr/files/anc/files/1_Normes_fran%C3%A7aises/Plans%20comptables/2026/PCG--1er-janvier-2026.pdf -->
<!-- last_updated: 2026-02-17 -->
<!-- pages: 183 -->

## Document

- **Regulation**: Règlement ANC N° 2014-03
- **Title**: Plan Comptable Général (PCG)
- **Version**: Consolidée au 1er janvier 2026
- **Authority**: Autorité des Normes Comptables (ANC)
- **Structure**: 3 books, 12 titles, 183 pages

---

## Fundamental Principles (Livre I, Titre I)

| Principle | Article | Summary |
|-----------|---------|---------|
| Image fidèle | 121-1 | Financial statements must reflect a true and fair view of assets, financial position, and results |
| Continuité d'activité | 121-2 | Accounts are prepared on a going-concern basis |
| Régularité et sincérité | 121-3 | Accounts comply with rules in force, applied with sincerity. Derogation allowed if a rule would misrepresent fair view (must be disclosed in notes) |
| Prudence | 121-4 | Accounts are prepared on a prudent basis to avoid transferring current uncertainties to future periods |
| Permanence des méthodes | 121-5 | Consistency of accounting methods and financial statement structure across periods. Change only if it provides better information (Art. 122-2) |
| Non-compensation | 112-2 | No offsetting between asset/liability items or between income/expense items |
| Indépendance des exercices | 112-3 / 511-3 | Income statement reflects charges and products of the period regardless of payment date |

### Changes and Corrections
- **Method change** (Art. 122-1 to 122-3): Retrospective effect on opening equity (report à nouveau), unless fiscal rules require P&L treatment
- **Estimation change** (Art. 122-5): Prospective effect only, on current and future periods
- **Error correction** (Art. 122-6): Recognized in P&L of the period when discovered, presented separately if significant

### Reference Methods (Art. 121-5)
These are recommended best practices (adoption is irrevocable):
- Provisioning pension and retirement commitments (Art. 324-1)
- Capitalizing development costs (Art. 212-3)
- Expensing constitution/transformation costs (Art. 212-9)
- Capitalizing acquisition fees (duties, commissions) (Art. 213-8, 213-22)

---

## Chart of Accounts (Titre XI)

### Balance Sheet Accounts (Classes 1-5)

| Class | Name | Main Groups |
|-------|------|-------------|
| **1** | Capitaux | 10 Capital, 11 Report à nouveau, 12 Résultat, 13 Subventions d'investissement, 14 Provisions réglementées, 15 Provisions, 16 Emprunts, 17 Dettes rattachées participations, 18 Comptes liaison |
| **2** | Immobilisations | 20 Incorporelles, 21 Corporelles, 22 Mises en concession, 23 En-cours, 26 Participations, 27 Autres immo financières, 28 Amortissements, 29 Dépréciations |
| **3** | Stocks | 31 Matières premières, 32 Autres approvisionnements, 33 En-cours production biens, 34 En-cours production services, 35 Stocks produits, 37 Marchandises, 39 Dépréciations |
| **4** | Tiers | 40 Fournisseurs, 41 Clients, 42 Personnel, 43 Organismes sociaux, 44 État, 45 Groupe/associés, 46 Débiteurs/créditeurs divers, 47 Comptes transitoires, 48 Régularisation, 49 Dépréciations |
| **5** | Financiers | 50 VMP, 51 Banques, 52 Instruments financiers à terme, 53 Caisse, 58 Virements internes, 59 Dépréciations |

### Income Statement Accounts (Classes 6-7)

| Class | Name | Main Groups |
|-------|------|-------------|
| **6** | Charges | 60 Achats, 61/62 Services extérieurs, 63 Impôts/taxes, 64 Personnel, 65 Autres charges gestion, 66 Charges financières, 67 Charges exceptionnelles, 68 Dotations amort/dépréc/provisions, 69 Participation/IS |
| **7** | Produits | 70 Ventes, 71 Production stockée, 72 Production immobilisée, 74 Subventions exploitation, 75 Autres produits gestion, 76 Produits financiers, 77 Produits exceptionnels, 78 Reprises amort/dépréc/provisions, 79 Transferts charges |

### Special Accounts
| Class | Name |
|-------|------|
| **8** | Comptes spéciaux (engagements hors bilan, résultat en instance) |

### Numbering Rules (Art. 1131-1)
- Terminal digit **9** in 3+ digit accounts = reverse operations (e.g. 409 = fournisseurs débiteurs, 419 = clients créditeurs)
- Accounts starting with **401** auto-create suppliers, **411** auto-create customers (in Pennylane)

---

## Asset Evaluation Rules (Titre II)

### Definitions
- **Asset** (Art. 211-1): Identifiable element with positive economic value, controlled by the entity from past events, from which future economic benefits are expected
- **Incorporeal** (Art. 211-5): Non-monetary asset without physical substance, separable or arising from legal/contractual right
- **Corporeal** (Art. 211-6): Physical asset used in production/services/rental/internal management, expected to be used beyond current period
- **Stock** (Art. 211-7): Asset held for sale, in production for sale, or to be consumed in production

### Entry Value (Art. 213-1)
| Acquisition type | Valuation |
|-----------------|-----------|
| Purchased (onerous) | Acquisition cost |
| Self-produced | Production cost |
| Free acquisition | Fair value (valeur vénale) |
| Exchange | Fair value (unless no commercial substance) |

### Acquisition Cost (Art. 213-8)
= Purchase price (net of discounts, after non-recoverable taxes) + directly attributable costs to make asset operational + dismantling/restoration costs (if obligation exists)

**Options** (independent of each other):
- Training costs: capitalize or expense
- Duties/commissions/fees: capitalize (reference method) or expense
- Borrowing costs: capitalize (if eligible asset, Art. 213-9) or expense

### Non-significant assets (Art. 212-6)
May be expensed directly instead of capitalized.

---

## Depreciation and Amortization (Titre II, Ch. I, Sect. 4)

### Amortization
- **Starts** at the date benefits begin to be consumed, generally commissioning date (Art. 214-12)
- **Depreciable amount** = Gross value - Residual value (if significant and measurable) (Art. 214-4)
- **Method** must reflect consumption pattern. Linear by default. (Art. 214-13)
- **Component approach** required for elements with different useful lives (Art. 214-9)
- **Mandatory even if no profit** (Art. 214-7)
- **Duration**: based on use, not fiscal. Small companies (Art. L.123-16) may use fiscal duration (Art. 214-13)
- **Goodwill** (fonds commercial): presumed unlimited life. If limited: amortize over useful life or 10 years if not determinable. Small companies may amortize all goodwill over 10 years (Art. 214-3)
- **Development costs**: amortize over estimated useful life, max 5 years if not determinable (Art. 214-3)
- **Establishment costs**: amortize max 5 years (Art. 212-9)
- **Derogatory amortization**: fiscal amortization exceeding economic amortization recorded in provisions réglementées (Art. 214-8)

### Depreciation (Impairment)
- **Test trigger** (Art. 214-15): At each closing, check for impairment indicators. For goodwill with unlimited life: test at least annually
- **Indicators** (Art. 214-16): External (market value, rates, environment) and Internal (obsolescence, usage change, underperformance)
- **Rule** (Art. 214-17): If current value < net book value, recognize depreciation. Adjusts future amortization base prospectively
- **Reversal** (Art. 214-19): Reverse when reasons cease. Exception: goodwill depreciation is never reversed
- **No upward revaluation** above entry value (Art. 214-20), except for formal revaluation operations (Art. 214-27)

---

## Stock Evaluation (Titre II, Ch. I, Sect. 3-4)

- **Cost** includes all acquisition, transformation, and other costs to bring stock to current location/condition (Art. 213-30)
- **Wastage excluded** from costs
- **Fungible items** (Art. 213-34): Weighted average cost (WAC) or FIFO method. Must be consistent for similar stocks (Art. 213-35)
- **At closing** (Art. 214-22): Compare entry value vs. inventory value. Depreciate if necessary. Sale price and prospects must be considered
- **Firm sale contract** (Art. 214-23): Entry value maintained if sale price covers value + remaining costs

---

## Liabilities (Titre III)

### Definitions
- **Liability** (Art. 321-1): Obligation toward a third party that will probably result in an outflow of resources with no equivalent counterpart expected
- **Provision** (Art. 321-5): Liability of uncertain timing or amount

### Recognition Criteria (Art. 322-1, 322-2)
A liability is recognized when:
1. Entity has an obligation toward a third party
2. It is probable that resources will be required to settle
3. Amount can be reliably estimated

### Key Rules
- **Restructuring provisions** (Art. 322-10): Only if decision announced to affected parties before closing, and no expected counterpart
- **Future operating losses** (Art. 322-12): Cannot be provisioned (not a liability)
- **Evaluation** (Art. 323-2): Best estimate of expenditure required. Pre-tax (Art. 323-4)
- **Reversal** (Art. 323-12): When obligation ceases or outflow becomes improbable
- **Pensions/retirement** (Art. 324-1): May be provisioned (reference method = full provisioning)

---

## Revenue and Expense Recognition (Titre V)

### Revenue (Art. 512-1 to 512-4)
- Products of the period regardless of collection date
- Includes: sales, stored/destored production, capitalized production, provision reversals, asset sale proceeds
- **Turnover** (Art. 512-2): Business with third parties in normal professional activity
- **Retention of title** (Art. 512-3): Recognized at delivery, not ownership transfer
- Only **realized profits** at closing date (Art. 513-3)

### Expenses (Art. 511-1 to 511-3)
- Charges of the period regardless of payment date
- Includes: purchases/services consumed, legal obligations, amortization/depreciation/provisions, net book value of disposed assets

### Result Levels (Art. 513-2 to 513-5)
- **Operating result**: Normal and current activity
- **Financial result**: Financial management
- **Exceptional result** (Art. 513-5): Items directly linked to a major AND unusual event. Criteria: significant impact on user judgment, did not occur in recent periods, unlikely to recur. Fiscal-origin entries also classified as exceptional

### Tax (Art. 515-1)
- Apply rate in force at closing date
- Tax rate changes voted after closing affect the period of the vote, not the closed period

---

## Foreign Currency Operations (Titre IV)

- **Entry** (Art. 420-1): Convert at transaction date rate
- **Closing** (Art. 420-5): Convert receivables/liabilities at closing rate. Differences → conversion accounts (asset for latent loss, liability for latent gain)
- **Latent losses** require provision (Art. 420-5), unless hedged (Art. 420-6)
- **Latent gains** not recognized in P&L (prudence principle)
- **Cash/immediate items** (Art. 420-7): Convert at closing rate, differences in P&L

---

## Accounting Organization (Titre X)

### Principles (Art. 911-1 to 911-4)
- Accounting must comply with general rules, applied in good faith
- Must ensure completeness, correctness, and traceability of information
- Based on supporting documents (pièces justificatives)

### Books (Art. 921-1 to 921-3)
- **Journal**: Chronological record of all transactions
- **Grand livre**: All accounts with debits and credits
- **Balance**: Summary of all account balances

### Recording Rules (Art. 922-1)
- Each entry must indicate: date, accounts, amounts, reference to supporting document
- Entries are recorded day by day
- Entries cannot be altered after recording (corrections via reversal entries only)

---

## Key Audit Checkpoints

Based on the PCG rules above, an audit should verify:

1. **Balance debit/credit**: All journal entries must balance (total debits = total credits)
2. **Invoice numbering**: Sequential, no gaps (legal requirement)
3. **Period cutoff**: Charges and products correctly attributed to the right period
4. **VAT consistency**: Rates applied match the nature of operations and applicable rates
5. **Depreciation plans**: Applied consistently, correct methods and durations
6. **Provisions**: Properly justified, evaluated at best estimate, reviewed at each closing
7. **Non-compensation**: No offsetting of asset/liability or income/expense
8. **Stock valuation**: Consistent method (WAC or FIFO), depreciation if below cost
9. **Receivables/payables**: Existence confirmed, foreign currency properly converted
10. **Exceptional items**: Only for truly major and unusual events
11. **Method consistency**: No unexplained method changes between periods
12. **Supporting documents**: Each entry must reference a justificative piece
