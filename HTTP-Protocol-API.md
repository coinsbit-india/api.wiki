- [HTTP Protocol API](#http-protocol-api) 

  - [HTTP Authorization](#http-authorization)
  - [Return Codes of Errors](#return-codes-of-errors)
  - [Public Data Methods](#public-data-methods)
    - [List of Public Pairs](#list-of-public-pairs)
    - [Specific Public Ticker Data](#specific-public-ticker-data)
    - [List of Order Book](#list-of-order-book)
    - [Market History Data](#market-history-data)
    - [Public Pair List](#public-pair-list)
    - [Depth List](#depth-list)
    - [List of Graphic Data KLine](#list-of-graphic-data-kline)
 
  - [Private Data Methods](#public-data-methods)
    - [Create new Limit Order](#create-new-limit-order)
    - [Cancel Order](#cancel-order)
    - [My Active Orders](#my-active-orders)
    - [My All Trade Balances](#my-all-trade-balances)
    - [My Specific Trade Balance](#my-specific-trade-balance)
    - [Get My Order Info](#get-my-order-info)
    - [My Order History](#my-order-history)



# HTTP Protocol API

  <details open>
  <summary>
  </summary>

**Public Methods:**

This method provides information via `GET`. The response will return all the information that was posted by the platform. To obtain private information, use the same methods via `POST` as an authorized user using api keys.


- [List of Public Pairs](#list-of-public-pairs) - returns the history of trades for all public pairs - used for tracking to compare prices in the market, control positions for many markets at once.
- [Specific Public Ticker Data](#specific-public-ticker-data) - returns the trading history for a specific selected pair - used to track a specific pair and track its key characteristics.
- [List of Order Book](#list-of-order-book) - Returns all positions for a specific market for all orders of the order book in the selected direction with pagination - used for full monitoring of the order book status, its changes, evaluation of its placed orders and their priority.
- [Market History Data](#market-history-data) - returns the history of trading on the market - used to track your own or someone else's executed orders, trading dynamics, control over buying / selling.
- [Public Pair List](#public-pair-list) - returns all public pairs - used to track new pairs, monitor pairs for MM.
- [Depth List](#depth-list) - returns data on the order book with pagination for a specific pair - used to track the depth of the order book, control placed orders, monitor the market in light mode.
- [List of Graphic Data KLine](#list-of-graphic-data-kline) - returns data on charts - is used to create personal charts, control market trends.


**Public Methods Via `POST`:**

First of all to use `POST` methods check how to made [HTTP Authorization](#http-authorization)
Use next methods via `POST` and obtain full information:

- [List of Public Pairs](#list-of-public-pairs)
- [Specific Public Ticker Data](#specific-public-ticker-data)
- [List of Order Book](#list-of-order-book)
- [Market History Data](#market-history-data)
- [Public Pair List](#public-pair-list)
- [Depth List](#depth-list)
- [List of Graphic Data KLine](#list-of-graphic-data-kline)


**Private Methods:**

All of this methods can be use only with `POST`. Before using check [HTTP Authorization](#http-authorization)


- [Create new Limit Order](#create-new-limit-order) - used to create a Limit Order with the specified parameters, if successful, returns information about the placed order.
- [Create new Market Order](#create-new-market-order) - is used to create a Market Order with the specified parameters; if successful, it returns information about the placed order.
- [Cancel Order](#cancel-order) - used to close the placed Limit Order with the ID of the placed order, if successful, returns information about the closed order.
- [My Active Orders](#my-active-orders) - used to obtain information on the user's active orders, if successful, it returns a list of active orders.
- [My All Trade Balances](#my-all-trade-balances) - returns the entire list of user balances - used to control all balances.
- [My Specific Trade Balance](#my-specific-trade-balance) - returns the balance for the specified coin - used to control a specific coin, as a faster alternative to the first method.
- [Get My Order Info](#get-my-order-info) - returns information about a specific order of a specific user - used to track the status of an order.
- [My Order History](#my-order-history)- returns the history of orders, it is used to generate reports, control orders and executed orders.



</details>


## HTTP Authorization


Follow 5 simple steps to use private methods:

* Before authorization, you need to log in to https://coinsbit.in/login or register if the user has not yet been created https://coinsbit.in/register.
* After authorization, you need to go to https://coinsbit.in/user/security-main and activate 2-factor authentication.
* After enabling 2-factor authentication, you need to go to the API manager to create API keys that will be required for authorization in the API https://coinsbit.in/user/api.
* To create keys, click Add Key and the 1st package of keys for connecting the API will be created. Key packages can be up to 5 pieces.
* Before using the apkey, they must be activated - for this, on the created package, click on the switch which will switch them to the "Active" state.


Each package will contain 3 keys:
apiKey - public key
apiSecret - private key
weKey - key for websockets




**Important!**

  `nonce` - used as a parameter to protect against DDoS attacks and an excessive number of API requests. This parameter is most often used through a timestamp with a minimum step per second. Each next request must be greater than the next one in the `nonce` parameters.



Let's look at a few examples of authorization in different development languages:

**PHP**
  <details  open>
  <summary>
  </summary>
  
  
```php
use GuzzleHttp\Client;

public function callApi()
{
    $apiKey = '';
    $apiSecret = '';
		$request = ''; // /api/v1/order/new
    $baseUrl = 'https://api.coinsbit.in';

    $data = [
        'request' => $request,
        'nonce' => (string)\Carbon\Carbon::now()->timestamp,
    ];

    $completeUrl = $baseUrl . $request;
    $dataJsonStr = json_encode($data, JSON_UNESCAPED_SLASHES);
    $payload = base64_encode($dataJsonStr);
    $signature = hash_hmac('sha512', $payload, $apiSecret);

    $client = new Client();
    try {
        $res = $client->post($completeUrl, [
            'headers' => [
                'Content-type' => 'application/json',
                'X-TXC-APIKEY' => $apiKey,
                'X-TXC-PAYLOAD' => $payload,
                'X-TXC-SIGNATURE' => $signature
            ],
            'body' => json_encode($data, JSON_UNESCAPED_SLASHES)
        ]);
    } catch (\Exception $e) {
        return response()->json(['error' => $e->getMessage()]);
    }

    return response()->json(['result' => json_decode($res->getBody()->getContents())]);
}
```
</details>

**Nest.js or Node.js**
  <details  open>
  <summary>
  </summary>
  
  
```javascript

import { HttpService, Injectable } from '@nestjs/common';
import * as crypto from 'crypto';
import { AxiosResponse } from 'axios';

export interface InvoicePayload {
  success: boolean;
  message: string;
  result: {
    invoice: string;
    redirect_link: string;
    ticker: string;
    payment_method: string | null;
    invoiceAmount: string;
    success_url: string | null;
    error_url: string | null;
    order_number: string;
    callback_url: string | null;
  };
  code: number;
}

@Injectable()
export class PaymentService {
  constructor(private http: HttpService) {}
  createInvoice(): Promise<AxiosResponse<InvoicePayload>> {
    const now = Date.now();
    const input = {
      callback_url: 'https://callback.url',
      success_url: 'https://google.com/',
      error_url: 'https://google.com/',
      invoiceAmount: '100',
      order_number: 'test',
      request: '/api/v1/merchant/ipn_create',
      ticker: 'ETH',
      nonce: now,
    };
    const secret = '';
    const apiKey = '';
    const baseUrl = 'https://api.coinsbit.io';
    const payload = JSON.stringify(input, null, 0);
    console.log(payload);
    const jsonPayload = Buffer.from(payload).toString('base64');
    const encrypted = crypto.createHmac('sha512', secret).update(jsonPayload).digest('hex');
    return this.http
      .post<InvoicePayload>(`${baseUrl}/api/v1/merchant/ipn_create`, input, {
        headers: {
          'Content-type': 'application/json',
          'X-TXC-APIKEY': apiKey,
          'X-TXC-PAYLOAD': jsonPayload,
          'X-TXC-SIGNATURE': encrypted,
        },
      })
      .toPromise();
  }
}

```
  </details>

**JAVA (with RestAssured)**
<details  open>
  <summary>
  </summary>

```java


import io.restassured.builder.RequestSpecBuilder;
import io.restassured.specification.RequestSpecification;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.util.Base64;
import java.util.Formatter;

import static io.restassured.RestAssured.given;

public class AuthencationRA {

    private static final String REQUEST_URL = "https://api.coinsbit.io";
    private static final String API_PATH = "/api/v1/account/balance";

    private static final String API_KEY = " ";
    private static final String API_SECRET = " ";


    public static void main(String[] args) throws Exception {
/*
        for example, the POST request is taken 'My Specific Trade Balance'
        API_PATH - /api/v1/account/balance
        Request:
        {
            "request": "/api/v1/account/balance",
            "currency": "ETH",
            "nonce": "1636632351778" //<- TimeStamp
        }
*/
        String dataJson =
                String.format("{\"request\":\"%1$s\",\"currency\":\"%2$s\",\"nonce\":\"%3$s\"}",
                API_PATH,
                "ETH",
                System.currentTimeMillis());

        // Create payload and signature ----------------------------------------------------------------------------
        String payload = Base64.getEncoder().encodeToString(dataJson.getBytes());
        String signature = calcSignature(payload);


        /**
         * Request Specification for Authencation
         * Content-Type     - application/json
         * X-TXC-APIKEY     - public key (keyAPI)
         * X-TXC-PAYLOAD    - where payload is base64-encoded body data
         * X-TXC-SIGNATURE  - where signature is hex(HMAC_SHA512(payload), key=API_SECRET))
         */
        RequestSpecification requestSpecificForPublicPOST = new RequestSpecBuilder()
                .addHeader("Content-type", "application/json")
                .addHeader("X-TXC-APIKEY", API_KEY)
                .addHeader("X-TXC-PAYLOAD", payload)
                .addHeader("X-TXC-SIGNATURE", signature)
                .setBaseUri(REQUEST_URL)
                .build();

        // the operation of sending and receiving a request ------------------------------------------------------------
        given()
                .spec(requestSpecificForPublicPOST).body(dataJson).log().all()
                .when().post(API_PATH)
                .then().log().body().statusCode(200);
    }

    /**
     * @param data - is base64-encoded body data
     * @return - signature is hex(HMAC_SHA512(data), key=API_SECRET))
     * @throws NoSuchAlgorithmException - NoSuchAlgorithmException
     * @throws InvalidKeyException      - InvalidKeyException
     */
    private static String calcSignature(String data) throws NoSuchAlgorithmException, InvalidKeyException {

        final String SHA512 = "HmacSHA512";
        SecretKeySpec secretKeySpec = new SecretKeySpec(API_SECRET.getBytes(), SHA512);
        Mac mac = Mac.getInstance(SHA512);
        mac.init(secretKeySpec);

        byte[] bytes = mac.doFinal(data.getBytes());
        Formatter formatter = new Formatter();
        for (byte b : bytes) {
            formatter.format("%02x", b);
        }

        return formatter.toString();
    }
}

```
</details>


## Return Codes of Errors
  <details open>
  <summary>
  </summary>
	

* HTTP `200` return code is used when the Succesful responce;
* HTTP `401` return code is used when the request made by Unauthorized user;
* HTTP `403` return code is used when the request made to Forbidden data from user without necessary permissions;
* HTTP `404` return code is used when the request made with undefined data and service can Not Found data for response.

***
### Errors messages:
**"Invalid payload"** - this error occurs when the data that was provided in the body of the request doesn't match the base64-decoded payload.
```java
{
     "message": [
         [
             "Invalid payload."
         ]
     ],
     "result": [],
     "success": false
}
```
**"Nonce not provided."** - this error occurs if your request is missing "nonce" in the request body.
```java
{
    "message": [
        [
            "Nonce not provided."
        ]
    ],
    "result": [],
    "success": false
}
```
**"Request not provided."** - this error occurs if your request is missing "request" path in the request body.
```java
{
    "message": [
        [
            "Request not provided."
        ]
    ],
    "result": [],
    "success": false
}
```
**"Unauthorized request."** - this error occurs if the request was signed incorrectly.
```java
{
    "message": [
        [
            "Unauthorized request."
        ]
    ],
    "result": [],
    "success": false
}
```
**"This action is unauthorized. Enable your key in API settings"** - this error occurs when you are using disabled API key.
```java
{
    "message": [
        [
            "This action is unauthorized. Enable your key in API settings"
        ]
    ],
    "result": [],
    "success": false
}
```
**"Invalid payload"** - this error occurs when the data that was provided in the body of the request doesn't match the base64-decoded payload.
```java
{
     "message": [
         [
             "Invalid payload."
         ]
     ],
     "result": [],
     "success": false
}
```
  </details>

  </details>




## Public Data Methods

All public methods requested with `GET` and consist only publick data.

### List of Public Pairs

  <details open>
  <summary>
  </summary>

```
/api/v1/public/markets
```


**Response Parameters:**

Name | Type | 
------------ | ------------ 
name | STRING | 
moneyPrec | NUMERIC |
stock | STRING | NO |
money | STRING | 
stockPrec | NUMERIC | 
feePrec | NUMERIC | 
minAmount | STRING | 



**Response:**
```javascript
{
  "code": 0,
  "message": {},
  "result": 
  [
    {
      "name":"BCH_BTC",
      "moneyPrec":8,
      "stock":"BCH",
      "money":"BTC",
      "stockPrec":8,
      "feePrec":8,
      "minAmount":"0.001"
    },
    {
      ... 
    },
  ],
}
```

</details>

### List of Public Tickers

  <details open>
  <summary>
  </summary>

```
/api/v1/public/tickers
```


**Response Parameters:**

Name | Type | 
------------ | ------------ 
name | STRING | 
bid | STRING |
ask | STRING |
open | STRING | 
high | STRING |
low | STRING |
last | STRING | 
volume | STRING | 
deal | STRING | 
change | STRING | 


**Response:**
```javascript
{
  "code": 0,
  "message": {},
  "result": 
  [
    {
      "name":"ETH_BTC",
      "bid":"0.05075249",
      "ask":"0.05075451",
      "open":"0.04799996",
      "high":"0.05086171",
      "low":"0.047891",
      "last":"0.05068996",
      "volume":"71.7808779340174791",
      "deal":"1446.73007651",
      "change":"5"
    },
    {
      ...
    },
  ],
}
```

</details>

### Specific Public Ticker Data


  <details open>
  <summary>
  </summary>

```
/api/v1/public/ticker
```

**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Public Market


**Request:**


```javascript
{
  market: ETH_BTC 
}
```

*url exapmle
```
/api/v1/public/ticker?market=ETH_BTC
```


**Response Parameters:**

Name | Type | 
------------ | ------------ 
name | STRING | 
bid | STRING |
ask | STRING |
open | STRING | 
high | STRING |
low | STRING |
last | STRING | 
volume | STRING | 
deal | STRING | 
change | STRING | 



**Response:**
```javascript
{
  "code": 0,
  "message": {},
  "result": 
  [
    {
      "name":"ETH_BTC",
      "bid":"0.05075249",
      "ask":"0.05075451",
      "open":"0.04799996",
      "high":"0.05086171",
      "low":"0.047891",
      "last":"0.05068996",
      "volume":"71.7808779340174791",
      "deal":"1446.73007651",
      "change":"5"
    },
  ],
}
```

</details>


### List of Order Book


  <details open>
  <summary>
  </summary>

```
/api/v1/public/book
```



**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Public Market
side | STRING | YES |  buy / sell
offset | NUMERIC | NO | Default 0
limit | NUMERIC | NO | Default 50; min 1; max 1000


**Request:**


```javascript
{
  market: "ETH_BTC" 
  side: "sell" 
  offset: 0 
  limit: 100 
}
```
url exapmle
```
/api/v1/public/book?market=ETH_BTC&side=sell&offset=0&limit=1
```

**Response Parameters:**

Name | Type | 
------------ | ------------ 
id | NUMERIC | 
market | STRING |
price | STRING |
amount | STRING | 
left | STRING |
type | STRING |
side | STRING | 
timestamp | NUMERIC | 
dealFee | STRING | 
takerFee | STRING | 
dealStock | STRING | 
dealMoney | STRING | 

**Response:**
```javascript
{
"code":200,
"success":true,
"message":"",
"result":
   {
    "offset":0,
    "limit":1,
    "total":337,
    "orders":
    [
      {
        "id":324101293,
        "market":"ETH_BTC",
        "price":"0.05065051",
        "amount":"1.462",
        "left":"1.462",
        "type":"limit",
        "side":"sell",
        "timestamp":1619691495.549000,
        "dealFee":"0",
        "takerFee":"0",
        "makerFee":"0",
        "dealStock":"0",
        "dealMoney":"0"
      },
      {
        ...
      },
    ],
  },
}
```

</details>

### Market History Data

  <details open>
  <summary>
  </summary>

```
/api/v1/public/history/result
```


**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Public Market
since | NUMERIC | YES |  Min 1; Market History Since Selected `tid`
limit | NUMERIC | NO | Default 50; min 1; max 1000


**Request:**


```javascript
{
  market: "ETH_BTC" 
  since: 1
  limit: 100
}
```
url exapmle
```
/api/v1/public/history/result?market=ETH_BTC&since=1&limit=20
```

**Response Parameters:**

Name | Type | 
------------ | ------------ 
tid | NUMERIC | 
date | NUMERIC |
price | STRING |
type | STRING | 
amount | STRING |
total | STRING |


**Response:**
```javascript
[
  {
    "tid":23914004,
    "date":1619693164,
    "price":"0.05065949",
    "type":"buy",
    "amount":"0.01854886",
    "total":"0.00093968"
  },
  {
   ...
  },
]
```

</details>


### Public Pair List


  <details open>
  <summary>
  </summary>

```
/api/v1/public/symbols
```


**Response Parameters:**

Name | Type | 
------------ | ------------ 
Pair | STRING | 


**Response:**
```javascript
{
"code":200,
"success":true,
"message":"",
"result":
    [
      "AAVE_BTC",
      "BCH_BTC",
      "BCH_USD",
      "BNB_BTC",
      "BNB_ETH",
      "BNB_USD",
      "BNB_USDT",
    ]
}
```

</details>


### Depth List


  <details open>
  <summary>
  </summary>

```
/api/v1/public/depth/result
```



**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Public Market
limit | NUMERIC | NO | Default 50; min 1; max 1000


**Request:**


```javascript
{
  market: "ETH_BTC" 
  limit: 100 
}
```
url exapmle
```
/api/v1/public/depth/result?market=ETH_BTC&limit=2
```

**Response Parameters:**

Name | Type | Description
------------ | ------------ | ------------ 
type | STRING | asks (sell) / bids (buy)
price | STRING | 1st parametr - in left side currency
amount | STRING |2st parametr - in left side currency


**Response:**
```javascript
{
  "asks":
    [
      [
        "0.05084851", //price
        "21.437"      //amount
      ],
      [
        "0.05084951", //price
        "0.453"       //amount
      ]
    ],
  "bids":
    [
      [
        "0.05084649", //price
        "3.99"        //amount
      ],
      [
        "0.05084549", //price
        "18.15"       //amount
      ]
    ]
}
```

</details>

### List of Graphic Data KLine


  <details open>
  <summary>
  </summary>

```
/api/v1/public/kline
```



**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Public Market
start | NUMERIC | YES |  unixtime from
end | NUMERIC | YES | unixtime to
interval | NUMERIC | NO | Default 60; min 60; max 604800 sec


**Request:**


```javascript
{
  market: "ETH_BTC" 
  start: 1601359005 
  end: 1601389005 
  interval: 60 
}
```
url exapmle
```
/api/v1/public/kline?market=ETH_BTC&start=1619695680&end=1619699280&interval=60
```

**Response Parameters:**

Name | Type | 
------------ | ------------ 
time | NUMERIC | 
open | STRING |
close | STRING |
highest | STRING | 
lowest | STRING |
volume | STRING |
amount | STRING | 
market | STRING | 

**Response:**
```javascript
{
"code":200,
"success":true,
"message":"",
"result":
  {
    "market":"ETH_BTC",
    "start":1619695680,
    "end":1619699280,
    "interval":60,
    "kline":
      [
        {
          "time":1619695680,
          "open":"0.05068385",
          "close":"0.05068196",
          "highest":"0.05069765",
          "lowest":"0.0506626",
          "volume":"0.45754085",
          "amount":"0.0231873341977513",
          "market":"ETH_BTC"
        },
        {
          ...
        },
     ]
  }
}
```

</details>


## Private Data Methods


### Create new Limit Order

  <details open>
  <summary>
  </summary>

```
/api/v1/order/new
```


**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Market
side | STRING | YES |  sell or buy
amount | STRING | YES | Order amount in 1st Ticker of Pair
price | STRING | YES | Order price in 2st Ticker of Pair


**Request:**

```javascript
{
  "market": "ETH_BTC",
  "side" : "sell",
  "amount" : "0.1",
  "price" : "0.1",
}
```

**Response Parameters:**


Name | Type  | Description
------------ | ------------ | ------------ 
orderId | STRING  | ID of placed order
market | STRING  |  Market of placed order
price | STRING  | Price of placed order
side | STRING  | Side of placed order
type | STRING  | Type of placed order
timestamp | NUMERIC  | Time of placed order
dealMoney | STRING  | Order Amount in 2st Ticker of Pair 
dealStock | STRING  | Order Amount in 1st Ticker of Pair
amount | STRING  | Order Amount in 1st Ticker of Pair
takerFee | STRING  | Order Taker Fee
makerFee | STRING  | Order Maker Fee
left | STRING  | Order left amount - shows how much left in order; if = 0 - order finished
dealFee | STRING  | Deal Fee of Order


**Response:**
```javascript
{
    "success": true,
    "message": "",
    "result": [
        "orderId": 25749,
        "market": "ETH_BTC",
        "price": "0.1",
        "side": "sell",
        "type": "limit",
        "timestamp": 1537535284.828868,
        "dealMoney": "0",
        "dealStock": "0",
        "amount": "0.1",
        "takerFee": "0.002",
        "makerFee": "0.002",
        "left": "0.1",
        "dealFee": "0"
    ]
}
```

</details>



### Create new Market Order

  <details open>
  <summary>
  </summary>

```
/api/v1/order/new_market
```


**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Market
direction | STRING | YES |  sell or buy
amount | STRING | YES | Order amount in 1st Ticker of Pair


**Request:**

```javascript
{
  "market": "ETH_BTC",
  "direction": "buy", // or "sell"
  "amount": 100,
}
```

**Response Parameters:**


Name | Type  | Description
------------ | ------------ | ------------ 
orderId | STRING  | ID of placed order
market | STRING  |  Market of placed order
price | STRING  | Price of placed order
side | STRING  | Side of placed order
type | STRING  | Type of placed order
timestamp | NUMERIC  | Time of placed order
dealMoney | STRING  | Order Amount in 2st Ticker of Pair 
dealStock | STRING  | Order Amount in 1st Ticker of Pair
amount | STRING  | Order Amount in 1st Ticker of Pair
takerFee | STRING  | Order Taker Fee
makerFee | STRING  | Order Maker Fee
left | STRING  | Order left amount - shows how much left in order; if = 0 - order finished
dealFee | STRING  | Deal Fee of Order


**Response:**
```javascript
{
   "success":true,
   "message":"",
   "result":{
      "orderId":39325112,
      "market":"BTC_USD",
      "price":"0",
      "side":"buy",
      "type":"market",
      "timestamp":1583265553.375065,
      "dealMoney":"9.9999262264853952",
      "dealStock":"0.00114336",
      "amount":"10",
      "takerFee":"0.002",
      "makerFee":"0",
      "left":"0.0000737735146048",
      "dealFee":"0.019999852452970790"
   },
   "code":200
}
```

</details>


### Cancel Order

  <details open>
  <summary>
  </summary>

```
/api/v1/order/cancel
```


**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Market
orderId | STRING | YES |  Order ID for canceling

**Request:**

```javascript
{
  "market": "ETH_BTC",
  "orderId": 25749
}
```

**Response Parameters:**


Name | Type  | Description
------------ | ------------ | ------------ 
orderId | STRING  | ID of placed order
market | STRING  |  Market of placed order
price | STRING  | Price of placed order
side | STRING  | Side of placed order
type | STRING  | Type of placed order
timestamp | NUMERIC  | Time of placed order
dealMoney | STRING  | Order Amount in 2st Ticker of Pair 
dealStock | STRING  | Order Amount in 1st Ticker of Pair
amount | STRING  | Order Amount in 1st Ticker of Pair
takerFee | STRING  | Order Taker Fee
makerFee | STRING  | Order Maker Fee
left | STRING  | Order left amount - shows how much left in order; if = 0 - order finished
dealFee | STRING  | Deal Fee of Order


**Response:**
```javascript
{
    "success": true,
    "message": "",
    "result": [
        "orderId": 25749,
        "market": "ETH_BTC",
        "price": "0.1",
        "side": "sell",
        "type": "limit",
        "timestamp": 1537535284.828868,
        "dealMoney": "0",
        "dealStock": "0",
        "amount": "0.1",
        "takerFee": "0.002",
        "makerFee": "0.002",
        "left": "0.1",
        "dealFee": "0"
    ]
}
```

</details>




### My Active Orders

  <details open>
  <summary>
  </summary>

```
/api/v1/orders
```


**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Market
offset | STRING | NO |  Default: 0
limit | NUMERIC | NO |  Default: 50

**Request:**

```javascript
{
  "market": "ETH_BTC",
  "offset": 10,
  "limit": 100 
}
```

**Response Parameters:**


Name | Type  | Description
------------ | ------------ | ------------ 
orderId | STRING  | ID of placed order
market | STRING  |  Market of placed order
price | STRING  | Price of placed order
side | STRING  | Side of placed order
type | STRING  | Type of placed order
timestamp | NUMERIC  | Time of placed order
dealMoney | STRING  | Order Amount in 2st Ticker of Pair 
dealStock | STRING  | Order Amount in 1st Ticker of Pair
amount | STRING  | Order Amount in 1st Ticker of Pair 
takerFee | STRING  | Order Taker Fee
makerFee | STRING  | Order Maker Fee
left | STRING  | Order left amount - shows how much left in order; if = 0 - order finished
dealFee | STRING  | Deal Fee of Order


**Response:**
```javascript
{
    "success": true,
    "message": "",
    "result": 
      {
          "limit": 100,
          "offset": 10,
          "total": 17,
          "result": 
            [
	       {
                 "id": 9472,
                 "left": "1",
                 "market": "ETH_BTC",
                 "amount": "1",
                 "type": "limit" | "market",
                 "price": "0.01",
                 "timestamp": 1533561772.211871,
                 "side": "sell" | "buy",
                 "dealFee": "0",
                 "takerFee": "0",
                 "makerFee": "0",
                 "dealStock": "0",
                 "dealMoney": "0"
               },
               {
	         ...
	       },
            ]
      }
}
```

</details>



### My All Trade Balances

  <details open>
  <summary>
  </summary>

```
/api/v1/account/balances
```


**Response Parameters:**


Name | Type  | Description
------------ | ------------ | ------------ 
available | NUMERIC | Amount without active orders
freeze | STRING | active orders amount




**Response:**
```javascript
{
    "success": true,
    "message": "",
    "result": 
       {
            "ATB": 
	    	{
                   "available": "0",
                   "freeze": "0"
            	},
            "USD": 
	    	{
                   "available": "8990",
                   "freeze": "0"
            	},
            	{
	           ...
	    	},
       }
}
```

</details>


### My Specific Trade Balance

  <details open>
  <summary>
  </summary>

```
/api/v1/account/balance
```


**Request Parameters:**


Name | Type  | 
------------ | ------------ 
currency | STRING 




**Request:**
```javascript
{
  "currency": "ETH"
}
```

**Response Parameters:**


Name | Type  | Description
------------ | ------------ | ------------ 
available | NUMERIC | Amount without active orders
freeze | STRING | active orders amount




**Response:**
```javascript
{
    "success": true,
    "message": "",
    "result": 
    	{
            "available": "8990",
            "freeze": "0"
        }
}
```

</details>


### Get My Order Info

  <details open>
  <summary>
  </summary>

```
/api/v1/account/order
```


**Request Parameters:**


Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Market
offset | STRING | NO |  Default: 0
limit | NUMERIC | NO |  Default: 50

**Request:**

```javascript
{
  "market": "ETH_BTC",
  "offset": 10,
  "limit": 100 
}
```

**Response Parameters:**

Name | Type  | Description
------------ | ------------ | ------------
time | NUMERIC  | Trade Time
fee | STRING  | Trade Fee
price | STRING  | Trade Price
amount | STRING  | Trade amount in 1st Ticker of Pair
Id | NUMERIC  | User ID
dealOrderId | NUMERIC  | Trade ID
role | NUMERIC  | Trade Role: Taker or Maker
deal | STRING  | Trade amount in 2st Ticker of Pair. 






**Response:**
```javascript
{
  {
    "success": true,
    "message": "",
    "result": 
       {
          "offset": 0,
          "limit": 50,
          "records": 
            {
              "time": 1533310924.935978,
              "fee": "0",
              "price": "80.22761599",
              "amount": "2.12687945",
              "id": 548,
              "dealOrderId": 1237,
              "role": 1,
              "deal": "170.6344677716224055"
            }
   }
}
```

</details>


### My Order History

  <details open>
  <summary>
  </summary>

```
/api/v1/account/order_history_list
```


**Request Parameters:**


Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
market | STRING | YES | Any Market
offset | STRING | NO |  Default: 0
limit | NUMERIC | NO |  Default: 50

**Request:**

```javascript
{
  "market": "ETH_BTC",
  "offset": 10,
  "limit": 100 
}
```

**Response Parameters:**

Name | Type  | Description
------------ | ------------ | ------------ 
amount | STRING  | Order Amount in 1st Ticker of Pair 
price | STRING  | Price of placed order
type | STRING  | Type of placed order
Id | STRING  | ID of placed order
side | STRING  | Side of placed order 
ctime | NUMERIC  | Time of create order
takerFee | STRING  | Order Taker Fee
ftime | NUMERIC  | Time of finishing order
market | STRING  |  Market of placed order
makerFee | STRING  | Order Maker Fee
dealFee | STRING  | Deal Fee of Order
dealStock | STRING  | Order Amount in 1st Ticker of Pair
dealMoney | STRING  | Order Amount in 2st Ticker of Pair 
marketName | STRING  |  Market of placed order




**Response:**
```javascript
{
  {
    "success": true,
    "message": "",
    "result": 
      {
        "records": 
	  [
            {
                "amount": "1",
                "price": "0.01",
                "type": "limit" 
                "id": 9740,
                "side": "sell" 
                "ctime": 1533568890.583023,
                "takerFee": "0.002",
                "ftime": 1533630652.62185,
                "market": "ETH_BTC",
                "makerFee": "0.002",
                "dealFee": "0.002",
                "dealStock": "1",
                "dealMoney": "0.01",
                "marketName": "ETH_BTC"
            },
            {
	      ...
	    }
	  ]
  }
}
```

</details>

