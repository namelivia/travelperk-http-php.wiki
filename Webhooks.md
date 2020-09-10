## List all webhook endpoints
[List all webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-webhooks).

This function will list all webhook subscriptions.
```php
$webhooks = $travelperk->webhooks()->webhooks()->all();
```