<p align="center">
  <a href="https://www.tincomply.com/"><img src="https://github.com/TINComply/.github/raw/main/profile/banner.svg" alt="TIN Comply developer resources" width="100%"></a>
</p>

## TIN Comply for developers

[TIN Comply](https://www.tincomply.com/) validates the vendors, payees and customers you do business with: IRS TIN and name matching, EIN lookup, sanctions and watchlist screening across 330+ lists, USPS address validation, and provider and carrier checks. Everything in the portal is also available through one API.

### Start here

<table>
  <tr><td><a href="https://github.com/TINComply/tincomply-api-examples"><b>tincomply-api-examples</b></a></td><td>Start here: overview, examples in ten languages, recipes and the OpenAPI description</td></tr>
  <tr><td><a href="https://www.tincomply.com/help-center/api"><b>API reference</b></a></td><td>Every endpoint and field, with samples</td></tr>
  <tr><td><a href="https://www.postman.com/tincomply-api/tin-comply-api/overview"><b>Postman workspace</b></a></td><td>Every request ready to send; fork it and add your key</td></tr>
  <tr><td><a href="https://www.tincomply.com/help-center/api/openapi.json"><b>OpenAPI description</b></a></td><td>For code generators and AI tools</td></tr>
  <tr><td><a href="https://www.tincomply.com/status"><b>Service status</b></a></td><td>Live status of each validation source</td></tr>
</table>

### Libraries

| Language | Repository | Install |
|---|---|---|
| Python | **[tincomply-python](https://github.com/TINComply/tincomply-python)** | `pip install tincomply` |
| JavaScript and TypeScript | **[tincomply-node](https://github.com/TINComply/tincomply-node)** | `npm install tincomply` |
| .NET | **[tincomply-dotnet](https://github.com/TINComply/tincomply-dotnet)** | `dotnet add package TinComply` |
| Java | **[tincomply-java](https://github.com/TINComply/tincomply-java)** | `com.tincomply:tincomply` on Maven Central |
| Go | **[tincomply-go](https://github.com/TINComply/tincomply-go)** | `go get github.com/TINComply/tincomply-go` |
| PHP | **[tincomply-php](https://github.com/TINComply/tincomply-php)** | `composer require tincomply/tincomply` |

### Quick start

```sh
pip install tincomply
```

```python
from tincomply import TinComply

client = TinComply()  # reads TINCOMPLY_API_KEY
response = client.tin_match("13-0871985", "International Business Machines Corp")
print(response["irsTinNameMatchingResult"]["message"])
```

### What teams use it for

| Task | Checks used | Who runs it |
|---|---|---|
| **Vendor and supplier onboarding** | TIN verification against the IRS, OFAC and sanctions screening, USPS address validation, in one call | [Accounts payable](https://www.tincomply.com/industries/accounts-payable-vendor-management) and [procurement](https://www.tincomply.com/industries/procurement-vendor-management) |
| **W-9 validation and 1099 filing** | IRS TIN and name matching before you file, to prevent B-notices (CP2100), penalties and backup withholding | [Tax compliance](https://www.tincomply.com/industries/tax-compliance) and [payroll](https://www.tincomply.com/industries/payroll-hr) |
| **KYB at account opening** | EIN verification, company details, sanctions and watchlist screening, GIIN and LEI validation | [Banks and lenders](https://www.tincomply.com/industries/banking-financial-services), [fintech and crypto](https://www.tincomply.com/industries/crypto-fintech) |
| **Contractor and seller signup** | TIN matching at signup for 1099-NEC and 1099-K payees | [Gig platforms and marketplaces](https://www.tincomply.com/industries/gig-economy-1099-workforce) |
| **Provider verification** | NPI registry lookup, Medicare enrollment and opt-out status | [Healthcare](https://www.tincomply.com/industries/healthcare-medical-services) |
| **Carrier vetting** | FMCSA operating authority, insurance and safety by USDOT number | [Logistics and freight](https://www.tincomply.com/industries/logistics-supply-chain) |

Every check is recorded in your account's request history, which gives you the audit trail for each decision. See [all industries](https://www.tincomply.com/industries).

### AI assistants

TIN Comply also runs an MCP server, so Claude, ChatGPT, Cursor and other AI assistants can run the same checks when you ask in plain language, for example "run a TIN match on this W-9 and screen the vendor against sanctions".

- **Connect:** add a custom connector in your assistant and paste `https://www.tincomply.com/mcp`. There is nothing to install and no API key to paste.
- **Authorization:** OAuth 2.1 with PKCE. You sign in on a TIN Comply page, approve what the assistant may do, and can revoke the connection at any time.
- **Records:** calls use your account's checks and appear in the same request history as API calls.

Details: [Connect AI assistants to TIN Comply](https://www.tincomply.com/product/ai-connections).

### Get an API key

[Create an account](https://www.tincomply.com/signup), then add a key in the portal under **Admin > API Key Management**. A trial account includes free checks.

### Contact

Questions about the API or these libraries: dev@tincomply.com
