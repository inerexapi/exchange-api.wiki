# GET get-ticker
Get best price/qty on the order book for a symbol.

## Permission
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
			<td>the code of symbol</td>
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
</thead>
<tbody>
<tr>
<td align="left">status</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">ok, error</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">long</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">ticker</td>
<td align="left">object</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
</tbody>
</table>
 <table>
<thead>
<tr>
<th align="left">ticker</th>
<th align="left">type</th>
<th align="left">mandatory</th>
<th align="left">value(s)</th>
<th align="left">remarks</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">last</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">bid</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left">bid1 price</td>
</tr>
<tr>
<td align="left">ask</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left">ask1 price</td>
</tr>
<tr>
<td align="left">24hrHigh</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">24hrLow</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">24hrVol</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">24hrAmt</td>
<td align="left">decimal</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
</tbody>
</table>

<p>Please be noted that parameter names are case sensitive.</p>

### Response Sample
<p>GET get-ticker?symbol=BCH_BTC</p>

<pre>
<code>
{
 	"status":"ok",
	"ticker":[
		{
			"symbol":"BCH_BTC",
			"24hrHigh":0.05,
			"last":0.0001,
			"24hrVol":0.2525,
			"ask":0.0001,
			"24hrLow":0.0001,
			"bid":0.0001
		}
	],
	"timestamp":1537881682945
}
</code>
</pre>

### Error Code
<p>Incorrect symbol parameter</p>

<pre>
<code>
{
    "description":"Invalid Symbol.",
    "status":"error",
    "timestamp":1516801104095
}
</code>
</pre>