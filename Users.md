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

## Create a new user
[Create a new user reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#create-a-new-user).

Given some mandatory parameters, this function will create and return new user.

```php
$newUser = $travelperk->scim()->users()->create(
  new CreateUserInputParams(
    'username',
    true, # Create an active user
    new NameInputParams(
      'Given name',
      'Family name'
    )
  )
);
```

## Retrieve a user
[Retrieve a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-a-user-1).

Given a user id this function will return all user fields.
```php
$userId = 1;
$user = $travelperk->scim()->users()->get($userId);
```

## Update a user
[Update a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#update-a-user).

This operation [has not been implemented yet](https://github.com/namelivia/travelperk-http-php/issues/7) you can use Replace a user instead.

## Replace a user
[Replace a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#replace-a-user).

Given a user id and a set of attributes this will override all of a user's attributes.
```php
$userId = 1;
$replacedUser = $travelperk->scim()->users()->replace(
  $userId,
  new ReplaceUserInputParams(
    'username',
    true, # Active user
    new NameInputParams(
      'Given name',
      'Family name'
    )
  )
);
```

## Delete a user
[Delete a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#deactivate-a-user).

Given a user id this function will remove it.
```php
$userId = 1;
$travelperk->scim()->users()->delete($userId);
```