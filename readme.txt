=== HDWebmobile Affiliate Program ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: affiliate, referral program, affiliate links, commission, referral marketing
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Run a referral program: affiliate links earn commission on completed orders, payouts stay admin-approved and self-referrals are blocked server-side.

== Description ==

HDWebmobile Affiliate Program lets any logged-in customer generate their own referral link from My Account. When someone buys through that link, a percentage of the completed order is credited to the referrer as a commission. The store owner reviews and approves commissions, then marks them paid once the payout is actually sent.

= Key Features =
* Every customer gets their own referral link from My Account, generated automatically
* Configurable store-wide commission percentage
* A simple Pending -> Approved -> Paid workflow with one-click admin actions
* Cancelled or refunded orders automatically reverse an unpaid commission

= Technical & Security Highlights =
* **Referrals you can trust.** A sale is credited only through the random code in a real referral link, checked again when the order is placed and when the commission is awarded. Shoppers cannot name their own referrer.
* **No self-referral.** An affiliate never earns commission on their own orders.
* **Paid once, never twice.** Each order can create only one commission, even if WooCommerce fires the same event again.
* **You approve every payout.** Only shop managers can approve or mark commissions as paid.
* **Block and classic Checkout.** The referral is recorded when the order is created on either the block-based or the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* One flat commission percentage store-wide; no per-product or per-affiliate rates in this version
* No automated payout integration (PayPal, bank transfer, etc.) -- marking a commission "Paid" is a record of a payment made elsewhere
* Attribution is last-click, 30-day cookie window

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-affiliate-program/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-affiliate-program/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-affiliate-program` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Affiliate & Referral Program** to set your commission percentage.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The referral is recorded when the order is created on either the block-based or the classic Checkout.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Customers get a link =
Once logged in, a customer sees their own referral link on the My Account dashboard.

= 2. Orders earn commission =
When someone completes an order after clicking that link, a pending commission is created automatically.

= 3. Review and pay =
Approve pending commissions and mark them paid from the same screen once you've actually sent the payout.

== Screenshots ==

1. The referral link and earnings summary on My Account.
2. The commissions table under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: referral links, commission ledger, and an admin-approved payout workflow, with self-referral blocked server-side.
