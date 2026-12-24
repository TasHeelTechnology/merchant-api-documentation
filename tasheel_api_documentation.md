# Tasheel Travel Now Pay Later - Merchant API Integration Guide

## 1. Overview
Tasheel BNPL API enables merchants to create invoices for customers who want to travel now and pay later. Customers can view invoices in the Tasheel app and pay the downpayment. Merchants can:
- Check customer eligibility and payment plan.
- Create invoice (cart) if eligible.
- Authenticate to get JWT token.
- Check payment status after downpayment.

---

## 2. Authentication & Authorization
Merchants authenticate using OAuth flow.

### 2.1 Create OAuth Client
```
POST api/oauth/clients
```
**Headers:**
```
Authorization: Bearer <access_token> // token from POST api/oauth/token
Content-Type: application/json
Accept: application/json
```
**Body:**
```json
{
  "name": "MerchantApp",
  "redirect": "https://merchant.com/callback",
  "grant_type": "client_credentials"
}
```
**Response:**
```json
{
  "client_id": 123,
  "client_secret": "abc123xyz",
  "name": "MerchantApp",
  "redirect": "https://merchant.com/callback",
  "grant_type": "client_credentials"
}
```

### 2.2 Issue Access Token
```
POST api/oauth/token
```
**Body:**
```json
{
  "client_id": 123,
  "client_secret": "abc123xyz",
  "grant_type": "client_credentials"

}
```
**Response:**
```json
{
  "access_token": "jwt-token",
  "token_type": "Bearer",
  "expires_at": "2025-12-01T12:00:00Z"
}
```
Use `Authorization: Bearer <jwt-token>` for all subsequent requests.

---

## 3. Base URL & Environment
- Sandbox: `https://sandbox.tasheelbnpl.com/api`
- Production: `https://api.tasheelbnpl.com`

---

## 4. Rate Limits
- `/oauth/token`: 30 requests/minute
- `/checkout/summery`: 20 requests/minute
- `/checkout/status`: 25 requests/minute

---

## 5. Idempotency
Tasheel uses `referenceCode` in the request body for idempotency. Merchants must concatenate their `merchantId` and `merchantOrderId`:
```
"referenceCode": "tasheel123-ORD98765"
```
If the same referenceCode is sent again, Tasheel will return the existing cart instead of creating a new one.

---

## 6. Endpoints

### 6.1 Get Summary
```
POST /checkout/summery
```
**Body:**
```json
{
  "merchantId": "tasheel123",
  "customerPhone": "96891234567",
  "cartItems": [
    {"productId": "FLIGHT001", "quantity": 1, "price": 150, "total": 150}
  ],
  "totalAmount": 150,
  "service_fee_pass_to_customer": true

}
```
**Response:**
```json

{
    "status": "success",
    "code": "CART_SUMMARY",
    "message": "Cart summary",
    "cart": {
        "base_amount": 151500000,
        "total_amount_without_vat": 166650000,
        "total_amount_with_vat": 167407500,
        "total_vat_amount": 757500,
        "shortage": 167358099.475,
        "per_installment": 12350.131,
        "down_payment_without_vat": 166612949.606,
        "down_payment_with_vat": 167370449.607,
        "remaining_after_down_payment": 37050.393,
        "per_installment_with_vat": 12350.131,
        "used_eligibility": 49400.525,
        "eligibility": 49400.525,
        "is_eligible": true,
        "plan_html": false,
        "installment_calendar": [
            {
                "sequence": 1,
                "type": "down_payment",
                "due_date": "2026-08-17",
                "amount": 167370449.607
            },
            {
                "sequence": 2,
                "type": "installment",
                "due_date": "2026-09-16",
                "amount": 12350.131
            },
            {
                "sequence": 3,
                "type": "installment",
                "due_date": "2026-10-16",
                "amount": 12350.131
            },
            {
                "sequence": 4,
                "type": "installment",
                "due_date": "2026-11-15",
                "amount": 12350.131
            }
        ],
        "json_rates": "{\"customer_rate\":0,\"pg_rate\":0,\"vat_rate\":0.05,\"merchant_rate\":0.03,\"tasheel_profit_rate\":0,\"service_fee_type\":\"percent\",\"service_fee_value\":10,\"service_fee_pass_to_customer\":1}",
        "customer_rate": 0,
        "vat_rate": 0.05,
        "pg_rate": 0,
        "merchant_rate": 0.03,
        "tasheel_profit_rate": 0,
        "tasheel_price_without_vat": 0,
        "tasheel_vat_amount": 0,
        "monthly_installments": 3,
        "user_eligibility_data": {
            "amount": 49400.52499771118,
            "eligible": true,
            "daysSinceLastLoan": 4,
            "minimum_days_required": -1,
            "user_status": 1,
            "kyc_status": 1,
            "maximum_limit": "50000.000",
            "total_loan_due": 599.4750022888184,
            "has_active_loan": true,
            "error_message": null,
            "eligibility_errors": []
        },
        "service_fee_amount": 15150000,
        "service_fee_vat": 757500,
        "service_fee_total": 15907500,
        "merchant_service_fee_amount": 15150000,
        "merchant_service_fee_vat": 757500,
        "merchant_service_fee_total": 15907500,
        "service_fee_pass_to_customer": 1,
        "service_fee_type": "percent",
        "service_fee_value": 10,
        "merchant_commission_amount": 12120000,
        "merchant_settlement_amount": 139380000,
        "tasheel_profit_excl_vat": 15150000,
        "tasheel_profit_vat": 757500,
        "tasheel_profit_incl_vat": 15907500,
        "applied_mdr_rate": 8,
        "applied_mdr_basis": "merchant",
        "applied_mdr_base_amount": 151500000,
        "tasheel_commission_amount": 12120000
    },
    "merchant_credit_utilisation": {
        "eligible_limit": null,
        "current_eligible": null,
        "utilised": null
    },
    "snapshot": {
        "tasheel": {
            "base_amount": 151500000,
            "total_amount_without_vat": 166650000,
            "total_amount_with_vat": 167407500,
            "total_vat_amount": 757500,
            "shortage": 167358099.475,
            "per_installment": 12350.131,
            "down_payment_without_vat": 166612949.606,
            "down_payment_with_vat": 167370449.607,
            "remaining_after_down_payment": 37050.393,
            "per_installment_with_vat": 12350.131,
            "used_eligibility": 49400.525,
            "eligibility": 49400.525,
            "is_eligible": true,
            "plan_html": false,
            "installment_calendar": [
                {
                    "sequence": 1,
                    "type": "down_payment",
                    "due_date": "2026-08-17",
                    "amount": 167370449.607
                },
                {
                    "sequence": 2,
                    "type": "installment",
                    "due_date": "2026-09-16",
                    "amount": 12350.131
                },
                {
                    "sequence": 3,
                    "type": "installment",
                    "due_date": "2026-10-16",
                    "amount": 12350.131
                },
                {
                    "sequence": 4,
                    "type": "installment",
                    "due_date": "2026-11-15",
                    "amount": 12350.131
                }
            ],
            "json_rates": "{\"customer_rate\":0,\"pg_rate\":0,\"vat_rate\":0.05,\"merchant_rate\":0.03,\"tasheel_profit_rate\":0,\"service_fee_type\":\"percent\",\"service_fee_value\":10,\"service_fee_pass_to_customer\":1}",
            "customer_rate": 0,
            "vat_rate": 0.05,
            "pg_rate": 0,
            "merchant_rate": 0.03,
            "tasheel_profit_rate": 0,
            "tasheel_price_without_vat": 0,
            "tasheel_vat_amount": 0,
            "monthly_installments": 3,
            "user_eligibility_data": {
                "amount": 49400.52499771118,
                "eligible": true,
                "daysSinceLastLoan": 4,
                "minimum_days_required": -1,
                "user_status": 1,
                "kyc_status": 1,
                "maximum_limit": "50000.000",
                "total_loan_due": 599.4750022888184,
                "has_active_loan": true,
                "error_message": null,
                "eligibility_errors": []
            },
            "service_fee_amount": 15150000,
            "service_fee_vat": 757500,
            "service_fee_total": 15907500,
            "merchant_service_fee_amount": 15150000,
            "merchant_service_fee_vat": 757500,
            "merchant_service_fee_total": 15907500,
            "service_fee_pass_to_customer": 1,
            "service_fee_type": "percent",
            "service_fee_value": 10,
            "merchant_commission_amount": 12120000,
            "merchant_settlement_amount": 139380000,
            "tasheel_profit_excl_vat": 15150000,
            "tasheel_profit_vat": 757500,
            "tasheel_profit_incl_vat": 15907500,
            "applied_mdr_rate": 8,
            "applied_mdr_basis": "merchant",
            "applied_mdr_base_amount": 151500000,
            "tasheel_commission_amount": 12120000
        },
        "items": [
            {
                "productId": "FLIGHTS_TOTAL",
                "quantity": 1,
                "price": 10.2,
                "total": 10.2
            },
            {
                "productId": "EXTRAS",
                "quantity": 1,
                "price": 10.2,
                "total": 10.2
            }
        ],
        "meta": {
            "merchant_id": 17,
            "merchant_uuid": "8f431d21-4975-4c8f-b11f-080dbb680c72",
            "user_id": 735
        }
    },
    "overdue": false,
    "installment_calendar": [
        {
            "sequence": 1,
            "type": "down_payment",
            "due_date": "2026-08-17",
            "amount": 167370449.607
        },
        {
            "sequence": 2,
            "type": "installment",
            "due_date": "2026-09-16",
            "amount": 12350.131
        },
        {
            "sequence": 3,
            "type": "installment",
            "due_date": "2026-10-16",
            "amount": 12350.131
        },
        {
            "sequence": 4,
            "type": "installment",
            "due_date": "2026-11-15",
            "amount": 12350.131
        }
    ],
    "overdue_message": null
}

```

**Expected Error Response (403 - User Overdue / Not Eligible):**
```json
{
  "status": "error",
  "code": "LOAN_NOT_ELIGIBLE_OVERDUE",
  "message": "User is not eligible for a new loan due to overdue installments.",
  "errors": {
    "LOAN_NOT_ELIGIBLE_OVERDUE": [
        "The user has overdue installments.",
    ],

```

### 6.2 Create Cart
```
POST /checkout/cart
```
**Body Parameters:**
- `merchantId` (required): A string representing the merchant ID. Must exist in the `branch_staff` table.
- `customerPhone` (required): A string representing the customer's phone number. Maximum length is 15 characters.
- `customerEmail` (optional): A string representing the customer's email address. Must be a valid email format and have a maximum length of 255 characters.
- `quotationType` (optional): A string specifying the type of quotation. Allowed values are `refundable` and `non_refundable`.
- `cartItems` (required): An array of cart items. Each item must include:
  - `productId` (required): A string representing the product ID.
  - `quantity` (required): An integer representing the quantity. Minimum value is 1.
  - `price` (required): A numeric value representing the price. Minimum value is 0.
  - `total` (required): A numeric value representing the total price. Minimum value is 0.
  - `description` (optional): A string describing the product. Maximum length is 255 characters.
- `totalAmount` (required): A numeric value representing the total amount. Minimum value is 0.
- `referenceCode` (optional): A string representing the reference code. Maximum length is 255 characters.
- `cartValidity` (optional): How long the customer has to confirm and pay the down payment, in `HH:mm` format (two-digit hours, minutes `00`–`59`). Allowed range is `00:01` (1 minute) to `48:00` (2 days). Defaults to `01:00` (60 minutes) when not sent. A value outside the range, such as `00:00` or `48:01`, is rejected with `422 VALIDATION_FAILED`.
- `callback_url` (optional): The URL that receives the payment webhook for **this cart**. Must be a valid `http://` or `https://` URL, maximum 1000 characters. When sent, it is used instead of the Call back URL in the merchant's Integration Settings. When not sent, the Integration Settings Call back URL is used. See [7. Webhooks](#7-webhooks).
- `service_fee_pass_to_customer` (optional): A boolean indicates whether the service fee is passed to the customer (true) or absorbed by the merchant (false).

**Sample Request:**
```json
{
  "merchantId": "tasheel123",
  "customerPhone": "96891234567",
  "customerEmail": "customer@example.com",
  "quotationType": "refundable", // Specifies the type of quotation. Use "refundable" if the quotation allows refunds, or "non-refundable" if refunds are not permitted.
  "cartItems": [
    {"productId": "FLIGHT001", "quantity": 1, "price": 150, "total": 150}
  ],
  "totalAmount": 150,
  "referenceCode": "tasheel123-ORD98765",
  "cartValidity": "02:00", // Maximum time the user can confirm and pay the downpayment. Minimum is "00:01" (1 minute) and maximum is "48:00" (2 days).
  "callback_url": "https://merchant.com/webhook", // Optional. Webhook URL for this cart; overrides the Integration Settings Call back URL.
  "service_fee_pass_to_customer": true
}
```
**Response:**
```json
{
  "status": "success",
  "code": "CART_CREATED",
  "message": "Cart created successfully",
  "cart_id": "UUID123",
  "ref_code": "tasheel123-ORD98765",
  "otp_expire_at": "2025-11-25T12:10:00Z",
  "cart_expire_at": "2025-11-25T14:10:00Z",
  "redirect_url": "https://tasheelbnpl.com/pay/UUID123"
}
```

**Expected Error Response (422 - Invalid `cartValidity` format):**

Returned when `cartValidity` is not `HH:mm`, for example `1:00`, `01:60` or `abc`.
```json
{
  "status": "error",
  "code": "VALIDATION_FAILED",
  "message": "Validation failed",
  "errors": {
    "cartValidity": [
      "The cart validity format is invalid."
    ]
  }
}
```

**Expected Error Response (422 - `cartValidity` out of range):**

Returned when `cartValidity` is below `00:01` or above `48:00`, for example `00:00`, `48:01` or `72:00`.
```json
{
  "status": "error",
  "code": "VALIDATION_FAILED",
  "message": "Validation failed",
  "errors": {
    "cartValidity": [
      "The cartValidity must be between 00:01 and 48:00."
    ]
  }
}
```

**Expected Error Response (422 - Invalid `callback_url`):**

Returned when `callback_url` is not a valid `http://` or `https://` URL (for example `ftp://merchant.com/webhook` or `merchant.com/webhook`), or is longer than 1000 characters.
```json
{
  "status": "error",
  "code": "VALIDATION_FAILED",
  "message": "Validation failed",
  "errors": {
    "callback_url": [
      "The callback url format is invalid."
    ]
  }
}
```

**Expected Error Response (422 - Invalid `service_fee_pass_to_customer` format):**
```json
{
    "status": "error",
    "code": "VALIDATION_FAILED",
    "message": "Validation failed",
    "errors": {
        "service_fee_pass_to_customer": [
            "The service fee pass to customer field must be true or false."
        ]
    }
}
```

### 6.3 Get Status
```
GET /checkout/status
```
Use the same JWT access token generated in 2.2 Issue Access Token.

**Headers:**
```
Authorization: Bearer <access_token>  // token from POST api/oauth/token
Content-Type: application/json
```
```
**Body Parameters:**
- `refCode` (optional): Merchant reference code used for idempotency. It equals `merchantId` concatenated with the merchant’s order number (e.g., `tasheel123-ORD98765`). Must exist in `tasheel_payment_links` table.
- `cartId` (optional): The cart UUID returned from Create Cart (e.g., `cart_id`). Must exist in `tasheel_payment_links` table.
- `txnId` (optional): Transaction ID provided by Tasheel in the webhook request to your `callback_url` when Tasheel calls the merchant’s callback. Use if `refCode` or `cartId` is unavailable. Must exist in `payments` table.

**Sample Request:**
```json
{
  "refCode": "ref_1234567890_1627056000",
  "cartId": "1b796418-d380-431c-a083-830fe2ec295c",
  "txnId": "RPBK3THJQ7RB"
}
```
**Response:**
```json
{
  "status": "success",
  "code": "CART_STATUS",
  "message": "Cart status",
  "data": {
    "uuid": "UUID123",
    "referenceCode": "tasheel123-ORD98765",
    "payment": {
      "txn_id": "TXN123456",
      "created_at": "2025-11-25T10:30:00Z",
      "try": 1,
      "status": "completed", // Status options: 1 => "completed", 2 => "pending", 3 => "cancel", default => "unknown".
      "note": "Downpayment received",
      "amount": 50.00,
      "final_amount": 50.00,
      "currency": "OMR",
      "ref_code": "tasheel123-ORD98765"
    },
    "quotation": {
      "title": "Cart for John Doe",
      "description": "Travel package",
      "package": {
        "name": "Holiday Package",
        "details": "Includes flight and hotel"
      },
      "plan": {
        "installments": [
          {"amount": 50, "due_date": "2025-12-01"},
          {"amount": 50, "due_date": "2026-01-01"}
        ]
      },
      "base_amount": 150.00,
      "total_amount": 150.00,
      "vat_rate": 5,
      "currency": "OMR",
      "quotationNumber": "QTN98765"
    },
    "user": {
      "uuid": "USR123",
      "branch": {"name": "Main Branch"},
      "branchStaff": {"name": "Staff Name"},
      "accountNumber": "ACC12345",
      "firstName": "John",
      "lastName": "Doe",
      "username": "johndoe",
      "email": "john@example.com",
      "countryCode": "+968",
      "mobile": "91234567",
      "balance": 500.00,
      "image": "https://cdn.tasheel.com/user123.jpg",
      "address": "Muscat, Oman",
      "status": "active",
      "isCompany": false,
      "malaaCreditScore": 720
    },
    "requestData": {
      "merchantId": "tasheel123",
      "customerPhone": "96891234567",
      "cartItems": [
        {"productId": "FLIGHT001", "quantity": 1, "price": 150, "total": 150}
      ],
      "totalAmount": 150,
      "referenceCode": "tasheel123-ORD98765"
    }
  }
}
```

#### Status interpretation for payment.status
- completed: Downpayment paid successfully
- pending: Payment started but not final yet. The bank or payment gateway has not confirmed it, and the customer may already have been charged. Keep the order on hold and call Get Status again every 10 to 15 seconds; each call checks the payment gateway directly. If it is still pending after 5 minutes, wait for the webhook. Do not fulfil, cancel or ask the customer to pay again.
- cancel: Payment rejected or declined
- unknown: Treated as cancel

### 6.4 Delete Cart
```
DELETE /checkout/cart
```
Use the same JWT access token generated in 2.2 Issue Access Token.

**Headers:**
```
Authorization: Bearer <access_token>  // token from POST api/oauth/token
Content-Type: application/json
```
**Body Parameters:**
- `refCode` (optional): Merchant reference code used for idempotency. It equals `merchantId` concatenated with the merchant’s order number (e.g., `tasheel123-ORD98765`). Must exist in `tasheel_payment_links` table.
- `cartId` (optional): The cart UUID returned from Create Cart (e.g., `cart_id`). Must exist in `tasheel_payment_links` table.
- `txnId` (optional): Transaction ID provided by Tasheel in the webhook request to your `callback_url` when Tasheel calls the merchant’s callback. Use if `refCode` or `cartId` is unavailable. Must exist in `payments` table.

**Sample Request:**
```json
{
  "refCode": "ref_1234567890_1627056000",
  "cartId": "1b796418-d380-431c-a083-830fe2ec295c",
  "txnId": "RPBK3THJQ7RB"
}
```

**Response:**
```json
{
  "status": "success",
  "code": "CART_DELETED",
  "message": "Cart deleted successfully"
}
```

---

## 7. Webhooks
When a payment for a cart becomes final, Tasheel sends a `POST` request to the merchant's webhook URL.

**Which URL receives the webhook:**

1. The `callback_url` sent in the Create Cart request for that cart, if one was sent.
2. Otherwise, the Call back URL set in the merchant's Integration Settings.

This applies to both successful (`status: true`) and failed (`status: false`) payments. A per-cart `callback_url` lets one merchant account send each cart's result to a different endpoint.

`callback_url` is optional. If you don't send it, nothing changes: the webhook goes to your Integration Settings Call back URL, as before.

**If neither URL is set:** no webhook is sent. The payment and the cart are not affected. As before, if a Redirect URL is set in Integration Settings (see [section 10](#10-setting-redirect-url-after-successful-payment)), Tasheel calls it from its server with `GET ?txnId=<payment_track>&status=true|false`. Use Get Status to confirm the result.

**Signature:** the webhook is signed the same way whichever URL receives it. If a hash key is set in Integration Settings, the request includes:

- `X-Timestamp`: Unix timestamp (seconds) when the webhook was sent.
- `X-Signature`: HMAC-SHA256 of `X-Timestamp` followed by `txnId` (no separator), using the hash key.

If you use a hash key, check `X-Signature` to confirm the webhook came from Tasheel.

**Body:**
```json
{
  "txnId": "TXN123456",
  "status": true
}
```
Merchant then calls Get Status API.

- `status: true`: the payment succeeded. `status: false`: the payment failed.
- The webhook is sent only when the payment is final. No webhook is sent while a payment is still pending.
- `txnId` is the Tasheel payment reference (`payment_track`); pass it to Get Status as `txnId`.

---

## 8. Laravel Middleware Notes
- `auth:passport` for merchant routes
- `auth:api_branch_staff` for status/delete
- Throttle limits applied per route

---

## 9. Versioning, Timeouts & Retries
- Versioning: `/`
- Timeout: 30s
- Retry: Exponential backoff for transient errors

---

### 10. Setting Redirect URL After Successful Payment

To set the redirect URL after a successful payment, follow these steps:

1. Navigate to the Merchant Dashboard.
2. Locate the "Integration Settings" section.
3. Set the "Redirect URL" field to the desired URL where customers will be redirected after a successful payment.

Below is a screenshot from the Merchant Dashboard for reference:

![Integration Settings Screenshot](integration.png)

Ensure that the URL is accessible and properly handles the response from the payment gateway.

Tasheel appends `?txnId=<payment_track>&status=true|false` to this URL. `status=false` can also mean the payment was still being verified when the customer returned, so always confirm the result with Get Status before fulfilling or cancelling the order.

---

## 11. Merchant Refund APIs


### 11.1 Base URL

- Prefix: `/api`
- Refund routes prefix: `/refund`
- Full base path for this module: `/api/refund`

### 11.2 Authentication and Authorization



Use the same JWT access token generated in `2.2 Issue Access Token`.

Expected headers:

```http
Authorization: Bearer <access_token>
Accept: application/json
Content-Type: application/json
```

### 11.3 Endpoints

#### 11.3.1 Calculate Refund Summary

- Method: `POST`
- URL: `/api/refund/calculate-summary`

Request body:

```json
{
  "tasheel_order_uuid": "07da47f6-ddd7-4672-812e-26f68f83f860",
  "airline_refund_amount": 70,
  "currency": "OMR"
}
```

Validation rules:

- `tasheel_order_uuid`: required, string, max length `36` (Payment Link UUID)
- `airline_refund_amount`: required, numeric, min `0`, must be less than or equal to backend-calculated ticket amount
- `currency`: required, string, max length `10`

Success response (`200`):

```json
{
  "status": "success",
  "code": "refund_summary",
  "data": {
    "summary": {
      "total_amount": 300,
      "refund_amount": 70,
      "paid_amount": 106.5,
      "paid_ticket_amount": 75,
      "ticket_refund_on_paid_portion": 70,
      "total_remaining": 225,
      "service_fee_total": 30,
      "vat_total": 1.5,
      "captured_service_fees_with_vat": 31.5,
      "service_fees_collection_mode": "DOWNPAYMENT_ONLY",
      "is_downpayment_paid": true,
      "shortage_on_refund": 155,
      "refund_effect_on_next_installments": {
        "shortage_before_capture": 155,
        "captured_from_next_installments": 155,
        "shortage_after_capture": 0,
        "installments_to_cancel_count": 0
      },
      "next_installments": [
        {
          "id": 1026,
          "amount": 75,
          "installment_date": "2026-05-09",
          "is_downpayment": false,
          "capture_amount": 75,
          "cancel_amount": 0,
          "action": "capture_then_cancel"
        },
        {
          "id": 1027,
          "amount": 75,
          "installment_date": "2026-06-08",
          "is_downpayment": false,
          "capture_amount": 75,
          "cancel_amount": 0,
          "action": "capture_then_cancel"
        },
        {
          "id": 1028,
          "amount": 75,
          "installment_date": "2026-07-08",
          "is_downpayment": false,
          "capture_amount": 5,
          "cancel_amount": 70,
          "action": "capture_then_cancel"
        }
      ]
    }
  }
}
```

Error responses:

- `422` validation error

```json
{
  "status": "error",
  "code": "VALIDATION_ERROR",
  "message": "Validation failed",
  "errors": {
    "tasheel_order_uuid": [
      "The tasheel order uuid may not be greater than 36 characters."
    ]
  }
}
```

- `404` tasheel order uuid not found

```json
{
  "status": "error",
  "code": "CART_NOT_FOUND",
  "message": "Cart not found.",
  "errors": {
    "CART_NOT_FOUND": [
      "Payment cart not found"
    ]
  }
}
```

- `403` unauthorized access to tasheel order uuid

```json
{
  "status": "error",
  "code": "MERCHANT_UNAUTHORIZED",
  "message": "You are not permitted to access this tasheel order",
  "errors": {
    "MERCHANT_UNAUTHORIZED": [
      "You are not permitted to access this tasheel order"
    ]
  }
}
```
#### 11.3.2 Create Refund Request
- Method: `POST`
- URL: `/api/refund/request`

Notes:

- This endpoint creates a refund request and immediately attempts auto-approval through the refund approval service.

Request body:

```json
{
  "tasheel_order_uuid": "07da47f6-ddd7-4672-812e-26f68f83f860",
  "airline_refund_amount": 70,
  "currency": "OMR",
  "callback_url": "https://merchant.example.com/refunds/callback"
}
```

Validation rules:

- `tasheel_order_uuid`: required, string, max length `36` (Payment Link UUID)
- `airline_refund_amount`: required, numeric, min `0`, must be less than or equal to backend-calculated ticket amount
- `currency`: required, string, max length `10`
- `callback_url`: optional, valid URL, max length `1000`

Success response (`200`):

```json
{
  "status" : "success",
  "code" : "refund_request_summary",
  "message": {
      "success": "Refund request accepted and approved successfully"
    },
  "tasheel_order_uuid": "07da47f6-ddd7-4672-812e-26f68f83f860",
  "total_amount": 300,
  "refund_amount": 70,
  "paid_amount": 106.5,
  "paid_ticket_amount": 75,
  "service_fee_total": 30,
  "vat_total": 1.5,
  "captured_service_fees": 31.5,
  "shortage_on_refund": 155,
  "next_installments": [
    {
      "id": 966,
      "amount": 75,
      "installment_date": "2026-05-05",
      "is_downpayment": false,
      "capture_amount": 75,
      "cancel_amount": 0,
      "action": "capture_then_cancel"
    },
    {
      "id": 967,
      "amount": 75,
      "installment_date": "2026-06-04",
      "is_downpayment": false,
      "capture_amount": 75,
      "cancel_amount": 0,
      "action": "capture_then_cancel"
    },
    {
      "id": 968,
      "amount": 75,
      "installment_date": "2026-07-04",
      "is_downpayment": false,
      "capture_amount": 5,
      "cancel_amount": 70,
      "action": "capture_then_cancel"
    }
  ]
}
```

Error responses:

- `422` validation error

```json
{
  "status": "error",
  "code": "VALIDATION_ERROR",
  "message": "Validation failed",
  "errors": {
    "tasheel_order_uuid": [
      "The tasheel order uuid field is required."
    ]
  }
}
```
- `404` tasheel order uuid not found

```json
{
  "status": "error",
  "code": "CART_NOT_FOUND",
  "message": "Cart not found.",
  "errors": {
    "CART_NOT_FOUND": [
      "Payment cart not found"
    ]
  }
}
```

- `403` unauthorized access to tasheel order uuid

```json
{
  "status": "error",
  "code": "MERCHANT_UNAUTHORIZED",
  "message": "You are not permitted to access this tasheel order",
  "errors": {
    "MERCHANT_UNAUTHORIZED": [
      "You are not permitted to access this tasheel order"
    ]
  }
}
```
#### 11.3.2 List Refund Requests

- Method: `GET`
- URL: `/api/refund/`

Notes:

- Returns refunds for the authenticated merchant.
- Results are paginated (`15` per page).

Success response (`200`):

```json
{
  "status": "success",
  "code": "refunds_list",
  "data": [
    {
      "id": 1,
      "tasheel_order_uuid": "c5ea8070-5f67-4f7f-8fe0-3d95ff2d95e5",
      "merchant_id": "123",
      "ticket_amount": 120.5,
      "airline_refund_amount": 100,
      "currency": "OMR",
      "callback_url": "https://merchant.example.com/refunds/callback",
      "status": 0,
      "status_label": "<span class=\"badge badge--warning\">Pending</span>",
      "admin_feedback": null,
      "calculation_summary": {},
      "approved_refund_amount": null,
      "approved_at": null,
      "created_at": "2026-03-11 09:30:00",
      "updated_at": "2026-03-11 09:30:00",
      "payments": []
    }
  ],
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 15,
    "total": 1
  }
}
```

#### 11.3.3 Get Refund Request Details

- Method: `GET`
- URL: `/api/refund/{id}`

Path parameters:

- `id`: refund request ID

Success response (`200`):

```json
{
  "status": "success",
  "code": "refund_details",
  "data": {
    "refund": {
      "id": 1,
      "tasheel_order_uuid": "c5ea8070-5f67-4f7f-8fe0-3d95ff2d95e5",
      "merchant_id": "123",
      "ticket_amount": 120.5,
      "airline_refund_amount": 100,
      "currency": "OMR",
      "callback_url": "https://merchant.example.com/refunds/callback",
      "status": 0,
      "status_label": "<span class=\"badge badge--warning\">Pending</span>",
      "payments": []
    },
    "total_paid": 60.25,
    "total_pending": 60.25,
    "total_cancelled": 0,
    "loans": []
  }
}
```

Error responses:

- `404` if refund request is not found (`findOrFail`)

### 11.4 Quick cURL Examples

```bash
curl -X POST "https://<host>/api/refund/calculate-summary" \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "tasheel_order_uuid": "07da47f6-ddd7-4672-812e-26f68f83f860",
    "airline_refund_amount": 70,
    "currency": "OMR"
  }'

curl -X POST "https://<host>/api/refund/request" \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "tasheel_order_uuid": "07da47f6-ddd7-4672-812e-26f68f83f860",
    "airline_refund_amount": 70,
    "currency": "OMR",
    "callback_url": "https://merchant.example.com/refunds/callback"
  }'

curl -X GET "https://<host>/api/refund/" \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json"

curl -X GET "https://<host>/api/refund/1" \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/json"
```

### 11.5 Callback Payload Example

When admin approves or rejects a request and `callback_url` exists, a `POST` request is sent:

```json
{
  "refund_request_id": 45,
  "tasheel_order_uuid": "c5ea8070-5f67-4f7f-8fe0-3d95ff2d95e5",
  "merchant_id": "123",
  "status": 1,
  "status_text": "approved",
  "approved_refund_amount": 60.25,
  "airline_refund_amount": 100,
  "currency": "OMR",
  "admin_note": "Approved after review",
  "approved_at": "2026-03-11 10:20:00",
  "updated_at": "2026-03-11 10:20:00"
}
```

