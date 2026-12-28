# WordPress.org and GitHub release checklist — v1.0.0

**Current publication status, checked December 28, 2026:** The first stable release is available in [GitHub Releases](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v1.0.0) and the [WordPress.org Plugin Directory](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/). See the root README for installation instructions.

## Current-release evidence

- [x] Stable tag and plugin version set to 1.0.0. Separate GitHub and WordPress.org distributions preserve the supported translation behavior.
- [x] PHP 7.4 / 8.3 isolated regression, JavaScript checkout fixtures and package checks passed.
- [x] The owner reported successful real-world use of the established payment workflow; the administration-only 1.0.0 changes were checked on a separate WooCommerce 11.1.0 installation and the demo store without another funds transfer.
- [x] Unified merchant network settings preserve existing enabled routes and credentials on upgrade.
- [x] Versioned GitHub installation package and WordPress.org SVN publication verified on December 28.
- [x] Current slug and publisher account match the WordPress.org listing.

The following checklist remains appropriate for each new merchant configuration. It is not a claim that every route or downstream fulfillment configuration was tested with real funds.

## Deployment-specific real-payment acceptance

For each enabled asset/network combination, use a **new WooCommerce order** and a small real payment. The merchant records evidence privately, not in this public repository. Do not post credentials, receiving addresses, or customer information in GitHub issues.

| Asset / network | New Woo order + Hosted Checkout | Exact address/amount verified before sending | Confirmed BoltUtil payment | Signed Webhook delivered | Woo order paid exactly once | Return page checked |
| --- | --- | --- | --- | --- | --- | --- |
| USDT / TRON (TRC20) | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDT / Ethereum (ERC20) | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDC / Ethereum (ERC20) | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDT / BNB Smart Chain (BEP20) | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Binance-Peg USDC / BNB Smart Chain (BEP20) | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDT / Polygon PoS | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDC / Polygon PoS | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDT / Solana | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDC / Solana | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Bridged USDT / Base | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| USDC / Base | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

For one representative payment, also confirm that repeating the same signed event does not create a second completion or order note. Verify an expired unpaid order becomes Failed after a merchant-scoped status read. An underpaid or mismatched payment must stay unpaid and be visible for merchant review. Confirm the scheduled reconciliation path in the actual WordPress/MySQL/Action Scheduler environment, and verify WooCommerce customer emails after mail transport is configured. A browser return alone must never complete an order.

## Future release procedure

1. Verify the plugin header, Stable tag, compatibility declarations and current release notes.
2. Rebuild, run PHP/JS/translation and package checks; test on an isolated site before publication.
3. Publish the versioned GitHub ZIP and checksum; use the separate WordPress.org directory distribution procedure for SVN trunk and matching tag.
4. Verify both public download contents and the directory listing. Do not publish credentials, customer data, private host details or internal fixtures.
