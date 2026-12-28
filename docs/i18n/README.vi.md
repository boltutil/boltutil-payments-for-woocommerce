# BoltUtil — Nhận USDT và USDC trong WooCommerce

[English](../../README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**Tham gia cộng đồng nhà phát triển BoltUtil trên Telegram**](https://t.me/boltutil_developers)

[![Cửa hàng demo](../../.github/demo/vi.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=vi_website)

Xem miễn phí. Khi thanh toán, bạn sẽ dùng tiền thật.

[Install from WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) · [GitHub ZIP](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v1.0.0) · [Integration guide](https://boltutil.com/woocommerce?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=vi_woocommerce) · [Pricing](https://boltutil.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=vi_pricing)

![BoltUtil USDT / USDC](../../wordpress-org-assets/banner-1544x500.png)

Plugin **v1.0.0** kết nối WooCommerce với BoltUtil Hosted Checkout. Khách chọn đồng tiền và mạng rồi trả đúng số tiền hiển thị. Trên thiết bị và mạng được hỗ trợ, ví kết nối tự điền địa chỉ và số tiền để khách kiểm tra, xác nhận. Chuyển khoản thủ công vẫn có sẵn. Tiền đi thẳng vào ví nhận của người bán.

Sáu mạng: TRON, Ethereum, BNB Smart Chain, Polygon, Solana và Base. USDT hỗ trợ sáu mạng, USDC hỗ trợ năm mạng, tổng cộng mười một tổ hợp. TRON chỉ hỗ trợ USDT; USDT trên Base là Bridged USDT và USDC trên BNB là Binance-Peg USDC. Tùy chọn chỉ hiện khi dịch vụ, ví người bán và plugin đều bật tuyến đó.

## Cài đặt và cấu hình

Tải ZIP cài đặt v1.0.0 và tải lên trang plugin WordPress. Đặt tiền tệ cửa hàng là USD. Trong cùng tài khoản người bán BoltUtil, tạo LIVE API Key, cấu hình ví nhận và Webhook đang hoạt động, rồi lưu khóa và mạng trong plugin. Nâng cấp giữ nguyên đơn hàng và thông tin xác thực; cần bật USDC riêng.

**WordPress 7.0+ · PHP 7.4+ · WooCommerce 11.1+ · HTTPS · USD**

## Ngôn ngữ và thanh toán

WordPress quyết định ngôn ngữ giao diện. Nhãn do người bán tự viết không được dịch tự động. Có hạn mức miễn phí mỗi ngày; gói đăng ký không giới hạn số đơn mỗi ngày. Xem quyền lợi và phí hiện hành trên website. Trả đúng số tiền ở checkout; phí mạng được tính riêng. Quay lại cửa hàng không chứng minh đã trả tiền: plugin kiểm tra chữ ký và trạng thái trước khi hoàn tất đơn.

Xem demo miễn phí; mua sản phẩm nhỏ sử dụng tiền thật. Đã được phát hành trên thư mục plugin WordPress.org.

[Full setup and payment contract](../../README.md#configure-in-five-steps) · [Language guide](../I18N.md) · [Security](../../SECURITY.md)

ZIP trên GitHub gồm tiếng Anh và mười một bản dịch. Bản WordPress.org dùng gói ngôn ngữ đã phát hành theo ngôn ngữ WordPress được chọn; nội dung người bán tự viết không tự động được dịch.

## WooCommerce · USDT (ERC20)

**Đơn hàng mô phỏng. Không gửi tiền.**

| Cấu hình | Token và mạng |
|:---:|:---:|
| [![Cấu hình](../../wordpress-org-assets/screenshot-1.jpg)](../../wordpress-org-assets/screenshot-1.jpg) | [![Token và mạng](../../wordpress-org-assets/screenshot-2.jpg)](../../wordpress-org-assets/screenshot-2.jpg) |

| Thanh toán bằng ví | Chuyển thủ công |
|:---:|:---:|
| [![Thanh toán bằng ví](../../wordpress-org-assets/screenshot-3.jpg)](../../wordpress-org-assets/screenshot-3.jpg) | [![Chuyển thủ công](../../wordpress-org-assets/screenshot-4.jpg)](../../wordpress-org-assets/screenshot-4.jpg) |

| Đang xác nhận | Đã xác nhận |
|:---:|:---:|
| [![Đang xác nhận](../../wordpress-org-assets/screenshot-5.jpg)](../../wordpress-org-assets/screenshot-5.jpg) | [![Đã xác nhận](../../wordpress-org-assets/screenshot-6.jpg)](../../wordpress-org-assets/screenshot-6.jpg) |

[**Khám phá cách thanh toán bằng USDT và USDC tại cửa hàng demo ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=vi_website) · Xem miễn phí. Khi thanh toán, bạn sẽ dùng tiền thật.
