POST create-order
Permission
Trade APIs are private. When using trade APIs, you need to API ID and Secret has trade permission.
Parameters
 
parameter	type	mandatory	value(s)	remarks	   
api_key	string	true			   
price	string	true			   
qty	string	true			   
symbol	string	true			   
type	string	true	BUY / SELL		   
secret	string	true			 
Response
 
name	type	mandatory	value(s)	remarks	   
status	string	true	ok, error		   
timestamp	long	true			   
message	long	true			   
order_id	string	true		order ID	   
type	string	true		BUY / SELL	 
Please be noted that parameter names are case sensitive.
Response Sample
POST create-order
{
	"status":"ok",
	"timestamp":1537882992676,
	"message":"Order has been placed.",
	"order_id":24,
	"type":"BUY"
}


Error Code
Did not use POST method
{
    "description":"Invalid Request Method.",
    "status":"error",
    "timestamp":1516801104095
}
Incorrect parameter or parameter missing
{
    "description":"Invalid Param.",
    "status":"error"
}
Check Balance
{
    "description":"Insufficient Balance.",
    "status":"error"
}
Incorrect symbol parameter
{
    "description":"Invalid Symbol.",
    "status":"error"
}
Incorrect API ID
{
    "description":"Invalid API Credentials.",
    "status":"error"
}
