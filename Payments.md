Before enabling payments user must be registered in the Monetha platform. See [Authorization](/monetha/platform/wiki/Authorization) section for more information.
## Enable
### Crypto
The easiest way to enable e-commerce payments is in our [web app](https://www.monetha.io/user/payments). You will need to fill form and wait for confirmation. 

Second way is to use Monetha [Rest API](/monetha/platform/wiki/Rest-API)

Request:
```
curl -X POST \
  https://api.monetha.io/mth/v1/users/payments/enable \
  -H 'Accept: */*' \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Authorization: <AUTHORIZATION_TOKEN>' \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -d '{
    "company_code": "<company_code>",
    "company_name": "<company_name>",
    "company_registration_address": "<company_registration_address>",
    "name": "<name>",
    "wallet_address": "<recommended to provide monetha wallet address>"
}'
```
### Fiat
After enabling Crypto payments user can enable fiat payments in merchant [cabinet](https://www.monetha.io/user/payments) payments section.

## Orders Management
To access orders login to [web app](https://www.monetha.io/user/orders)
## Exchange to Fiat. Conversion and Withdrawal
For automatic crypto exchange to fiat, setup exchange settings in [web app](https://www.monetha.io/user/exchange)
## ERC20 exchange to ETH
To exchange ERC20 tokens to Ether - setup token exchange [settings](https://www.monetha.io/user/token-exchange)

## Loyalty program
