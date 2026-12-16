# Migrating from DePay to BoltUtil for WooCommerce

[DePay announced](https://depay.com/docs/payments/integrate/link) that its services will end on **December 31, 2026**. Schedule your switch early enough to reconcile outstanding orders. This guide covers new USDT and USDC orders on USD stores. BoltUtil does not import DePay credentials, invoices or payment history.

## 1. Check your store before switching

- Confirm [plugin requirements](../README.md#install-the-plugin), USD pricing and the [supported token and network combinations](../README.md#supported-tokens-and-networks). Changing the currency setting alone will not convert your catalog prices.
- Check each receiving wallet against the token and network. USDT on TRON is supported. USDC on TRON is not. Check the exact asset variant on Base and BNB Smart Chain.
- Back up your store and record pending DePay order IDs, amounts, networks and transaction references privately. Keep the previous integration available for reconciliation while it still operates.

## 2. Prepare the new gateway

[Install the plugin](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) and follow the [configuration steps](../README.md#configure-in-five-steps). Create separate BoltUtil credentials and configure the store-specific webhook. Never paste a wallet seed phrase or a DePay secret into the plugin.

Review the [simulated checkout](../README.md#see-the-checkout). Check the payment options on desktop and mobile. The screenshots do not initiate a payment. A live checkout uses real funds.

## 3. Switch new orders and reconcile old ones

1. Stop offering DePay for new orders without deleting old records. Enable BoltUtil for new orders and keep an alternative checkout method available.
2. For the first new order, match the WooCommerce order, exact payable amount, token and network. Wait for the plugin to verify the signed webhook and payment status. A browser redirect alone is insufficient.
3. Confirm that fulfillment ran once. If the status is unclear, pause fulfillment and investigate before requesting another payment.
4. Reconcile pending DePay payments separately before the shutdown. Never mark a new BoltUtil order paid using an old transfer. If a buyer already paid, resolve that payment before issuing another invoice.

If the switch fails, disable BoltUtil for new checkouts and offer a working alternative. Keep existing orders and callback handling intact until all payments have been accounted for.
