After you've registered yourself an account, you'll need to sign in.

POST request to `/Customers/login/` with following JSON body:

```json
{
    "email": "<your_email>",
    "password": "<password>"
}
```

If you this response:
```json
{
    "error": {
        "statusCode": 401,
        "name": "Error",
        "message": "login failed as the email has not been verified",
        "code": "LOGIN_FAILED_EMAIL_NOT_VERIFIED",
        "details": {
            "userId": "5e822b9b-88dc-43f2-9f53-3bac04dbd295"
        }
    }
}
```
, you should activate account's email as described in [register documentation step 2](https://github.com/developerfromjokela/ceepos_api/wiki/Register#register-step-2-activate-account).

Valid response:
```json
{
    "created": "2021-04-13T16:40:09.698Z",
    "id": "<authtoken>",
    "ttl": 1209600,
    "userId": "<user_id>"
}
```

To authenticate almost all other requests, you would use `Authorization` header, with `id` as its value.