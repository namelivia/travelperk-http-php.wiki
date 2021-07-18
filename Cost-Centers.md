## List of cost centers
[List of cost centers endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#getting-started-with-your-api-2).

This function will return the list of all cost centers.
```php
$travelperk->costCenters()->costCenters()->all();
```

## Creating a cost center
[Creating a cost center reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#creation-of-a-cost-center).

This function will create a cost center with the provided name.
```php
$travelperk->costCenters()->costCenters()->create('your-new-cost-center-name');
```

## Details of a cost center
[Details of a cost center reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#details-of-a-cost-center).

This function will return the details of a cost center with its assigned users.
```php
$travelperk->costCenters()->costCenters()->get('your-cost-center-id');
```

## Update a cost center
[Update a cost center reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#update-a-cost-center).

This function will update the name and/or the archive status of a cost center.
```php
$travelperk->costCenters()->costCenters()->modify('your-cost-center-id')
  ->setName('New name')
  ->setArchive(false)
  ->save();
```

## Bulk update of cost centers
[Bulk update of cost centers reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#bulk-update-of-cost-centers).

This function will archive/unarchive a list of cost centers defined in the input.
```php
$travelperk->costCenters()->costCenters()->bulkUpdate()
  ->setIds(['one-cost-center-id', 'another-cost-center-id'])
  ->setArchive(false)
  ->save();
```


## Set users to a cost center
[Set users to a cost center reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#set-users-to-a-cost-center).

This function will  replace the users associated with the cost center with the list in the input.
```php
$travelperk->costCenters()->costCenters()->setUsers('your-cost-center-id')
  ->setIds(['one-user-id', 'another-user-id'])
  ->save();
```