# Magento 2 Order Details on Success Page Extension by BSS Commerce

[![License: OSI Approved :: Open Software License 3.0 (OSL-3.0)](https://img.shields.io/badge/License-OSL--3.0-blueviolet.svg)](https://opensource.org/licenses/OSL-3.0)
[![Magento 2 Compatible](https://img.shields.io/badge/Magento%202-Compatible-brightgreen.svg)](https://www.magento.com/)

**Enhance Post-Purchase Experience by Displaying Detailed Order Information on the Success Page**

The **Magento 2 Order Details on Success Page Extension by BSS Commerce** transforms the default order success page into a valuable resource for customers. By displaying comprehensive order details directly after checkout, you provide clarity, reduce post-purchase anxiety, and enhance the overall customer experience.

## Feature Highlights in Detail

*   **Comprehensive Order Information Display**:
    *   **Order Items Table**:  Show a detailed table listing all products ordered, including product name, image (optional), SKU, quantity, price, and row total.
    *   **Order Totals Breakdown**: Display a clear breakdown of order totals, including subtotal, shipping cost, tax amount, discount (if applicable), and grand total.
    *   **Shipping & Billing Addresses**: Present customer-provided shipping and billing addresses for order confirmation and record-keeping.
    *   **Payment & Shipping Methods**: Clearly indicate the payment method selected by the customer and the chosen shipping method for the order.
    *   **Order Number & Date**: Prominently display the order number and order placement date for easy reference.
*   **Customizable Display Settings**: Control which order details are displayed on the success page and customize the layout to match your store's design through the intuitive Magento admin panel.
*   **Customizable Thank You Message**: Personalize the success page with a custom "Thank You" message. Magento 2 admins can modify the text, size, and color to match their store's branding, ensuring a warm and appreciative note is displayed prominently at the top of the page.
*   **Freely to Add Custom Text**: Enhance the thank you page by adding custom text above or below the order details. Store admins can freely edit the content, adjust the font size, and change colors to provide additional information, promotions, or a friendly note to customers.
*   **Improved Customer Self-Service**: Provide customers with immediate access to order information, reducing the need to contact customer support for basic order inquiries.
*   **Enhanced Post-Purchase Confidence**: Build customer trust and confidence by providing transparent and readily available order details.

> *You can explore demo site here*: **[Backend Demo](https://order-details-on-success-page.demom2.bsscommerce.com/admin/sales/order/index/key/d631cbdec4dd5f41c45f8c752800800d66f6bd1217a939912421a0b553758009/)** | **[Frontend Demo](https://order-details-on-success-page.demom2.bsscommerce.com/checkout/cart/)**

> *View the full feature list of this module here*: **[https://bsscommerce.com/magento-2-order-details-on-success-page-extension.html](https://bsscommerce.com/magento-2-order-details-on-success-page-extension.html)**

## Installation

**Step 1**: After purchase, plase download the extension throught the email we sent to you

**Step 2**: Unzip the file

**Step 3**: Create Module Directory: In your Magento root directory, create `app/code/Bss/OrderDetails/`. You can verify this name in the composer.json file under the psr-4 node.

**Step 4**: Upload Files: Move the extracted extension files into `app/code/Bss/OrderDetails/`, ensuring the structure matches Magento's directory format.

**Step 5**: Run this commandline in the Magento 2 root directory

```bash
php bin/magento setup:upgrade
php bin/magento setup:static-content:deploy
```

**Step 6**: Clear cache

## Other helpful Magento 2 Extensions by BSSCommerce


☞ [Checkout Success Page](https://bsscommerce.com/magento-2-checkout-success-page-extension.html): Extend the default thank you/success page with order info, custom messages, coupon sections, and product suggestions to boost post-purchase engagement.

☞ [One Step Checkout](https://bsscommerce.com/magento-2-one-step-checkout-extension.html): Streamline checkout into a single page to reduce cart abandonment and speed up the purchase process.

☞ [Checkout Custom Field](https://bsscommerce.com/magento-2-checkout-custom-field-extension.html): Add custom fields during checkout (e.g., gift messages, customer notes) that appear in order details and emails.

☞ [Customer Attributes](https://bsscommerce.com/magento-2-customer-attributes-extension.html): Capture richer customer data (extra profile fields) for improved account and order management.

☞ [Guest to Customer](https://bsscommerce.com/magento-2-guest-to-customer-extension.html): Automatically convert guest buyers into registered customers for easier order tracking and loyalty building.

☞ [Magento 2 B2B Extension Package](https://bsscommerce.com/magento-2-b2b-extensions-package.html): Scalable and advanced customer group management, tiered pricing, and streamlined B2B order workflows, ideal for growing wholesale and corporate buyers.

☞ [Quick Order](https://bsscommerce.com/magento-2-wholesale-fast-order-extension.html): Let customers add multiple products to cart quickly via SKU or CSV, complementing MOQ and bulk order management.

☞ [Minimum Order Quantity (MOQ)](https://bsscommerce.com/magento-2-minimum-order-quantity-extension.html): Set minimum and maximum order quantities per customer group to maintain profitability and manage bulk orders efficiently.

☞ [Admin Product Preview Plus](https://bsscommerce.com/magento-2-admin-product-preview-plus-extension.html): Quickly preview product pages to verify MOQ rules and other product settings on the frontend.

☞ [Admin Action Log](https://bsscommerce.com/magento-2-reward-points-extension.html): Track all backend changes to product rules, orders, and customer settings for security and accountability.

☞ [Reward Points](https://bsscommerce.com/tax-per-store-view-for-magento-2.html): Implement loyalty points and rewards to incentivize repeat purchases.

☞ [Multiple Wishlists](https://bsscommerce.com/magento-2-multiple-wishlists-extension.html): Allow customers to create multiple wishlists, encouraging bulk order planning.

Explore the full collection of [BSS Commerce Magento 2 Extensions](https://bsscommerce.com/magento-2-extensions.html) to enhance product management, checkout, and B2B workflows.


## Frequently Asked Questions (FAQ)

**1. Question 1:** "What information can I customize to display on the success page with this module? For example, can I hide the billing address or add promotional messages?"

**Answer:**

The **Magento 2 Order Details on Success Page** module typically offers flexible configuration options that allow you to customize the information displayed on the order confirmation (success) page.  Generally, you can:

**Display Control**: You can choose to show or hide specific order details, including:

* Payment Method
* Shipping MethodBilling Address
* Shipping Address
* Ordered Products
* Order Status
* Print Order Link
* Reorder Link

**Thank You Message**: Customize a thank you message by editing the text, adjusting its size, and selecting a color to match your branding.

**Additional Text**: Add custom text above and below the order details. You can edit the content, set the text size, and choose the color, allowing you to include promotional messages or other information.

These features enable you to tailor the success page to enhance customer experience and convey important information effectively.

**2. Question 2:** "Will this module affect the loading speed of the success page? The success page needs to load quickly to ensure a good user experience."

**Answer:**

This is a very important question, as page load speed directly impacts user experience and conversion rates, especially on the order confirmation page.

Well-developed **Magento 2 Order Details on Success Page** modules are typically optimized to minimize any significant impact on page load speed. However, the degree of impact can vary based on several factors:

*   **Module Code Quality:**  Modules coded carefully, with optimized database queries and efficient caching mechanisms, will have less impact on page load times.
*   **Amount of Information Displayed:** Displaying excessive and complex information (e.g., high-resolution product images in large quantities, numerous product attributes) can increase page loading time.
*   **Your Server Configuration:** A powerful, well-configured server will help mitigate the module's impact on page load speed.

**To ensure optimal success page loading speed:**

*   **Choose Modules from Reputable Vendors:**  Reputable module providers usually prioritize performance and optimize their code.
*   **Configure Information Display Reasonably:**  Select only the truly necessary and useful information to display for customers on the success page. Avoid displaying excessive, unnecessary details.
*   **Optimize Product Images:** If you display product images, ensure they are optimized for web use in terms of size and format to load quickly.
*   **Test Page Load Speed After Installation:** Use page speed testing tools (e.g., Google PageSpeed Insights, GTmetrix) to measure the success page loading speed before and after installing the module. If you notice a significant slowdown, re-evaluate the module's configuration or contact the vendor for support.
*   **Utilize Magento Caching:** Ensure you have properly configured and enabled Magento's caching types (e.g., Full Page Cache, Block Cache) to improve overall website performance and specifically the success page.

> *Simplify and speed up the checkout process with the **[BSS One Step Checkout Extension for Magento 2](https://bsscommerce.com/magento-2-one-step-checkout-extension.html)**, allowing customers to complete their purchases on a single, user-friendly page - boosting conversions and reducing cart abandonment*.

**3. Question 3:** "Is this module compatible with my Magento 2 theme? I am concerned about potential interface conflicts or display errors."

**Answer:**

Theme compatibility is a valid concern when installing any Magento 2 module, especially those that affect the frontend interface like **Magento 2 Order Details on Success Page** modules.

**To ensure good theme compatibility:**

*   **Select a Module Compatible with Your Magento 2 Version:** Double-check the module description to ensure it is designed and compatible with the specific Magento 2 version you are using (e.g., Magento 2.3.x, 2.4.x).
*   **Choose Modules from Reputable Vendors:** Reputable module providers typically test their modules for compatibility with popular themes and adhere to Magento coding standards, reducing the risk of conflicts.
*   **Check Theme Compatibility Information (if available):** Some module vendors might list themes that the module has been tested and confirmed to be compatible with. If your theme is on this list, you can be more confident.
*   **Install and Test in a Staging Environment:** Always install and test the module in a staging environment before installing it on your live (production) website. This allows you to identify any conflicts or display errors early without affecting your live store.
*   **Thoroughly Test After Installation:** After installing the module in your staging environment, visit the success page on the frontend to check if the order information displays correctly and without any layout issues. Test on both desktop and mobile to ensure responsiveness.
*   **Contact Support if Issues Arise:** If you encounter any compatibility problems, immediately contact the module vendor for technical support.
