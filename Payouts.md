## List payouts

[API docs: List payouts](https://developer.gocardless.com/api-reference/#payouts-list-payouts)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payouts()
	.withCreditor( "CR123")
	.withCreditorBankAccount( "BA123")
	.withCurrency( "GBP" )
	.withStatus( "pending" )
	.execute();
payouts = result.data.payouts;// an array
```

## Get a single payout

[API docs: Get a single payout](https://developer.gocardless.com/api-reference/#payouts-get-a-single-payout)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payouts().get( "PO123" ).execute();
payout = result.resource;
payoutID = payout.id;
```