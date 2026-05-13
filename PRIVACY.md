# Privacy Policy — Bond Reconciliation Helper

**Effective Date:** May 13, 2026
**Operator:** Law Offices of Robert Bond, Esq. ("Operator")
**Application:** Bond Reconciliation Helper (the "App")
**Contact:** rbond@phillylawcenter.com

## 1. Scope and Audience

This Privacy Policy applies to the Bond Reconciliation Helper, an internal automation tool used by the Operator against the Operator's own QuickBooks Online ("QBO") company file via the Intuit Accounting API.

**The App has no external users.** The only person who authenticates the App via OAuth is the Operator (or the Operator's authorized personnel) connecting the App to the Operator's own QBO company. No third parties install, register, or use the App.

## 2. Data Collected and Used

The App accesses the following data via the Intuit Accounting API, solely to perform bookkeeping reconciliation tasks:

- Chart of accounts (account IDs, names, types) for the Operator's QBO company.
- Journal entries created by, modified by, or queried by the Operator.
- Account balances and transaction listings sufficient to confirm reconciliation status.

The App does **not** collect, store, sell, or transmit:
- Personal data of clients of the Operator's law firm.
- Banking credentials.
- Bank account or routing numbers.
- Social Security numbers, government IDs, or other Personal Identifiable Information ("PII") of natural persons outside the Operator's own bookkeeping context.
- Marketing data of any kind.

## 3. Data Storage

- **OAuth tokens** (access token, refresh token, realm ID, client ID/secret) are stored locally on the Operator's machine in `~/.qbo_api/` with file permissions restricted to the Operator's user account (`chmod 600`).
- **No data is transmitted to any third party** other than Intuit's API endpoints (over TLS) for the purpose of executing requested bookkeeping operations.
- **No analytics, telemetry, or usage tracking** is performed.

## 4. Data Sharing

The App **does not share data with any third party.** All API calls are made directly from the Operator's local machine to Intuit's API endpoints.

## 5. Data Retention

OAuth tokens are retained until the Operator either:
- Revokes the App's authorization in the Operator's Intuit account, or
- Manually deletes the local credential files at `~/.qbo_api/`.

Journal entry payloads are not persisted by the App beyond the duration of each API call.

## 6. Security

- Local credentials use Unix file-mode 600 (read/write by file owner only).
- All API requests use TLS 1.2 or higher.
- The App source code is auditable by the Operator.
- The Operator promptly rotates the Intuit Client Secret if any compromise is suspected.

## 7. Children's Privacy

The App is not directed to children under 13 and does not knowingly collect personal information from children.

## 8. Changes to This Policy

The Operator may update this Privacy Policy from time to time. Updates will be reflected in this repository with a new Effective Date.

## 9. Contact

For privacy questions:
- Email: rbond@phillylawcenter.com
- Address: 11880 Bustleton Ave, Suite 206, Philadelphia, PA 19116
- Phone: (215) 240-7565

## 10. Compliance

This Policy is intended to comply with applicable U.S. federal and Pennsylvania state law as of the Effective Date, and with the Intuit Developer Terms of Service. Use of the Intuit Accounting API is also subject to Intuit's published privacy practices.
