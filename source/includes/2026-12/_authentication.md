# <span style="color: black;"> Oauth Authentications </span>

EasyParcel's API uses the OAuth 2.0 authorization framework to ensure secure access to its services. OAuth 2.0 allows applications to authenticate and access the API on behalf of a user without directly exposing user credentials. 

## OAuth 2.0

- **Grant Types Supported**: Authorization Code

OAuth (Open Authorization) is an open standard protocol that allows secure authorization in a simple and standardized way from web, mobile, and desktop applications. EasyParcel uses OAuth to enable applications to securely access resources on behalf of the user without exposing the user's credentials.

**OAuth involves three main components:**

1. **Client**: The application requesting access to the user's resources.

2. **Resource Server**: The server hosting the protected resources.

3. **Authorization Server**: The server responsible for authenticating the user and issuing access tokens.

### Security Considerations
Ensure to use HTTPS to protect communication between clients and servers to prevent eavesdropping and man-in-the-middle attacks.

## OAuth 2.0 Authorization Flow

<p align="center">
<img width="435" height="587" alt="Screenshot 2026-01-15 at 11 25 12 AM" src="https://github.com/user-attachments/assets/96610ca2-031c-452b-a537-b671d8ba2a49" />
</p>

### Authorization Endpoint
The Authorization Endpoint is used by the client to obtain authorization from the resource owner via user-agent redirection.
### Authorization Endpoint URL: 
https://api.easyparcel.com/oauth/login

### Token Endpoint
The Token Endpoint is used by the client to obtain an access token by presenting its authorization grant.
### Token Endpoint URL: 
https://api.easyparcel.com/oauth/token

## Get OAuth Access token

1.) Pass the below params to the urls
```
https://api.easyparcel.com/oauth/login
```

Request:

| **Requested Parameters** | **Type** | **Required** | **Details**                                                                                                                   | Remarks |
| ------------------------ | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------- | ------- |
| client_id                | string   | Yes          | client_id of your application                                                                                                 | -       |
| redirect_uri             | string   | Yes          | The URL to which the client was redirected from the authorization server. The url of your app to redirect to                  | -       |
| state                    | string   | Optional     | Generate and pass a unique string that helps ensure the response comes from the same client request, preventing CSRF attacks. | -       |
| scope                    | string   | Optional     | The scopes this login asks for, separated by spaces or commas, for example `shipment:read imported_order:read`. Leave it out to get all of your app's permissions. It can only ask for fewer: a value outside your app's permissions refuses the login with `invalid_scope`. Ignored until your app's permissions are saved in the Developer Hub. | See [Scopes](#scopes-login) |

2.) Will be prompt to login (these below steps are to authorize linking the application to your easyparcel account)

1. Login to your easyparcel account
	<p align="center">
	<img width="2560" height="1246" alt="image" src="https://github.com/user-attachments/assets/89a970a8-754f-4250-a1c4-a3e0c8617479" alt="image" style="max-width: 105%; height: auto;"/>
	</p>

2. Select an account desire to link (You can select either Demo or live account)
	
	If you have not yet setup demo account, you follow : [To setup demo account](#sandbox-account)
   
	<p align="center">
   	<img width="2556" height="916" alt="image" src="https://github.com/user-attachments/assets/1c6e96d7-a716-4eb6-a33b-322d6759b40d" alt="image" style="max-width: 105%; height: auto;"/>
	</p>

3.  Allow access to Authorize link the account to with the application
   
	<p align="center">
	<img width="2560" height="1238" alt="image" src="https://github.com/user-attachments/assets/49c5f98a-da94-474b-b48f-b8926bda5b9f" alt="image" style="max-width: 105%; height: auto;"/>
	</p>

3.) Respond param in redirect url
Sample redirect url respond: 
```
https://your-callback-url/callback?code=(code that requires to regenerate access token)
```

- code(pass in get access token url)
- state (if got pass in auth url request)

| Responded Parameters | Type   | Details                                                                                                     | Remarks |
| -------------------- | ------ | ----------------------------------------------------------------------------------------------------------- | ------- |
| code                 | string | The authorization code to pass to Oauth to get the access token.                                          | -       |
| state                | string | A unique string that helps ensure the response comes from the same client request, preventing CSRF attacks. | -       |
| error                | string | Sent instead of `code` when the login is refused. `invalid_scope`: the `scope` asked for something outside your app's permissions, and nothing was granted. | See [Scopes](#scopes-login) |

4.) Pass the below params to get access token url or refresh access token url
```
https://api.easyparcel.com/oauth/token
```

**Request:**

- grant_type = “authorization_code”
- redirect_uri
- code
- refresh_token (if want refresh access token)
- state (optional)

Header
authorization - Basic [encoded base:64 format (app_client_id:app_secret)]

-> get the string for app_client_id and app_secret from developer hub <br> ->
Encode both client_id and app_secret into 64 format <br> ->
Use encoded value and pass back into Basic<br> 

| Requested Parameters | Type   | Required                                   | Details                                                                                                                                 | Remarks                      |
| -------------------- | ------ | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| grant_type           | string | Yes                                        | The authorization_code to generate the access token.                                                                                    | default = authorization_code refresh token = refresh_token|
| redirect_uri         | string | Yes                                        | The URI to which the client was redirected from the authorization server. The URL of your app to redirect to.                           | -                            |
| code                 | string | Yes                                        | The authorization code received from the OAuth flow that needs to be exchanged for an access token.                                     | -                            |
| refresh_token        | string | Optional (Required for refresh)            | The token that requests to generate a new access token once the current token expires.                                                  | -                            |
| state                | string | Optional                                   | Request to check the state. A unique string that helps ensure the response comes from the same client request, preventing CSRF attacks. | -                            |

5.) then will respond back with the access_token

```json
{
	"token_type": "Bearer",
	"expires_in": 36000,
	"expires_at": "2024-12-12T13:03:23.013Z",
	"access_token": "your access token",
	"refresh_token": "Your refresh token",
	"refresh_token_expires_in": 31557600,
	"refresh_token_expires_at": "2025-12-12T09:03:23.013Z",
	"scope": ["shipment:read", "imported_order:read"],
	
	"app": {
	"client_id": "your client-id",
	"callbackUrls": [],
	"redirectUris": [ "Your redirect uri"]
	}
}
```

| Responded Parameters     | Type      | Details                                                                            | Remarks              |
| ------------------------ | --------- | ---------------------------------------------------------------------------------- | -------------------- |
| token_type               | string    | Token type                                                                         | -                    |
| expires_in               | int       | The token life span in seconds                                                     | -                    |
| expires_at               | date time | The Access token expiry date                                                       | -                    |
| access_token             | string    | The access token, required to access the API                                       | -                    |
| refresh_token            | string    | The new Refresh token for the next refresh (Depends if requested on Oauth/token) | -                    |
| refresh_token_expires_in | int       | The refresh token life span in seconds                                             | -                    |
| refresh_token_expires_at | date time | The refresh token expiry date                                                      | -                    |
| scope                    | array     | The scopes this access token holds. A Full access token holds the Full access scope names. | Refer to [Scopes](#scopes) |
| app                      | array     | informations regarding your applications                                           | Refer to [App](#App) |

### App

| Responded Parameters | Type   | Details                                                                               | Remarks |
| -------------------- | ------ | ------------------------------------------------------------------------------------- | ------- |
| client_id            | string | Client ID of the application                                                          | -       |
| callbackUrls         | string | Destination that sends the user back after they have authenticated and granted access | -       |
| redirectUris         | string | Redirect destination for the user after the authorization process                     | -       |

6.) Use the access token to call the [API Endpoints](#version-2026-12)
