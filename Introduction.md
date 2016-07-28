FlexPay API allows dynamically set parameters for Verotel Order Pages. This is especially useful when integrating with eCommerce or other systems which use dynamic pricing.
###FlexPay version 3 offers two types of orders:

* purchase
* subscription

The main difference between purchase and subscription is that subscription has some duration - a time period - for which it is active while purchase is just a simple one-off sale.

###The subscriptions can be of two types:

* "one-time" subscriptions - simply expire after a given time.
* "recurring" subscriptions - Verotel will attempt to rebill the buyer periodically until the subscription is cancelled or terminated. Recurring subscriptions can have a trial period.

This document provides the description of v3 FlexPay Subscription API.

###Setup

* Create a FlexPay website in Control Center > Setup Websites. From the Website detail page you will now have access to several configuration options.
* Configure the "Postback script" and the "Success page" URLs in FlexPay options page. (SEE POSTBACK SUMMARY AND DATA POSTED TO SUCCESS URL UPON THE FLEXPAY SUBSCRIPTION TRANSACTION (OK DATA)