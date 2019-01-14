### GET symbol
Get best price/qty on the order book for all the inerex symbols 


### Permission
All API users.

### Parameters
None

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
			<td>symbol</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>
<table>
<thead>
		<tr>
			<th align="left">symbol</th>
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
			<td>24hrHigh</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>last</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>24hrVol</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>ask</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td>Ask price</td>
		</tr>
		<tr>
			<td>24hrLow</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>bid</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td>Bid price</td>
		</tr>
</thead>
</table>
 
**Please be noted that parameter names are case sensitive.**

**Response Sample**

<pre>
<code>
{
    "status": "ok",
    "symbol": [
        {
            "symbol": "ETH_BTC",
            "24hrHigh": 55.00000000,
            "last": 15,
            "24hrVol": 55.00000000,
            "ask": 0.1111,
            "24hrLow": 50.00000000,
            "bid": 15
        }
        ....
    ],
    "timestamp": 1538047135010
}
</code>
</pre>
