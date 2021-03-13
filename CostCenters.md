## List of cost centers
[List of cost centers endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#getting-started-with-your-api-2).

This function will return the list of all cost centers.
```php
$travelperk->costCenters()->costCenters()->all();
```

## Details of a cost center
[Details of a cost center reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#details-of-a-cost-center).

This function will return will return the details of a cost center with Its assigned users.
```php
$costCenterId = "1";
$travelperk->costCenters()->costCenters()->get($costCenterId);
```