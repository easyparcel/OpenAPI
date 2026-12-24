<h1 id="scopes"><span style="color: black;">Scopes</span></h1>

A scope is one permission your app holds on a connected EasyParcel account, such as "see your shipments" or "pay from your wallet". Ask only for the scopes your app needs: the user sees exactly those on the consent page, and the access token can call only the endpoints they open.

<h2 id="scopes-short-version">The short version</h2>

- Set your app's permissions in the Developer Hub: **Full access**, or **Choose permissions** from the 11 scopes below. See [Permissions](#developer-hub-permissions-2026-12).
- A login gets your app's permissions. To ask for fewer in one login, add `scope` to the [authorization URL](#get-oauth-access-token). You can never ask for more.
- Booking needs **both** `shipment:write` and `wallet:spend`.
- A call outside the token's scopes gets [HTTP 403 `insufficient_scope`](#scopes-403).
- An app created before scopes keeps working exactly as before until you save its Permissions page.
- Scopes are the same in every API version. Paths below are shown without the `/open_api/<version>` prefix, and a scope opens its endpoints in every version that has them.

<h2 id="scopes-table">Scopes and endpoints</h2>

| Scope | Area | Consent page line | Endpoints |
|---|---|---|---|
| `account:info` | Account | See your account details | `GET /account/get_account_information`<br>`GET /account/list_accounts`<br>`GET /organization/list`<br>`GET /organization/access` |
| `account:switch` | Account | Use this app on your other accounts where it is installed | `POST /account/switch_token` |
| `wallet:balance` | Wallet | See your wallet balance | `GET /wallet`<br>`GET /wallet/free_credit` |
| `wallet:spend` | Wallet | Pay from your wallet | Only together with `shipment:write`, to book:<br>`POST /shipment/submit_orders`<br>`POST /ondemand/order`<br>`POST /ondemand/priority_fee` |
| `rate:read` | Rates | See your shipping rates and coupons | `POST /shipment/quotations`<br>`GET /shipment/get_coupon_list`<br>`POST /shipment/get_coupon_discount`<br>`POST /insurance_quotations`<br>`POST /shipment/insurance_quotations`<br>`POST /ondemand/quotation`<br>`GET /ondemand/get_coupon_list` |
| `shipment:read` | Shipments | See your shipments, tracking and labels | `POST /shipment/list`<br>`POST /shipment/details`<br>`POST /shipment/tracking_status`<br>`GET /shipment/bulk_awbs`<br>`POST /ondemand/list`<br>`POST /ondemand/details` |
| `shipment:write` | Shipments | Book and cancel shipments | `POST /shipment/cancel`<br>`POST /ondemand/cancel`<br>Together with `wallet:spend`, to book:<br>`POST /shipment/submit_orders`<br>`POST /ondemand/order`<br>`POST /ondemand/priority_fee` |
| `imported_order:read` | Imported Orders | See the orders this app sent | `POST /imported_orders/tracking`<br>`GET /imported_orders/stores`<br>`POST /imported_orders/list` |
| `imported_order:write` | Imported Orders | Add and update orders | `POST /imported_orders/create`<br>`POST /imported_orders/update` |
| `address_book:read` | Address book | See your saved receiver addresses | `GET /address/search` |
| `einvoice:write` | E-invoice | Submit Malaysia e-invoices to LHDN | `POST /einvoice/malaysia/submit`<br>`POST /einvoice/malaysia/verify_access`<br>App-level: see [E-invoice](#scopes-einvoice). |

<h3 id="scopes-reference-data">Reference data</h3>

A token with at least one of the scopes above can also call these. They hold no account data, so they have no line on the consent page.

`GET /courier/list` · `POST /courier/get_courier_dropoff_points` · `POST /shipment/get_courier_dropoff_points` · `POST /courier/get_courier_pickup_points` · `GET /parcel_category/list` · `GET /hscode/list` · `POST /geocoding/search` · `POST /geocoding/reverse` · `GET /exchange_rate`

<h3 id="scopes-booking">Booking needs two scopes</h3>

| Your app holds | It can |
|---|---|
| `shipment:write` and `wallet:spend` | Book, pay and cancel |
| `shipment:write` only | Cancel only. Booking is refused. |
| `wallet:spend` only | Only [reference data](#scopes-reference-data). |

<h3 id="scopes-common-setups">Common setups</h3>

| Your integration | Ask for |
|---|---|
| A website or system that sends orders into Imported Orders and reads their bookings back | `imported_order:write` `imported_order:read` |
| Order and shipment tracking | `shipment:read`, plus `imported_order:read` if the orders are in Imported Orders |
| A platform serving many merchants, tracking only | `shipment:read`. Each merchant connects their own account. |
| Rates, booking and labels | `rate:read` `shipment:read` `shipment:write` `wallet:spend` |

<h2 id="scopes-full-access">Full access</h2>

**Full access** is the access every app had before scopes. A Full access token holds the app's original scope names, usually all eight of these:

`profile:read` `profile:write` `account:read` `account:write` `wallet:read` `wallet:write` `order:read` `order:write`

They are not among the 11 scopes above and you can't choose them one by one. Every endpoint keeps accepting a Full access token exactly as before.

<h2 id="scopes-existing-apps">Apps created before scopes</h2>

An app created before scopes keeps working exactly as before, until you save its Permissions page in the Developer Hub once:

- Its logins and tokens are Full access.
- A `scope` on its login link is ignored.
- Its existing tokens and refresh tokens are not changed.

Saving **Full access** keeps every login without `scope` exactly as before, and from then on a login can ask for fewer permissions with `scope`. Saving **Choose permissions** limits every new login to the scopes you chose.

<h3 id="scopes-not-covered">Scopes your app can't choose</h3>

An existing app can choose a scope only if its current access already reaches every endpoint that scope opens. The others are shown greyed out under **Not covered by this app's current access**. A new app can choose any of the 11.

| Scope | The app's current access must include |
|---|---|
| `account:info`, `account:switch`, `wallet:balance`, `imported_order:read`, `address_book:read`, `einvoice:write` | `account:read`, `wallet:read` |
| `shipment:read`, `imported_order:write` | `account:read`, `wallet:read`, `order:write` |
| `rate:read`, `shipment:write`, `wallet:spend` | `account:read`, `wallet:read`, `wallet:write`, `order:write` |

<h2 id="scopes-login">Asking for fewer in one login</h2>

Add `scope` to the [authorization URL](#get-oauth-access-token). Separate the values with spaces or commas. They are case-sensitive.

```
https://api.easyparcel.com/oauth/login?client_id=YOUR_CLIENT_ID&redirect_uri=https%3A%2F%2Fyourapp.com%2Fcallback&state=xyz&scope=shipment%3Aread%20imported_order%3Aread
```

What the login gets:

| Your app's permissions | No `scope` | With `scope` |
|---|---|---|
| **Chosen** | The scopes you chose | Exactly the values sent, if every one is among the scopes you chose. Anything else: `invalid_scope`. |
| **Full access**, saved in the Developer Hub | Full access | Only scopes from the table above, each one your app covers: exactly those.<br>No scope from the table above (only Full access names or other words): ignored, so the login gets Full access.<br>Anything else, such as a scope from the table above sent with a Full access name, or a value in the wrong case such as `Shipment:Read`: `invalid_scope`. |
| **Not saved yet** (an app created before scopes) | Full access | Ignored. The login gets Full access. |

**`invalid_scope`.** The login is refused and nothing is granted. The user is sent back to your `redirect_uri` with `error=invalid_scope` and your `state`. If the `redirect_uri` is not one registered for your app, the error is shown on the EasyParcel page instead.

The [token response](#get-oauth-access-token) always carries `scope`: the scopes the access token holds.

<h2 id="scopes-consent">Consent and connecting again</h2>

- The consent page lists exactly the scopes the token will get, grouped by area, using the lines in the [table](#scopes-table).
- When the user connects an account again, the consent page is skipped if that account already approved everything the login asks for. If the login asks for more than the account approved last time, the user sees the consent page again.
- A refreshed token has the same scopes as the token it replaces.

<h3 id="scopes-changing">When you change your app's permissions</h3>

The Developer Hub shows what a change does before you save it.

| You | What happens |
|---|---|
| Move from Full access to chosen scopes | Logins get only the chosen scopes. Each connected account sees the consent page once, the next time it connects. |
| Add a scope | Each connected account must approve it the next time it connects. |
| Remove a scope | New logins asking for it are refused with `invalid_scope`. |
| Move back to Full access | An account that approved fewer scopes sees the consent page before it gets a Full access token. |

Tokens already issued are not changed: they keep their scopes until they expire, and so do the tokens refreshed from them. Use the token from the account's next connection to work with the new permissions.

<h2 id="scopes-accounts">One account per token</h2>

A token with scopes from the table above works on one account: the one the user chose when connecting.

- **`POST /shipment/tracking_status`** looks up only that account's AWBs. Another account's AWB answers exactly like an unknown one.
- **`GET /account/list_accounts`** lists only the accounts the user owns (not ones they are only a member of) where your app is installed.
- **`POST /account/switch_token`** needs `account:switch`. It works only for an account the user owns where your app is already installed, and it never installs your app. The new token gets your token's scopes, limited to what that account approved.

<h3 id="scopes-einvoice">E-invoice is app-level</h3>

`einvoice:write` lets your app submit Malaysia e-invoices. It is not tied to the account that approved it: the `tin_no` you send decides whose e-invoice is submitted, and that TIN must have added EasyParcel as its intermediary in MyInvois. A token for a sandbox account is refused.

<h3 id="scopes-webhooks">Webhook: imported_order.fulfilled</h3>

An app with chosen permissions can subscribe to `imported_order.fulfilled` only if it has `imported_order:read`. A subscription made earlier keeps sending for an account until that account connects again without `imported_order:read`.

<h2 id="scopes-403">When a call is refused (HTTP 403)</h2>

A token with scopes from the table above that calls an endpoint outside them gets:

```json
{
  "status_code": 403,
  "request_id": "1766563200123.0f6b2c4e-8a1d-4c3e-9b7a-2d5e6f708192",
  "message": "insufficient_scope",
  "code": "SCOPE_INSUFFICIENT",
  "data": "This token needs the shipment:write and wallet:spend scopes"
}
```

| Field | Meaning |
|---|---|
| `message` | Always `insufficient_scope`. |
| `code` | Always `SCOPE_INSUFFICIENT`. |
| `data` | The scopes this endpoint needs. |

A Full access token gets the same 403 as before:

```json
{
  "status_code": 403,
  "request_id": "1766563200123.0f6b2c4e-8a1d-4c3e-9b7a-2d5e6f708192",
  "message": "Unauthorized Access",
  "data": "Invalid Access Token"
}
```

Retrying with the same token won't help. Make sure your app has the scopes named in `data` (add them on the Permissions page if needed), then have the user connect again to get a token that holds them.
