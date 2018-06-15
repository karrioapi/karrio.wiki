## Client

Config your client
```python
from open_mappers.mappers.fedex.fedex_client import  FedexClient

fedexClient = FedexClient(
  "https://wsbeta.fedex.com:443/web-services",
  "FEDEX_USER_KEY",
  "FEDEX_PASSWORD",
  "FEDEX_ACCOUNT_NUMBER",
  "FEDEX_METER_NUMBER"
)
```

## Providers

Use the default provider
```python
from open_mappers.mappers.fedex.fedex_provider import initProvider

fedexProvider = initProvider(fedexClient)
```

## Quotes (Rate)

Use Fedex mapper and providers to get quotes

```python
from open_mappers.domain.entities import createQuoteRequest, jsonify

# json data

shipper = {"Address": {"PostalCode":"H3N1S4", "CountryCode":"CA"}}
recipient = {"Address": {"City":"Lome", "CountryCode":"TG"}}
shipmentDetails = {"Packages": [{"Id":"1", "Height":3, "Lenght":10, "Width":3,"Weight":4.0}]}

# create domain quote request object from json
quoteRequest = createQuoteRequest(
  Shipper=shipper,
  Recipient=recipient,
  ShipmentDetails=shipmentDetails
)

# get Fedex quote request xml object from payload 
request = fedexProvider.mapper.quote_request(quoteRequest)

# request quotes from Fedex servers using the provider
response = fedexProvider.get_quotes(request)

# extract domain response from Fedex quote response
quotes = fedexProvider.mapper.quote_response(response)

```

## Shipment
TODO

## Booking
TODO

## Tracking
TODO