The Refresh API key function allows users to generate a new API key using their refresh token. This lets users rotate their API key on their own schedule without contacting Brooklyn Health.

Each refresh issues a new API key and a new refresh token. The previous API key and refresh token are deactivated immediately, so all subsequent calls to WillisAPI Client functions must use the new API key, and the next refresh must use the new refresh token.

## Usage

```py
import willisapi_client as willisapi

result = willisapi.refresh_api_key(
    refresh_token="your_refresh_token",
    env="dev"
)

print(result)
```

### Parameters

- `refresh_token` (str): Your current refresh token.
- `env` (str, optional): The target environment for the API request; default is "prod".

### Exception handling

The function raises a `WillisException` whenever an API request fails, allowing errors to be handled explicitly using a `try/except` block.

```py
import willisapi_client as willisapi
from willisapi_client import WillisException

try:
    result = willisapi.refresh_api_key(
        refresh_token="your_refresh_token",
        env="dev"
    )
except WillisException as e:
    print(e.status)
    print(e.code)
    print(e.message)
```

The WillisException returns the following details:
- `status`: Overall request status (success or failure).
- `code`: Code identifying the request result.
- `message`: Description of the request result or error.

### Returns

- `dict`: A dictionary containing the status of the request and, if successful, the new API key and refresh token.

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

## Error codes and messages

This section outlines the possible error codes and their corresponding messages returned by the function.

| Error code | Status  | Message                                                   |
|------------|---------|-----------------------------------------------------------|
| 200        | SUCCESS | API key refreshed successfully.                           |
| 400        | FAILED  | Invalid request. Please check the request payload.        |
| 400        | FAILED  | Required fields are missing from the request.             |
| 401        | FAILED  | Invalid or missing access token.                          |
| 401        | FAILED  | Access token has expired.                                 |
| 403        | FAILED  | You do not have permission to perform this operation.     |
| 404        | FAILED  | Resource not found.                                       |
| 500        | FAILED  | Internal server error.                                    |
| 503        | FAILED  | The service is temporarily unavailable. Please try again later. |