### POST create-order
This api use for send in a new order.

### Permission
**Trade APIs are private. When using trade APIs, you need to API ID and Secret has trade permission.
Parameters**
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
			<td>api_key</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>price</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>qty</td>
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
			<td>type</td>
			<td>string</td>
			<td>true</td>
			<td>BUY / SELL</td>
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
			<td>message</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>order_id</td>
			<td>string</td>
			<td>true</td>
			<td>order ID</td>
			<td></td>
		</tr>
		<tr>
			<td>type</td>
			<td>string</td>
			<td>true</td>
			<td>BUY / SELL</td>
			<td></td>
		</tr>
</thead>
</table>

		 
**Please be noted that parameter names are case sensitive.**

**Response Sample**
**POST create-order**

<pre>
<code>
POST create-order
{
	"status":"ok",
	"timestamp":1537882992676,
	"message":"Order has been placed.",
	"order_id":24,
	"type":"BUY"
}
</code>
</pre>

### Error Code
**Did not use POST method**
<pre>
<code>
{
    "description":"Invalid Request Method.",
    "status":"error",
    "timestamp":1516801104095
}
</code>
</pre>


**Incorrect parameter or parameter missing**
<pre>
<code>
{
    "description":"Invalid Param.",
    "status":"error"
}
</code>
</pre>

**Check Balance**
<pre>
<code>
{
    "description":"Insufficient Balance.",
    "status":"error"
}
</code>
</pre>

**Incorrect symbol parameter**
<pre>
<code>
{
    "description":"Invalid Symbol.",
    "status":"error"
}
</code>
</pre>


**Incorrect API ID**
<pre>
<code>
{
    "description":"Invalid API Credentials.",
    "status":"error"
}
</code>
</pre>

