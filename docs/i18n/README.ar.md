# BoltUtil — قبول USDT وUSDC في WooCommerce

[English](../../README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**انضم إلى مجتمع مطوري BoltUtil على Telegram**](https://t.me/boltutil_developers)

[![المتجر التجريبي](../../.github/demo/ar.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ar_website)

التصفح مجاني. تُستخدم أموال حقيقية عند الدفع.

[Install from WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/) · [GitHub ZIP](https://github.com/boltutil/boltutil-payments-for-woocommerce/releases/tag/v1.0.0) · [Integration guide](https://boltutil.com/woocommerce?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ar_woocommerce) · [Pricing](https://boltutil.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ar_pricing)

![BoltUtil USDT / USDC](../../wordpress-org-assets/banner-1544x500.png)

<div dir="rtl">

يربط الإصدار **v1.0.0** من الإضافة WooCommerce بخدمة BoltUtil Hosted Checkout. يختار العميل العملة والشبكة ثم يدفع المبلغ الدقيق المعروض. على الأجهزة والشبكات المدعومة، تملأ المحفظة المتصلة عنوان الاستلام والمبلغ ليتم مراجعتهما وتأكيد المعاملة. يتوفر التحويل اليدوي أيضًا. تصل الأموال مباشرة إلى محفظة التاجر المحددة.

ست شبكات: TRON وEthereum وBNB Smart Chain وPolygon وSolana وBase. تدعم USDT ست شبكات وUSDC خمسًا، بإجمالي إحدى عشرة توليفة. تدعم TRON عملة USDT فقط. تستخدم Base إصدار Bridged USDT، وتستخدم BNB إصدار Binance-Peg USDC. لا تظهر إلا المسارات المفعلة في الخدمة ومحافظ التاجر وإعدادات الإضافة.

## التثبيت والإعداد

نزّل ملف ZIP القابل للتثبيت للإصدار v1.0.0 وارفعه من صفحة إضافات WordPress. اضبط عملة المتجر على USD. أنشئ LIVE API Key ومحافظ الاستلام وWebhook نشطًا في حساب التاجر نفسه لدى BoltUtil، ثم احفظ بيانات الاعتماد والشبكات في الإضافة. تحتفظ الترقية بالطلبات وبيانات الاعتماد، ويجب تفعيل USDC بصورة منفصلة.

**WordPress 7.0+ · PHP 7.4+ · WooCommerce 11.1+ · HTTPS · USD**

## اللغات والدفع

يحدد WordPress لغة الواجهة. لا تُترجم النصوص الخاصة التي يكتبها التاجر تلقائيًا. تتوفر حصة مجانية يومية، ولا تضع الاشتراكات حدًا يوميًا لعدد الطلبات. راجع الموقع لمعرفة المزايا والرسوم الحالية. ادفع المبلغ الدقيق المعروض؛ رسوم الشبكة منفصلة. العودة إلى المتجر ليست إثباتًا للدفع: تتحقق الإضافة من التوقيع وحالة الدفع قبل إكمال الطلب.

تصفح المتجر التجريبي مجاني، لكن المشتريات الصغيرة تستخدم أموالًا حقيقية. متاح الآن في دليل إضافات WordPress.org.

</div>

[Full setup and payment contract](../../README.md#configure-in-five-steps) · [Language guide](../I18N.md) · [Security](../../SECURITY.md)

يتضمن ZIP من GitHub الإنجليزية وإحدى عشرة ترجمة. يستخدم إصدار WordPress.org حزم اللغات المنشورة وفق لغة WordPress المحددة؛ لا تُترجم نصوص التاجر المخصصة تلقائيًا.

## WooCommerce · USDT (ERC20)

**طلب تجريبي. لا ترسل أموالاً.**

| الإعدادات | العملة والشبكة |
|:---:|:---:|
| [![الإعدادات](../../wordpress-org-assets/screenshot-1.jpg)](../../wordpress-org-assets/screenshot-1.jpg) | [![العملة والشبكة](../../wordpress-org-assets/screenshot-2.jpg)](../../wordpress-org-assets/screenshot-2.jpg) |

| الدفع بالمحفظة | التحويل اليدوي |
|:---:|:---:|
| [![الدفع بالمحفظة](../../wordpress-org-assets/screenshot-3.jpg)](../../wordpress-org-assets/screenshot-3.jpg) | [![التحويل اليدوي](../../wordpress-org-assets/screenshot-4.jpg)](../../wordpress-org-assets/screenshot-4.jpg) |

| جارٍ التأكيد | تم تأكيد الدفع |
|:---:|:---:|
| [![جارٍ التأكيد](../../wordpress-org-assets/screenshot-5.jpg)](../../wordpress-org-assets/screenshot-5.jpg) | [![تم تأكيد الدفع](../../wordpress-org-assets/screenshot-6.jpg)](../../wordpress-org-assets/screenshot-6.jpg) |

[**استكشف الدفع بعملتَي USDT وUSDC في المتجر التجريبي ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=woocommerce_plugin&utm_content=ar_website) · التصفح مجاني. تُستخدم أموال حقيقية عند الدفع.
