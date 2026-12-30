<h1 id="shipment-listing-2026-12">Shipment Listing</h1>

This endpoint allows users to retrieve a list of shipments with optional filtering parameters. Results are sorted by the latest shipments first.

<h2 id="http-request-listing-2026-12">HTTP Request (Listing)</h2>

`POST https://api.easyparcel.com/open_api/2026-12/shipment/list`

<h2 id="pagination-2026-12">Pagination</h2>

This API uses cursor-based pagination with the `before_shipment_number` parameter. To retrieve the next page of results:

1. Make your initial request with desired filters and `limit`
2. Note the `shipment_number` of the last shipment in the response
3. Use that shipment number as `before_shipment_number` in your next request to get older shipments

Since results are sorted newest first, each subsequent request returns the next set of older shipments.

### Request Sample

```json
{
  "limit": 3,
  "before_shipment_number": "ES-2601-K8S32",
  "shipment_status_code": "7",
  "date_from": "2025-04-01",
  "date_to": "2025-04-23"
}
```

> Note: You can submit a request without any filters, but the maximum limit is 250 shipments per API call. Results are sorted with the latest shipments first.

### Main Structure

| Parameter               | Type        | Required | Description                                | Remarks                                     |
|-------------------------|-------------|----------|--------------------------------------------|---------------------------------------------|
| limit                   | int         | No       | Maximum number of results to return        | Default: 10, Maximum: 250                   |
| before_shipment_number  | string      | No       | Get shipments before this shipment number  | For pagination purposes                     |
| shipment_status_code    | string      | No       | Filter by shipment status code             | Example: "7" for "Schedule In Arrangement"  |
| date_from               | date        | No       | Start date for filtering shipments         | Format: YYYY-MM-DD                          |
| date_to                 | date        | No       | End date for filtering shipments           | Format: YYYY-MM-DD                          |

<h2 id="shipment-listing-returned-parameters-2026-12">Returned Parameters</h2>

### Response Sample

```json
{
    "status_code": 200,
    "message": "success",
    "data": [
        {
            "shipment_number": "ES-2612-X2KV5",
            "awb_number": "SAMPLE000000002",
            "awb_url": "https://example.com/awb/SAMPLE000000002.pdf",
            "tracking_url": "https://app.easyparcel.com/tools/easytrack/details?courier=Sample Courier&awb=SAMPLE000000002",
            "shipment_status_code": 5,
            "shipment_status": "Delivered",
            "coll_date": "2026-12-03 00:00:00",
            "courier": {
                "service_type": "Sample Courier (Drop-Off)",
                "courier_id": "EP-CR0AP",
                "service_id": "EP-CS0AP",
                "courier_name": "Sample Courier",
                "courier_short_name": "Sample Courier",
                "courier_logo": "https://s3-ap-southeast-1.amazonaws.com/easyparcel-static/Public/source/general/img/couriers/"
            },
            "sender_details": {
                "name": "Sample Sender",
                "email": "test@easyparcel.com",
                "contact": "SG60000000",
                "alternative_contact": 0,
                "address1": "Sample Street 1",
                "subdivision_code": null,
                "postal_code": "000000",
                "country": "SG"
            },
            "receiver_details": {
                "name": "Sample Receiver",
                "email": "test@easyparcel.com",
                "contact": "SG60000000",
                "alternative_contact": 0,
                "subdivision_code": null,
                "postal_code": "000000",
                "country": "SG"
            },
            "pricing": {
                "currency_code": "SGD",
                "price": 9.17,
                "total_price": "10.00",
                "is_adjustment_final": true,
                "adjusted_total_price": "13.27"
            },
            "adjustments": [
                {
                    "adjustment_number": "EA-2612-D3E4F",
                    "adjustment_type": "Domestic Weight Adjustment",
                    "reason": "SAMPLE000000002 (from 0.50kg to 2.00kg)",
                    "currency_code": "SGD",
                    "amount": "3.00",
                    "tax_amount": "0.27",
                    "total_amount": "3.27",
                    "refunded_amount": "0.00",
                    "applied_amount": "3.27",
                    "status_code": 2,
                    "status": "Paid",
                    "appeal_status_code": 7,
                    "appeal_status": "Courier Rejected",
                    "scheduled_charge_at": "2026-12-17 03:00:00",
                    "charged_at": "2026-12-18 00:00:12",
                    "created_at": "2026-12-10 03:00:00"
                }
            ]
        },
        {
            "shipment_number": "ES-2612-K8S32",
            "awb_number": "SAMPLE000000001",
            "awb_url": "https://example.com/awb/SAMPLE000000001.pdf",
            "tracking_url": "https://app.easyparcel.com/tools/easytrack/details?courier=Sample Courier&awb=SAMPLE000000001",
            "shipment_status_code": 5,
            "shipment_status": "Delivered",
            "coll_date": "2026-12-03 00:00:00",
            "courier": {
                "service_type": "Sample Courier (Drop-Off)",
                "courier_id": "EP-CR0AP",
                "service_id": "EP-CS0AP",
                "courier_name": "Sample Courier",
                "courier_short_name": "Sample Courier",
                "courier_logo": "https://s3-ap-southeast-1.amazonaws.com/easyparcel-static/Public/source/general/img/couriers/"
            },
            "sender_details": {
                "name": "Sample Sender",
                "email": "test@easyparcel.com",
                "contact": "SG60000000",
                "alternative_contact": 0,
                "address1": "Sample Street 1",
                "subdivision_code": null,
                "postal_code": "000000",
                "country": "SG"
            },
            "receiver_details": {
                "name": "Sample Receiver",
                "email": "test@easyparcel.com",
                "contact": "SG60000000",
                "alternative_contact": 0,
                "subdivision_code": null,
                "postal_code": "000000",
                "country": "SG"
            },
            "pricing": {
                "currency_code": "SGD",
                "price": 9.17,
                "total_price": "10.00",
                "is_adjustment_final": null,
                "adjusted_total_price": "10.00"
            },
            "adjustments": []
        }
    ],
    "pagination": {
        "next_page_token": "eyJsYXN0X2lkIjoxMjM0NX0=",
        "next_shipment_number": "ES-2612-K8S32",
        "has_more": true,
        "limit": 2,
        "filter_applied": null
    }
}
```

The first shipment has one adjustment. It is Paid and its appeal failed, so it cannot be appealed again and `is_adjustment_final` is `true`. The second has none and was not cancelled, so `adjustments` is empty, `adjusted_total_price` is the same as `total_price` and `is_adjustment_final` is null.

### Main Response Structure

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| status_code         | int       | Status code of the response                |
| message             | string    | Response message                           |
| data                | array     | Array of shipment objects                  |

### Shipment Object

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| shipment_number     | string    | Unique shipment identifier                 |
| awb                 | string    | Airway bill number (null if not assigned)  |
| shipment_status_code| int       | Status code of the shipment                |
| shipment_status     | string    | Human-readable shipment status             |
| coll_date           | string    | Collection date and time                   |
| courier             | object    | Courier information                        |
| sender_details      | object    | Sender information                         |
| receiver_details    | object    | Receiver information                       |
| pricing             | object    | Pricing information                        |
| adjustments         | array     | Price adjustments of this shipment, newest first. Empty if there are none. See [Adjustment Object](#shipment-adjustment-object-2026-12) |

### Courier Object

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| service_type        | string    | Type of courier service                    |
| courier_id          | string    | Unique identifier for the courier          |
| service_id          | string    | Unique identifier for the service          |
| courier_name        | string    | Full name of the courier company           |
| courier_short_name  | string    | Short name of the courier company          |
| courier_logo        | string    | URL to the courier logo image              |

### Sender Details Object

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| name                | string    | Name of the sender                         |
| email               | string    | Email address of the sender                |
| contact             | string    | Contact number with country code           |
| alternative_contact | string/int| Alternative contact number (0 if none)     |
| address1            | string    | First line of the sender's address         |
| subdivision_code    | string    | State/province code (null if not provided) |
| postal_code         | string    | Postal/ZIP code                            |
| country             | string    | Country code                               |

### Receiver Details Object

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| name                | string    | Name of the receiver                       |
| email               | string    | Email address of the receiver              |
| contact             | string    | Contact number with country code           |
| alternative_contact | string/int| Alternative contact number (0 if none)     |
| subdivision_code    | string    | State/province code (null if not provided) |
| postal_code         | string    | Postal/ZIP code                            |
| country             | string    | Country code                               |

### Pricing Object

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| currency_code       | string    | Currency code for the price                |
| price               | double    | Price of the shipment. For a BYOC shipment this is the courier's own shipping cost (billed to the account's own courier account, not to EasyParcel). |
| total_price         | string    | Amount charged when the shipment was booked, including tax, add-ons and any free credit used. It does not change after cancellation. Same as `total_price` in Shipment Details |
| is_adjustment_final      | boolean   | Whether `adjusted_total_price` is final. `true`: no adjustment on this shipment is under appeal or can still be appealed. `false`: at least one is, so `adjusted_total_price` can still change. null: no adjustments. See [When the Price Is Final](#price-final-2026-12) |
| adjusted_total_price         | string    | `total_price` - cancellation refunds + adjusted price. The adjusted price is the `total_amount` of every adjustment that is Paid, or that is unpaid and can no longer be appealed. Waived, In Review and Resolving For You adjustments are not counted |

<h3 id="shipment-adjustment-object-2026-12">Adjustment Object</h3>

A price adjustment is an extra charge raised after a shipment is booked, for example when the courier's measured weight is higher than the weight you declared. One shipment can have more than one adjustment.

Adjustments of every status are returned.

| Parameter | Type | Description |
|-----------|------|-------------|
| adjustment_number   | string | Unique price adjustment number                                                |
| adjustment_type     | string | Type of charge, e.g. Domestic Weight Adjustment                                        |
| reason              | string | Why the adjustment was raised (may be null)                                   |
| currency_code       | string | Currency of the amounts                                                       |
| amount              | string | Adjustment amount, excluding tax                                              |
| tax_amount          | string | Tax on the adjustment. Estimated at the current tax rate until the adjustment is charged |
| total_amount        | string | Total including tax (`amount` + `tax_amount`)                                 |
| refunded_amount     | string | Amount returned to you after a successful appeal, including tax. `0.00` if nothing was refunded |
| applied_amount | string | Final amount of this adjustment only, including tax. `total_amount` when Paid, or when unpaid and no longer appealable. `0.00` when Waived. null in all other cases. It can still change while `is_adjustment_final` is `false` |
| status_code         | int    | See [Adjustment Status](#price-adjustment-status-2026-12)                       |
| status              | string | Human-readable status                                                         |
| appeal_status_code  | int    | See [Appeal Status](#price-adjustment-appeal-status-2026-12) (null if there is no appeal) |
| appeal_status       | string | Human-readable appeal status (null if there is no appeal)                |
| scheduled_charge_at | string | When the amount is due to be deducted, in UTC (may be null)                   |
| charged_at          | string | When the amount was charged, in UTC (null if not charged)                     |
| created_at          | string | When the adjustment was raised, in UTC                                        |

<h2 id="price-adjustment-status-2026-12">Adjustment Status</h2>

| Code | Status                        | Meaning                                                    |
|------|-------------------------------|------------------------------------------------------------|
| 1    | Pending Deduction             | Not charged yet                                            |
| 2    | Paid                          | Charged                                                    |
| 3    | Waived                        | Cancelled, nothing to pay. Refunded if already charged     |
| 4    | In Review                     | An appeal was submitted. Deduction is paused               |
| 5    | Failed Credit Deduction       | Deduction from EasyParcel credit failed. Still unpaid      |
| 6    | Failed Credit Card Deduction  | Credit card charge failed. Still unpaid                    |
| 7    | Resolving For You             | EasyParcel is handling the case for you                    |

<h2 id="price-adjustment-can-appeal-2026-12">When You Can Appeal</h2>

Appeals are submitted under Price Adjustment in your EasyParcel account, not through this API. A failed appeal is one that ended as Rejected, Courier Rejected or Expired.

| Status | Can appeal | Cannot appeal |
|--------|------------|---------------|
| Pending Deduction | First appeal: until `scheduled_charge_at`. After one failed appeal: once more, within 14 days of `created_at` | `scheduled_charge_at` has passed and you have not appealed, or one appeal failed and 14 days have passed, or two appeals failed |
| Paid | Once, within 14 days of `created_at` | More than 14 days since `created_at`, or an earlier appeal already failed |
| Waived, Failed Credit Deduction, Failed Credit Card Deduction | Only after one failed appeal, within 14 days of `created_at`, if it was never Paid | All other cases |
| In Review, Resolving For You | - | Always. An appeal or case is already open |

If `appeal_status` is Resubmit Document, the appeal is still open. Send the documents in the existing ticket instead of a new appeal.

<h2 id="price-final-2026-12">When the Price Is Final</h2>

Once an adjustment can no longer be appealed, its `total_amount` is added to `adjusted_total_price` automatically, even if it has not been charged yet.

| Adjustment | In `adjusted_total_price` | Final |
|------------|------------------|-------|
| Unpaid, can still be appealed | No | No |
| Unpaid, can no longer be appealed | Yes | Yes |
| Paid, can still be appealed | Yes | No |
| Paid, can no longer be appealed | Yes | Yes |
| In Review, Resolving For You | No | No |
| Waived | No | Yes |

Unpaid means Pending Deduction, Failed Credit Deduction or Failed Credit Card Deduction. `is_adjustment_final` is `true` only when every adjustment on the shipment is final.

`is_adjustment_final` covers the adjustments raised so far. If a new adjustment is raised later, EasyParcel waives one, or the shipment is cancelled and refunded, the price changes. For an unpaid adjustment the tax is an estimate until it is charged.

<h2 id="price-adjustment-appeal-status-2026-12">Appeal Status</h2>

| Code | Status             | Applies to          |
|------|--------------------|---------------------|
| 1    | Pending            | Other adjustments   |
| 2    | Approved           | Other adjustments   |
| 3    | Rejected           | Other adjustments   |
| 4    | Document Submitted | Weight adjustments  |
| 5    | Resubmit Document  | Weight adjustments  |
| 6    | Courier Reviewing  | Weight adjustments  |
| 7    | Courier Rejected   | Weight adjustments  |
| 8    | Courier Approved   | Weight adjustments  |
| 9    | Expired            | Weight adjustments  |

<h2 id="common-status-codes-shipment-listing-2026-12">Common Status Code</h2>

| Status Code | Description                                          |
|-------------|------------------------------------------------------|
| 200         | Successful request                                   |
| 400         | Bad request (missing or invalid parameters)          |
| 401         | Unauthorized (invalid authentication)                |
| 404         | Not found (no shipments matching the criteria)       |
| 500         | Server error                                         |

<h2 id="shipment-listing-usage-notes-2026-12">Usage Notes (Listing)</h2>

1. For pagination, use the `before_shipment_number` parameter with the last shipment number from the previous request.
2. Date filters (`date_from` and `date_to`) filter by the date the shipment was created.
3. Results are always sorted by newest first.
4. When no filters are applied, the API returns the most recent shipments up to the specified limit.
5. An adjustment can be raised after delivery, so check a shipment again later instead of only once.
6. A Paid adjustment can still be appealed in some cases, see [When You Can Appeal](#price-adjustment-can-appeal-2026-12). While the appeal is open it is In Review and is not included in `adjusted_total_price`. If the appeal succeeds, it becomes Waived, the charge is refunded and it stays out of `adjusted_total_price`. If the appeal fails, it goes back to Paid, is included again and can no longer be appealed.
7. For the weights, adjustment timeline and appeal timeline, use [Shipment Details](#shipment-details-2026-12).

---
