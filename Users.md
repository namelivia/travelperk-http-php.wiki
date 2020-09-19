## List users
[List users endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-users).

This function will list all users.
```php
#Get all users without pagination
$users = $travelperk->scim()->users()->all();

#Get paginated users
$users = $travelperk->scim()->users()->all((new UsersInputParams())
  ->setCount(3)
  ->setStartIndex(3)
);
```