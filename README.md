# Pennylane Skill for Claude Code (Beta)

> **Beta**: This skill is under active development. We strongly recommend using it with a [Pennylane sandbox environment](#sandbox-testing) before operating on production data. If you encounter any issue, please [open an issue](https://gitlab.com/baptistebca/pennylane-claude-skill/-/issues).

Interact with the [Pennylane](https://www.pennylane.com) accounting API v2 directly from [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Create invoices, manage customers and suppliers, query ledger entries, reconcile transactions, and more through natural language.

## Features

- Full coverage of Pennylane API v2 endpoints
- Natural language interface: just describe what you need
- Built-in rate limiting awareness (25 req/5s)
- Automatic cursor-based pagination
- Safety confirmations before any write operation
- Readable JSON output via `jq`
- Loadable accounting rules reference (e.g. French PCG, IFRS) for audit assistance
- Session-start check to ensure accounting standards are up to date

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- A [Pennylane](https://www.pennylane.com) account with API access enabled
- `jq` installed (`brew install jq` on macOS, `apt install jq` on Linux)
- `curl` (included on macOS and Linux)
- `pdftotext` for accounting rules import (`brew install poppler` on macOS, `apt install poppler-utils` on Linux)

## Installation

> New to Claude Code or not comfortable with git? Watch the [getting started video](https://youtu.be/TPBhkprmSGs).

### 1. Clone the repository

```bash
git clone https://gitlab.com/baptistebca/pennylane-claude-skill.git
```

### 2. Copy the skill to Claude Code

```bash
cp -r pennylane-claude-skill/skills/pennylane ~/.claude/skills/pennylane
```

### 3. Set your API key

Generate an API token from Pennylane:
1. Go to **Settings > Connectivity > Developers**
2. Click **Generate an API Token**
3. Choose **Read and Write** for full access
4. Copy the token (it's shown only once)

Then set the environment variable:

```bash
export PENNYLANE_API_KEY=your_api_key_here
```

Add it to your shell profile for persistence:

```bash
echo 'export PENNYLANE_API_KEY=your_api_key_here' >> ~/.zshrc
```

## Usage

In Claude Code, invoke the skill with:

```
/pennylane
```

Then describe what you want to do in natural language. Examples:

| What you say | What happens |
|-------------|-------------|
| `/pennylane list my customers` | Lists all customers with pagination |
| `/pennylane create an invoice for ACME Corp` | Guides you through invoice creation |
| `/pennylane show unpaid invoices` | Filters invoices by status |
| `/pennylane what are my revenue accounts?` | Queries ledger accounts starting with 7xx |
| `/pennylane list bank transactions` | Shows recent bank transactions |
| `/pennylane create a product "Consulting 1h" at 100 EUR` | Creates a product in your catalog |

## API Coverage

| Resource | Read | Create | Update | Special |
|----------|------|--------|--------|---------|
| Customers | Yes | Yes | Yes | |
| Suppliers | Yes | Yes | Yes | |
| Customer Invoices | Yes | Yes | Yes | Finalize, send by email, mark as paid |
| Supplier Invoices | Yes | Import | | Match transactions |
| Products | Yes | Yes | Yes | |
| Quotes | Yes | Yes | Yes | Convert to invoice |
| Ledger Accounts | Yes | Yes | Yes | |
| Ledger Entries | Yes | Yes | | |
| Journals | Yes | Yes | | |
| Transactions | Yes | | | Match to invoice |
| Bank Accounts | Yes | | | |
| Categories | Yes | Yes | Yes | |
| File Attachments | Yes | Upload | | |
| Changelogs | Yes | | | 7-day window |

## Data Privacy: Use Local Models

**Your accounting data is sensitive.** Customer names, invoice amounts, bank transactions, and ledger entries should not be sent to cloud-hosted LLMs in a production context.

We strongly recommend running this skill with a **local model via Ollama**, which keeps all your data on your machine:

1. [Set up Ollama with Claude Code](https://docs.ollama.com/integrations/claude-code)
2. Use a capable model (e.g. `qwen2.5-coder`, `deepseek-coder`, or similar)
3. Your accounting data never leaves your computer

> **Testing with Anthropic models (Claude)?** You can use Claude Code with Anthropic's cloud models for evaluation or demo purposes, but only on a **Pennylane sandbox environment** — never on production accounting data. See [Sandbox Testing](#sandbox-testing) below.

## Disclaimer

This software is provided **"as is"**, without warranty of any kind. It is a **technical interface** to the Pennylane API and does **not** constitute accounting, tax, legal, or financial advice. It does not replace a qualified accountant.

The author(s) and contributors shall **not be held liable** for any damages arising from the use of this software, including errors in accounting entries, data loss, regulatory non-compliance, or financial losses of any kind.

**You are solely responsible** for:
- Verifying all operations before and after execution
- Ensuring compliance with your local accounting standards and tax regulations
- Ensuring that any data sent to your LLM provider complies with applicable data protection laws (GDPR, etc.)
- Consulting a qualified professional (expert-comptable, CPA, or equivalent) for accounting decisions

> **Important**: When used with cloud-hosted models, your accounting data (customer names, invoice amounts, bank transactions, etc.) is transmitted to the LLM provider's servers. For production data, use a [local model](#data-privacy-use-local-models). See the full **[Disclaimer / Avertissement juridique](DISCLAIMER.md)** for details (available in French and English).

Use of the Pennylane sandbox environment is strongly recommended for testing before operating on production data.

## Security & Safety

- API key is read from an **environment variable** (`PENNYLANE_API_KEY`), never hardcoded
- The API key is **never stored, logged, or displayed** by the skill
- All **write operations require explicit user confirmation** before execution
- **Deletions are never performed** without unambiguous user request naming the specific resource
- Invoice **finalization requires explicit approval** (it's irreversible in Pennylane)
- The full JSON payload is **shown to the user** before any POST/PUT/DELETE request
- **Bulk operations** require listing all items and explicit batch approval
- Unusual amounts (> 10,000) are **flagged** before execution
- No data is stored or cached by the skill

## Accounting Rules

On first use, the skill will ask you to provide a URL to your accounting standards document (PDF). This allows Claude to assist with accounting validation, audits, and compliance checks.

Supported examples:
- **France (PCG)**: [ANC Regulations](https://www.anc.gouv.fr) - Plan Comptable Général
- **IFRS**: International Financial Reporting Standards
- **Other national standards**: any PDF with accounting rules

The rules are extracted, summarized, and stored locally in `reference/accounting-rules.md`. At the start of each new session, the skill checks whether the rules are still current and prompts you to update if needed.

> **Note**: The initial extraction uses a significant number of tokens as Claude reads and summarizes the PDF. Subsequent sessions only read the stored summary.

## Sandbox Testing

Pennylane provides a sandbox environment for testing. Create one from your Pennylane profile menu > "Test environment". The sandbox uses the same API base URL but with a separate account and token.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Test your changes with the Pennylane sandbox
4. Submit a pull request

## Support

If you find this skill useful, you can support the project on [Liberapay](https://liberapay.com/StackGuide).

[![Donate using Liberapay](https://liberapay.com/assets/widgets/donate.svg)](https://liberapay.com/StackGuide)

## License

[AGPL-3.0](LICENSE)

## Links

- [Pennylane API Documentation](https://pennylane.readme.io)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Pennylane](https://www.pennylane.com)
