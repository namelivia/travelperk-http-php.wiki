## List All Invoices
[List All Invoices reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-invoice).

This function will return a list of all invoices.
```php
# Retrieve all invoices without pagination
$invoices = $travelperk->expenses()->invoices()->query()->get();

#Retrieve an invoices paginated response
$invoices = $travelperk->expenses()->invoices()->query()->setOffset(50)->setLimit(10)->get();
```

## Retrieve an invoice
[Retrieve an invoice reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#get-invoice).

Given the serial number, this function will get the contents of a single invoice.
```php
$invoice = $travelperk->expenses()->invoices()->get('your-invoice-serial-number');
```
## Retrieve invoice PDF
[Retrieve invoice PDF reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#download-pdf).

Given the serial number, this function will get the contents of a single invoice as a PDF file.
```php
$invoice = $travelperk->expenses()->invoices()->pdf('your-invoice-serial-number');
```
## List all invoice lines
[List all invoice lines reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-invoice-lines-1).

This function will return a list of all invoice lines.
```php
# Retrieve all invoice lines without pagination
$invoices = $travelperk->expenses()->invoices()->linesQuery()->get();

#Retrieve an invoice lines paginated response
$invoices = $travelperk->expenses()->invoices()->linesQuery()
  ->setOffset(50)
  ->setLimit(10)
  ->get();
```

## Get billing periods

Will return all possible billing periods.
```php
$travelperk->expenses()->invoices()->billingPeriods();
```

## Get statuses

Will return all possible statuses.
```php
$travelperk->expenses()->invoices()->statuses();
```


## Get sorting values

Will return all possible sorting values.
```php
$travelperk->expenses()->invoices()->sorting();
```