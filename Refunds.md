## Create a refund

[API docs: Create a refund](https://developer.gocardless.com/api-reference/#refunds-create-a-refund)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.refunds().create()
	.withAmount( 100 )
	.withMetadata( { key: "value" } )
	.withPayment( "PM123" )
	.withReference( "REF-123" )
	.withTotalAmountConfirmation( 150 )
	.withIdemPotencyKey( "138c089a" )
	.execute();
refund = result.resource;
refundID = refund.id;
```

## List refunds

[API docs: Create a refund](https://developer.gocardless.com/api-reference/#refunds-list-refunds)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.refunds().list()
	.withMandate( "MD123" )
	.execute();
refunds = result.data.refunds;// an array
```

## Get a single refund

[API docs: Get a single refund](https://developer.gocardless.com/api-reference/#refunds-get-a-single-refund)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.refunds().get( "PM123" ).execute();
refund = result.resource;
refundID = refund.id;
```

## Update a refund

[API docs: Update a refund](https://developer.gocardless.com/api-reference/#refunds-update-a-refund)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.refunds().update( "PM123" )
	.withMetadata( { key: "value" } )
	.execute();
```