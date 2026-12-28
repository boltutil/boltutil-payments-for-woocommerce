# v1.0.0 — First stable release

The existing merchant-tested checkout workflow remains unchanged. The administrator now configures each of the six USDT and five USDC routes independently in two groups, using accessible switch controls. The gateway enable checkbox has a matching switch appearance. Existing token/network combinations are preserved on upgrade; explicit disabled routes remain disabled. Only active merchant routes are offered. No payment, webhook, amount, order status or credential validation semantics have changed.

PHP 7.4 and 8.3 isolated regression checks, JavaScript checkout fixtures and package checks passed. The merchant reported successful real-world use of the previous payment workflow; the 1.0.0 administration changes were verified on a separate WooCommerce 11.1.0 installation and the BoltUtil demo store. The upgrade preserved the existing gateway configuration and credentials; no new funds were transferred for this administration-only release. WordPress.org and GitHub edition distribution channels remain unchanged.

## 简体中文

1.0.0 首个正式版本。管理端采用统一开关与 USDT/USDC 独立网络分组，升级保留现有组合及凭据，未改变付款与回调处理逻辑。
