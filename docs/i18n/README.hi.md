# BoltUtil — WooCommerce में USDT और USDC भुगतान स्वीकार करें

[English](../../README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**Telegram पर BoltUtil डेवलपर समुदाय से जुड़ें**](https://t.me/boltutil_developers)

[![डेमो स्टोर](../../.github/demo/hi.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=hi_website)

स्टोर देखना मुफ़्त है। भुगतान में असली पैसे लगते हैं।

[Install from WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) · [GitHub ZIP](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v1.0.0) · [Integration guide](https://boltutil.com/woocommerce?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=hi_woocommerce) · [Pricing](https://boltutil.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=hi_pricing)

![BoltUtil USDT / USDC](../../wordpress-org-assets/banner-1544x500.png)

प्लगइन **v1.0.0** WooCommerce को BoltUtil Hosted Checkout से जोड़ता है। ग्राहक टोकन और नेटवर्क चुनकर दिखाई गई सटीक राशि का भुगतान करता है। समर्थित डिवाइस और नेटवर्क पर जुड़ा हुआ वॉलेट पता और राशि भर देता है; ग्राहक जाँचकर लेनदेन की पुष्टि करता है। मैन्युअल ट्रांसफ़र भी उपलब्ध है। धन सीधे व्यापारी के निर्धारित वॉलेट में पहुँचता है।

छह नेटवर्क: TRON, Ethereum, BNB Smart Chain, Polygon, Solana और Base। USDT छह और USDC पाँच नेटवर्क पर उपलब्ध हैं, कुल ग्यारह संयोजन। TRON केवल USDT का समर्थन करता है। Base पर USDT, Bridged USDT है और BNB पर USDC, Binance-Peg USDC है। केवल सेवा, व्यापारी के वॉलेट और प्लगइन में सक्रिय रूट दिखते हैं।

## इंस्टॉलेशन और सेटअप

v1.0.0 का इंस्टॉल करने योग्य ZIP डाउनलोड करके WordPress के प्लगइन अपलोड पेज से इंस्टॉल करें। स्टोर की मुद्रा USD रखें। एक ही BoltUtil व्यापारी खाते में LIVE API Key, प्राप्तकर्ता वॉलेट और सक्रिय Webhook बनाकर प्लगइन में विवरण और नेटवर्क सहेजें। अपडेट पुराने ऑर्डर और क्रेडेंशियल सुरक्षित रखता है; USDC अलग से सक्रिय करना होगा।

**WordPress 7.0+ · PHP 7.4+ · WooCommerce 11.1+ · HTTPS · USD**

## भाषाएँ और भुगतान

इंटरफ़ेस की भाषा WordPress तय करता है। व्यापारी के अपने लिखे लेबल का स्वचालित अनुवाद नहीं होता। रोज़ाना मुफ़्त कोटा मिलता है और सब्सक्रिप्शन में दैनिक ऑर्डर सीमा नहीं है; मौजूदा सुविधाएँ और शुल्क वेबसाइट पर देखें। Checkout की सटीक राशि भेजें; नेटवर्क शुल्क अलग हैं। स्टोर पर वापस आने से भुगतान पूरा नहीं माना जाता: प्लगइन हस्ताक्षर और भुगतान की स्थिति जाँचता है।

डेमो देखना मुफ़्त है, लेकिन छोटी खरीद में असली धन का उपयोग होता है। प्लगइन WordPress.org प्लगइन डायरेक्टरी में प्रकाशित है।

[Full setup and payment contract](../../README.md#configure-in-five-steps) · [Language guide](../I18N.md) · [Security](../../SECURITY.md)

GitHub ZIP में अंग्रेज़ी और ग्यारह अनुवाद शामिल हैं। WordPress.org संस्करण चुनी गई WordPress भाषा के प्रकाशित भाषा पैक उपयोग करता है; व्यापारी के अपने लिखे पाठ का स्वतः अनुवाद नहीं होता।

## WooCommerce · USDT (ERC20)

**यह डेमो ऑर्डर है। पैसे न भेजें।**

| सेटिंग्स | टोकन और नेटवर्क |
|:---:|:---:|
| [![सेटिंग्स](../../wordpress-org-assets/screenshot-1.jpg)](../../wordpress-org-assets/screenshot-1.jpg) | [![टोकन और नेटवर्क](../../wordpress-org-assets/screenshot-2.jpg)](../../wordpress-org-assets/screenshot-2.jpg) |

| वॉलेट से भुगतान | मैन्युअल ट्रांसफ़र |
|:---:|:---:|
| [![वॉलेट से भुगतान](../../wordpress-org-assets/screenshot-3.jpg)](../../wordpress-org-assets/screenshot-3.jpg) | [![मैन्युअल ट्रांसफ़र](../../wordpress-org-assets/screenshot-4.jpg)](../../wordpress-org-assets/screenshot-4.jpg) |

| पुष्टि जारी है | भुगतान की पुष्टि हुई |
|:---:|:---:|
| [![पुष्टि जारी है](../../wordpress-org-assets/screenshot-5.jpg)](../../wordpress-org-assets/screenshot-5.jpg) | [![भुगतान की पुष्टि हुई](../../wordpress-org-assets/screenshot-6.jpg)](../../wordpress-org-assets/screenshot-6.jpg) |

[**डेमो स्टोर में USDT और USDC से भुगतान की प्रक्रिया देखें ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=hi_website) · स्टोर देखना मुफ़्त है। भुगतान में असली पैसे लगते हैं।
