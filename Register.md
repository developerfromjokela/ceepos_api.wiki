## Register, step 1
POST request to `/Customers/`

With JSON Body:

```json
{
    "firstName": "<name>",
    "lastName": "<name>",
    "email": "example@example.co",
    "password": "<password>",
    "shopPassword": "<4-digit pin-code>",
    "phone": "<phone>"
}
```

Valid response (OK 200):
```json
{
    "uuid": "<userid>",
    "email": "<email>",
    "firstName": "<name>",
    "lastName": "<name>",
    "phone": "<phone>",
    "shopPassword": "<4-digit pin-code>",
    "activeSeller": "",
    "activeProvider": ""
}
```

## Register, step 2, activate account
Ceepos sent an activation code to the email address you registered with.

Account activation would be an GET request with following URL:

`/Customers/<account_email>/verification/<verification_code_from_email>`

Valid response:

```json
{
    "uuid": "<userid>",
    "email": "<email>",
    "firstName": "<name>",
    "lastName": "<name>",
    "phone": "<phone>",
    "shopPassword": "<4-digit pin-code>",
    "activeSeller": "",
    "activeProvider": "",
    "emailVerified": true
}
```

Now your email is verified, you can proceed to sign in.