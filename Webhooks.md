## List all webhooks
[List all webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-webhooks).

This function will list all webhook subscriptions.
```php
$webhooks = $travelperk->webhooks()->webhooks()->all();
```

## Create a webhook
[Create a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#subscribe-to-event).

Given the attributes for a new webhook, this function will create a webhook that will subscribe to one or more events.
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

## Retrieve a webhook
[Retrieve a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#get-subscription-details).

Given a webhook id this function will get the details for an specific webhook.
```php
$webhook = $travelperk->webhooks()->webhooks()->get('webhook-id');
```

## Update a webhook
[Update a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#update-subscription).

Given an id and the attributes to update for a webhook, this function will update the webhook and set the attributes passed.
```php
$webhook = $travelperk->webhooks()->webhooks()->update(
  'webhook-id',
  new UpdateWebhookInputParams()
    ->setName('newName') # Update the name
    ->setEnabled(false) # And disable the webhook
  )
);
```

## Test a webhook
[Test a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#delete-webhook-subscription).

Given a webhook id this function will perform a test call to the endpoint url.
```php
$webhook = $travelperk->webhooks()->webhooks()->test('webhook-id');
```

## Delete a webhook
[Delete a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#delete-webhook-subscription).

Given a webhook id this function will remove the webhook.
```php
$webhook = $travelperk->webhooks()->webhooks()->delete('webhook-id');
```