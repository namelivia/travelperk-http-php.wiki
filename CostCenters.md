## List of cost centers
[List of cost centers endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#getting-started-with-your-api-2).

Given the origin, destination, and a `Carbon` date, this function will fetch the travel restrictions between the two locations at the specific date.
```php
$travelperk->travelSafe()->travelSafe()->travelRestrictions(
  'ES',
  'FR',
  'country_code',
  'country_code',
  Carbon::today()
);
```