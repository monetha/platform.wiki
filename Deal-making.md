## Public deals

Normally, when creating a deal, you have to specify the other party. Public deals have no such requirement. It means that anyone willing can join in and trade with you. You can share a public deal with others directly (such as by email or text message), on social media, or use the provided link and post it anywhere you like.
If you have found a public deal on the web, you can press "I'm interested" – then you will enter into the deal and become a party to it. You will still be able to negotiate the details or cancel the deal before signing it. 

You can find all public deals in Monetha deals [listing](https://www.monetha.io/deals).

Use Monetha [app](https://www.monetha.io/get) or [web](https://www.monetha.io/user/deals) to create public deal.

Or via Rest API:

```
curl -X POST \
  https://api.monetha.io/mth/v1/deals \
  -H 'Authorization: <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
  "deal_type": "goods",
  "seller_id": "<YOUR_ID>",
  "total": 1.12,
  "currency": "EUR",
  "title": "<TITLE>",
  "description": "<DESCRIPTION>" ,
  "condition": "used",
  "is_defected": false
}'
```

## Private deals

Creating a private deal flow is similar to public deal creation. Only in the last step it is require to provide recipient phone number. 

Rest API request:

```
curl -X POST \
  https://api.monetha.io/mth/v1/deals \
  -H 'Authorization: <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
  "deal_type": "goods",
  "buyer_id": "<BUYER_ID>",
  "seller_id": "<YOUR_ID>",
  "total": 1.12,
  "currency": "EUR",
  "title": "<TITLE>",
  "description": "<DESCRIPTION>" ,
  "condition": "used",
  "is_defected": false
}'
```

## Enabling in-app direct payments

Enable direct payments in [app](https://www.monetha.io/get) deal settings section. 