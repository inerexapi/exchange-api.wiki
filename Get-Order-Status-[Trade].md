### POST order-info
Get the order info in detail like how many qty have filled. 

### Permission
**Trade APIs are private. When using trade APIs, you need to API ID and Secret has trade permission.**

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
			<td>ok, error</td>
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
			<th align="left">order</th>
			<th align="left">type</th>
			<th align="left">mandatory</th>
			<th align="left">value(s)</th>
			<th align="left">remarks</th>
		</tr>
		<tr>
			<td>id</td>
			<td>string</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>date</td>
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
			<td>total_fee</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>filled_quantity</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
</thead>
</table>
			 
**Please be noted that parameter names are case sensitive.**
**Response Sample**
### POST order-info

<pre>
<code>
{
	"status":"ok",
	"timestamp":1537883934304,
	"orders":[
		{
			"date":1533820052000,
			"id":12,
			"price":15,
			"total_fee":0,
			"filled_quantity":1	
		}
	]
}
</code>
</pre>