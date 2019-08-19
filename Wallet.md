## Create
Create Monetha Ethereum wallet from [web](https://www.monetha.io/user/login) or mobile [app](https://www.monetha.io/get). We are creating Ethereum wallet automatically after user sign-up.

Or via Rest API:

```
curl -X POST \
  https://api.monetha.io/mth/v1/users/wallet \
  -H 'Authorization: <TOKEN>' \
  -H 'Content-Type: application/json' \
  -H 'mth-passphrase: <base64encodePASSWORD>'
```

## BackUp

After wallet creation user can back-up it. From [web](https://www.monetha.io/user/wallet), [mobile](https://www.monetha.io/get) app.

Or via Rest API:

```
curl -X POST \
  https://api.monetha.io/mth/v1/users/wallet/backup \
  -H 'Authorization: <TOKEN>' \
  -H 'Content-Type: application/json' \
  -H 'mth-passphrase: <base64encodePASSWORD>'
```

## Enabling in-app direct payments


