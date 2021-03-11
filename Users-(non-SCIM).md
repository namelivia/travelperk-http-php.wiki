## List All Users
[List All Users reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-users-1).

This function will return a list of all users.
```php
# Retrieve all users without pagination
$users = $travelperk->users()->users()->query()->get();

#Retrieve an invoices paginated response
$users = $travelperk->users()->users()->query()->setOffset(50)->setLimit(10)->get();
```