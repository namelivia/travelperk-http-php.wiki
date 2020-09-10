## Service provider configuration
[Service provider configuration reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#service-provider-configuration).

This function will return TravelPerk's configuration details for our SCIM API, including which operations are supported..
```php
$config = $travelperk->scim()->discovery()->serviceProviderConfig();
```