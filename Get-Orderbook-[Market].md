### GET get-order-book
Get order book for a specific symbol.
### Permission
**All API users.**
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
			<td>symbol</td>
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
			<th align="left">parameter</th>
			<th align="left">type</th>
			<th align="left">mandatory</th>
			<th align="left">value(s)</th>
			<th align="left">remarks</th>
		</tr>
		<tr>
			<td>status</td>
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
			<td>status</td>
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
			<td></td>
		</tr>
		<tr>
			<td>price</td>
			<td>quantity</td>
			<td>volume</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>
				 
**Please be noted that parameter names are case sensitive.**

**Response Sample**

GET get-order-book?symbol=BCH_BTC

<pre>
<code>
{
	"status":"ok",
	"timestamp":1537883682151,
	"orders":[
		{
			"price":0.0001,
			"quantity":10,
			"volume":"0.00100000"
		},
		{
			"price":0.001,
			"quantity":1,
                        "volume":"0.00100000"
                }
       ]
}
</code>
</pre>

### Error Code
**Incorrect symbol parameter**
<pre>
<code>
{
    "description":"Invalid Symbol.",
    "status":"error"
}
</code>
</pre>

