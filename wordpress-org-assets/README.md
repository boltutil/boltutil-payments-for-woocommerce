# WordPress.org listing artwork

Screenshots refreshed on 2026-12-16. The first two use the PHP templates and CSS from the December 16 screenshot session with local WooCommerce fixtures. The next four use the hosted checkout UI from the local frontend with a simulated order. The QR code encodes a demo message. No live credentials, funds or customer data are involved.

1. Gateway setup panel
2. Invoice with USDT on Ethereum selected
3. Connected-wallet checkout options
4. Manual transfer and QR code
5. Transfer detected and confirming
6. Payment confirmed

All six JPEGs are 1600 × 1720. Use the same captions in trunk and the stable 1.0.0 readme. Keep the MP4 outside the plugin and SVN assets.

`directory-introduction.txt` preserves the WordPress.org feature overview, search terms and demo-payment disclosure. `tools/build-wordpress-release.py` combines it with the verified GitHub package and removes bundled language loading for the directory edition. The only content differences are the main PHP translation bootstrap, the listing readme and omitted language catalogs.

The versionless BoltUtil banner and own-brand icons are retained. Screenshot names match readme.txt. Publish only icon-128x128.png, icon-256x256.png, banner-772x250.png, banner-1544x500.png, their zh_CN banner counterparts, and screenshot-1.jpg through screenshot-6.jpg to the top-level SVN assets directory. Do not ship source banner variants or this developer note in the installable plugin.
