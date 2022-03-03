## Get flight emissions
[Get flight emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-flight).

This function will return the carbon emissions for a flight.
```php
$travelperk->greenPerk()->greenPerk()->flightEmissions(
  'BCN',
  'LHR',
  'economy',
  'BA'
)
```

## Get train emissions
[Get train emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-train).

This function will return the carbon emissions for a train.
```php
$travelperk->greenPerk()->greenPerk()->trainEmissions(
  'c44ba069-4109-4b40-815c-bf519c2c2844',
  '637d125e-9d00-478a-822c-e60c6e219227',
  'eurostar'
)
```

## Get car emissions
[Get car emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-car).

This function will return the carbon emissions for a car.
```php
$travelperk->greenPerk()->greenPerk()->carEmissions('MCFD', 2, 100)
```

## Get hotel emissions
[Get hotel emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-hotel).

This function will return the carbon emissions for a hotel.
```php
$travelperk->greenPerk()->greenPerk()->hotelEmissions('ES', 2)
```