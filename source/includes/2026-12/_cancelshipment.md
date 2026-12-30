<h1 id="cancel-shipments-2026-12">Cancel Shipments</h1>

This endpoint allows users to cancel one or more shipments. Users can provide a list of shipment numbers along with cancellation remarks.

<h2 id="http-request-cancel-2026-12">HTTP Request (Cancel)</h2>

`POST https://api.easyparcel.com/open_api/2026-12/shipment/cancel`

<h2 id="cancel-request-parameter-2026-12">Cancel Request Parameters</h2>

### Request Sample

```json
{
    "cancel_list": [
        {
            "shipment_number": "ES-2601-K8S32",
            "remark": "test"
        },
        {
            "shipment_number": "ES-2601-XV7UN",
            "remark": "test"
        }
    ]
}
```

### Main Structure

| Parameter    | Type    | Required | Description                  |
|--------------|---------|----------|------------------------------|
| cancel_list  | array   | Yes      | List of shipments to cancel  |

### Cancel Item Object

| Parameter       | Type    | Required | Description                   | Remarks                     |
|-----------------|---------|----------|-------------------------------|----------------------------- |
| shipment_number | string  | Yes      | Shipment number to cancel     | Format: ES-YYMM-XXXXX       |
| remark          | string  | Yes      | Reason for cancellation       | -                           |

<h2 id="cancel-return-parameters-2026-12"> Cancel Return Parameters </h2>

### Successful Response Example

```json
{
    "status_code": 200,
    "message": "2 requests success, 0 request error.",
    "data": [
        {
            "status": "success",
            "message": "Shipment Cancelled",
            "shipment_number": "ES-2602-4VW9E"
        },
        {
            "status": "success",
            "message": "Shipment Cancelled",
            "shipment_number": "ES-2602-VC4KV"
        }
    ]
}
```

### Main Response Structure

| Parameter    | Type    | Description                                               |
|--------------|---------|-----------------------------------------------------------|
| status_code  | int     | Status code of the response                               |
| message      | string  | Summary message (e.g., "2 requests success, 0 request error.") |
| data         | array   | Array of cancellation results                             |

### Cancellation Result Object

| Parameter       | Type    | Description                              |
|-----------------|---------|------------------------------------------|
| status          | string  | Status of the cancellation request ("success" or "error") |
| message         | string  | Detailed message about the cancellation result |
| shipment_number | string  | The shipment number that was processed   |

### Error Response Example

```json
{
    "status_code": 200,
    "message": "0 requests success, 3 request error.",
    "data": [
        {
            "status": "error",
            "message": "Shipment Already Cancelled, Cannot Cancel Again",
            "shipment_number": "ES-2602-4VW9E"
        },
        {
            "status": "error",
            "message": "The shipment cancellation period is over (7 days from collection date: 2025-05-19)",
            "shipment_number": "ES-2602-VC4KV"
        },
        {
            "status": "error",
            "message": "Shipment Not Found",
            "shipment_number": "ES-2504-GPC39"
        }
    ]
}
```
<h2 id="usage-notes-cancellation-2026-12"> Usage Notes (Cancellation)</h2>

1. You can cancel multiple shipments in a single request by including them in the `cancel_list` array.
2. Only shipments that have not yet been processed by the courier can be cancelled.
3. Each shipment in the `cancel_list` will be processed independently - some may succeed while others fail.
4. A successful response (`status_code: 200`) does not guarantee all shipments were cancelled. Always check individual status values in the data array.
5. Cancellation remarks are mandatory and should provide a reason for the cancellation.
6. The API returns a 200 status code even when all cancellations fail, so always check the message and data fields.
7. **Refunds.** A shipment reported as `Shipment Cancelled` is refunded straight away, as part of the same request. What you paid from your credit wallet for the shipment and its add-ons (tax included) goes back to the credit wallet. What was paid with free credit goes back to free credit. Coupon discounts are not paid out as credit. The cancel response does not include the refund amount, and the shipment's `total_price` in [Shipment Details](#shipment-details-2026-12) is not reduced. The price after the refund is in `adjusted_total_price`.
