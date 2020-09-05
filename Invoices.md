## List All Invoices
[List All Invoices reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-invoice-profiles).

This function will return a list of all invoices.

Examples
```php
# Retrieve all invoices without pagination
$invoices = $travelperk->expenses()->invoices()->all();

#Retrieve an invoices paginated response
$invoices = $travelperk->expenses()->invoices()->all(
  (new InvoicesInputParams())->setOffset(50)->setLimit(10)
);
```
