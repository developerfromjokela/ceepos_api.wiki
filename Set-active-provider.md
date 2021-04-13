Firstly get all [providers](https://github.com/developerfromjokela/ceepos_api/wiki/Providers-List).
Pick your desired provider, which should look like this in JSON Format:
```json
{
    "uuid": "21D9207D-FCFA-4BE6-8668-76FC3584F666",
    "key": "LUOVI",
    "serviceProviderId": "5648E84B-12B8-48C2-B9B3-28337DAB0D94"
}
```

To activate this provider, you would need to do a PUT request to following URL:
`/Customers/<user_id>/serviceProviders/rel/<serviceProviderId from json>/`.

Valid response:
```json
{
    "id": 2476,
    "customerId": "<your_user_id>",
    "serviceProviderId": "5648E84B-12B8-48C2-B9B3-28337DAB0D94"
}
```

Invalid request, such as invalid serviceProviderId just leaves the socket open, until it eventually times out by your HTTP client. Weird, but I guess **datanomi** developers don't care ¯\_(ツ)_/¯