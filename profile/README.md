<p align="center">
  <a href="https://www.tincomply.com/"><img src="https://github.com/TINComply/.github/raw/main/profile/banner.svg" alt="TIN Comply developer resources" width="100%"></a>
</p>

## TIN Comply for developers

[TIN Comply](https://www.tincomply.com/) validates the vendors, payees and customers you do business with: IRS TIN and name matching, EIN lookup, sanctions and watchlist screening across 330+ lists, USPS address validation, and provider and carrier checks. Everything in the portal is also available through one API.

### Start here

<table>
  <tr><td><a href="https://github.com/TINComply/tincomply"><b>tincomply</b></a></td><td>Start here: overview, examples in ten languages, recipes and the OpenAPI description</td></tr>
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

### Get an API key

[Create an account](https://www.tincomply.com/signup), then add a key in the portal under **Admin > API Key Management**. A trial account includes free checks.

### Contact

Questions about the API or these libraries: dev@tincomply.com
