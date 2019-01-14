### POST get-balance
Get the account balance for a specific account and currency.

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
			<td>Can apply at exchange</td>
		</tr>
		<tr>
			<td>currency</td>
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
			<td>Personal key</td>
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
			<td>balance</td>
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
			<th align="left">balance</th>
			<th align="left">type</th>
			<th align="left">mandatory</th>
			<th align="left">value(s)</th>
			<th align="left">remarks</th>
		</tr>
		<tr>
			<td>available</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>reserved</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>total</td>
			<td>decimal</td>
			<td>true</td>
			<td></td>
			<td></td>
		</tr>
		
</thead>
</table>	
	 
### Please be noted that parameter names are case sensitive.
### Response Sample
### POST get-balance

<pre>
<code>
{
    "status": "ok",
    "timestamp": 1538048795543,
    "balance": [
        {
            "available": "1000.00000000",
            "reserved": "0.00000000",
            "total": "1000.00000000"
        }
    ]
}
</code>
</pre>

### Error Code
**Did not use POST method**

<pre>
<code>
{
    "description":"Invalid Request Method.",
    "status":"error"
}
</code>
</pre>

**Incorrect parameter or parameter missing (Please be noted parameter names are case sensitive, the params should be encode with UTF-8 char set)**

<pre>
<code>
{
    "description":"Invalid Param.",
    "status":"error"
}
</code>
</pre>

**Incorrect API ID**

<pre>
<code>
{
    "description":"Invalid API Details",
    "status":"error"
}
</code>
</pre>