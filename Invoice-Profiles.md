## List all invoice profiles
[List all invoice profiles reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-invoice-profiles).

This function will return a list of all invoice profiles.
```php
# Retrieve all invoice proflies without pagination
$invoices = $travelperk->expenses()->invoiceProfiles()->query()->get();

#Retrieve an invoices paginated response
$invoices = $travelperk->expenses()->invoiceProfiles()->query()
  ->setOffset(20)
  ->setLimit(30)
  ->get();
```