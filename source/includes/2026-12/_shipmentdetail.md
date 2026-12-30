<h1 id="shipment-details-2026-12">Shipment Details</h1>

This endpoint allows users to retrieve detailed information about a specific shipment using its shipment number.

<h2 id="http-request-detail-2026-12">HTTP Request (Detail)</h2>

`POST https://api.easyparcel.com/open_api/2026-12/shipment/details`

<h2 id="shipment-details-request-parameters-2026-12">Shipment Details Request</h2>

| Parameter       | Type    | Required | Description                | Remarks                |
|-----------------|---------|----------|----------------------------|------------------------|
| shipment_number | string  | Yes      | Shipment number to query   | Format: ES-YYMM-XXXXX  |

### Request Sample

```json
{
  "shipment_number": "ES-2612-X2KV5"
}
```


<h2 id="shipment-details-return-parameters-2026-12">Shipment Details Response</h2>

### Response Sample

```json
{
    "status_code": 200,
    "message": "success",
    "data": [
        {
            "shipment_number": "ES-2612-X2KV5",
            "order_number": "EI-2612-U8FZW",
            "shipment_details": {
                "weight": 0.5,
                "height": 5,
                "length": 5,
                "width": 5,
                "shipment_status_code": 5,
                "shipment_status": "Delivered",
                "parcels_value": "50",
                "insurance_label": "basic",
                "awb_number": "SAMPLE000000002",
                "awb_url": "https://example.com/awb/SAMPLE000000002.pdf",
                "tracking_url": "https://app.easyparcel.com/tools/easytrack/details?courier=Sample Courier&awb=SAMPLE000000002",
                "coll_date": "2026-12-03 00:00:00",
                "reference": null
            },
            "parcel_content": [
                {
                    "content": "Electronics",
                    "weight": "0.50000",
                    "height": 5,
                    "length": 5,
                    "width": 5,
                    "value": 50,
                    "currency_code": "SGD"
                }
            ],
            "courier": {
                "courier_name": "Sample Courier",
                "service_id": "EP-CS0AP",
                "courier_id": "EP-CR0AP",
                "courier_logo": "https://s3-ap-southeast-1.amazonaws.com/easyparcel-static/Public/source/general/img/couriers/aramex.jpg",
                "service_types": "Sample Courier (Drop-Off)"
            },
            "sender": {
                "name": "John Doe",
                "company_name": "ABC Corp",
                "email": "test@easyparcel.com",
                "contact": "+6560000000",
                "alternative_contact": null,
                "subdivision_code": null,
                "postal_code": "000000",
                "country": "SG",
                "address1": "123 Main St",
                "address2": "Apt 4B",
                "city": "Singapore"
            },
            "receiver": {
                "name": "Jane Smith",
                "company_name": "XYZ Inc",
                "email": "test@easyparcel.com",
                "contact": "+6560000000",
                "alternative_contact": null,
                "subdivision_code": null,
                "postal_code": "000000",
                "country": "SG",
                "address1": "456 High St",
                "address2": "Floor 2",
                "city": "Singapore",
                "tax_id": null
            },
            "pricing": {
                "currency_code": "SGD",
                "total_price": "10.00",
                "is_adjustment_final": true,
                "adjusted_total_price": "13.27",
                "shipment_price": "9.17",
                "tax_price": "0.83",
                "sms_notification": null,
                "email_notification": null,
                "whatsapp_notification": null,
                "awb_branding": null,
                "insurance": null,
                "ddp": null,
                "byoc_charges": null,
                "byoc_charges_tax": null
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
                    "created_at": "2026-12-10 03:00:00",
                    "weight": {
                        "declared_weight": 0.5,
                        "courier_weight": 2,
                        "unit": "kg"
                    },
                    "adjustment_timeline": [
                        {
                            "description": "Adjustment Created",
                            "created_at": "2026-12-10 03:00:00"
                        },
                        {
                            "description": "Pending Deduction",
                            "created_at": "2026-12-10 03:00:00"
                        },
                        {
                            "description": "In Review",
                            "created_at": "2026-12-11 06:20:00"
                        },
                        {
                            "description": "Deduction Paused",
                            "created_at": "2026-12-11 06:20:00"
                        },
                        {
                            "description": "Appeal Resolved",
                            "created_at": "2026-12-16 04:10:00"
                        },
                        {
                            "description": "Pending Deduction",
                            "created_at": "2026-12-16 04:10:00"
                        },
                        {
                            "description": "Paid",
                            "created_at": "2026-12-18 00:00:12"
                        }
                    ],
                    "appeal_timeline": [
                        {
                            "description": "Document Submitted",
                            "created_at": "2026-12-11 06:20:00"
                        },
                        {
                            "description": "Courier Reviewing",
                            "created_at": "2026-12-12 02:05:00"
                        },
                        {
                            "description": "Courier Rejected",
                            "created_at": "2026-12-16 04:10:00"
                        }
                    ]
                }
            ]
        }
    ]
}
```

### Response Sample (Charged, Then Appealed and Refunded)

The customer was charged first, then appealed. The courier approved the appeal, so the charge was refunded and `adjusted_total_price` went back to `total_price`. Only the related fields are shown.

```json
{
    "pricing": {
        "currency_code": "SGD",
        "total_price": "10.00",
        "is_adjustment_final": true,
        "adjusted_total_price": "10.00"
    },
    "adjustments": [
        {
            "adjustment_number": "EA-2612-F5G6H",
            "adjustment_type": "Domestic Weight Adjustment",
            "reason": "SAMPLE000000003 (from 0.50kg to 2.00kg)",
            "currency_code": "SGD",
            "amount": "3.00",
            "tax_amount": "0.27",
            "total_amount": "3.27",
            "refunded_amount": "3.27",
            "applied_amount": "0.00",
            "status_code": 3,
            "status": "Waived",
            "appeal_status_code": 8,
            "appeal_status": "Courier Approved",
            "scheduled_charge_at": "2026-12-08 03:00:00",
            "charged_at": "2026-12-09 00:00:12",
            "created_at": "2026-12-01 03:00:00",
            "weight": {
                "declared_weight": 0.5,
                "courier_weight": 2,
                "unit": "kg"
            },
            "adjustment_timeline": [
                {
                    "description": "Adjustment Created",
                    "created_at": "2026-12-01 03:00:00"
                },
                {
                    "description": "Pending Deduction",
                    "created_at": "2026-12-01 03:00:00"
                },
                {
                    "description": "Paid",
                    "created_at": "2026-12-09 00:00:12"
                },
                {
                    "description": "In Review",
                    "created_at": "2026-12-10 06:20:00"
                },
                {
                    "description": "Appeal Resolved",
                    "created_at": "2026-12-15 04:10:00"
                },
                {
                    "description": "Waived",
                    "created_at": "2026-12-15 04:10:00"
                }
            ],
            "appeal_timeline": [
                {
                    "description": "Document Submitted",
                    "created_at": "2026-12-10 06:20:00"
                },
                {
                    "description": "Courier Reviewing",
                    "created_at": "2026-12-11 02:05:00"
                },
                {
                    "description": "Courier Approved",
                    "created_at": "2026-12-15 04:10:00"
                }
            ]
        }
    ]
}
```

### Main Response Structure

| Parameter    | Type    | Description                           |
|--------------|---------|---------------------------------------|
| status_code  | int     | Status code of the response           |
| message      | string  | Response message                      |
| data         | array   | Array containing the shipment details |

### Shipment Object

| Parameter         | Type    | Description                            |
|-------------------|---------|----------------------------------------|
| shipment_number   | string  | Unique shipment identifier             |
| order_number      | string  | Order number associated with shipment  |
| shipment_details  | object  | Detailed shipment information          |
| parcel_content    | array   | List of items in the shipment          |
| courier           | object  | Courier service information            |
| sender            | object  | Sender information                     |
| receiver          | object  | Receiver information                   |
| pricing           | object  | Detailed pricing breakdown             |
| adjustments       | array   | Price adjustments of this shipment, newest first. Empty if there are none. See [Adjustment Object](#shipment-detail-adjustment-object-2026-12) |

### Shipment Details Object

| Parameter           | Type      | Description                                 |
|---------------------|-----------|---------------------------------------------|
| weight              | double    | Total weight of the shipment                |
| height              | double    | Height of the shipment                      |
| length              | double    | Length of the shipment                      |
| width               | double    | Width of the shipment                       |
| shipment_status_code| int       | Status code of the shipment                 |
| shipment_status     | string    | Human-readable shipment status              |
| parcels_value       | string    | Total value of items in the shipment        |
| insurance_label     | string    | Insurance information (null if not insured) |
| awb_number          | string    | Airway bill number (null if not assigned)   |
| tracking_url        | string    | URL to track the shipment                   |
| awb_url             | string    | URL to access the airway bill               |
| coll_date           | string    | Collection date and time                    |
| reference          | string    | Reference of ther parcel                    |

### Parcel Content Object

| Parameter       | Type      | Description                       |
|-----------------|-----------|-----------------------------------|
| content         | string    | Description of the item           |
| weight          | string    | Weight of the item                |
| height          | int       | Height of the item                |
| length          | int       | Length of the item                |
| width           | int       | Width of the item                 |
| value           | double    | Monetary value of the item        |
| currency_code   | string    | Currency code for the item value  |

### Courier Object

| Parameter       | Type      | Description                            |
|-----------------|-----------|----------------------------------------|
| courier_name    | string    | Full name of the courier company       |
| service_id      | string    | Unique identifier for the service      |
| courier_id      | string    | Unique identifier for the courier      |
| courier_logo    | string    | URL to the courier logo image          |
| service_types   | string    | Type of courier service                |

### Sender Object

| Parameter           | Type      | Description                                |
|---------------------|-----------|--------------------------------------------|
| name                | string    | Name of the sender                         |
| company_name        | string    | Company name of the sender                 |
| email               | string    | Email address of the sender                |
| contact             | string    | Contact number with country code           |
| alternative_contact | string    | Alternative contact number (null if none)  |
| subdivision_code    | string    | State/province code (null if not provided) |
| postal_code         | string    | Postal/ZIP code                            |
| country             | string    | Country code                               |
| address1            | string    | First line of the sender's address         |
| address2            | string    | Second line of the sender's address        |
| city                | string    | City/town of the sender                    |

### Receiver Object

| Parameter           | Type      | Description                                 |
|---------------------|-----------|---------------------------------------------|
| name                | string    | Name of the receiver                        |
| company_name        | string    | Company name of the receiver                |
| email               | string    | Email address of the receiver               |
| contact             | string    | Contact number with country code            |
| alternative_contact | string    | Alternative contact number (null if none)   |
| subdivision_code    | string    | State/province code (null if not provided)  |
| postal_code         | string    | Postal/ZIP code                             |
| country             | string    | Country code                                |
| address1            | string    | First line of the receiver's address        |
| address2            | string    | Second line of the receiver's address       |
| city                | string    | City/town of the receiver                   |
| tax_id              | string    | Receiver's tax ID or customs code, e.g. the Korea PCCC (null if none). All but the last 4 characters are hidden (e.g. `*********9012`) unless your app has access to full receiver details |

### Pricing Object

| Parameter               | Type      | Description                                      |
|-------------------------|-----------|--------------------------------------------------|
| currency_code           | string    | Currency code for all pricing                    |
| total_price             | string    | Amount charged by EasyParcel when the shipment was booked, including tax, any enabled add-ons and any free credit used. It does not change after cancellation. For a BYOC shipment the base is the BYOC platform charge + its tax (the courier cost goes to the account's own courier account); otherwise it is the shipment charge. |
| is_adjustment_final          | boolean   | Whether `adjusted_total_price` is final. `true`: no adjustment on this shipment is under appeal or can still be appealed. `false`: at least one is, so `adjusted_total_price` can still change. null: no adjustments. See [When the Price Is Final](#price-final-2026-12) |
| adjusted_total_price         | string    | `total_price` - cancellation refunds + adjusted price. The adjusted price is the `total_amount` of every adjustment that is Paid, or that is unpaid and can no longer be appealed. Waived, In Review and Resolving For You adjustments are not counted. Same as `total_price` if there are no counted adjustments and no refunds |
| shipment_price          | string    | Base shipping cost. For a BYOC shipment this is the courier's own shipping cost, billed to the account's own courier account (not to EasyParcel). |
| tax_price               | string    | Tax amount, including any enabled add-on tax. For a BYOC shipment the base is the tax on the BYOC platform charge. |
| sms_notification        | string    | Price for SMS notification (null if not enabled) |
| email_notification      | string    | Price for email notification (null if not enabled) |
| whatsapp_notification   | string    | Price for WhatsApp notification (null if not enabled) |
| awb_branding            | string    | Price for AWB branding (null if not enabled)     |
| insurance               | string    | Price for insurance (null if not purchased)      |
| ddp                     | string    | Delivered Duty Paid fee (null if not applicable) |
| byoc_charges            | string    | EasyParcel's BYOC platform charge for this shipment (null for a non-BYOC shipment). |
| byoc_charges_tax        | string    | Tax on the BYOC platform charge (null for a non-BYOC shipment). |

<h3 id="shipment-detail-adjustment-object-2026-12">Adjustment Object</h3>

Each adjustment has all the fields of the [Adjustment Object](#shipment-adjustment-object-2026-12) in Shipment Listing, plus:

| Parameter           | Type   | Description                                                        |
|---------------------|--------|--------------------------------------------------------------------|
| weight              | object | Declared and courier weight (null when the adjustment is not about weight) |
| adjustment_timeline | array  | Changes to the adjustment, oldest first                            |
| appeal_timeline     | array  | Steps of the appeal, oldest first. Empty if there is no appeal     |

See [Adjustment Status](#price-adjustment-status-2026-12) and [Appeal Status](#price-adjustment-appeal-status-2026-12) for the status codes, and [When You Can Appeal](#price-adjustment-can-appeal-2026-12) for the appeal rules.

### Weight Object

`weight` is null when the adjustment is not about weight.

| Parameter       | Type   | Description                                          |
|-----------------|--------|------------------------------------------------------|
| declared_weight | double | Weight the shipment was charged for before the adjustment |
| courier_weight  | double | Weight measured by the courier                       |
| unit            | string | Always `kg`                                          |

### Adjustment Timeline Object

Each entry in `adjustment_timeline` is one change to the adjustment, oldest first.

| Parameter   | Type   | Description                     |
|-------------|--------|---------------------------------|
| description | string | What happened                   |
| created_at  | string | When it happened, in UTC        |

### Appeal Timeline Object

Each entry in `appeal_timeline` is one step of the appeal, oldest first. The array is empty if there is no appeal.

| Parameter   | Type   | Description                                                                 |
|-------------|--------|-----------------------------------------------------------------------------|
| description | string | [Appeal Status](#price-adjustment-appeal-status-2026-12) text at that step. May be followed by a remark, e.g. `Resubmit Document - Photo is not clear` |
| created_at  | string | When it happened, in UTC                                                    |

<h3 id="shipment-detail-amount-final-2026-12">Can the amount change after booking?</h3>

`total_price` is the amount charged when the shipment was booked. It does not change afterwards, not after delivery and not after cancellation.

`adjusted_total_price` can change, because it includes price adjustments and cancellation refunds. Check `is_adjustment_final` to see whether the adjustments are final. It does not cover refunds.

- **Price adjustments.** If the courier finds the parcel's actual weight or size differs from what was declared, EasyParcel raises a price adjustment for the difference. It is listed in `adjustments`, and added to `adjusted_total_price` when it is Paid or can no longer be appealed, see [When the Price Is Final](#price-final-2026-12). A new adjustment can still arrive after delivery, and `adjusted_total_price` and `is_adjustment_final` are then updated. To pay or submit an appeal, use Price Adjustment in your EasyParcel account.
- **Cancellation refunds.** When a shipment is cancelled and refunded, the refunded amount, including tax and free credit, is taken off `adjusted_total_price`. If everything is refunded and there are no counted adjustments, it is `0.00`. `total_price` stays the same. See [Cancel Shipments](#cancel-shipments-2026-12).


### Error Response

If the shipment is not found or the request is invalid, the API will return an error response:

```json
{
    "status_code": 404,
    "message": "No Order with shipment_number ES-2601-K8S3 found from this account",
    "data": []
}
```

<h2 id="usage-notes-shipment-detail-2026-12">Usage Notes (Detail)</h2>

1. This endpoint retrieves comprehensive information about a single shipment.
2. The shipment number must be in the format ES-YYMM-XXXXX (e.g., ES-2504-3WYYP).
3. Values for various fields like awb_number, insurance_label, etc. may be null if they aren't applicable to the shipment's current status.
4. Pricing details provide a complete breakdown of all charges associated with the shipment.
5. The tracking_url can be used to provide tracking information to customers.
