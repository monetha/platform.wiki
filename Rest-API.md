Monetha API allows developers to integrate our digital identity, wallet and payment gateway features into your product. 
For accessing the API a valid JWT token must be passed in all the queries in the 'Authorization' header. 

For more details see [Authorization](/monetha/platform/wiki/Authorization) section.

- https://api.monetha.io/mth/v1/
- https://api.staging.monetha.io/mth/v1/

- https://api.monetha.io/mth-gateway/v1/
- https://api.staging.monetha.io/mth-gateway/v1/

## Mobile API
[Mobile API (v1.0.0)](https://api.monetha.io/mth/v1/docs) covers digital identity, wallet and pear to pear deal making with built in payment solution.

### Deals

- Public
    - [Get open deals](https://api.monetha.io/mth/v1/docs#operation/GetOpenDeals)
    - [Get open deal](https://api.monetha.io/mth/v1/docs#operation/GetOpenDeal)    

- Create / edit
    - [Create deal](https://api.monetha.io/mth/v1/docs#operation/CreateDeal)
    - [Upload deal image](https://api.monetha.io/mth/v1/docs#operation/UploadDealImage), [Delete deal image](https://api.monetha.io/mth/v1/docs#operation/DeleteDealImage)
    - [Get deal](https://api.monetha.io/mth/v1/docs#operation/GetDealByID), [Get deal images](https://api.monetha.io/mth/v1/docs#operation/GetDealImages), [Get deal state](https://api.monetha.io/mth/v1/docs#operation/CheckState)
    - [Update deal](https://api.monetha.io/mth/v1/docs#operation/UpdateDeal), [Patch deal](https://api.monetha.io/mth/v1/docs#operation/PatchDeal)

- Interaction
    - [Participate to deal](https://api.monetha.io/mth/v1/docs#operation/ParticipateToDeal)
    - [Cancel deal](https://api.monetha.io/mth/v1/docs#operation/CancelDeal), [Trash deal](https://api.monetha.io/mth/v1/docs#operation/TrashDeal)
    - [Accept deal](https://api.monetha.io/mth/v1/docs#operation/AcceptDeal)
    - [Send deal to buyer](https://api.monetha.io/mth/v1/docs#operation/SendDealToBuyer)
    - [Set deal payment method](https://api.monetha.io/mth/v1/docs#operation/PaymentMethod)
    - [Prepare deal payment order](https://api.monetha.io/mth/v1/docs#operation/PrepareDealPaymentOrder)
    - [Confirm Payment](https://api.monetha.io/mth/v1/docs#operation/ConfirmPayment)

- Finalize
    - [Create deal signature](https://api.monetha.io/mth/v1/docs#operation/CreateSignature)
    - [Sign deal](https://api.monetha.io/mth/v1/docs#operation/Sign)
    - [Create finalized deal](https://api.monetha.io/mth/v1/docs#operation/CreateFinalizedDeal)
    - [Rate deal](https://api.monetha.io/mth/v1/docs#operation/Rate)

- Claim
    - [Create deal claim](https://api.monetha.io/mth/v1/docs#operation/CreateClaim)
    - [Get deal claims](https://api.monetha.io/mth/v1/docs#operation/GetDealClaims)

### Users

- Auth
    - [Verify user phone number](https://api.monetha.io/mth/v1/docs#operation/UserVerify)
    - [Sign up](https://api.monetha.io/mth/v1/docs#operation/UserSignup)
    - [Sign in with validated phone number](https://api.monetha.io/mth/v1/docs#operation/UserSignin)
    - [Create a user](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users%2Fpost)
    - [Resend email verification](https://api.monetha.io/mth/v1/docs#operation/ResendEmailVerification), [Verify users email address](https://api.monetha.io/mth/v1/docs#operation/VerifyEmailAddress)
    - [Extend authorization](https://api.monetha.io/mth/v1/docs#operation/ExtendAuthorization)
    - [Logout](https://api.monetha.io/mth/v1/docs#operation/Logout)

- Deals
    - [Get user's deals](https://api.monetha.io/mth/v1/docs#operation/GetDeals)
    - [Get total deals count](https://api.monetha.io/mth/v1/docs#operation/GetDealsCount)

- Own profile
    - [Update user profile](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile%2Fput)
    - [Update users device](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile~1device%2Fput)
    - [Update profile image](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile~1image%2Fput)
    - [Create shareable URL](https://api.monetha.io/mth/v1/docs#operation/GenerateUserProfileURL)
    - [Enable merchant payments](https://api.monetha.io/mth/v1/docs#operation/EnableEscrowPayments), [User has merchant](https://api.monetha.io/mth/v1/docs#operation/UserHasMerchant)
    
- Public profile
    - [Get profile](https://api.monetha.io/mth/v1/docs#tag/Profiles%2Fpaths%2F~1profiles~1%7Buser_hash%7D%2Fget), [Get user](https://api.monetha.io/mth/v1/docs#operation/GetUserByUUID)
    - [Get user by email](https://api.monetha.io/mth/v1/docs#operation/GetUserByEmail), [Get user by phone](https://api.monetha.io/mth/v1/docs#operation/GetUserByPhone), [Retrieve user's profile](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1profile%2Fget)
    - [Get reputation history by UUID](https://api.monetha.io/mth/v1/docs#operation/GetReputationHistoryByUUID), [Get reputation history](https://api.monetha.io/mth/v1/docs#operation/GetReputationHistory)
    - [Get reviews by UUID](https://api.monetha.io/mth/v1/docs#operation/GetUserReviewsByUUID), [Get reviews count by UUID](https://api.monetha.io/mth/v1/docs#operation/GetUserReviewCount)
    - [Get reviews](https://api.monetha.io/mth/v1/docs#operation/GetProfileReviews), [Get reviews count](https://api.monetha.io/mth/v1/docs#operation/GetProfileReviewCount)

- Wallet
    - [Create wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fpost)
    - [Retrieves user's wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fget)
    - [Retrieves wallet's private key](https://api.monetha.io/mth/v1/docs#operation/GetUserWalletPrivateKey)
    - [Backup wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet~1backup%2Fpost)
    - [Recover wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fput)
    - [Delete wallet](https://api.monetha.io/mth/v1/docs#tag/Users%2Fpaths%2F~1users~1wallet%2Fdelete)

## Payments API
[MTH Gateway API (v1.0.0)](https://api.monetha.io/mth-gateway/v1/docs) is for creating and managing eCommerce orders, processing payments, exchange crypto to fiat.
