# Sign Verification
When using trade APIs, api key and api secret is required. Your API ID must have trade permission.
## REST API Sample
This is a sample of place order API (POST api.exchange.com/create-order), the parameters are below,
## API parameters
symbol=btcusdt, type=buy-limit, price=10000.00, qty=1.0000
## API ID parameters
apiid=123456, secret=abcdef
* Connect all the parameters with ‘&’，
api_key=123456&price=10000.00&qty=1.0000&secret=ABCDEF&symbol=BTCUSDT&TYPE=BUY
### Please use POST method to request the trade APIs.
