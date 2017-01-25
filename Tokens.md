Many of the actions made available by the API require a CSRF token. If a token is required, the request body for a particular action will include a `token` key. This token can be obtained by sending a POST request to `/v1/tokens`. POST and PUT requests require tokens, while GET requests do not. Tokens obtained through this method will expire 10 minutes after creation or when they are used, irrespective of whether the request resulted in an error or not.

The response to this request if no errors occur will be:
```json
{
	"token": "$token"
}
```