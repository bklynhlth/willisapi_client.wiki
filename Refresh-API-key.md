The Refresh API key function allows users to generate a new API key using their refresh token. This lets users rotate their API key on their own schedule without contacting Brooklyn Health.

Each refresh issues a new API key and a new refresh token. The previous API key and refresh token are deactivated immediately, so all subsequent calls to WillisAPI Client functions must use the new API key, and the next refresh must use the new refresh token.

## Usage

```py
import willisapi_client as willisapi

result = willisapi.refresh_api_key(
    refresh_token="your_refresh_token"
)

print(result)
```

### Parameters

- `refresh_token` (str): Your current refresh token

### Returns

- `dict`: A dictionary containing the status of the request and, if successful, the new API key and refresh token

## Key lifecycle

- `api_key`: Used to authenticate every function call. Replaced each time the refresh token is used.
- `refresh_token`: Used only to get a new API key. Each refresh token works once and is replaced with a new one on every refresh.

Save both the new API key and refresh token as soon as they are returned. If you lose your refresh token, please reach out to your technical contact at Brooklyn Health.

Store both securely and do not commit them to source code repositories or share them in plain text.

## Response

The JSON response below demonstrates the format returned when the API key is refreshed successfully.

```json
{
  "status": "SUCCESS",
  "code": "200",
  "message": "API key refreshed successfully.",
  "api_key": "your_new_api_key",
  "refresh_token": "your_new_refresh_token"
}
```
