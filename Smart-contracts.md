## Trust Reputation Smart Contracts

## Payment Contracts
* **GenericERC20.sol** - Handles payments of erc20 tokens.
* **MerchantDealsHistory.sol** - Contract stores hash of Deals conditions together with parties reputation for each deal. This history enables to see evolution of trust rating for both parties.
* **MerchantWallet.sol** - Serves as a public Merchant profile with merchant profile info, payment settings and latest reputation value. Also MerchantWallet accepts payments for orders.
* **MonethaGateway.sol** - MonethaGateway forward funds from order payment to merchant's wallet and collects Monetha fee.
* **MonethaSupportedTokens.sol** - MonethaSupportedTokens stores all erc20 token supported by Monetha.
* **PaymentProcessor.sol** - Each Merchant has one PaymentProcessor that ensure payment and order processing with Trust and Reputation.
* **PrivatePaymentProcessor.sol** - Each Merchant has one PrivatePaymentProcessor that ensure cheep payment and order processing with Trust and Reputation.

You can find more information about decentralized payment layer in [payment-contracts](/monetha/payment-contracts) repository.

## Loyalty Contracts


You can find more information about decentralized loyalty solution in [loyalty-contracts](/monetha/loyalty-contracts) repository.