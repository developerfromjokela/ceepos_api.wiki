When your provider is [activated](https://github.com/developerfromjokela/ceepos_api/wiki/Activate-provider), you can proceed to get its code.

To get qr code content, make an Authenticated GET Request to: `/Customers/<user_id>/qrcode/<serviceProviderId>`.

Valid response:
```json
{
    "qrcode": "CM:<unique_id_per_user>:<randomid>"
}
```

Error response, when provider is not activated:
```json
{
    "error": {
        "statusCode": 400,
        "name": "Error",
        "message": "{\"statuscode\":\"20\",\"statustext\":\"No ID found with <unique_id_per_user>.\"}"
    }
}
```

QR Code should be generated using response's `qrcode` content.
To get User ID, split the `qrcode` content with `:` delimiter, and get second item from array.