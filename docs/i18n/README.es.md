# BoltUtil — Acepta USDT y USDC en WooCommerce

[English](../../README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**Únete a la comunidad de desarrolladores de BoltUtil en Telegram**](https://t.me/boltutil_developers)

[![Tienda de demostración](../../.github/demo/es.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=es_website)

Explorar la tienda es gratis. Los pagos usan fondos reales.

[Install from WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) · [GitHub ZIP](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v0.6.3) · [Integration guide](https://boltutil.com/woocommerce?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=es_woocommerce) · [Pricing](https://boltutil.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=es_pricing)

![BoltUtil USDT / USDC](../../wordpress-org-assets/banner-1544x500.png)

El plugin **v0.6.3** conecta WooCommerce con BoltUtil Hosted Checkout. El cliente elige una moneda y una red, y paga el importe exacto mostrado. En dispositivos y redes compatibles, una cartera conectada completa la dirección y el importe para revisarlos y confirmar. También se puede hacer una transferencia manual. Los fondos llegan a la cartera configurada por el comerciante.

Seis redes: TRON, Ethereum, BNB Smart Chain, Polygon, Solana y Base. USDT está disponible en seis y USDC en cinco: once combinaciones. TRON solo admite USDT; el USDT de Base es Bridged USDT y el USDC de BNB es Binance-Peg USDC. Solo aparecen las rutas habilitadas por el servicio, la cartera del comerciante y el plugin.

## Instalación y configuración

Descarga el ZIP instalable de v0.6.3 y súbelo desde Plugins de WordPress. Configura la moneda de la tienda en USD. En la misma cuenta de comerciante de BoltUtil, crea una clave API LIVE, configura las carteras receptoras y un Webhook activo; guarda las credenciales y las redes en el plugin. La actualización conserva pedidos y credenciales; USDC debe habilitarse expresamente.

**WordPress 7.0+ · PHP 7.4+ · WooCommerce 11.1+ · HTTPS · USD**

## Idiomas y pagos

WordPress selecciona el idioma de la interfaz. Las etiquetas escritas por el comerciante no se traducen automáticamente. Hay una cuota gratuita diaria y los planes de suscripción no tienen límite diario de pedidos; consulta las condiciones actuales en BoltUtil. Paga el importe exacto del checkout; las comisiones de red son independientes. Volver a la tienda no confirma el pago: el plugin verifica la firma y el estado antes de completar el pedido.

La demo puede explorarse gratis; las compras pequeñas usan fondos reales. Disponible en el directorio de plugins de WordPress.org.

[Full setup and payment contract](../../README.md#configure-in-five-steps) · [Language guide](../I18N.md) · [Security](../../SECURITY.md)

El ZIP de GitHub incluye inglés y once traducciones. La edición de WordPress.org utiliza los paquetes de idioma publicados para el idioma seleccionado; los textos personalizados del comerciante no se traducen automáticamente.

## WooCommerce · USDT (ERC20)

**Pedido simulado. No envíes fondos.**

| Configuración | Moneda y red |
|:---:|:---:|
| [![Configuración](../../wordpress-org-assets/screenshot-1.jpg)](../../wordpress-org-assets/screenshot-1.jpg) | [![Moneda y red](../../wordpress-org-assets/screenshot-2.jpg)](../../wordpress-org-assets/screenshot-2.jpg) |

| Pago con billetera | Transferencia manual |
|:---:|:---:|
| [![Pago con billetera](../../wordpress-org-assets/screenshot-3.jpg)](../../wordpress-org-assets/screenshot-3.jpg) | [![Transferencia manual](../../wordpress-org-assets/screenshot-4.jpg)](../../wordpress-org-assets/screenshot-4.jpg) |

| Confirmando | Pago confirmado |
|:---:|:---:|
| [![Confirmando](../../wordpress-org-assets/screenshot-5.jpg)](../../wordpress-org-assets/screenshot-5.jpg) | [![Pago confirmado](../../wordpress-org-assets/screenshot-6.jpg)](../../wordpress-org-assets/screenshot-6.jpg) |

[**Prueba el pago con USDT y USDC en la tienda de demostración ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=es_website) · Explorar la tienda es gratis. Los pagos usan fondos reales.
