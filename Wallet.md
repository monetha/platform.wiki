## Create
Create a Monetha Ethereum wallet using:
* the [web app](https://www.monetha.io/user/login) or 
* the [mobile app](https://www.monetha.io/get). 
*the Rest API:
```
curl -X POST \
  https://api.monetha.io/mth/v1/users/wallet \
  -H 'Authorization: <TOKEN>' \
  -H 'Content-Type: application/json' \
  -H 'mth-passphrase: <base64encodePASSWORD>'
```

We create a wallet automatically for users during the sign-up process.

## BackUp

After wallet creation the user can back it up using:
* the [web app](https://www.monetha.io/user/wallet)
* the [mobile app](https://www.monetha.io/get).
* the Rest API:
```
curl -X POST \
  https://api.monetha.io/mth/v1/users/wallet/backup \
  -H 'Authorization: <TOKEN>' \
  -H 'Content-Type: application/json' \
  -H 'mth-passphrase: <base64encodePASSWORD>'
```

