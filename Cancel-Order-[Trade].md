### POST cancel-order
This api use for cancel an active order.

### Permission
**Trade APIs are private. When using trade APIs, you need API ID and Secret has trade permission.**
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
			<td>order_id</td>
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
</thead>
</table>

		 
**Please be noted that parameter names are case sensitive.**

**Response Sample**
**POST cancel-order**

<pre>
<code>
{
	"status":"ok",
	"timestamp":1537883532195,
	"message":"Order Cancelled Successfully."
} 
</code>
</pre>