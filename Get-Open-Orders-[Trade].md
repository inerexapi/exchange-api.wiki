### POST open-orders
Get all open orders on a symbol. Careful when accessing this with no symbol.

### Permission
**Trade APIs are private. When using trade APIs, you need API ID and Secret has trade permission.**
**Parameters**

<table>
<thead>
		<tr>
			<th align="left">parameter</th>
			<th align="left">type</th>
			<th align="left">mandatory</th>
			<th align="left">value(s)</th>
			<th align="left">remarks</th>
		</tr>
		<tr>
			<td>api_key</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>symbol</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>secret</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>
			 
### Response
 
<table>
<thead>
		<tr>
			<th align="left">name</th>
			<th align="left">type</th>
			<th align="left">mandatory</th>
			<th align="left">value(s)</th>
			<th align="left">remarks</th>
		</tr>
		<tr>
			<td>status</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>timestamp</td>
			<td>long</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>orders</td>
			<td>object</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>

<table>
<thead>
		<tr>
			<th align="left">orders</th>
			<th align="left">type</th>
			<th align="left">mandatory</th>
			<th align="left">value(s)</th>
			<th align="left">remarks</th>
		</tr>
		<tr>
			<td>timestamp</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>currency</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>type</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>price</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>units_filled</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>units_total</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>estimated_total</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>
		 
**Please be noted that parameter names are case sensitive.**
**Response Sample**
**POST open-orders**

<pre>
<code>
{
"status":"ok",
"orders":[
{
"timestamp":1537876616000,
"type":"BUY",
"price":0.0001,
"currency":"BTC",
"units_filled":"5.00000000",
"units_total":"10.00000000",
"estimated_total":"0.00050000"
},
{
"timestamp":1537880675000,
"type":"BUY",
"price":0.0001,
"currency":"BTC",
"units_filled":"0.00000000",
"units_total":"10.00000000",
"estimated_total":"0.00100000"
},
{
"timestamp":1537882992000,
"type":"BUY",
"price":0.001,
"currency":"BTC",
"units_filled":"0.00000000",
"units_total":"1.00000000",
"estimated_total":"0.00100000"
}
],
"timestamp":1537883201960
} 
</pre>
</code>
