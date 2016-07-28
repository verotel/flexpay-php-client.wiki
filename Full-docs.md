| **Author:**            | Verotel IT Services       |
|------------------------|---------------------------|
| **Related documents:** | FlexPay Purchase v3.x API |

Document History

| **No.** | **Description**                                                                             | **Changed by:**     | **Date:**  |
|---------|---------------------------------------------------------------------------------------------|---------------------|------------|
| 1.0     | Document created                                                                            | Verotel IT Services | 14/4/2015  |
| 1.0.1   | Corrections in text                                                                         | Verotel IT Services | 11/5/2015  |
| 1.0.2   | Added notes on Rebill retry and minimum periods                                             | Verotel IT Services | 06/06/2015 |
| 1.0.3   | Added information for CardBilling                                                           | Verotel IT Services | 11/06/2015 |
| 1.1     | Added DDEU payment method                                                                   | Verotel IT Services | 15/10/2015 |
| 1.1.1   | Added BTC for one-time subscriptions                                                        | Verotel IT Services | 18/01/2016 |
| 1.2     | Listed Verotel IPs, Testing postbacks, priceAmount and trialAmount description in postbacks | Verotel IT Services | 10/5/2016  |
| 1.3     | Version updated to 3.2, added backURL                                                       | Verotel IT Services | 17/03/2016 |

Introduction
============

FlexPay API allows dynamically set parameters for Verotel Order Pages. This is especially useful when integrating with eCommerce or other systems which use dynamic pricing.

FlexPay version 3.2 offers two types of orders:

-   **purchase**

-   **subscription**

The main difference between purchase and subscription is that **subscription** has some duration - a time period - for which it is active while **purchase** is just a simple one-off sale.

In version 3.2 of the FlexPay Purchase API there is one change:

- New parameter **backURL** allowing to dynamically set the URL to which the Order Page is redirected after a successful transaction.

The subscriptions can be of two types:

-   **"one-time"** subscriptions - simply expire after a given time.

-   **"recurring"** subscriptions - Verotel will attempt to rebill the buyer periodically until the subscription is cancelled or terminated. Recurring subscriptions can have a trial period.

This document provides the description of **v3 FlexPay Subscription API.**

Setup
=====

-   Create a FlexPay website in *Control Center* &gt; *Setup Websites*. From the *Website detail* page you will now have access to several configuration options.
    <img src="./media/image1.png" width="465" height="115" />

-   Configure the "*Postback script*" and the "*Success page*" URLs in *FlexPay options* page.
    <span style="font-variant:small-caps;">*(See*</span> <span style="font-variant:small-caps;">*Postback summary and*</span> <span style="font-variant:small-caps;">*Data posted to success URL upon the FlexPay Subscription transaction (OK data)
    *</span> <img src="./media/image2.png" width="292" height="211" />

-   As subscription FlexPay only supports Credit card payment method, this method needs to be enabled in order for the "**startorder**" request to work.
    <img src="./media/image3.png" width="204" height="148" />

-   Get the FlexPay "**Signature Key**" - this can be found on the same page. This key is used for calculating signatures to ensure integrity of data in requests and postbacks (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>).
    <img src="./media/image4.png" width="252" height="61" />

-   Customize the order page to match your website design <img src="./media/image5.png" width="253" height="261" />

-   Additionally you can require the buyers to enter their billing address by enabling this option in the *Orderpage options* section. You can also restrict sales to one of the predefined territories.
    <img src="./media/image6.png" width="354" height="99" />

-   NEXT: Integrate the Verotel OrderPage to your website.

FlexPay Subscription interactions
=================================

<img src="./media/image7.png" width="515" height="558" />

While FlexPay purchase is a once-off operation without any active time period, subscription has a duration for which it is active.

During this period Verotel system sends various postback calls notifying the webmaster's system about the subscription state. If the subscription is recurring, Verotel system manages periodical charges (rebills) of the buyer's credit card.

### A new subscription order starts with a subscription "startorder" request

> The "**startorder**" subscription request is used to redirect buyer to the Verotel Order Page in order to process subscription with a given amount, duration and currency.
>
> <span style="font-variant:small-caps;">*See "Constructing subscription "startorder" request"*</span>
>
> **Once the initial transaction is successfully processed the enduser is redirected to the "success URL" or backURL**
>
> Verotel system also sends a set of data ("OK data") describing the sale along as HTTP parameters.
>
> <span style="font-variant:small-caps;">*See "Data posted to success URL upon the FlexPay Subscription transaction (OK data)"*</span>

### **Successful initial sale postback ("OK data") is sent in the background**

> The "**initial**" OK data postback is sent to the nominated "Postback URL" immediately after the sale has been processed.
>
> The postback is sent only for successfully approved transactions. The data in the postback provide essential information about the sale. If more information is needed, for example billing address or email address of the buyer, the merchant should [query the status page](#_FlexPay_status_page).
> **
> Important**: The Verotel system expects "**OK**" response otherwise an automated refund will be issued ( for Credit Card payments).
>
> <span style="font-variant:small-caps;">*See "'OK data' postback call"*</span>

### **The follow-up actions depend on the subscription type **

#### If the subscription is "one-time"

1.  Subscription will expire after the given period (subscription can also be terminated, by performing refund or in case Verotel receives a chargeback request) and the "**expiry**" postback is sent to inform the webmaster's system about the "end-of-life" event. <span style="font-variant:small-caps;">*(See "'Expiry' Postback call")*</span>

2.  If the webmaster or Verotel staff extend the subscription from Verotel Control Center then the "**extend**" postback is sent. <span style="font-variant:small-caps;">*(See "'Cancel' Postback call")*</span>

#### If the subscription is "**recurring**"

1.  Verotel system will attempt to rebill the enduser again at the end of the current period. If the rebill is successful the website will receive "**rebill**" postback.
    <span style="font-variant:small-caps;">*(See "'Rebill' Postback call")*</span>

2.  The "**expiry**" postback is sent in case the last rebill got declined or the next rebill was cancelled and the subscription ended. (And of course subscription can also be terminated by performing refund or Verotel receives a chargeback request). <span style="font-variant:small-caps;">*(See "'Expiry' Postback call")*</span>

3.  Enduser, Merchant or Verotel staff can cancel further rebills - in this case the "**cancel**" postback gets sent and the subscription expires at the end of the current active period. <span style="font-variant:small-caps;">*(See "'Cancel' Postback call")*</span>
    The cancel action can be reverted by Verotel staff in which case the "**uncancel**" postback informs the webmaster's website and there will be again a rebill at the end of the current rebill period. <span style="font-variant:small-caps;">*(See "'Uncancel' Postback call")*</span>

### <span id="_Ref416961980" class="anchor"><span id="_Toc457482582" class="anchor"></span></span>**Postback summary**

-   "[**initial**](#_"OK_data"_postback_1)" - Successful sale - informs about a successful initial transaction

-   "[**extend**](#_"Extend"_Postback_call_1)" is sent when subscription duration is manually extended either by the webmaster or Verotel support staff

-   "[**expiry**](#_"Expiry"_Postback_call)" is sent when a subscription is terminated and ends.

> Recurring subscription specific postbacks

-   "[**rebill**](#_"Rebill"_Postback_call)" informs about a successful rebill in the case of recurring subscription

-   "[**cancel**](#_"Cancel"_Postback_call)" is sent when the recurring subscription rebill is cancelled by enduser, webmaster or Verotel support. This means that although the subscription might still be active, there will be no more rebills in the future and the subscription will expire at the end of the current period.

-   "[**uncancel**](#_"Uncancel"_Postback_call)" is sent in case the subscription cancel gets reverted by Verotel support.

### Sale status request

> Although it is an optional step, we recommend that you cross check the received data with the Verotel Status service. You need send the Verotel transaction ID or the sale Reference ID (if you have provided one in the "**startorder"** request) to the Verotel status script in order to verify the status of the transaction. Usually, this extra check is performed before the buyer is informed that the transaction was successfully processed. The Verotel Status service can be used anytime after the transaction took place and it will give you information about the current state of the subscription. <span style="font-variant:small-caps;">*(See "FlexPay status page request")*</span>

<span id="_Ref416443043" class="anchor"></span>

Technical details
=================

### <span id="_Ref416784795" class="anchor"><span id="_Toc457482585" class="anchor"></span></span>Constructing subscription "startorder" request

The FlexPay subscription call is used to redirect the buyer to the Verotel Order Page in order to process one-time or recurring payment subscriptions.

The "**startorder**" request for FlexPay purchase consists of number of parameters passed to **"*https://secure.verotel.com/startorder?"*** *for Verotel accounts or* **"*https://secure.billing.creditcard/startorder?"*** *for CardBilling accounts* and is secured by a signature.The "**subscriptionType"** parameter specifies which of the two subscription types is to be created:

-   **"one-time"** subscriptions - simply expire after the time specified in "**period**" parameter.

-   **"recurring"** subscriptions - will attempt to rebill the buyer in order to stay active.
    The initial period can have different price and duration (set via "**trialPeriod**" and "**trialAmount**" parameters) then the following rebill periods (specified in "**period**" and "**priceAmount"** parameters).

| **Parameter**        | **Type**   | **Optional / Mandatory** | **Description**                                                                                                                                                                         |
|----------------------|------------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| backURL              | *string*   | optional                 | URL for redirect after successful transaction. **NOTE:**                                                                                                                                
                                                                Max 255 characters                                                                                                                                                                       
                                                                Supported from version **3.2**                                                                                                                                                           |
| **custom1**          | string     | optional                 | pass-through variable - max 255  printable characters                                                                                                                                   |
| **custom2**          | string     | optional                 | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**          | string     | optional                 | pass-through variable - max 255 printable characters                                                                                                                                    |
| **email**            | string     | optional                 | email of the buyer. If not set, it will be collected on the Order Page                                                                                                                  
                                                                **NOTE**: email is **excluded** from signature calculations                                                                                                                              |
| **name**             | string     | optional                 | name of the subscription. Text is displayed on the order page                                                                                                                           |
| **paymentMethod**    | string     | optional                 | payment method, "**CC**","**DDEU**" or “**BTC**”                                                                                                                                        
                                                                (if not set then buyers can choose from available payment methods)                                                                                                                       
                                                                **Note**:                                                                                                                                                                                
                                                                                                                                                                                                                                                         
                                                                -   **DDEU** is available only in DE, AT, CH, BE, IT, NL, ES and FR and only for "**one-time**"                                                                                          
                                                                                                                                                                                                                                                         
                                                                -   **BTC** is only available for "**one-time**"                                                                                                                                         |
| **period**           | string     | mandatory                | duration in ISO8601 format, for example: P30D, **minimum is 7 days for "recurring" and 2 days for "on-time"**                                                                           |
| **priceAmount**      | number     | mandatory                | amount to be processed in nnn.nn format                                                                                                                                                 |
| **priceCurrency**    | string     | mandatory                | 3 char ISO code, must be one of the Sale currencies (**USD, EUR, GBP, AUD, CAD, CHF, DKK, NOK, SEK**)                                                                                   
                                                                **Note:** only **EUR** is can be used for **DDEU** payment method                                                                                                                        |
| **referenceID**      | string     | optional                 | Merchant's reference identifier. It must be unique if provided                                                                                                                          |
| **shopID**           | number     | mandatory                | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **signature**        | string     | optional                 | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |
| **subscriptionType** | string     | mandatory                | "**one-time**" or "**recurring**"                                                                                                                                                       
                                                                **Note**: **DDEU** and **BTC** only support "**one-time**"                                                                                                                               |
| **trialAmount**      | number     | optional                 
                                     **recurring only**        | amount to be processed in nnn.nn format for the initial trial period, **minimum is 2 days**                                                                                             |
| **trialPeriod**      | string     | optional                 
                                     **recurring only**        | duration in ISO8601 format, for example: P30D                                                                                                                                           |
| **type**             | string     | mandatory                | "**subscription**"                                                                                                                                                                      |
| **version**          | number     | mandatory                | version of the flexpay call, "**3.2**" for this                                                                                                                                         
                                                                version                                                                                                                                                                                  |

<span id="_Ref416443254" class="anchor"></span>

**Example "startorder" request:**

> *https://secure.verotel.com/startorder?name=1+Month+recurring+Subscription&period=P1M&priceAmount=29.99&priceCurrency=USD&shopID=64233&type=subscription&subscriptionType=recurring&trialAmount=10&trialPeriod=P7D&version=3.2&signature=a1eaced551d406f0227e32759e743c6b5269f7e3*

Opens the Order Page for sale which will be recurring every 1 month and has a 7 day trial period:

<img src="./media/image8.png" width="601" height="261" />

### <span id="_Ref416876226" class="anchor"><span id="_Toc457482586" class="anchor"></span></span>Data posted to success URL upon the FlexPay Subscription transaction (OK data)

After a successful transaction, the buyer is redirected to a nominated "Success URL" or to URL defined in **backURL** parameter and a set of data describing the sale is sent along as HTTP parameters.

| **Parameter**                     | **Type** | **Description**                                                                                                                                                                         |
|-----------------------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**                        | *number* | website id                                                                                                                                                                              |
| **type**                          | *string* | "**subscription**"                                                                                                                                                                      |
| **subscriptionType**              | *string* | "**one-time**" or "**recurring**"                                                                                                                                                       |
| **event**                         | *string* | "**initial**"                                                                                                                                                                           |
| **referenceID**                   | *string* | Merchant's reference identifier if provided.                                                                                                                                            |
| **saleID**                        | *number* | identifier of the sale in the Verotel system                                                                                                                                            |
| **priceAmount**                   | *number* | amount to be processed (max 2 decimal places, stripped zeroes)                                                                                                                          |
| **priceCurrency**                 | *string* | 3 char ISO code of the Sale currency                                                                                                                                                    |
| **period**                        | *number* | subscription duration in ISO8601 format                                                                                                                                                 |
| **trialAmount**                   | *number* | amount to be processed (max 2 decimal places, stripped zeroes) for the initial trial period                                                                                             |
| **trialPeriod**                   | *string* | duration in ISO8601 format                                                                                                                                                              |
| **expiresOn** or **nextChargeOn** | *date*   | date of next rebill or expiry date \[yyyy-mm-dd\]                                                                                                                                       
                                                e.g "2015-04-24"                                                                                                                                                                         |
| **custom1**                       | *string* | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom2**                       | *string* | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**                       | *string* | pass-through variable - max 255 printable characters                                                                                                                                    |
| **paymentMethod**                 | *string* | used payment method                                                                                                                                                                     |
| **signature**                     | *string* | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

<span id="_"OK_data"_postback" class="anchor"></span>

### <span id="_"OK_data"_postback_1" class="anchor"><span id="_Ref416877367" class="anchor"><span id="_Toc457482587" class="anchor"></span></span></span>'OK data' postback call

OK data postback is sent to the postback URL immediately after the sale has been processed.

OK data is sent only for successfully approved transactions. The data in the postback provide essential information about the sale. If more information is needed, for example billing address or email address of the buyer, the merchant should query the [status  page](#_FlexPay_status_page).

**Important**: The Verotel system expects "**OK**" response otherwise an automated refund will be issued.

| Parameter                     | Type     | Description                                                                                                                                                                             |
|-------------------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**                    | number   | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **type**                      | string   | "**subscription**"                                                                                                                                                                      |
| **subscriptionType**          | string   | "**one-time**" or "**recurring**"                                                                                                                                                       |
| **event**                     | string   | "**initial**"                                                                                                                                                                           |
| **referenceID**               | string   | merchant reference identifier. It must be unique if provided                                                                                                                            |
| **saleID**                    | number   | identifier of the sale in the Verotel system                                                                                                                                            |
| **priceAmount**               | number   | amount to be processed (max 2 decimal places, stripped zeroes)                                                                                                                          |
| **priceCurrency**             | string   | 3 char ISO code of the Sale currency                                                                                                                                                    |
| **period**                    | number   | duration in ISO8601 format, for example P30D                                                                                                                                            |
| **trialAmount**               | number   | amount to be processed (max 2 decimal places, stripped zeroes)                                                                                                                          |
| **trialPeriod**               | string   | duration in ISO8601 format, for example P30D                                                                                                                                            |
| **expiresOn or nextChargeOn** | date     | date when the cancelled or one-time subscription expires, or date of the next planned rebill \[yyyy-mm-dd\]                                                                             
                                            e.g "2015-04-24"                                                                                                                                                                         |
| **custom1**                   | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom2**                   | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**                   | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **paymentMethod**             | string   | payment method used for the payment, "**CC**", "**DDEU**" or "**BTC**"                                                                                                                  |
| **signature**                 | string   | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

### <span id="_"Rebill"_Postback_call" class="anchor"><span id="_Ref416784981" class="anchor"><span id="_Toc457482588" class="anchor"></span></span></span>'Rebill' Postback call

Rebill postback call is sent to the merchant's URL immediately after a successful rebill transaction.

| **Parameter**         | **Type** | **Description**                                                                                                                                                                         |
|-----------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**            | number   | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **type**              | string   | "**subscription**"                                                                                                                                                                      |
| **subscriptionType**  | string   | "**recurring**"                                                                                                                                                                         |
| **event**             | string   | "**rebill**"                                                                                                                                                                            |
| **referenceID**       | string   | Merchant's reference identifier if provided                                                                                                                                             |
| **saleID**            | number   | identifier of the sale in the Verotel system                                                                                                                                            |
| **amount**            | number   | amount to be processed (max 2 decimal places, stripped zeroes)                                                                                                                          |
| **currency**          | string   | 3 char ISO code of the Sale currency                                                                                                                                                    |
| **nextChargeOn**      | date     | date of the next planned rebill \[yyyy-mm-dd\]                                                                                                                                          
                                    e.g "2015-04-24"                                                                                                                                                                         |
| **subscriptionPhase** | string   | "**normal**" (or "**discounted**" if cancel discount was accepted - not yet supported)                                                                                                  |
| **custom1**           | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom2**           | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**           | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **paymentMethod**     | string   | payment method used for the payment - "**CC**" (DDEU and BTC only support one-time)                                                                                                     |
| **signature**         | string   | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

### <span id="_"Cancel"_Postback_call" class="anchor"><span id="_Ref416784939" class="anchor"><span id="_Toc457482589" class="anchor"></span></span></span>'Cancel' Postback call

Cancel postback call is sent to the merchant's URL after the subscription is cancelled by the buyer, merchant, Verotel support or by the system.

| **Parameter**         | **Type** | **Description**                                                                                                                                                                         |
|-----------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**            | number   | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **type**              | string   | "**subscription**"                                                                                                                                                                      |
| **subscriptionType**  | string   | "**recurring**"                                                                                                                                                                         |
| **event**             | string   | "**cancel**"                                                                                                                                                                            |
| **referenceID**       | string   | merchant reference identifier if  provided                                                                                                                                              |
| **saleID**            | number   | identifier of the sale in the Verotel system                                                                                                                                            |
| **expiresOn**         | date     | date when the cancelled subscription expires \[yyyy-mm-dd\]                                                                                                                             
                                    e.g "2015-04-24"                                                                                                                                                                         |
| **subscriptionPhase** | string   | "**trial**", "**normal**" (or "**discounted**" if cancel discount was accepted - not yet supported)                                                                                     |
| **cancelledBy**       | string   | "**user**", "**support**", "**merchant**", or "**system**"                                                                                                                              |
| **custom1**           | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom2**           | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**           | string   | pass-through variable - max 255 printable characters                                                                                                                                    |
| **signature**         | string   | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

### <span id="_"Uncancel"_Postback_call" class="anchor"><span id="_Ref416785071" class="anchor"><span id="_Toc457482590" class="anchor"></span></span></span>'Uncancel' Postback call

Occasionally, buyers wish to revert cancellation of their subscription. Uncancel can be done only by Verotel support. The postback call is sent to the merchant's postback URL immediately after the subscription was uncancelled.

| **Parameter**         | **Type**   | **Description**                                                                                                                                                                         |
|-----------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**            | number     | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **type**              | string     | "**subscription**"                                                                                                                                                                      |
| **subscriptionType**  | string     | "**recurring**"                                                                                                                                                                         |
| **event**             | string     | "**uncancel**"                                                                                                                                                                          |
| **referenceID**       | string     | merchant reference identifier. It must be unique if  provided                                                                                                                           |
| **saleID**            | number     | identifier of the sale in the Verotel system                                                                                                                                            |
| **nextChargeOn**      | date       | date of the next planned rebill                                                                                                                                                         |
| **subscriptionPhase** | string     | "**trial**", "**normal**" (or "**discounted**" if cancel discount was accepted - not yet supported)                                                                                     |
| **uncancelledBy**     | string     | "**support**"                                                                                                                                                                           |
| **custom1**           | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom2**           | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**           | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **signature**         | string     | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

<span id="_"Extend"_Postback_call" class="anchor"></span>

### <span id="_"Extend"_Postback_call_1" class="anchor"><span id="_Toc457482591" class="anchor"></span></span>'Extend' Postback call

Merchant or Verotel support may grant extra days to an active subscription. This means that the expiration date or the date of the next planned rebill gets shifted by number of days to the future. The extend postback is then sent to merchant's postback URL to notify the merchant about that the subscription got extended.

**Please note that the extend postback is also sent when the merchant has "Rebill-retry" enabled** and the first rebill is declined. In such situation the system extends the subscription as if the rebill was approved (sends the extend postback) and rebill retries are scheduled. If any of the retries is successful the subscription continues normally. If the last rebill retry fails then the subscription gets terminated early.

| **Parameter**                 | **Type**   | **Description**                                                                                                                                                                         |
|-------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**                    | number     | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **type**                      | string     | "**subscription**"                                                                                                                                                                      |
| **subscriptionType**          | string     | "**one-time**" or "**recurring**"                                                                                                                                                       |
| **event**                     | string     | "**extend**"                                                                                                                                                                            |
| **referenceID**               | string     | merchant reference identifier if provided                                                                                                                                               |
| **saleID**                    | number     | identifier of the sale in the Verotel system                                                                                                                                            |
| **nextChargeOn or expiresOn** | date       | date when cancelled or one-time subscription expires, or date of the next planned rebill \[yyyy-mm-dd\]                                                                                 
                                              e.g "2015-04-24"                                                                                                                                                                         |
| **subscriptionPhase**         | string     | "**trial**", "**normal**" (or "**discounted**" if cancel discount was accepted - not yet supported)                                                                                     |
| **custom1**                   | string     | pass-through variable - max 255 printable  characters                                                                                                                                   |
| **custom2**                   | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**                   | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **signature**                 | string     | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

### <span id="_"Expiry"_Postback_call" class="anchor"><span id="_Ref416784877" class="anchor"><span id="_Toc457482592" class="anchor"></span></span></span>'Expiry' Postback call

Expiry postback call is sent to the merchant's postback URL when the subscription gets terminated. The reason for the termination could be the end of a cancelled subscription, declined rebill transaction, refund, chargeback or termination by Verotel support or the merchant.

| **Parameter**        | **Type**   | **Description**                                                                                                                                                                         |
|----------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **shopID**           | number     | numerical ID of the shop or website in the Verotel system                                                                                                                               |
| **type**             | string     | "**subscription**"                                                                                                                                                                      |
| **subscriptionType** | string     | "**recurring**" or "**one-time**"                                                                                                                                                       |
| **event**            | string     | "**expiry**"                                                                                                                                                                            |
| **referenceID**      | string     | Merchant's reference identifier if provided                                                                                                                                             |
| **saleID**           | number     | identifier of the sale in the Verotel system                                                                                                                                            |
| **custom1**          | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom2**          | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **custom3**          | string     | pass-through variable - max 255 printable characters                                                                                                                                    |
| **signature**        | string     | security token to verify the integrity of the postback data (<span style="font-variant:small-caps;">*see*</span> <span style="font-variant:small-caps;">*Calculating signature*</span>) |

<span id="_Ref416786042" class="anchor"></span>

### <span id="_FlexPay_status_page" class="anchor"><span id="_Ref416876351" class="anchor"><span id="_Toc457482593" class="anchor"></span></span></span>FlexPay status page request

A status of a sale made with a FlexPay API can be reviewed by querying the status page. Status page provides complete information about the sale, the buyer, and its status.

Status request URL**:** "**https:// secure.verotel.com/status/order?**" (*Verotel*) or "**https://secure.billing.creditcard/status/order?**" (*CardBilling*) followed by parameters in the table bellow:

| **GET parameters in response** | **Description**                                                                                                                                                                 |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **version**                    | Version of the Verotel Purchase OrderPage protocol.                                                                                                                             
                                  Currently "**1**" , "**2**", "**3**" or "**3.2**"                                                                                                                                |
| **shopID**                     | numerical ID of the website or shop in Verotel system                                                                                                                           |
| **referenceID (optional)**     | Merchant's reference identifier if provided (referenceID OR saleID must be posted - NOT BOTH)                                                                                   |
| **saleID                       
 (optional)**                    | Verotel saleID identifier (referenceID OR saleID must be posted - NOT BOTH)                                                                                                     |
| **signature**                  | SHA-1 hash generated on data listed above and Merchant's private key stringsha1\_hex(signatureKey + ":referenceID=" + referenceID + ":saleID=" + saleID + ":shopID=" + shopID + 
                                  ":version=" + version)                                                                                                                                                           |

**
Example**:

> https://secure.verotel.com/status/order?version=3.2&shopID=64233&saleID=7285297&signature=daaa46972dfce10dd68c8230d6c64259e60d60db

### Flexpay Subscription Status response:

The date returned to the status request is in plain-text and contains lines with parameterName, colon, parameterValue:

| **Output parameter name**     | **Description**                                                                                                                               |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **response**                  | search response code:                                                                                                                         
                                 "**FOUND**" - purchase record found and returned                                                                                               
                                 "**NOTFOUND**" - purchase not found                                                                                                            
                                 "**ERROR**" - error (see 'error' key)                                                                                                          |
| **description**               | Product description text                                                                                                                      |
| **error**                     | error message (for response=ERROR)                                                                                                            |
| **expired**                   | **"yes"** or "**no"**                                                                                                                         |
| **saleID**                    | a unique identifier of the transaction in Verotel System                                                                                      |
| **shopID**                    | numerical ID of the website or shop in Verotel system                                                                                         |
| **paymentMethod**             | an identifier of payment method that was used for the transaction. Currently can be "**Credit Card**", "**Direct Debit EU**" or "**Bitcoin**" |
| **priceAmount**               | amount to be processed (max 2 decimal places, stripped zeroes)                                                                                |
| **priceCurrency**             | 3 char ISO code of the Sale currency                                                                                                          |
| **period**                    | duration in ISO8601 format, for example: P30D                                                                                                 |
| **referenceID**               | Merchant's reference identifier if provided                                                                                                   |
| **subscriptionType**          | **"recurring"** or "**one-time"**                                                                                                             |
| **subscriptionPhase**         | "**trial**", "**normal**" or "**discounted**"                                                                                                 |
| **type**                      | "**subscription**"                                                                                                                            |
| **name**                      | name of the buyer                                                                                                                             |
| **email**                     | email address of the buyer                                                                                                                    |
| **country**                   | selected or detected country ISO code (ISO 3166-1-alpha-2 code)                                                                               |
| **expiresOn or nextChargeOn** | date when the cancelled or one-time subscription expires, or date of the next planned rebill \[dd-mmm-yyyy hh:mm:ss\]                         
                                 e.g. ***16-APR-2014 09:20:23***                                                                                                                |
| **cancelled**                 | **yes**/**no**                                                                                                                                |
| **cancelledOn**               | date of cancel \[dd-mmm-yyyy hh:mm:ss\]                                                                                                       
                                 e.g. ***16-APR-2014 09:20:23***                                                                                                                |
| **cancelledBy**               | **"user,** "**support"**, "**merchant"** or "**system**"                                                                                      |
| **discountPrice**             | if cancel discount was accepted, the price after discount                                                                                     |
| **createdOn**                 | Timestamp of sale creation (dd-mmm-yyyy hh:mm:ss)                                                                                             
                                 e.g. ***16-APR-2014 09:20:23***                                                                                                                |
| **saleResult**                | purchase processing result ("**APPROVED**")                                                                                                   |
| **billingAddr\_fullName**     | billing address: full name field value                                                                                                        |
| **billingAddr\_company**      | billing address: company field value                                                                                                          |
| **billingAddr\_addressLine1** | billing address: 1st line field value                                                                                                         |
| **billingAddr\_addressLine2** | billing address: 2nd line field value                                                                                                         |
| **billingAddr\_city**         | billing address: city name                                                                                                                    |
| **billingAddr\_zip:**         | billing address: zip code / postal code                                                                                                       |
| **billingAddr\_state**        | billing address: US state code (ISO 3166-2)                                                                                                   |
| **billingAddr\_country**      | billing address: country ISO code (ISO 3166-1-alpha-2 code)                                                                                   |

**Example response:**

response: FOUND

shopID: 64233

paymentMethod: Credit Card

priceAmount: 51.20

priceCurrency: EUR

period: P1M

trialAmount: 2.95

trialPeriod: P3D

type:  subscription

subscriptionType: recurring

description: some description of product

referenceID: AX62362I3

saleID: 13029033

createdOn: 27-DEC-2014 03:22:12

saleResult: APPROVED

name: John Black

email: black@example.com

country: GB

subscriptionPhase: trial

expired: no

expiresOn: 30-DEC-2015

cancelled: yes

cancelledOn: 28-DEC-2014

cancelledBy: user

discountPrice: 3.95

billingAddr\_fullName: John Black

billingAddr\_company:

billingAddr\_addressLine1: Longstreet 3782/13

billingAddr\_addressLine2:

billingAddr\_city: London

billingAddr\_zip: 73811

billingAddr\_state:

billingAddr\_country: GB

<span id="_Ref416431762" class="anchor"><span id="_Toc457482595" class="anchor"></span></span>Calculating signature
-------------------------------------------------------------------------------------------------------------------

The signature used in FlexPay requests and postbacks is calculated as SHA-1 hash (hexadecimal output) from the request parameters.

The first parameter has to be your signatureKey, followed by the parameters ordered alphabetically by their names.

Optional arguments that are used (have value) must be contained in the signature calculation. Optional arguments that are not used must not be contained in the signature calculation.

The email parameter in "**startorder**" request is not included in the signature calculations.

It is mandatory to convert arguments values into UTF-8 before computing the signature.

**e.g.**

signature = sha1\_hex( signatureKey + ":name=" + name + ":period=" + period + ":priceAmount=" + priceAmount + ":priceCurrency=" + priceCurrency + ":referenceID=" + referenceID + ":shopID=" + shopID + ":subscriptionType=" + subscriptionType + ":type=" + type + ":version=" + version )

**Example calculation:**

| Parameter          | Value                          |     |
|--------------------|--------------------------------|-----|
| (signatureKey)     | BddJxtUBkDgFB9kj7Zwguxde4gAqha |     |
| name               | 1 Month Subscription           |     |
| period             | P1M                            |     |
| priceAmount        | 9.99                           |     |
| priceCurrency      | USD                            |     |
| custom1            | xxyyzz                         |     |
| *subscriptionType* | one-time                       |     |
| *type*             | recurring                      |     |
| *version*          | 3.2                            |     |

signature = sha1\_hex *(BddJxtUBkDgFB9kj7Zwguxde4gAqha:custom1=xxyyzz:name=1 Month Subscription:period=P1M:priceAmount=9.99:priceCurrency=USD:shopID=64233:subscriptionType=one-time:type=subscription:version=3.2) =&gt; b0a884d46028350de6b92497e45f83f226913368*

**
**

**The FlexPay subscription request then is:
***https://secure.verotel.com/startorder?custom1=xxyyzz&custom2=12345&name=1+Month+Subscription&paymentMethod=CC&period=P1M&priceAmount=9.99&priceCurrency=EUR&referenceID=345245245524&shopID=64233&subscriptionType=recurring&trialAmount=5.00&trialPeriod=P3D&type=subscription&version=3.2&signature=11d30a8c28d25ace0de23cc1ddc174e596227c3e*

Verotel IP addresses used postbacks
-----------------------------------

The latest list of Verotel IPs is available here: <http://www.verotel.com/static/nats/proxy-ips.txt>

<span id="_Toc450658241" class="anchor"></span>195.20.32.202

217.115.203.18

89.187.131.244

 Testing postbacks
------------------

For developers there is a tool available in the Control Center for generating postback calls. The “Test FlexPay postbacks” tool is available on FlexPay website detail:

<img src="./media/image9.png" width="493" height="111" />

This tool allows developers to define Purchase Ok Data postback parameters, send the postback to the website postback URL and view the postback result.

<img src="./media/image10.png" width="194" height="225" />
