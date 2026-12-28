<p align="center">
  <a href="https://www.tincomply.com/"><img src="https://raw.githubusercontent.com/TINComply/.github/main/profile/header.svg" alt="TIN Comply developer resources" width="100%"></a>
</p>

## TIN Comply for developers

[TIN Comply](https://www.tincomply.com/) validates the vendors, payees and customers you do business with: IRS TIN and name matching, EIN lookup, sanctions and watchlist screening across 330+ lists, USPS address validation, and provider and carrier checks. Everything in the portal is also available through one API.

### Start here

| | |
|---|---|
| **[tincomply](https://github.com/TINComply/tincomply)** | Official client libraries for Python, JavaScript and .NET, a command-line tool, and examples in nine languages |
| **[API reference](https://www.tincomply.com/help-center/api)** | Every endpoint and field, with samples |
| **[OpenAPI description](https://www.tincomply.com/help-center/api/openapi.json)** | For Postman, code generators and AI tools |
| **[Service status](https://www.tincomply.com/status)** | Live status of each validation source |

### Install

```sh
pip install tincomply          # Python
npm install tincomply          # JavaScript and TypeScript
dotnet add package TinComply   # .NET
```

```python
from tincomply import TinComply

client = TinComply()  # reads TINCOMPLY_API_KEY
response = client.tin_match("13-0871985", "International Business Machines Corp")
print(response["irsTinNameMatchingResult"]["message"])
```

### Get an API key

[Create an account](https://www.tincomply.com/signup), then add a key in the portal under **Admin > API Key Management**. A trial account includes free checks.

### Contact

Questions about the API or these libraries: dev@tincomply.com
