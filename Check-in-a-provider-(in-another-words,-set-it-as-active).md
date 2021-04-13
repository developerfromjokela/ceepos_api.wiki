Authenticated GET request to: `/Customers/<userId>/checkInProvider/<serviceProviderId>/` will set your active provider.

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
    "activeProvider": "6600EEDB-D8F8-4FC2-9681-084E85BD86D9",
    "emailVerified": true
}
```
Every response, which is by its model, this user info, will return the activeProvider.<br>
To get user info, check out [this documentation page](https://github.com/developerfromjokela/ceepos_api/wiki/User-Info).