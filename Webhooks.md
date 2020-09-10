## List all webhooks
[List all webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-webhooks).

This function will list all webhook subscriptions.
```php
$webhooks = $travelperk->webhooks()->webhooks()->all();
```

## Create a webhook
[Create a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#subscribe-to-event).

This function will create a webhook that will subscribe to one or more events.
```php
$webhook = $travelperk->webhooks()->webhooks()->create(
  new CreateWebhookInputParams(
    'webhookName',
    'webhookUrl',
    'webhookSecret',
    'webhookEvents'
  )
);
```