=== BoltUtil USDT & USDC Payments for WooCommerce ===
Contributors: boltutildev
Tags: crypto payment gateway, USDT, USDC, stablecoin, TRC20
Requires at least: 7.0
Tested up to: 7.1
Requires PHP: 7.4
Requires Plugins: woocommerce
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Accept USDT and USDC in WooCommerce. Non-custodial crypto payment gateway; six networks, direct wallet payments and automatic order updates.

== Description ==

Accept cryptocurrency payments in WooCommerce without handing over control of your funds. **BoltUtil is a non-custodial USDT (Tether) and USDC (USD Coin) payment gateway for WooCommerce.** Receive stablecoins directly in your own wallet, offer a dedicated hosted checkout, and automatically update WooCommerce orders after verified blockchain payments.

**Why merchants choose BoltUtil**

* **Direct-to-wallet payments:** Customers pay your configured receiving wallet. BoltUtil does not hold your funds or require your wallet private key or recovery phrase.
* **USDT and USDC on six blockchains:** Accept TRON (TRC20), Ethereum (ERC20), BNB Smart Chain (BEP20), Polygon PoS, Solana and Base, with eleven supported token/network combinations. Select individual routes in your WooCommerce settings.
* **Two payment methods, one checkout:** Connect a supported wallet to fill in the exact recipient and payment amount, or pay by QR code and manual transfer. The customer still reviews and authorizes the transaction.
* **Automatic order confirmation:** Signed webhooks and independent payment-status verification update the WooCommerce order only after a confirmed blockchain payment. Built-in payment records, manual recheck and scheduled reconciliation help merchants investigate exceptions.
* **Compatible WooCommerce checkout:** Supports Classic Checkout, Checkout Blocks, the order payment page and High-Performance Order Storage (HPOS).
* **Flexible costs:** The plugin is free and open source. BoltUtil includes a daily free order allowance and currently charges no platform fee for manual transfers. Connected-wallet service fees and blockchain costs may apply; check the current pricing before enabling payments.

**How crypto checkout works**

1. The customer chooses a USDT or USDC payment route you have enabled in your store.
2. BoltUtil creates a hosted checkout with the exact amount, network and receiving wallet. The customer connects a supported wallet or pays by manual transfer.
3. BoltUtil monitors the blockchain, verifies the transfer and sends a signed payment notification. WooCommerce verifies the status and records the payment. If confirmation is pending, the customer should wait rather than pay again.

**Get started with stablecoin payments**

1. Create a BoltUtil merchant account and configure an active receiving wallet for each network you want to accept.
2. Install this free WooCommerce plugin, enter your LIVE API key and webhook secret, and enable the desired USDT and USDC routes.
3. Configure the webhook URL shown in the plugin, save the settings, then complete a small end-to-end test before accepting customer payments.

The integration requires a WooCommerce store priced in USD. Check the supported WordPress, PHP and WooCommerce versions before installation. You do not need to deploy a smart contract or run a blockchain node for the integration.

[Step-by-step WooCommerce setup guide](https://boltutil.com/woocommerce) | [Plans and fees](https://boltutil.com/pricing) | [Explore the demo store](https://shop-test.boltutil.com/)

The screenshots use simulated orders. The demo store sells sample products; submitting a payment there transfers real funds. Use the interactive preview to explore checkout without sending money.

**Supported tokens and networks**

USDT supports TRON (TRC20), Ethereum (ERC20), BNB Smart Chain (BEP20), Polygon PoS, Solana and Base. Base uses Bridged USDT.

USDC is available on Ethereum, Polygon PoS, Solana and Base as native USDC, and on BNB Smart Chain as Binance-Peg USDC. BoltUtil does not offer USDC on TRON.

Each route must be active in BoltUtil, have a receiving wallet and be enabled in the plugin. Existing enabled token/network combinations are preserved when upgrading; new installations default to USDT only.

**Order amounts and fees**

The USD order total is the starting amount. BoltUtil may assign a precise amount to help match the transfer to the correct order. Customers should send the amount shown on the hosted checkout, including every decimal digit. The plugin does not provide a live exchange rate or rate lock.

BoltUtil charges no platform fee for manual transfers. Connected-wallet payments may carry a platform fee. Network or withdrawal fees may also apply. Check the amount the receiving wallet will get before confirming.

**External service and data sharing**

BoltUtil is an external service required for this plugin. Merchants must register a BoltUtil account, create a LIVE API key, configure receiving wallets and an active Webhook, and enter the key and Webhook secret in the gateway settings. A free order allowance is available each day; subscription plans have no daily order limit. Current allowances, plan benefits and fees are described at https://boltutil.com/pricing . The service, rather than plugin code, enforces account limits.

When a customer checks out, the plugin sends the order amount, USD currency, selected USDT or USDC token, selected network, a store-specific external order ID, the store's return URL, and a merchant reference to BoltUtil over HTTPS. It sends the merchant API key and a signed request; it does not send the customer's wallet private key. The plugin receives signed payment events and queries BoltUtil to verify status before completing a WooCommerce order. See https://boltutil.com/privacy and https://boltutil.com/terms for BoltUtil service policies. The merchant remains responsible for their store's own privacy notice and payment disclosures.

== Installation ==

1. Install and activate WooCommerce, then install this plugin.
2. Set the WooCommerce store currency to USD.
3. In BoltUtil, create a LIVE API key, enable a receiving wallet for each desired network, and create an active Webhook using the URL shown in WooCommerce > Settings > Payments > BoltUtil Payments.
4. Enter the LIVE API key and the matching Webhook secret in the gateway settings. Enable individual USDT and USDC routes backed by active receiving wallets, enable the gateway, and save.
5. Place an unpaid order to check the network choice, BoltUtil redirect, amount, address, and return link. Returning to the store does not mark the order paid.

== Frequently Asked Questions ==

= How do I accept USDT (TRC20) payments in WooCommerce? =

Configure an active TRON receiving wallet in your BoltUtil account, connect the plugin with a LIVE API key and matching webhook secret, then enable the USDT / TRON (TRC20) route in WooCommerce. Customers can choose that route and pay the exact USDT amount shown at checkout. USDC is not available on TRON. Network or exchange withdrawal costs are separate.

= Can I accept USDC on Ethereum, Polygon or Solana? =

Yes, when you have enabled the corresponding receiving wallet and route in both BoltUtil and the plugin. Native USDC is supported on Ethereum, Polygon PoS, Solana and Base. BNB Smart Chain uses Binance-Peg USDC. Customers must select the same asset and network as the checkout.

= Is this a free and non-custodial WooCommerce payment gateway? =

The WordPress plugin is free and open source; BoltUtil is a separate service and requires a merchant account. Funds go straight to your receiving wallet. A daily free order allowance is available, and manual transfers currently have no BoltUtil platform fee. Other fees and network costs may apply. Review https://boltutil.com/pricing for the current terms.

= Can I switch from another WooCommerce crypto payment gateway? =

Yes. Configure BoltUtil separately and check the token and network choices before offering it to customers. Keep your previous provider’s callbacks available for outstanding payments where possible. BoltUtil cannot reconcile invoices created by another provider. Do not ask customers to pay an existing invoice a second time.

= Why does a 10.00 USD order show 10.001 USDT in the screenshots? =

This simulated order uses 10.001 USDT to illustrate exact payment matching. The extra decimal is specific to the example. Never calculate it yourself or round the payable amount. For a manual transfer, scan or copy the address and enter the amount shown for that order.

= Can customers connect a wallet instead of entering the amount manually? =

BoltUtil Hosted Checkout offers connected-wallet payment on supported devices and networks. The receiving address and exact amount are filled in; the customer reviews and confirms in the wallet. Manual transfer remains available. Availability depends on the selected token, network, device and wallet, and is handled by the BoltUtil service rather than a wallet SDK bundled in this plugin.

= Does the plugin store my wallet private key? =

No. Receiving wallets are configured in BoltUtil. The plugin stores the merchant's API key and Webhook secret encrypted using the WordPress site's authentication salts. Keep the WordPress installation and its salts secure.

= Why do the credential fields show masked text after saving? =

The masked preview shows only the credential type and last four characters; the actual input value remains empty. Leaving the input blank during a later save keeps the existing credential.

= When is a WooCommerce order marked paid? =

Only after BoltUtil confirms payment and the plugin verifies the signed Webhook and payment status, or after a merchant-scoped status reconciliation. A browser redirect back to the store is not proof of payment.

= Can customers pay with USDC or on Base? =

Native USDC on Ethereum, Polygon PoS and Solana, and Binance-Peg USDC on BNB Smart Chain (BEP20), are available only when the service activates the route and the merchant enables USDC in plugin settings. Base supports native USDC and Bridged USDT when the backend, receiving wallet and plugin settings enable the route. Base uses L2 confirmation by default and confirms an order after the configured requirements are met. Strict mode waits for L1 finality. Timing depends on network and service conditions; no fixed confirmation time is guaranteed. Planned or inactive routes are never offered.

= Which languages are available? =

English is the fallback. The GitHub installation ZIP includes English source text and eleven bundled translations. The WordPress.org edition uses WordPress language packs; available translations depend on published packs and the selected WordPress locale. Merchant-written checkout labels are not translated automatically.

= What happens when a payment needs investigation? =

The WooCommerce order displays the BoltUtil payment ID, stablecoin, network, invoice amount, and payable amount. An administrator can use the Recheck BoltUtil payment order action. Payment exceptions should also be reviewed in the BoltUtil merchant dashboard.

= What happens if a payment expires or fails? =

When BoltUtil verifies an EXPIRED, FAILED, or CANCELLED payment, the plugin marks the unpaid WooCommerce order Failed and records the BoltUtil status in its order notes. A buyer must place a new WooCommerce order to make a new payment attempt. Any unexpected late transfer or amount discrepancy needs merchant review in BoltUtil; the plugin never marks an underpaid order paid automatically.

= Where can merchants get support? =

Use https://github.com/boltutil/boltutil-payments-for-woocommerce/issues for plugin setup questions. The plugin support forum is available at https://wordpress.org/support/plugin/boltutil-payments-for-woocommerce/ . For BoltUtil account, API, wallet, or payment issues, email support@boltutil.com. Do not include API keys, Webhook secrets, private keys, or recovery phrases in a support request.

== Screenshots ==

1. Configure BoltUtil in WooCommerce. Check the store currency, receiving wallets, webhook URL and gateway settings.
2. Choose a token and network for a 10.00 USD demo order. This example uses USDT on Ethereum (ERC20).
3. Pay with a supported wallet. Review the recipient and the exact amount of 10.001 USDT before approving.
4. Transfer manually by scanning or copying the receiving address. The demo QR code and address cannot receive funds.
5. Transfer detected. Wait for network confirmations without sending another payment.
6. Payment confirmed. The customer can return to the store while WooCommerce verifies the payment status.

== Changelog ==

= 1.0.0 =
* First stable release after real payment workflow testing.
* Group USDT and USDC networks separately with independent, accessible switches.
* Preserve existing enabled token/network combinations on upgrade and continue checking active receiving wallets.
* Keep existing checkout and verified payment completion behavior.

== Upgrade Notice ==

= 1.0.0 =

First stable release. The gateway settings now group USDT and USDC by network with accessible switches. Existing enabled routes and merchant credentials are preserved. The established payment and callback flow is unchanged.
