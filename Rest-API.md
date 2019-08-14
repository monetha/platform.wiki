Monetha API allows developers to integrate our digital identity, wallet and payment gateway features into your product. 
For accessing the API a valid JWT token must be passed in all the queries in the 'Authorization' header. 

For more details see [Authorization](/monetha/platform/wiki/Authorization) section.

- https://api.monetha.io/mth/v1
- https://api.staging.monetha.io/mth/v1

- https://api.monetha.io/mth-gateway/v1
- https://api.staging.monetha.io/mth-gateway/v1

## Mobile API
[Mobile API (v1.0.0)](https://api.monetha.io/mth/v1/docs) covers digital identity, wallet and pear to pear deal making with built in payment solution.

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
[MTH Gateway API (v1.0.0)](https://api.monetha.io/mth-gateway/v1/docs) is for creating and managing eCommerce orders, processing payments, exchange crypto to fiat.
