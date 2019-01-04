## Authentications
Exchange API has two types of authentication, market and trade.
## Market API
Users can get latest market data via market APIs. Market APIs are public.
 
<table>
<thead>
		<tr>
			<th align="left">Features</th>
			<th align="left">API</th>
			<th align="left">Details</th>
		</tr>
		<tr>
			<td>Get Latest Price (Ticker)</td>
			<td>GET get-ticker</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Get-Ticker-%5BMarket%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Get Orderbook</td>
			<td>GET get-order-book</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Get-Orderbook-%5BMarket%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Get Symbol</td>
			<td>GET get-symbol</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Get-Symbols-%5BMarket%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Get Latest Trade Records</td>
			<td>GET get-trade</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Get-Trades-%5BMarket%5D" target="_blank" >Details</a></td>
		</tr>
</thead>
</table>


### Trade API
Users can trade via trade APIs in Exchange. Trade APIs are private. When using trade APIs, you need to sign according to API ID and Secret with trade permission.
 
<table>
<thead>
		<tr>
			<th align="left">Features</th>
			<th align="left">API</th>
			<th align="left">Details</th>
		</tr>
		<tr>
			<td>Get Account Balance</td>
			<td>POST get-balance</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Check-Balance-%5BTrade%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Place Order</td>
			<td>POST create-order</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Place-Order-%5BTrade%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Check Order Status</td>
			<td>POST order-info</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Check-Order-Status-%5BTrade%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Cancel Order</td>
			<td>POST cancel-order</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Cancel-Order-%5BTrade%5D" target="_blank" >Details</a></td>
		</tr>
		<tr>
			<td>Check Open Orders</td>
			<td>POST open-orders</td>
			<td><a href="https://github.com/inerexapi/exchange-api/wiki/Check-Open-Orders-%5BTrade%5D" target="_blank" >Details</a></td>
		</tr>
</thead>
</table>
