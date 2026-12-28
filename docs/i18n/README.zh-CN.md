# BoltUtil — WooCommerce USDT 收款插件与 USDC 支付网关

[English](../../README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**加入 BoltUtil Telegram 开发者社区**](https://t.me/boltutil_developers)

[![体验演示商城](../../.github/demo/zh-CN.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=zh-CN_website)

免费浏览，实际付款会使用真实资金。

[Install from WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) · [GitHub ZIP](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v1.0.0) · [Integration guide](https://boltutil.com/woocommerce?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=zh-CN_woocommerce) · [Pricing](https://boltutil.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=zh-CN_pricing)

![BoltUtil USDT / USDC](../../wordpress-org-assets/banner-1544x500-zh_CN.png)

插件 **v1.0.0** 将 WooCommerce 接入 BoltUtil 收银台，并统一账单付款页、经典结账与 Checkout Blocks 的卡片、字体、按钮和图标。顾客先选币种，再选可用网络，随后核对准确金额付款。支持的设备和网络可连接钱包自动填入地址与金额，核对后确认；手动转账也保留。资金直接进入商户配置的收款钱包。

支持 TRON、Ethereum、BNB Smart Chain、Polygon、Solana、Base：USDT 六种网络，USDC 五种网络，共十一种组合。TRON 仅支持 USDT；Base USDT 为桥接版本，BNB USDC 为 Binance-Peg 版本。只有服务、商户钱包和插件设置均启用的组合才会显示。

## 安装与配置

下载 v1.0.0 的安装 ZIP，通过 WordPress 插件上传入口安装。商店货币设为 USD；在同一 BoltUtil 商户账号创建 LIVE API Key、配置收款钱包和有效 Webhook，再填入插件设置并保存。升级保留已有订单与密钥；USDC 需要商户自行启用。

**WordPress 7.0+ · PHP 7.4+ · WooCommerce 11.1+ · HTTPS · USD**

## 语言与付款说明

WordPress 决定插件界面语言，商户自行填写的结账名称不会自动翻译。每天有免费额度，订阅不限每日订单数，权益及费用以官网为准。必须按收银台准确金额付款，网络费用另计。返回商店不代表付款成功；插件核验签名回调及付款状态后才更新订单。

演示店可免费浏览，小额购买使用真实资金。 已在 WordPress.org 插件目录发布。

[Full setup and payment contract](../../README.md#configure-in-five-steps) · [Language guide](../I18N.md) · [Security](../../SECURITY.md)

GitHub 安装 ZIP 包含英文及十一种翻译；WordPress.org 版使用语言包，实际可用翻译取决于已发布语言包与所选 WordPress 语言。商户自行填写的结账文案不会自动翻译。

[从 DePay 迁移到 BoltUtil（英文）](../migrating-from-depay.md)

## WooCommerce · USDT (ERC20)

**模拟订单，请勿付款。**

| 插件配置 | 币种与网络 |
|:---:|:---:|
| [![插件配置](../../wordpress-org-assets/screenshot-1.jpg)](../../wordpress-org-assets/screenshot-1.jpg) | [![币种与网络](../../wordpress-org-assets/screenshot-2.jpg)](../../wordpress-org-assets/screenshot-2.jpg) |

| 钱包支付 | 手动转账 |
|:---:|:---:|
| [![钱包支付](../../wordpress-org-assets/screenshot-3.jpg)](../../wordpress-org-assets/screenshot-3.jpg) | [![手动转账](../../wordpress-org-assets/screenshot-4.jpg)](../../wordpress-org-assets/screenshot-4.jpg) |

| 确认中 | 支付完成 |
|:---:|:---:|
| [![确认中](../../wordpress-org-assets/screenshot-5.jpg)](../../wordpress-org-assets/screenshot-5.jpg) | [![支付完成](../../wordpress-org-assets/screenshot-6.jpg)](../../wordpress-org-assets/screenshot-6.jpg) |

[**进入演示商城，体验 USDT 和 USDC 结账 ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=zh-CN_website) · 免费浏览，实际付款会使用真实资金。
