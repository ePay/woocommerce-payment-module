=== ePay Payment Solutions===
Contributors: ePay Payment Solutions
Tags: payment, gateway, subscription, subscriptions, psp
Requires at least: 4.0.0
Tested up to: 6.7.1
Stable tag: 6.0.25
License:           GPL v2 or later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html
WC requires at least: 3.2
WC tested up to: 9.0.2

Integrates ePay payment gateway into your WooCommerce installation.

== Description ==
With ePay Payment for WooCommerce, you are able to integrate the ePay payment window into your WooCommerce installation and start receiving secure online payments.

= Features =
* Receive payments securely through the ePay payment window
* Create and handle subscriptions
* Get an overview over the status for your payments directly from your WooCommerce order page.
* Capture your payments directly from your WooCommerce order page.
* Credit your payments directly from your WooCommerce order page.
* Delete your payments directly from your WooCommerce order page.
* Sign up, process, cancel, reactivate and change subscriptions
* Supports WooCommerce 2.6 and up.
* Supports WooCommerce Subscription 2.x, 3.x, 5.x
* Bulk Capture

== Installation ==
1. Go to your WordPress administration page and log in. Example url: https://www.yourshop.com/wp-admin

2. In the left menu click **Plugins** -> **Add new**.

3. Click the **Upload plugin** button to open the **Add Plugins** dialog.

4. Click **Choose File** and browse to the folder where you saved the file from step 1. Select the file and click **Open**.

5. Click **Install Now**

6. Click **Activate Plugin** 

7. In the left menu click **WooCommerce** -> **Settings**.

8. Click the tab **Checkout** and select **ePay**

9. Enter and adjust the settings which are described in the **Settings** section.

10. Click **Save Changes** when done and you are ready to use ePay Payment gateway

<a href="https://woocommerce.wpguiden.dk/en/configuration">Click here for more information about **Settings**</a>


== Changelog ==

= 6.0.25
* Avoid a secondary SOAP error lookup when a failed remote payment response does not contain a valid error code.

= 6.0.24
* Splitpayment

= 6.0.23
* Creditcard icons CSS front

= 6.0.21
* Creditcard icons in edit order

= 6.0.20
* Creditcard icons in checkout

= 6.0.19
* Ageverification

= 6.0.18
* Added support for new ePay gateway

= 6.0.13 =
* Payment completed log

= 6.0.11 =
* Ageverification

= 6.0.9 =
* Update creditcard on subscription

= 6.0.8 =
* Subscription added as block type

= 6.0.7 =
* Subscription order check

= 6.0.6 =
* WP_PLUGIN_URL -> plugins_url

= 6.0.5 =
* Changed paymentcard/logo image URLs to new CDN

= 6.0.4 =
* Support for WooCommerce Blocks

= 6.0.0 =
* Support for WooCommerce HPOS (High Performance Order Storage) and WooCommerce 8.2.
* Before upgrading to HPOS, please make sure to make a database backup. HPOS stores the orders in new database tables. Recommending compatibility mode to start with.


= 5.5.2 =
* Declare that this module is not yet compatible with WooCommerce HPOS

= 5.5.1 =
* Defer call to external script also.

* Fix for danish language

= 5.5.0 =

* Defer call for payment window until script is loaded


= 5.4.0 =
* PHP 8, some security changes, remove support for WC below 3.2.

= 5.3.3 =
* Send order instead of order id to WPML.

= 5.3.2 =
* Makes sure default values are set if WPML is recently installed.

= 5.3.1 =
* Adds support for WPML. Subscriptions are not supported for WPML with settings other than default.

= 5.2.2 =
* Added support for proxy. Settings for proxy should be made in wp-config.
* Update of logo to Wordline.

= 5.2.1 =
* Fix for card image ratio
* Added filter for receipt page
* Add subscription payment meta to allow for subscripts import to map tokens.

= 5.2.0 =
* Fix for capture on status complete.
* Added support for setting user-role-based access to Refund, Capture & delete.
* Fix for compatibility with other payment gateways.

= 5.1.4 =
* Update of logo

= 5.1.3 =
* Security enhancements

= 5.1.2 =
* Bug fix in JS file for opening the Payment Window

= 5.1.1 =
* Add fix for subscription x free renewals not showing the payment window

= 5.1.0 =
* Adds Capture on order status changed to Completed
* Adds Bulk capture on orders by order status Completed
* Fix for no status messages in Administration
* Refactoring of capture, refund and delete flows
* Fix for document ready failed on some themes. 

= 5.0.4 =
* Adds fix for declineurl using encoded version of & 

= 5.0.3 =
* Fix for unsupported date/time function in WC below 3.1 

= 5.0.2 =
* Adds hooks for payment actions like capture, refund and delete
* Code refactoring to comply with WordPress 5.x 

= 5.0.1 =
* Fix for Payment logos not always displayed as payment description.
* Fix for ordernumber cleaning. It now only supports letters from a-z and all digits

= 5.0.0 =
* The payment window can no longer be displayed as an Overlay and will now always be displayed as Full Screen
* Adds support for multiple subscription sign-up

= 4.0.6 =
* Fix for Chrome Iframe redirect issue when using mobile payment window

= 4.0.5 =
* Adds "Payment Type ID" to order meta info

= 4.0.4 =
* Fix for skipping paymentwindow if switching subscriptions with amount beeing zero

= 4.0.3 = 
* Fix for invoice error if product quantity is 2 or larger

= 4.0.2 =
* Adds Payment Type and logo to Order detail page in the backoffice

= 4.0.1 =
* Fix for renewal order status not beeing set to failed when subscription payments fails

= 4.0.0 =
* Refactoring of module to comply with WooCommerce 3.x and WooCommerce Subscription 2.x standards
* Adds Change payment for subscriptions
* Adds Reactivation of failed subscriptions
* Adds Reactivation of canceled subscriptions
* Removed support for multiple-subscriptions
* Improved information flow
* Improved error handling
* Adds filter to callback url and callback completion
* Changed payment icons
* Code cleanup and performance enhancement
* Updates orders from earlier modules to comply with new standards
* Labels and Translations updated
* Adds support for WooCommerce Sequential Order Numbers
* Adds debug logging with access from module configuration page
* Refactoring of invoice lines
* Refactoring of order actions

= 3.1.5 =
* Fix for transaction id not being saved in Woocommerce 3.x
* Adds check for epay subscription id

= 3.1.4 =
* Changed epay Logo size and css

= 3.1.3 =
* Fix for using wrong Helper class

= 3.1.2 =
* Improved quality for ePay logo
* Improved quality for ePay payment type logos
* Adds rounding option in module configuration
* Adds more language codes
* Refactoring of module css files

= 3.1.1 =
* Fixes bug where a failed subscription cancellation could cause an unhandled exception
* Updates translations

= 3.1.0 =
* Adds support for WooCommerce 3.0

= 3.0.2 =
* Fix for different property name between subscription and payment.asmx on pbsError
* Fix for refund keeps spinning and not reloading page.

= 3.0.1 =
* Fix for ePay callback keeps posting when order is completed

= 3.0.0 =
* Module name changed from woocommerce-gateway-epay-dk to epay_dk
* Code refactored to comply with WordPress code standard
* Translations changed to fit the new module name

= 2.6.7 =
* Fix for wrong parameter pbsresponse

= 2.6.6 =
* Adds readme.txt for marketplace integration
* Adds support for nb_NO
* Fix for subscription_cancellation throwing exception

= 2.6.5 =
* Fix for WooCommerce Subscription deprecation and errors
* Removed support for WooCommerce Subscription 1.x
* Adds Cancelation of Subscriptions
* Adds check for missing module configuration settings
* Fix for ePay error get error messages
* Adds calculation of minor units based on currency
* Adds Mobile payment window toggle
* Removed translations of module configuration settings
* Adds better handling of invoice data
* Code refactoring

= 2.6.4 =
* Adds icons for available payment types to the checkout page description
* Updates the admin order ePay panel with new styling and additional information on the payment
* Adds CSS styling
* Fixes error handling on failed API calls
* Fixes various minor issues
* Adds support for WooCommerce Subscriptions 2.0+

= 2.6.3 =
* Improves compatibility with other payment gateway modules.

= 2.6.2 =
* Fixes potential Undefined Index error

= 2.6.1 =
* Fix for wrong rounding on soap request

= 2.6.0 = 
* Fix for Undefined index: enableinvoice and preg_replace(/e) deprecation
* Fix for no translation of texts
* Fix for order update on callback with custom order status
* Fix for German language
* Add language Norwegian (Bookm&aoml;l)
* Add extended cms info on payment request
* Add error description on failed subscriptions
* Code cleanup

= 2.5.0 =
* WooCommerce Subscription upgraded to 2.0
* Module structural changes and minor bug fixes
