### GET get-trade
Get all the trades info for a specific symbol.

### Permission
All API users.

### Parameters
 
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
			<td>symbol</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>size</td>
			<td>Integer</td>
			<td>false</td>
			<td>1 to 2000</td>
			<td>The number of trade records, sorted by time reverse order. Default = 300</td>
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
			<td>symbol</td>
			<td>string</td>
			<td>true</td>
			<td>ok, error</td>
			<td></td>
		</tr>
		<tr>
			<td>timestamp</td>
			<td>long</td>
			<td>true</td>
			<td></td>
			<td>the timestamp of server side when sending the response</td>
		</tr>
		<tr>
			<td>trades</td>
			<td>object</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>



### Response Sample

**GET get-trade?symbol=BTC_BTC&size=100**

<pre>
<code>
{
	"status":"ok",
	"trades":[
		{
			"tradeId":13,
			"take":"SELL",
			"price":0.0001,
			"quantity":10,
			"datetime":1537876687000
		},
	],
	"timestamp":1537882135971
}
<code>
</pre>

**Incorrect symbol parameter**

<pre>
<code>
{
    "description":"Invalid Symbol.",
    "status":"error"
}
<code>
</pre>

