This document sample provides instructions on how to view and retrieve the Stripe balance using the Stripe API capabilities.

# How to use the Stripe API to view and retrieve Stripe balance
[Stripe](https://stripe.com/en-gb-us) is an online payment processing and credit card processing platform for businesses of all sizes. You can integrate with its functionality by using a specific program application interface (API).

The Stripe API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer) that has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

In this document, you may learn how to use the Stripe API to integrate with the **Retrieve balance** functionality. For that purpose, you need to:

* [Sign in to your Stripe account](https://github.com/ozhup/api_documentation_writing_sample/wiki/Stripe-API:-document-sample#sign-in-to-your-stripe-account)
* [Get the API keys](https://github.com/ozhup/api_documentation_writing_sample/wiki/Stripe-API:-document-sample#get-the-api-keys)
* [Investigate the functionality](https://github.com/ozhup/api_documentation_writing_sample/wiki/Stripe-API:-document-sample#investigate-the-functionality)
* [Send API request](https://github.com/ozhup/api_documentation_writing_sample/wiki/Stripe-API:-document-sample#what-requests-you-can-send) 
* [Receive API responses](https://github.com/ozhup/api_documentation_writing_sample/wiki/Stripe-API:-document-sample#what-responses-you-can-get)


_Note:_ You can use the Stripe API in test mode, which doesn’t affect your live data or interact with the banking networks. The API key you use to authenticate the request determines whether the request is in live mode or test mode.

_Note:_ The Stripe API doesn’t support bulk updates. You can work on only one object per request.

# Sign in to your Stripe account
To start using the Stripe API, you need to create or sign in to your account:
* If you don't have an account yet, open the [Stripe](https://stripe.com/en-gb-us) website and select the **Sign in** button in the upper-right corner. Then point out your email and password in the corresponding fields and follow further instructions.
* If you already have your account, select the **Log in** button in the upper-left corner of the [Stripe](https://stripe.com/en-gb-us) website.

Note: You can begin using your Stripe account in the test mode as soon as you create it. In the test mode, you can simulate all of Stripe’s features without moving real money. To accept real payments, you need to first [activate](https://stripe.com/docs/payments/account/activate) your account.

# Get the API keys 
You can authenticate your request by using the Stripe [API keys](https://stripe.com/docs/keys). To get your key:
1. Go to the [Stripe Dashboard](https://stripe.com/login?redirect=/account/apikeys)
1. Type **API keys** in the search field at the top of the window. 
1. Select **Developers > API keys**. The **API keys** page opens and you gain access to a **Publishable**, **Secret**, or **Restricted** key.  
1. Choose the appropriate key by using the recommendation from the Stripe [API keys documentation](https://stripe.com/docs/keys).
1. If you need to use the **Secret key**, select the **Reveal the key** button and click on the link to copy it.
1. If you need to use the **Publishable** or the **Restricted** key, click on the corresponding link to copy it.
# Investigate the functionality
The **Balance** functionality allows users to:
* View the Stripe balance
* Retrieve the Stripe balance and transaction history (charges, payouts, and so on).
The available and pending amounts for each currency are broken down further by payment source types.
# Send requests and receive responses
## What requests you can send
**To view the Stripe balance**, send the following request:

Method: `GET`

Endpoint: `/v1/balance`

Parameters:
* `available` (array of objects) — available funds that you can transfer or pay out automatically by Stripe.
* `pending` (array of objects) — funds that aren’t available in the balance yet.
* `object` (string) — the type of the object.
* `instant`_available (nullable array of objects) — funds that you can pay out using Instant Payouts.
* `issuing` (nullable object) — funds that you can spend on your Issue card.
* `livemode` (boolean) — has the value `true` if the object exists in live mode or the value `false` if the object exists in test mode.

**To retrieve the Stripe balance**, use the same authentication that was chosen to make the request. 

For example:

`GET/v1/balance` 

`1  curl https://api.stripe.com/v1/balance \`

`2  -u "sk_test_51OTOAtAYQqs0PiLqH0iSbATAl1Lbetx6LbiKRNyIvH73NStc3f8hMQrXoPihPWrjHDgEVnCmVnQYF7G9pOLZr6Wp00aUaREppH:"`
## What responses you can get
In the API response you can view the balance state of the authenticated account.

The example of the **successful response**:

**Status code: 200 (OK)**

`{`
 
`"available": [`
  
`{`
  
 `"amount": -88551822,`
   
`"currency": "ullamco cillum",`
   
`"source_types": {`
    
`"bank_account": -14779924,`
    
`"card": 68239090,`
    
`"fpx": 12003315`
   
`}`
  
`},`
  
`{`
  
 `"amount": 75436677,`
   
`"currency": "in qui exercitation voluptate",`
  
 `"source_types": {`
   
 `"bank_account": 76475850,`
    
`"card": -45296112,`
    
`"fpx": 4754805`
  
 `}`
  
`}`

 `],`
 
`"livemode": true,`
 
`"object": "balance",`
 
`"pending": [`
 
 `{`
   
`"amount": -9369851,`
  
 `"currency": "do nostrud deserunt exercitation",`
   
`"source_types": {`
    
`"bank_account": -34952097,`
    
`"card": -51844425,`
   
 `"fpx": -31214570`
   
`}`
  
`},`
 
 `{`
   
`"amount": -39530612,`
   
`"currency": "consectetur",`
  
 `"source_types": {`
   
 `"bank_account": 71213802,`
   
 `"card": -954015,`
   
 `"fpx": -61437910`
   
`}`
 
 `}`
 
`],`
 
`"connect_reserved": [`
  
`{`
  
 `"amount": 71487480,`
  
 `"currency": "minim ullamco i",`
  
 `"source_types": {`
   
 `"bank_account": 70475442,`
  
  `"card": 61702386,`
  
  `"fpx": 37559047`
  
 `}`
 
 `},`
 
 `{`
  
 `"amount": -32435879,`
  
 `"currency": "aliquip reprehenderit aute",`
  
 `"source_types": {`
   
 `"bank_account": 49434256,`
   
 `"card": 66354342,`
   
 `"fpx": -86410660`
  
 `}`
 
 `}`

 `],`
 
`"instant_available": [`
 
 `{`
  
 `"amount": 95426149,`
  
 `"currency": "id irure in consequat quis",`
   
`"source_types": {`
   
 `"bank_account": -69576702,`
    
`"card": 38087639,`
   
 `"fpx": 18818106`
  
 `}`
 
 `},`
 
 `{`
  
 `"amount": 12817045,`
  
 `"currency": "mollit Duis occaecat",`
   
`"source_types": {`
    
`"bank_account": 45969211,`
    
`"card": -2494554,`
    
`"fpx": 11780788`
  
 `}`
 
 `}`

 `],`
 
`"issuing": {`
  
`"available": [`
   
`{`
   
 `"amount": -28046428,`
   
 `"currency": "dolor",`
   
 `"source_types": {`
   
  `"bank_account": 86604445,`
   
  `"card": 54579303,`
    
 `"fpx": -30971311`
   
 `}`
 
  `},`
 
  `{`
  
  `"amount": 98937310,`
 
   `"currency": "fugiat nostrud",`
  
  `"source_types": {`
   
  `"bank_account": -5929238,`
    
 `"card": -15641764,`
   
  `"fpx": -10200105`
  
  `}`
   `}`

The example of the **error response**:

**Status code: 500 (Internal server error)**

`{`
 
`"error": {`
 
 `"type": "authentication_error",`
  
`"charge": "eiusmod adipisicing sunt",`
  
`"code": "cillum velit sed",`
 
 `"decline_code": "sit nulla ipsum",`
 
 `"doc_url": "sed dolor ullamco",`
  
`"message": "dolor esse enim",`
  
`"param": "labor",`
  
`"payment_intent": {`
  
 `"amount": 99195018,`
  
 `"capture_method": "manual",`
  
 `"confirmation_method": "manual",`
  
 `"created": -72111949,`
   
`"currency": "sed et ea reprehenderit ex",`
   
`"id": "sed",`
   
`"livemode": false,`
   
`"object": "payment_intent",`
   
`"payment_method_types": [`
   
 `"in ut occaecat laboris eu",`
   
 `"Lorem aute id adipisicing"`
   
`],`
   
`"status": "succeeded",`
   
`"amount_capturable": 47687871,`
   
`"amount_received": -90027746,`
   
`"application": "dolor fugiat ad",`
   
`"application_fee_amount": 12693473,`
   
`"canceled_at": -47346623,`
   
`"cancellation_reason": "requested_by_customer",`
   
`"charges": {`
    
`"data": [`
    
 `{`
    
  `"amount": 56663983,`
      
`"amount_captured": 89296541,`
      
`"amount_refunded": -51117229,`
      
`"billing_details": {`
      
 `"value": "<Error: Too many levels of nesting to fake this schema>"`
      
`},`
      
`"captured": false,`
     
 `"created": -68291089,`
      
`"currency": "sint in",`
      
`"disputed": true,`
     
 `"id": "aliquip reprehenderit ad",`
     
 `"livemode": false,`
     
 `"metadata": {},`
      
`"object": "charge",`
      
`"paid": false,`
    
  `"refunded": true,`
     
 `"refunds": {`
       
`"data": {`
       
 `"value": "<Error: Too many levels of nesting to fake this schema>"`
       `}`