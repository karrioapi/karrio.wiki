## Client

Configure your client
```python
from open_mappers.mappers.dhl.dhl_client import  DHLClient

dhlClient = DHLClient(
  "https://xmlpi-ea.dhl.com/XMLShippingServlet",
  "YOUR_DHL_SITE_ID",
  "YOUR_DHL_SITE_PASSWORD",
  "YOUR_DHL_ACCOUNT_NUMBER"
)
```

## Providers

Use the default provider
```python
from open_mappers.mappers.dhl.dhl_provider import initProvider

dhlProvider = initProvider(dhlClient)
```
Create a custom provider
```python
from open_mappers.mappers.dhl.dhl_mapper import DHLMapper
from open_mappers.mappers.dhl.dhl_provider import DHLProvider

dhlMapper = DHLMapper(dhlClient)
customProvider = DHLProvider(dhlClient, mapper)
customProvider.name = "CustomProviderName"
```

## Quotes

Use DHL mapper and providers to get quotes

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

# get DHL quote request xml object from payload 
request = dhlProvider.mapper.quote_request(quoteRequest)

#request quotes from DHL servers using the provider
response = dhlProvider.get_quotes(request)

#extract domain response from DHL quote response
quotes = dhlProvider.mapper.quote_response(response)

print(jsonify(quotes))
# -->
#[
#    [ --> Quote list
#        {
#            "BaseCharge": 195.32,
#            "Discount": 0,
#            "DutiesAndTaxes": 0,
#            "ExtraCharges": [
#                {
#                    "Name": "FUEL SURCHARGE",
#                    "Value": 10.74
#                }
#            ],
#            "Provider": "DHL",
#            "ServiceName": "EXPRESS WORLDWIDE DOC",
#            "ServiceType": "TD",
#            "TotalCharge": 206.06
#        }
#    ],
#    [] --> Error list
#]

```

## Shipment
TODO

## Booking
TODO

## Tracking
TODO