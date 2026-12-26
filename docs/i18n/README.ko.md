# BoltUtil — WooCommerce에서 USDT와 USDC 결제 받기

[English](../../README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**Telegram BoltUtil 개발자 커뮤니티 참여**](https://t.me/boltutil_developers)

[![데모 스토어](../../.github/demo/ko.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ko_website)

둘러보기는 무료입니다. 결제 시 실제 자금이 사용됩니다.

[Install from WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) · [GitHub ZIP](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v0.6.3) · [Integration guide](https://boltutil.com/woocommerce?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ko_woocommerce) · [Pricing](https://boltutil.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ko_pricing)

![BoltUtil USDT / USDC](../../wordpress-org-assets/banner-1544x500.png)

플러그인 **v0.6.3**은 WooCommerce를 BoltUtil Hosted Checkout에 연결합니다. 구매자는 코인과 네트워크를 선택하고 표시된 정확한 금액을 결제합니다. 지원되는 기기와 네트워크에서는 연결된 지갑에 주소와 금액이 자동 입력되며, 내용을 확인한 뒤 승인합니다. 수동 송금도 가능합니다. 자금은 판매자가 설정한 수신 지갑으로 직접 전달됩니다.

TRON, Ethereum, BNB Smart Chain, Polygon, Solana, Base 등 6개 네트워크를 지원합니다. USDT는 6개, USDC는 5개 네트워크로 총 11개 조합입니다. TRON은 USDT만 지원합니다. Base의 USDT는 Bridged USDT, BNB의 USDC는 Binance-Peg USDC입니다. 서비스, 판매자 지갑 및 플러그인에서 활성화된 조합만 표시됩니다.

## 설치 및 설정

v0.6.3 설치 ZIP을 내려받아 WordPress 플러그인 업로드 화면에서 설치합니다. 상점 통화를 USD로 설정하고 동일한 BoltUtil 판매자 계정에 LIVE API Key, 수신 지갑, 활성 Webhook을 구성한 뒤 저장합니다. 업데이트는 기존 주문과 인증 정보를 유지하며 USDC는 별도로 활성화해야 합니다.

**WordPress 7.0+ · PHP 7.4+ · WooCommerce 11.1+ · HTTPS · USD**

## 언어 및 결제 안내

플러그인 언어는 WordPress 로케일을 따릅니다. 판매자가 직접 입력한 문구는 자동 번역되지 않습니다. 매일 무료 할당량이 제공되며 구독에는 일일 주문 수 제한이 없습니다. 최신 혜택과 비용은 공식 사이트를 확인하세요. 결제 화면의 정확한 금액을 송금해야 하며 네트워크 수수료는 별도입니다. 상점으로 돌아온 것만으로 결제가 완료되지 않으며 서명과 결제 상태를 검증합니다.

데모 탐색은 무료지만 소액 구매에는 실제 자금이 사용됩니다. WordPress.org 플러그인 디렉터리에 게시되었습니다.

[Full setup and payment contract](../../README.md#configure-in-five-steps) · [Language guide](../I18N.md) · [Security](../../SECURITY.md)

GitHub ZIP에는 영어와 11개 번역이 포함됩니다. WordPress.org 버전은 선택한 WordPress 언어의 게시된 언어 팩을 사용하며 판매자가 작성한 문구는 자동 번역되지 않습니다.

## WooCommerce · USDT (ERC20)

**모의 주문입니다. 송금하지 마세요.**

| 결제 설정 | 코인 및 네트워크 |
|:---:|:---:|
| [![결제 설정](../../wordpress-org-assets/screenshot-1.jpg)](../../wordpress-org-assets/screenshot-1.jpg) | [![코인 및 네트워크](../../wordpress-org-assets/screenshot-2.jpg)](../../wordpress-org-assets/screenshot-2.jpg) |

| 지갑 결제 | 수동 송금 |
|:---:|:---:|
| [![지갑 결제](../../wordpress-org-assets/screenshot-3.jpg)](../../wordpress-org-assets/screenshot-3.jpg) | [![수동 송금](../../wordpress-org-assets/screenshot-4.jpg)](../../wordpress-org-assets/screenshot-4.jpg) |

| 확인 중 | 결제 완료 |
|:---:|:---:|
| [![확인 중](../../wordpress-org-assets/screenshot-5.jpg)](../../wordpress-org-assets/screenshot-5.jpg) | [![결제 완료](../../wordpress-org-assets/screenshot-6.jpg)](../../wordpress-org-assets/screenshot-6.jpg) |

[**데모 스토어에서 USDT 및 USDC 결제 화면 보기 ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ko_website) · 둘러보기는 무료입니다. 결제 시 실제 자금이 사용됩니다.
