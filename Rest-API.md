
[[_TOC_]]

The Monetha API allows developers to integrate our digital identity, wallet and payment gateway features into their products. 
For accessing the API, a valid JWT token must be passed in all queries in the 'Authorization' header. 

To get JWT token - please see [Authorization](/monetha/platform/wiki/Authorization) section.

## Mobile API
[Mobile API (v1.0.0)](https://api.monetha.io/mth/v1/docs) covers digital identity, cryptocurrency wallet and peer-to-peer deal making with a built-in payment solution.

- https://api.monetha.io/mth/v1
- https://api.staging.monetha.io/mth/v1

### Status

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/status](https://api.monetha.io/mth/v1/docs#operation/GetStatuses) | Mobile API Status |

### Deals

#### Public deals

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/deals](https://api.monetha.io/mth/v1/docs#operation/GetOpenDeals) | Get open deals |
| GET |  [/deals/{deal_id}/public](https://api.monetha.io/mth/v1/docs#operation/GetOpenDeal) | Get open deal |

#### Management

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/deals](https://api.monetha.io/mth/v1/docs#operation/CreateDeal) | Create deal |
| POST |  [/deals/{deal_id}/images](https://api.monetha.io/mth/v1/docs#operation/UploadDealImage) | Upload deal image |
| GET |  [/deals/{deal_id}](https://api.monetha.io/mth/v1/docs#operation/GetDealByID) | Get deal |
| PUT |  [/deals/{deal_id}](https://api.monetha.io/mth/v1/docs#operation/UpdateDeal) | Update deal |

#### Interaction

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/deals/{deal_id}/participate](https://api.monetha.io/mth/v1/docs#operation/ParticipateToDeal) | Participate to deal |
| POST |  [/deals/{deal_id}/cancel](https://api.monetha.io/mth/v1/docs#operation/CancelDeal) | Cancel deal |
| POST |  [/deals/{deal_id}/trash](https://api.monetha.io/mth/v1/docs#operation/TrashDeal) | Trash deal |
| POST |  [/deals/{deal_id}/accept}](https://api.monetha.io/mth/v1/docs#operation/AcceptDeal) | Accept deal |
| POST |  [/deals/{deal_id}/send-to-buyer](https://api.monetha.io/mth/v1/docs#operation/SendDealToBuyer) | Send deal to buyer |
| POST |  [/deals/{deal_id}/payment-method](https://api.monetha.io/mth/v1/docs#operation/PaymentMethod) | Set deal payment method |
| POST |  [/deals/{deal_id}/prepare_payment](https://api.monetha.io/mth/v1/docs#operation/PrepareDealPaymentOrder) | Prepare deal payment order |
| POST |  [/deals/{deal_id}/confirm-payment](https://api.monetha.io/mth/v1/docs#operation/ConfirmPayment) | Confirm Payment |

#### Finalize

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/deals/{deal_id}/create-signature](https://api.monetha.io/mth/v1/docs#operation/CreateSignature) | Create deal signature |
| POST |  [/deals/{deal_id}/sign](https://api.monetha.io/mth/v1/docs#operation/Sign) | Sign deal |
| POST |  [/merchant/{merchant_id}/deals/finalized](https://api.monetha.io/mth/v1/docs#operation/CreateFinalizedDeal) | Create finalized deal |
| POST |  [/deals/{deal_id}/rate](https://api.monetha.io/mth/v1/docs#operation/Rate) | Rate deal |

#### Claim management

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/deals/{deal_id}/claim](https://api.monetha.io/mth/v1/docs#operation/CreateClaim) | Create deal claim |
| GET |  [/deals/{deal_id}/claims](https://api.monetha.io/mth/v1/docs#operation/GetDealClaims) | Get deal claims |

### Users

#### Auth

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/users/verify](https://api.monetha.io/mth/v1/docs#operation/UserVerify) | Verify user phone number |
| POST |  [/users/signup](https://api.monetha.io/mth/v1/docs#operation/UserSignup) | Sign up |
| POST |  [/users/signin](https://api.monetha.io/mth/v1/docs#operation/UserSignin) | Sign in |
| POST |  [/users](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users%2Fpost) | Create a user |
| POST |  [/users/email/resend_verification/](https://api.monetha.io/mth/v1/docs#operation/ResendEmailVerification) | Resend email verification |
| POST |  [/users/email/verify/{user_id}/](https://api.monetha.io/mth/v1/docs#operation/VerifyEmailAddress) | Verify users email address |
| POST |  [/users/auth](https://api.monetha.io/mth/v1/docs#operation/ExtendAuthorization) | Extend authorization |
| POST |  [/users/logout](https://api.monetha.io/mth/v1/docs#operation/Logout) | Logout |

#### Deals

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/users/deals](https://api.monetha.io/mth/v1/docs#operation/GetDeals) | Get user's deals |
| GET |  [/users/deals/count](https://api.monetha.io/mth/v1/docs#operation/GetDealsCount) | Get total deals count |

#### Own profile

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/users/profile](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile%2Fget) | Retrieve user's profile |
| PUT |  [/users/profile](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile%2Fput) | Update user profile |
| PUT |  [/users/profile/device](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile~1device%2Fput) | Update users device |
| PUT |  [/users/profile/image](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile~1image%2Fput) | Update profile image |
| POST |  [/users/profile/share](https://api.monetha.io/mth/v1/docs#operation/GenerateUserProfileURL) | Create shareable URL |
| POST |  [/users/payments/enable](https://api.monetha.io/mth/v1/docs#operation/EnableEscrowPayments) | Enable merchant payments |
| GET |  [/users/has_merchant](https://api.monetha.io/mth/v1/docs#operation/UserHasMerchant) | User has merchant |
    
#### Public profile

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/profiles/{user_hash}](https://api.monetha.io/mth/v1/docs#tag/Profiles%2Fpaths%2F~1profiles~1%7Buser_hash%7D%2Fget) | Get profile |
| GET |  [/users/{user_id}](https://api.monetha.io/mth/v1/docs#operation/GetUserByUUID) | Get user by UUID |
| GET |  [/users/email/{email}/](https://api.monetha.io/mth/v1/docs#operation/GetUserByEmail) | Get user by email |
| GET |  [/users/phone/{country_code}/{phone_number}](https://api.monetha.io/mth/v1/docs#operation/GetUserByPhone) | Get user by phone |
| GET |  [/users/{user_id}/reputation_history](https://api.monetha.io/mth/v1/docs#operation/GetReputationHistoryByUUID) | Get reputation history by UUID |
| GET |  [/profiles/{user_hash}/reputation_history](https://api.monetha.io/mth/v1/docs#operation/GetReputationHistory) | Get reputation history |
| GET |  [/users/{user_id}/reviews](https://api.monetha.io/mth/v1/docs#operation/GetUserReviewsByUUID) | Get reviews by UUID |
| GET |  [/users/{user_id}/reviews/count](https://api.monetha.io/mth/v1/docs#operation/GetUserReviewCount) | Get reviews count by UUID |
| GET |  [/profiles/{user_hash}/reviews](https://api.monetha.io/mth/v1/docs#operation/GetProfileReviews) | Get reviews |
| GET |  [/profiles/{user_hash}/reviews/count](https://api.monetha.io/mth/v1/docs#operation/GetProfileReviewCount) | Get reviews count |

#### Wallet

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/users/wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fpost) | Create wallet |
| GET |  [/users/wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fget) | Retrieves user's wallet |
| GET |  [/users/wallet/privatekey](https://api.monetha.io/mth/v1/docs#operation/GetUserWalletPrivateKey) | Retrieves wallet's private key |
| POST |  [/users/wallet/backup](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet~1backup%2Fpost) | Backup wallet |
| PUT |  [/users/wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fput) | Recover wallet |
| DELETE |  [/users/wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fdelete) | Delete wallet |

## Payments API

- https://api.monetha.io/mth-gateway/v1
- https://api.staging.monetha.io/mth-gateway/v1

[MTH Gateway API (v1.0.0)](https://api.monetha.io/mth-gateway/v1/docs) is for creating and managing eCommerce orders, processing payments, exchange crypto to fiat.

### Status

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/status](https://api.monetha.io/mth-gateway/v1/docs#operation/GetStatuses) | Payments API Status |

### Merchants

#### Common

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/merchants](https://api.monetha.io/mth-gateway/v1/docs#operation/AddMerchant) | Adds new merchant  |
| GET |  [/merchants](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchants) | Get merchants  |
| GET |  [/merchants/count](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantsCount) | Get merchants count  |
| GET |  [/merchants/{id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchant) | Gets merchant by ID |
| PUT |  [/merchants/{id}](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateMerchant) | Updates merchant   |
| POST |  [/merchants/{id}/api_key/generate](https://api.monetha.io/mth-gateway/v1/docs#operation/GenerateMerchantApiKey) | Generates and saves to DB merchant's mth api key  |
| GET |  [/merchants/{id}/api_key](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantApiKey) | Gets merchant's mth api key  |
| DELETE |  [/merchants/{id}/api_key](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteMerchantApiKey) | Deletes merchant's mth api key  |
| POST |  [/merchants/offer_auth](https://api.monetha.io/mth-gateway/v1/docs#operation/PrepareMerchantOfferWithAuth) | Prepares merchant offer by requiring Authorization header |
| GET |  [/merchants/{id}/secret](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantSecret) | Gets merchant's secret  |
| POST |  [/merchants/{merchant_id}/payments/enable ](https://api.monetha.io/mth-gateway/v1/docs#operation/EnableEscrowPayments) | Enables escrow payments  |
| POST |  [/merchants/{merchant_id}/fiat_payments/enable](https://api.monetha.io/mth-gateway/v1/docs#operation/EnableMerchantFiatPayments) | Enables fiat payments  |
| GET |  [/merchants/{merchant_id}/fiat_payments/keys](https://api.monetha.io/mth-gateway/v1/docs#operation/GetFiatPaymentsKeys) | Gets fiat payments api username for merchant  |
| PUT |  [/merchants/{merchant_id}/fiat_payments/keys](https://api.monetha.io/mth-gateway/v1/docs#operation/SetFiatPaymentsKeys) | Sets fiat payments api crediantials for merchant  |
| DELETE |  [/merchants/{merchant_id}/fiat_payments/keys ](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteFiatPaymentsKeys) | Deletes fiat payments api crediantials for merchant  |
| GET |  [/merchants/{id}/vat](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantVat) | Gets merchant's VAT used retail  |
| PUT |  [/merchants/{id}/vat](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateMerchantVat) | Updates merchant's VAT  |
| GET |  [/merchants/{merchant_id}/tokens](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantTokens) | Gets merchant's supported tokens  |
| PUT |  [/merchants/{merchant_id}/tokens](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateMerchantTokens) | Updates merchant's supported tokens  |
| GET |  [/merchants/{id}/fiat_currencies](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantFiatCurrencies) | Gets merchant's supported FIAT currencies in retail  |
| PUT |  [/merchants/{id}/fiat_currencies](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateMerchantFiatCurrencies) | Updates merchant's supported FIAT currencies in retail  |

#### Retail

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/merchants/me/cashiers](https://api.monetha.io/mth-gateway/v1/docs#operation/CreateCashier) | Creates cashier for merchant |
| GET |  [/merchants/me/cashiers](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantsCashiers) | Gets merchant's cashiers  |
| GET |  [/cashiers/me](https://api.monetha.io/mth-gateway/v1/docs#operation/GetCashier) | Get cashier  |
| POST |  [/cashiers/signin](https://api.monetha.io/mth-gateway/v1/docs#operation/CashierSignin) | Signs in cashier  |
| POST |  [/cashiers/auth](https://api.monetha.io/mth-gateway/v1/docs#operation/ExtendCashierAuthorization) | Authenticate and prolong  |
| GET |  [/cashiers/{id}/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/GetCashierOrders) | Gets cashier's orders using limit and offset  |
| POST |  [/merchants/me/cashiers/{cashier_id}/reset](https://api.monetha.io/mth-gateway/v1/docs#operation/ResetCashierPassword) | Resets cashier password  |
| DELETE |  [/merchants/me/cashiers/{cashier_id}](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteCashier) | Deletes cashier by ID  |

#### Orders

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/GetOrders) | Gets orders using limit and offset  |
| PUT |  [/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateOrder) | Updates an existing order  |
| POST |  [/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/AddOrder) | Creates (adds) a new order  |
| GET |  [/merchants/{id}/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantOrders) | Gets merchant's orders using limit and offset  |
| GET |  [/merchants/{id}/orders/{order_id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetMerchantOrder) | Gets merchant's order  |
| GET |  [/orders/{hash}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetOrderByHash) | Returns the order for given hash  |
| PATCH |  [/orders/{hash}](https://api.monetha.io/mth-gateway/v1/docs#operation/PatchOrder) | Updates an existing order's discount and currency  |
| PUT |  [/orders/{hash}/currency](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateOrdersCurrency) | Updates an existing order's fiat or crypto currency  |
| GET |  [/orders/{hash}/qr](https://api.monetha.io/mth-gateway/v1/docs#operation/GetPaymentQr) | Get payment order QR code  |
| GET |  [/orders/{hash}/status](https://api.monetha.io/mth-gateway/v1/docs#operation/GetOrderStatus) | Get order status (number) of an order  |
| PUT |  [/orders/{hash}/token](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateOrdersToken) | Updates an existing order's crypto currency  |
| POST |  [/orders/{id}/cancel](https://api.monetha.io/mth-gateway/v1/docs#operation/CancelOrder) | Cancels the order  |
| POST |  [/orders/{id}/hooks/ping](https://api.monetha.io/mth-gateway/v1/docs#operation/PingOrderWebhook) | Triggers a ping event using order webhook  |
| POST |  [/orders/{id}/hooks/trigger](https://api.monetha.io/mth-gateway/v1/docs#operation/TriggerOrderWebhook) | Triggers relevant order event using order webhook  |
| GET |  [/orders/{id}/tx_data](https://api.monetha.io/mth-gateway/v1/docs#operation/GetOrderTransactionData) | Get direct payment transaction JWT for order  |
| POST |  [/orders/{id}/tx_data/submit](https://api.monetha.io/mth-gateway/v1/docs#operation/SubmitOrderTransactionData) | Submit direct payment transaction JWT for order along with tx signature  |

#### Clients

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/clients](https://api.monetha.io/mth-gateway/v1/docs#operation/CreateClient) | Create a client with provided information  |
| GET |  [/clients/{id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetClientByID) | Gets client by ID  |
| GET |  [/clients/{id}/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/GetClientOrders) | Gets client's orders using limit and offset  |
| GET |  [/clients/{id}/orders/{order_id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetClientOrder) | Gets client's order  |
| POST |  [/clients/{id}/wallets](https://api.monetha.io/mth-gateway/v1/docs#operation/CreateClientWallet) | Create a client's wallet with provided information  |
| GET |  [/clients/{wallet_address}/tx_data](https://api.monetha.io/mth-gateway/v1/docs#operation/GetWhitelistingCostTransactionData) | Gets raw tx data (JWT) for covering whitelisting cost  |
| POST |  [/clients/{wallet_address}/tx_data/submit](https://api.monetha.io/mth-gateway/v1/docs#operation/SubmitWhitelistingCostTransactionData) | Submits full tx data (JWT) for covering whitelisting cost  |

#### Deals

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/deals](https://api.monetha.io/mth-gateway/v1/docs#operation/GetDeals) | Gets deals  |
| PUT |  [/deals](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateDeal) | Updates deal  |
| POST |  [/deals](https://api.monetha.io/mth-gateway/v1/docs#operation/AddDeal) | Adds deal  |
| GET |  [/deals/{id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetDeal) | Gets deal by ID  |
| DELETE |  [/deals/{id}](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteDeal) | Deletes deal  |
| GET |  [/deals/execute](https://api.monetha.io/mth-gateway/v1/docs#operation/CreateOrderFromTokenQuery) | Creates order from JWT data in query param  |
| POST |  [/deals/execute](https://api.monetha.io/mth-gateway/v1/docs#operation/CreateOrderFromToken) | Creates order from JWT data  |

#### Exchange

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/rates/ticker](https://api.monetha.io/mth-gateway/v1/docs#tag/CurrencyConversion) | Get all currencies rates   |
| PUT |  [/exchange/{merchant_id}/keys](https://api.monetha.io/mth-gateway/v1/docs#operation/SetKrakenAPIKeys) | Set Kraken API keys  |
| GET |  [/exchange/{merchant_id}/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/GetExchangeOrders) | Get all exchange orders  |
| GET |  [/exchange/{merchant_id}/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/GetExchangeSettings) | Get exchange settings to fiat  |
| PUT |  [/exchange/{merchant_id}/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateExchangeSettings) | Create or update exchange settings to fiat  |
| DELETE |  [/exchange/{merchant_id}/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteExchangeSettings) | Delete exchange settings to fiat  |

#### Withdrawal

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/exchange/{merchant_id}/withdrawals](https://api.monetha.io/mth-gateway/v1/docs#operation/GetWithdrawalOrders) | Get all withdrawal orders  |
| GET |  [/exchange/{merchant_id}/withdrawal/settings ](https://api.monetha.io/mth-gateway/v1/docs#operation/GetWithdrawalSettings) | Get withdrawal settings for fiat  |
| PUT |  [/exchange/{merchant_id}/withdrawal/settings ](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateWithdrawalSettings) | Create or update withdrawal settings for fiat  |
| DELETE |  [/exchange/{merchant_id}/withdrawal/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteWithdrawalSettings) | Delete withdrawal settings for fiat  |

#### Payments

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| POST |  [/orders/{id}/charge](https://api.monetha.io/mth-gateway/v1/docs#operation/CreateCharge) | Creates new charge for an order  |
| GET |  [/payments/fiat/charges/{charge_id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetCharge) | Gets a charge for fiat payment  |
| POST |  [/payments/fiat/charges/{charge_id}/auth](https://api.monetha.io/mth-gateway/v1/docs#operation/AuthorizeCharge) | Authorizes a charge for fiat payment using payment fields token  |
| POST |  [/payments/fiat/charges/{charge_id}/capture](https://api.monetha.io/mth-gateway/v1/docs#operation/CaptureCharge) | Captures an authorized charge for fiat payment  |
| POST |  [/payments/fiat/charges/{charge_id}/return](https://api.monetha.io/mth-gateway/v1/docs#operation/ReturnCharge) | Returns fiat payment by reverting an authorized but non-captured charge  |
| GET |  [/payments/fiat/returns/{return_id}](https://api.monetha.io/mth-gateway/v1/docs#operation/GetChargeReturn) | Gets a charge return for fiat payment  |
| POST |  [/bluesnap/webhook/{merchant_id}](https://api.monetha.io/mth-gateway/v1/docs#operation/ReceiveBlueSnapNotification) | Receives BlueSnap notifications for specific merchant  |

#### TokenExchange

| Method | Endpoint | Description |
|------- | -------- | ----------- |
| GET |  [/tokens](https://api.monetha.io/mth-gateway/v1/docs#operation/GetTokensList) | Get all supported tokens   |
| GET |  [/token_exchange/{merchant_id}/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/GetTokenExchangeSettings) | Get token exchange settings  |
| PUT |  [/token_exchange/{merchant_id}/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/UpdateTokenExchangeSettings) | Create or update token exchange settings  |
| DELETE |  [/token_exchange/{merchant_id}/settings](https://api.monetha.io/mth-gateway/v1/docs#operation/DeleteTokenExchangeSettings) | Delete token exchange settings  |
| GET |  [/token_exchange/{merchant_id}/deposit_address ](https://api.monetha.io/mth-gateway/v1/docs#operation/GetBinanceDepositAddress) | Get Binance Deposit Address |
| PUT |  [/token_exchange/{merchant_id}/keys](https://api.monetha.io/mth-gateway/v1/docs#operation/SetBinanceAPIKeys) | Set Binance API keys  |
| GET |  [/token_exchange/{merchant_id}/orders](https://api.monetha.io/mth-gateway/v1/docs#operation/GetTokenExchangeOrders) | Get all token exchange orders  |
