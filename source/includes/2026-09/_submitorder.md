<h1 id="submit-orders-2026-09">Submit Orders</h1>

This feature enables users to submit shipment orders. Users are required to fill in the necessary fields to access the shipping service.

<h2 id="http-request-submit-2026-09">HTTP Request (Submit)</h2>

`POST https://api.easyparcel.com/open_api/2026-09/shipment/submit_orders`

<h2 id="submit-order-idempotency-2026-09">Avoiding duplicate orders (Idempotency-Key)</h2>

> Send the key as a request header:

```shell
Idempotency-Key: 3f0e6a52-1b7c-4d8e-9a2f-000000000000
```

A timeout or dropped connection can leave you unsure whether a Submit Orders request went through. Sending it again without a key can create, and charge for, the same orders twice. To retry safely, send an idempotency key.

- Send a unique value for each new submission in the `Idempotency-Key` header, for example a UUID or your own order ID. You can send it as `idempotency_key` in the request body instead. If you send both, the header is used.
- If a request times out or the connection drops, retry with the **same key and the same request body**.
- The key is optional. Without one, every request is processed as a new submission.
- A key can be up to 255 characters. Keys are kept separately for each app, shipping account and API version, so they never clash with another integration's keys.
- A key is remembered for **24 hours** after its request finishes. After that, the same key starts a new submission.
- A retry still counts towards your [rate limit](#rate-limits).

| When you retry with the same key | What you get |
|---|---|
| The first request created at least one shipment | The first request's response again, with the same order and shipment numbers. Nothing new is created or charged. |
| The first request created no shipments, for example every shipment failed validation | The request is processed again as a new submission, so you can fix the cause and retry with the same key. |
| The first request is still being processed | `status_code` 409, `Duplicate Request`. Wait a few seconds, then retry with the same key to get the result. |
| The request body is different from the first request | `status_code` 409, `Duplicate Request`. Use a new key for a different submission. |

If only some shipments in a request succeed, a retry with the same key returns that same result. To submit the failed shipments again, send them in a new request with a new key.

> Refusal while the first request is still being processed:

```json
{
    "status_code": 409,
    "request_id": "1764460800000.00000000-0000-0000-0000-000000000000",
    "message": "Duplicate Request",
    "data": "A request with this idempotency key is still being processed. Retry with the same key to collect the result."
}
```

A refusal is sent with HTTP status 200, like this API's other answers, so check `status_code` in the response body. When the body differs from the first request, `data` reads: "This idempotency key was already used with a different request body."

<h2 id="submit-order-request-2026-09">Submit Order Request</h2>

### Request Sample

```json
{
    "coupon_codes": [
        "77f39c22-427a-44f1-8bff-e4f3752ba165"
    ],
    "shipment": [
        {
            "reference": "order 1190",
            "service_id": "EP-CS096",
            "collection_date": "2025-05-19",
            "weight": 1.5,
            "height": 5,
            "length": 5,
            "width": 5,
            "item": [
                {
                    "content": "Electronics",
                    "weight": 0.5,
                    "height": 5,
                    "length": 5,
                    "width": 5,
                    "currency_code": "MYR",
                    "value": 50,
                    "quantity": 1
                },
                {
                    "content": "Electronics 2",
                    "weight": 0.5,
                    "height": 5,
                    "length": 5,
                    "width": 5,
                    "currency_code": "MYR",
                    "value": 50,
                    "quantity": 2
                }
            ],
            "sender": {
                "name": "John Doe",
                "company": "ABC Corp",
                "phone_number_country_code": "MY",
                "phone_number": "1126760658",
                "email": "test@easyparcel.com",
                "address_1": "123 Main St",
                "address_2": "Apt 4B",
                "postcode": "10150",
                "city": "Lunas",
                "subdivision_code": "MY-07",
                "country_code": "MY"
            },
            "receiver": {
                "name": "Jane Smith",
                "company": "XYZ Inc",
                "phone_number_country_code": "MY",
                "phone_number": "1163042981",
                "email": "test@easyparcel.com",
                "address_1": "456 High St",
                "address_2": "Floor 2",
                "postcode": "11950",
                "city": "Bayan Lepas",
                "subdivision_code": "MY-07",
                "country_code": "MY"
            },
            "feature": {
                "sms_tracking": true,
                "email_tracking": true,
                "whatsapp_tracking": true,
                "awb_branding": {
                    "enable": true,
                    "type": "text"
                },
                "courier_ddp": {
                    "enable": true,
                    "parcel_category_id": 1
                }
            }
        },
        {
            "reference": "order 1191",
            "service_id": "EP-CS09C",
            "collection_date": "2025-05-19",
            "weight": 1.5,
            "height": 30,
            "length": 40,
            "width": 20,
            "item": [
                {
                    "content": "Electronics",
                    "weight": 1,
                    "height": 30,
                    "length": 40,
                    "width": 20,
                    "currency_code": "MYR",
                    "value": 50,
                    "quantity": 1
                },
                {
                    "content": "Electronics 2",
                    "weight": 0.5,
                    "height": 10,
                    "length": 20,
                    "width": 20,
                    "currency_code": "MYR",
                    "value": 50,
                    "quantity": 1
                }
            ],
            "sender": {
                "name": "John Doe",
                "company": "ABC Corp",
                "phone_number_country_code": "MY",
                "phone_number": "1126760658",
                "email": "test@easyparcel.com",
                "address_1": "123 Main St",
                "address_2": "Apt 4B",
                "postcode": "10150",
                "city": "Lunas",
                "subdivision_code": "MY-07",
                "country_code": "MY"
            },
            "receiver": {
                "name": "Jane Smith",
                "company": "XYZ Inc",
                "phone_number_country_code": "MY",
                "phone_number": "1163042981",
                "email": "test@easyparcel.com",
                "address_1": "456 High St",
                "address_2": "Floor 2",
                "postcode": "11950",
                "city": "Bayan Lepas",
                "subdivision_code": "MY-07",
                "country_code": "MY"
            },
            "feature": {
                "sms_tracking": false,
                "email_tracking": true,
                "whatsapp_tracking": true,
                "awb_branding":  {
                    "enable": true,
                    "type": "text"
                }
            }
        }
    ]
}
```

### Main Structure

| Parameter | Type    | Required | Description              |
|-----------|---------|----------|--------------------------|
| shipment  | array   | Yes      | Array of shipment orders |
| idempotency_key | string(255) | No | Lets you retry a request without creating duplicate orders. Prefer the `Idempotency-Key` header. See [Avoiding duplicate orders](#submit-order-idempotency-2026-09). |
| auto_apply_coupon | boolean | No | Controls whether eligible coupons are automatically applied for the shipment. If this parameter is not specified, the behavior will follow the auto-apply coupon settings configured in EasyParcel. |

### Shipment Object

| Parameter           | Type        | Required | Description                          | Remarks                                |
|---------------------|-------------|----------|--------------------------------------|----------------------------------------|
| reference           | string      | No       | Reference of the parcel              |
-                                      |     
| service_id          | string(10)  | Yes      | Service Identification number        | -                                      |
| collection_date     | date        | Yes      | Date to collect the parcel           | Format: YYYY-MM-DD                     |
| customer_reference_no | string    | No       | Customer reference number            | -                                      |
| weight              | double(8,2) | Yes      | Weight of the parcel                 | in KG                                  |
| unit                | string      | No       | Unit of measurement                  | -                                      |
| height              | double(8,2) | Yes      | Height of the parcel                 | in CM                                  |
| length              | double(8,2) | Yes      | Length of the parcel                 | in CM                                  |
| width               | double(8,2) | Yes      | Width of the parcel                  | in CM                                  |
| item                | array       | Yes      | Items in the parcel                  | refer to [item](#submit-order-items-2026-09)                |
| sender              | object      | Yes      | Origin of the parcel                 | refer to [sender](#submit-order-sender-2026-09)             |
| receiver            | object      | Yes      | Destination of the parcel            | refer to [receiver](#submit-order-receiver-2026-09)         |
| feature             | object      | Yes      | Additional service features          | refer to [feature](#submit-order-feature-2026-09)           |

<h3 id="submit-order-sender-2026-09">Sender</h3>

| Parameter                        | Type      | Required | Description                              | Remarks                                                   |
|----------------------------------|-----------|----------|------------------------------------------|-----------------------------------------------------------|
| name                             | string    | Yes      | Sender's Name                            | -                                                         |
| company                          | string    | No       | Sender's Company                         | -                                                         |
| phone_number_country_code        | string    | Yes      | ISO 3166-1 Alpha-2 Country code of the Phone number         | Example: "MY"                                            |
| phone_number                     | string    | Yes      | Sender's phone number                    | -                                                         |
| alternate_phone_number_country_code | string | No       | ISO Country code for alternate phone number  | -                                                         |
| alternate_phone_number           | string    | No       | Sender's alternate phone number          | -                                                         |
| email                            | string    | No       | Sender's email                           | -                                                         |
| address_1                        | string    | Yes      | Sender's address                         | -                                                         |
| address_2                        | string    | No       | Sender's address (continued)             | -                                                         |
| postcode                         | string    | Yes      | Sender's postcode                        | -                                                         |
| city                             | string    | Yes      | Sender's city/town                       | -                                                         |
| subdivision_code                  | string    | No       | Sender's state/province code             | Example: "MY-07"                                          |
| country_code                     | string(2) | Yes      | The origin country of the parcel         | Example: "MY"                                             |
| point_code                       | string    | No       | Drop-off point where you will hand over the parcel | Required for drop-off services. Use a `point_id` from [Drop-off Points](#courier-drop-off-points-feature-2026-09). If it is missing for a drop-off service, the shipment fails with "Drop-off point is required for this drop-off service." |

<h3 id="submit-order-receiver-2026-09">Receiver</h3>

| Parameter                        | Type      | Required | Description                              | Remarks                                                   |
|----------------------------------|-----------|----------|------------------------------------------|-----------------------------------------------------------|
| name                             | string    | Yes      | Receiver's Name                          | -                                                         |
| company                          | string    | No       | Receiver's Company                       | -                                                         |
| phone_number_country_code        | string    | Yes      | ISO 3166-1 Alpha-2 Country code of the Phone number         | Example: "MY"                                            |
| phone_number                     | string    | Yes      | Receiver's phone number                  | -                                                         |
| alternate_phone_number_country_code | string | No       | Country code for alternate phone number  | -                                                         |
| alternate_phone_number           | string    | No       | Receiver's alternate phone number        | -                                                         |
| email                            | string    | No       | Receiver's email                         | -                                                         |
| address_1                        | string    | Yes      | Receiver's address                       | -                                                         |
| address_2                        | string    | No       | Receiver's address (continued)           | -                                                         |
| postcode                         | string    | Yes      | Receiver's postcode                      | -                                                         |
| city                             | string    | Yes      | Receiver's city/town                     | -                                                         |
| subdivision_code                  | string    | No       | Receiver's state/province code           | Example: "MY-07"                                          |
| country_code                     | string(2) | Yes      | The destination country of the parcel    | Example: "MY"                                             |
| point_code                       | string    | No       | Pickup point where the receiver will collect the parcel | Required for deliver-to-point services (`is_deliver_to_point: true` in quotations). Use a `point_id` from [Pickup Points](#pickup-points-2026-09). If it is missing for such a service, the shipment fails with "Pickup point is required for this deliver-to-point service." |
| eori_acknowledged                | boolean   | No       | Acknowledge the risk of submitting a shipment to a European country without a valid EORI number. | For EasyParcel Business accounts, shipments to Europe require a valid EORI number to be configured in the Business Profile. Set this to true to acknowledge the risk and proceed with order submission without an EORI number provided   |
| tax_id                           | string    | No       | Receiver's tax ID or customs code         | Required where the courier asks for it (`receiver_tax_id_required: true` in quotations), e.g. the Korea PCCC for TracX Logis. See [Receiver tax ID](#submit-order-receiver-tax-id-2026-09) |

<h3 id="submit-order-feature-2026-09">Feature</h3>

| Parameter          | Type    | Required | Description                                  | Remarks                                     |
|--------------------|---------|----------|----------------------------------------------|---------------------------------------------|
| sms_tracking       | boolean | No       | Enable SMS tracking notifications            | Default: false                              |
| email_tracking     | boolean | No       | Enable email tracking notifications          | Default: false                              |
| whatsapp_tracking  | boolean | No       | Enable WhatsApp tracking notifications       | Default: false                              |
| awb_branding       | object  | No       | Airway bill branding                         | refer to [awb_branding](#submit-order-awb-branding-2026-09)      |
| cod                | object  | No       | Cash on Delivery                             | refer to [cod](#submit-order-cod-2026-09)                        |
| courier_ddp        | object  | No       | Courier Delivered Duty Paid (DDP)            | refer to [courier_ddp](#submit-order-courier-ddp-2026-09)        |
| add_on_easy_cover  | boolean | No       | Buy EasyCover insurance for the shipment     | Default: false. See [EasyCover insurance](#submit-order-easycover-2026-09) |

<h3 id="submit-order-awb-branding-2026-09">awb_branding</h3>

| Parameter | Type    | Required | Description                                 | Remarks |
|-----------|---------|----------|---------------------------------------------|---------|
| enable    | boolean | Yes      | To enable or disable Airways Bills Branding | -       |
| type      | string  | No       | To select type of awb branding. Supported value: 'text', 'banner' | If this field is omitted, system will auto choose one last updated template.       |

<h3 id="submit-order-cod-2026-09">cod</h3>

| Parameter        | Type        | Required | Description                        | Remarks           |
|------------------|-------------|----------|------------------------------------|-------------------|
| cod_amount       | double      | Yes      | Cash on Delivery amount            | -                 |
| cod_currency     | string      | Yes      | Currency code for COD transaction  | Example: "MYR"    |

<h3 id="submit-order-courier-ddp-2026-09">courier_ddp</h3>

| Parameter          | Type    | Required | Description                                  | Remarks                                                                                                   |
|--------------------|---------|----------|----------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| enable             | boolean | No       | To request courier DDP for the shipment      | If omitted or false, DDP is not requested.                                                                |
| parcel_category_id | numeric | No       | Parcel category of the shipment contents     | Use an `id` from [Parcel Category List](#category-list-2026-09). Send it whenever `enable` is true: if it is omitted, DDP is skipped without an error and the shipment is submitted without DDP. |


<h3 id="submit-order-easycover-2026-09">EasyCover insurance</h3>

To insure a shipment with EasyCover, set `feature.add_on_easy_cover` to `true`:

```json
"feature": {
    "add_on_easy_cover": true
}
```

- The EasyCover charge is worked out from the item values at submission and is deducted together with the shipment. Use [Insurance Quotation](#insurance-quotation-feature-2026-09) to show the price beforehand.
- If EasyCover is not offered for the shipment, that shipment usually fails with "EasyCover insurance service is not available for this shipment", and the other shipments in the request are not affected. If no insurance can be quoted for the route at all, the shipment is submitted without cover.
- Some courier services come with mandatory insurance. It is added automatically, whether or not you set `add_on_easy_cover`.
- The cover actually bought is returned in each shipment's `insurance_purchase` in the response. Check it to confirm EasyCover was added.
- There is no `insurance_service_id` or `insurance` field in the submit request. Sending one has no effect.

<h3 id="submit-order-dropoff-2026-09">Drop-off shipments</h3>

Whether a shipment is collected or dropped off depends on the service you choose (`service_id`), not on a field in the request. For a drop-off service, pick a point from [Drop-off Points](#courier-drop-off-points-feature-2026-09) and send its `point_id` as `sender.point_code`:

```json
"sender": {
    "name": "John Doe",
    "point_code": "EP-CB0FF"
}
```

There is no `dropoff_point_id` or `collection_method` field in the submit request.

<h3 id="submit-order-pickup-point-2026-09">Deliver-to-point shipments</h3>

For a service that delivers to a pickup point (`is_deliver_to_point: true` in quotations), pick a point from [Pickup Points](#pickup-points-2026-09) and send its `point_id` as `receiver.point_code`:

```json
"receiver": {
    "name": "Jane Smith",
    "point_code": "EP-CB0A1B2"
}
```

<h3 id="submit-order-receiver-tax-id-2026-09">Receiver tax ID (Korea PCCC)</h3>

Some couriers need the receiver's tax ID or customs code to clear an international shipment. Send it as `receiver.tax_id`. A quotation tells you when a service needs it: `receiver_tax_id_required: true` (see [Quotation Response](#quotation-response-2026-09)).

| Courier | Route | What to send | Format |
|---------|-------|--------------|--------|
| TracX Logis (including BYOC TracX Logis) | Any other country to South Korea (`KR`) | The receiver's Personal Customs Clearance Code (PCCC), issued by Korea Customs | The letter `P` followed by 12 digits, e.g. `P123456789012`. Spaces, dashes and lower case are accepted and removed: `p 1234-5678-9012` is saved as `P123456789012`. |
| UPS | Malaysia (`MY`) to Vietnam (`VN`) | The receiver's tax ID | Up to 20 characters |

```json
"receiver": {
    "name": "Jane Smith",
    "country_code": "KR",
    "tax_id": "P123456789012"
}
```

- If it is missing where it is required, the shipment fails, for example with "Receiver PCCC is required for TRACX LOGIS shipments to KR."
- A PCCC in another format fails with "PCCC must be the letter P followed by 12 digits (e.g. P123456789012)."
- Elsewhere the field is optional (up to 100 characters) and is passed to couriers that use one. A shipment within one country never needs it.
- The saved value is returned as `receiver.tax_id` in the response and in [Shipment Details](#shipment-details-2026-09).

<h3 id="submit-order-items-2026-09">Items</h3>

| Parameter       | Type        | Required | Description                              | Remarks                       |
|-----------------|-------------|----------|------------------------------------------|------------------------------ |
| content         | string      | Yes      | Description of the content               | -                             |
| weight          | double(8,2) | Yes      | Weight of the item                       | in KG                         |
| height          | double(8,2) | Yes      | Height of the item                       | in CM                         |
| length          | double(8,2) | Yes      | Length of the item                       | in CM                         |
| width           | double(8,2) | Yes      | Width of the item                        | in CM                         |
| currency_code   | string(3)   | Yes      | The currency code of the item value      | Example: "MYR"                |
| value           | double(8,2) | Yes      | Value of the item                        | -                             |
| quantity        | int         | Yes      | The item quantity                        | -                             |
| hs_code         | string      | No       | Standardized numerical method of classifying traded products, used by customs authorities worldwide to identify goods, apply correct taxes, and ensure legal compliance for cross-border shipments                        | Example: "0101.21.00"                     |
| country_of_origin | string(2) | No     | Country where the item was made (manufactured) | 2-letter country code (ISO 3166-1 alpha-2). Example: "CN". Required on every item for FedEx and UPS shipments to the EU: without it the shipment is refused. When omitted for other shipments, the sender's country is generally used. |

<h2 id="submit-order-response-2026-09">Submit Order Response</h2>

### Successful Response Example
```json
{
    "status_code": 200,
    "message": "2 requests success, 0 request error.",
    "data": [
        {
            "order_details": {
                "order_number": "EI-2602-4P2SK",
                "account_id": 8583757
            },
            "pricing_breakdown": {
                "currency_code": "MYR",
                "total_order_amount": "23.67",
                "total_paid_amount": "23.67",
                "total_tax_amount": "0.00",
                "coupon_redeemed": "0.00"
            },
            "shipments": [
                {
                    "status": "success",
                    "shipment_number": "ES-2602-4VW9E",
                    "courier_service": null,
                    "courier": "Aramex",
                    "courier_logo": "https://s3-ap-southeast-1.amazonaws.com/easyparcel-static/Public/source/general/img/couriers/Aramex.jpg",
                    "awb_number": null,
                    "awb_url": "",
                    "awb_urls_by_format": {
                        "A4": "",
                        "A5": "",
                        "A6": ""
                    },
                    "tracking_url": null,
                    "weight": 1.5,
                    "height": 5,
                    "length": 5,
                    "width": 5,
                    "pricing_breakdown": {
                        "currency_code": "MYR",
                        "total_paid_amount": "10.25",
                        "shipment_price": "9.80",
                        "shipment_tax_amount": "0.00",
                        "total_features_price": "0.45",
                        "total_features_tax_amount": "0.00",
                        "byoc_charges": "0.00",
                        "byoc_charges_tax": "0.00",
                        "coupon_redeemed": "0.00"
                    },
                    "sender": {
                        "point_code": null,
                        "name": "John Doe",
                        "phone_number_country_code": "MY",
                        "phone_number": "1126760658",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "ABC Corp",
                        "address1": "123 Main St",
                        "address2": "Apt 4B",
                        "city": "Lunas",
                        "subdivision_code": "MY-07",
                        "postcode": "10150",
                        "country_code": "MY"
                    },
                    "receiver": {
                        "point_code": null,
                        "name": "Jane Smith",
                        "phone_number": "1163042981",
                        "phone_number_country_code": "MY",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "XYZ Inc",
                        "address1": "456 High St",
                        "address2": "Floor 2",
                        "city": "Bayan Lepas",
                        "subdivision_code": "MY-07",
                        "postcode": "11950",
                        "country_code": "MY",
                        "tax_id": null
                    },
                    "shipment_items": [
                        {
                            "content": "Electronics",
                            "weight": 0.5,
                            "height": 5,
                            "length": 5,
                            "width": 5,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 1
                        },
                        {
                            "content": "Electronics 2",
                            "weight": 0.5,
                            "height": 5,
                            "length": 5,
                            "width": 5,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 2
                        }
                    ],
                    "features": {
                        "cod": null,
                        "insurance_purchase": [
                            {
                                "service_name": "Insure Plus",
                                "insurance_cover_notice": "for lost or damage",
                                "currency_code": "MYR",
                                "charge_amount": "0.00",
                                "total_amount": "0.00",
                                "tax_amount": "0.00"
                            },
                            {
                                "service_name": "Basic Coverage",
                                "insurance_cover_notice": "for lost or damage",
                                "currency_code": "MYR",
                                "charge_amount": "0.00",
                                "total_amount": "0.00",
                                "tax_amount": "0.00"
                            }
                        ],
                        "privacy_masking": null,
                        "shipment_tracking_whatsapp": {
                            "message": "Hey there! Your order from John Doe is ready to be collected for delivery soon!\n\nTracking no: null",
                            "phone_country_code": "MY",
                            "phone_number": "1163042981",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.20",
                            "tax_amount": "0.00"
                        },
                        "shipment_tracking_sms": {
                            "message": "Your order from John Doe is ready & trackable once courier scans in. Track at EasyParcel with [Placeholder Trackin..] -Powered by EasyParcel",
                            "phone_country_code": "MY",
                            "phone_number": "1163042981",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.20",
                            "tax_amount": "0.00"
                        },
                        "shipment_tracking_email": {
                            "email": "test@easyparcel.com",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.05",
                            "tax_amount": "0.00"
                        },
                        "shipment_awb_branding": null
                    },
                    "reference": "order 1190"
                },
                {
                    "status": "success",
                    "shipment_number": "ES-2602-VC4KV",
                    "courier_service": null,
                    "courier": "DHL eCommerce",
                    "courier_logo": "https://s3-ap-southeast-1.amazonaws.com/easyparcel-static/Public/source/general/img/couriers/DHLeC.jpg",
                    "awb_number": "7028021894371796",
                    "awb_url": "https://app.easyparcel.com/portal/v2/public/label/ES-2602-VC4KV/3972206?format=A4",
                    "awb_urls_by_format": {
                        "A4": "https://app.easyparcel.com/portal/v2/public/label/ES-2602-VC4KV/3972206?format=A4",
                        "A5": "",
                        "A6": "https://app.easyparcel.com/portal/v2/public/label/ES-2602-VC4KV/3972206?format=A6"
                    },
                    "tracking_url": "https://app.easyparcel.com/tools/easytrack/details?courier=DHLeC&awb=7028021894371796",
                    "weight": 4,
                    "height": 30,
                    "length": 40,
                    "width": 20,
                    "pricing_breakdown": {
                        "currency_code": "MYR",
                        "total_paid_amount": "13.42",
                        "shipment_price": "13.02",
                        "shipment_tax_amount": "0.00",
                        "total_features_price": "0.40",
                        "total_features_tax_amount": "0.00",
                        "byoc_charges": "0.00",
                        "byoc_charges_tax": "0.00",
                        "coupon_redeemed": "0.00"
                    },
                    "sender": {
                        "point_code": null,
                        "name": "John Doe",
                        "phone_number_country_code": "MY",
                        "phone_number": "1126760658",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "ABC Corp",
                        "address1": "123 Main St",
                        "address2": "Apt 4B",
                        "city": "Lunas",
                        "subdivision_code": "MY-07",
                        "postcode": "10150",
                        "country_code": "MY"
                    },
                    "receiver": {
                        "point_code": null,
                        "name": "Jane Smith",
                        "phone_number": "1163042981",
                        "phone_number_country_code": "MY",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "XYZ Inc",
                        "address1": "456 High St",
                        "address2": "Floor 2",
                        "city": "Bayan Lepas",
                        "subdivision_code": "MY-07",
                        "postcode": "11950",
                        "country_code": "MY",
                        "tax_id": null
                    },
                    "shipment_items": [
                        {
                            "content": "Electronics",
                            "weight": 1,
                            "height": 30,
                            "length": 40,
                            "width": 20,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 1
                        },
                        {
                            "content": "Electronics 2",
                            "weight": 0.5,
                            "height": 10,
                            "length": 20,
                            "width": 20,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 1
                        }
                    ],
                    "features": {
                        "cod": null,
                        "insurance_purchase": [
                            {
                                "service_name": "Insure Plus",
                                "insurance_cover_notice": "for lost or damage",
                                "currency_code": "MYR",
                                "charge_amount": "0.00",
                                "total_amount": "0.00",
                                "tax_amount": "0.00"
                            },
                            {
                                "service_name": "Basic Coverage",
                                "insurance_cover_notice": "for lost or damage",
                                "currency_code": "MYR",
                                "charge_amount": "0.00",
                                "total_amount": "0.00",
                                "tax_amount": "0.00"
                            }
                        ],
                        "privacy_masking": [
                            {
                                "masking_section": "Sender Details",
                                "currency_code": "MYR",
                                "charge_amount": "0.07",
                                "bundle_discounted_amount": "0.03",
                                "tax_amount": "0.00",
                                "total_charge_amount": "0.00"
                            },
                            {
                                "masking_section": "Parcel Details",
                                "currency_code": "MYR",
                                "charge_amount": "0.08",
                                "bundle_discounted_amount": "0.02",
                                "tax_amount": "0.00",
                                "total_charge_amount": "0.00"
                            }
                        ],
                        "shipment_tracking_whatsapp": {
                            "message": "Hey there! Your order from [Sender's Name] is ready to be collected for delivery soon!\n\nTracking no: [Tracking No.]",
                            "phone_country_code": "MY",
                            "phone_number": "1163042981",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.20",
                            "tax_amount": "0.00"
                        },
                        "shipment_tracking_sms": null,
                        "shipment_tracking_email": {
                            "email": "test@easyparcel.com",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.05",
                            "tax_amount": "0.00"
                        },
                        "shipment_awb_branding": null
                    },
                    "reference": "order 1191"
                }
            ]
        }
    ]
}
```

### Successful Response

| Parameter           | Type      | Description                              |
|---------------------|-----------|------------------------------------------|
| status_code         | int       | Status code of the response              |
| message             | string    | Response message                         |
| data                | array     | Array of order results                   |

### Order Details Object

| Parameter           | Type      | Description                               |
|---------------------|-----------|-------------------------------------------|
| order_details       | object    | Details about the order                   |
| pricing             | object    | Pricing information                       |
| shipments           | array     | Array of shipment details                 |

### Order Details

| Parameter           | Type      | Description                               |
|---------------------|-----------|-------------------------------------------|
| order_number        | string    | Order number of the shipment batch        |
| account_id          | string    | Account ID used for the shipment          |

### Pricing

| Parameter           | Type      | Description                               |
|---------------------|-----------|-------------------------------------------|
| currency_code       | string    | Currency used for the shipment            |
| total_amount        | string    | Total cost of all shipments               |
| total_tax_amount    | string    | Total tax amount                          |

### Shipment Object

| Parameter           | Type      | Description                               |
|---------------------|-----------|-------------------------------------------|
| status              | string    | Status of the shipment request            |
| referencce          | string    | Reference of ther parcel                  |
| shipment_number     | string    | The unique number of the shipment         |
| courier_service     | string    | Service type selected for shipment        |
| courier             | string    | Name of the courier service               |
| collection_date     | string    | Collection date of the parcel             |
| awb_url             | string    | URL to access the airway bill             |
| awb_number          | string    | The airway bill number                    |
| awb_urls_by_format  | object    | AWB label URLs by format (A4, A5, A6)
| tracking_url        | string    | URL to track the parcel                   |
| weight              | double    | Weight of the shipment                    |
| height              | double    | Height of the shipment                    |
| length              | double    | Length of the shipment                    |
| width               | double    | Width of the shipment                     |
| pricing_breakdown   | object    | Detailed pricing breakdown                |
| sender              | object    | Sender details                            |
| receiver            | object    | Receiver details, including `tax_id` as saved (null if none) |
| shipment_items      | array     | Items in the shipment                     |
| features            | object    | Enabled features details                  |

### Pricing Breakdown

| Parameter           | Type      | Description                               |
|---------------------|-----------|-------------------------------------------|
| currency_code       | string    | Currency used for the shipment            |
| total_order_amount        | string    | Total cost of the shipment                |
| shipment_price      | string    | Base price of the shipment. For a BYOC shipment this is the courier's own shipping cost, which is billed directly to the account's own courier account (not to EasyParcel). |
| total_tax_amount          | string    | Tax amount                                |
| total_features_price| string    | Total price for additional features       |
| byoc_charges        | string    | EasyParcel's BYOC platform charge for this shipment. `"0.00"` for a normal (non-BYOC) shipment. |
| byoc_charges_tax    | string    | Tax on the BYOC platform charge. `"0.00"` for a normal (non-BYOC) shipment. |
| coupon_redeemed| string    | Total amonut deducted using coupon_redeemed       |
| coupon_codes | array | List or coupon codes applied |
| coupon_auto_applied | boolean | Whether coupon auto applied | 

<aside class="notice">
For a BYOC shipment, the courier shipping cost is billed to the account's own courier account, so <code>shipment_price</code> reflects that courier cost. The amount payable to EasyParcel for the shipment is <code>byoc_charges</code> + <code>byoc_charges_tax</code> (plus any add-ons). These two fields are always present and are <code>"0.00"</code> for normal shipments.
</aside>

### Features

| Parameter              | Type      | Description                            |
|------------------------|-----------|----------------------------------------|
| cod                    | object    | Cash on Delivery details (if enabled)  |
| shipment_tracking_whatsapp | object | WhatsApp tracking details (if enabled) |
| shipment_tracking_sms  | object    | SMS tracking details (if enabled)      |
| shipment_tracking_email| object    | Email tracking details (if enabled)    |

<h2 id="error-response-2026-09">Error Response</h2>

For failed requests, the response includes error details:

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| status_code         | int       | Status code indicating error               |
| message             | string    | Error summary message                      |
| data                | array     | Array of shipment request details          |
| errors              | array     | List of specific error messages            |

---

### Error Response Example

```json
{
    "status_code": 200,
    "message": "1 request success, 1 request error.",
    "data": [
        {
            "order_details": {
                "order_number": "EI-2601-CS99V",
                "account_id": 8583757
            },
            "pricing_breakdown": {
                "currency_code": "MYR",
                "total_order_amount": "12.55",
                "total_paid_amount": "12.55",
                "total_tax_amount": "0.00",
                "coupon_redeemed": "0.00"
            },
            "shipments": [
                {
                    "status": "success",
                    "shipment_number": "ES-2601-U2W24",
                    "courier_service": null,
                    "courier": "Aramex",
                    "courier_logo": "https://s3-ap-southeast-1.amazonaws.com/easyparcel-static/Public/source/general/img/couriers/Aramex.jpg",
                    "awb_number": null,
                    "awb_url": null,
                    "tracking_url": null,
                    "weight": 1.5,
                    "height": 5,
                    "length": 5,
                    "width": 5,
                    "pricing_breakdown": {
                        "currency_code": "MYR",
                        "total_paid_amount": "12.55",
                        "shipment_price": "12.10",
                        "shipment_tax_amount": "0.00",
                        "total_features_price": "0.45",
                        "total_features_tax_amount": "0.00",
                        "byoc_charges": "0.00",
                        "byoc_charges_tax": "0.00",
                        "coupon_redeemed": "0.00"
                    },
                    "sender": {
                        "point_code": null,
                        "name": "John Doe",
                        "phone_number_country_code": "MY",
                        "phone_number": "1126760658",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "ABC Corp",
                        "address1": "123 Main St",
                        "address2": "Apt 4B",
                        "city": "Lunas",
                        "subdivision_code": "MY-07",
                        "postcode": "10150",
                        "country_code": "MY"
                    },
                    "receiver": {
                        "point_code": null,
                        "name": "Jane Smith",
                        "phone_number": "1163042981",
                        "phone_number_country_code": "MY",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "XYZ Inc",
                        "address1": "456 High St",
                        "address2": "Floor 2",
                        "city": "Bayan Lepas",
                        "subdivision_code": "MY-07",
                        "postcode": "11950",
                        "country_code": "MY",
                        "tax_id": null
                    },
                    "shipment_items": [
                        {
                            "content": "Electronics",
                            "weight": 0.5,
                            "height": 5,
                            "length": 5,
                            "width": 5,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 1
                        },
                        {
                            "content": "Electronics 2",
                            "weight": 0.5,
                            "height": 5,
                            "length": 5,
                            "width": 5,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 2
                        }
                    ],
                    "features": {
                        "cod": null,
                        "insurance_purchase": [
                            {
                                "service_name": "Insure Plus",
                                "insurance_cover_notice": "for lost or damage",
                                "currency_code": "MYR",
                                "charge_amount": "0.00",
                                "total_amount": "0.00",
                                "tax_amount": "0.00"
                            },
                            {
                                "service_name": "Basic Coverage",
                                "insurance_cover_notice": "for lost or damage",
                                "currency_code": "MYR",
                                "charge_amount": "0.00",
                                "total_amount": "0.00",
                                "tax_amount": "0.00"
                            }
                        ],
                        "shipment_tracking_whatsapp": {
                            "message": "Hey there! Your order from John Doe is ready to be collected for delivery soon!\n\nTracking no: null",
                            "phone_country_code": "+60",
                            "phone_number": "1126760658",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.20",
                            "tax_amount": "0.00"
                        },
                        "shipment_tracking_sms": {
                            "message": "Your order from John Doe is ready & trackable once courier scans in. Track at EasyParcel with [Placeholder Trackin..] -Powered by EasyParcel",
                            "phone_country_code": "+60",
                            "phone_number": "1163042981",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.20",
                            "tax_amount": "0.00"
                        },
                        "shipment_tracking_email": {
                            "email": "test@easyparcel.com",
                            "currency_code": "MYR",
                            "total_amount": "0.00",
                            "price": "0.05",
                            "tax_amount": "0.00"
                        },
                        "shipment_awb_branding": null
                    }
                },
                {
                    "status": "error",
                    "collection_date": "",
                    "weight": "",
                    "height": "",
                    "length": "",
                    "width": "",
                    "sender": {
                        "point_code": null,
                        "name": "John Doe",
                        "phone_number_country_code": "MY",
                        "phone_number": "1126760658",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "ABC Corp",
                        "address1": "123 Main St",
                        "address2": "Apt 4B",
                        "city": "",
                        "subdivision_code": "",
                        "postcode": "10150",
                        "country_code": "MY"
                    },
                    "receiver": {
                        "point_code": null,
                        "name": "Jane Smith",
                        "phone_number": "1163642281",
                        "phone_number_country_code": "MY",
                        "alternate_phone_number": null,
                        "alternate_phone_number_country_code": null,
                        "email": "test@easyparcel.com",
                        "company_name": "XYZ Inc",
                        "address1": "456 High St",
                        "address2": "Floor 2",
                        "city": "",
                        "subdivision_code": "",
                        "postcode": "",
                        "country_code": "MY",
                        "tax_id": null
                    },
                    "shipment_items": [
                        {
                            "content": "Electronics",
                            "weight": 0.5,
                            "height": 30,
                            "length": 40,
                            "width": 20,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 1,
                            "insurance_purchase": null
                        },
                        {
                            "content": "Electronics 2",
                            "weight": 0.5,
                            "height": 10,
                            "length": 20,
                            "width": 20,
                            "currency_code": "MYR",
                            "value": 50,
                            "quantity": 2,
                            "insurance_purchase": null
                        }
                    ],
                    "features": {
                        "cod": false,
                        "shipment_tracking_whatsapp": false,
                        "shipment_tracking_sms": false,
                        "shipment_tracking_email": false
                    },
                    "errors": [
                        "The receiver postcode field is required "
                    ]
                }
            ]
        }
    ]
}
```
