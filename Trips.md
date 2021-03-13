## List All Trips
[List All Trips reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-trips).

This function will return a list of all trips.
```php
# Retrieve all trips without pagination
$users = $travelperk->trips()->trips()->query()->get();

#Retrieve a trips paginated response
$users = $travelperk->trips()->trips()->query()->setOffset(50)->setLimit(10)->get();
```