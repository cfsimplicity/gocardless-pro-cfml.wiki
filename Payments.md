## Create a payment

[API docs: Create a payment](https://developer.gocardless.com/api-reference/#payments-create-a-payment)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payments().create()
	.withAmount( 100 )
	.withAppFee( 1 )
	.withChargeDate( "2014-05-21" )
	.withCurrency( "GBP" )
	.withDescription( "Wine" )
	.withMandate( "MD123" )
	.withMetadata( { order_dispatch_date: "2014-05-22" } )
	.withIdemPotencyKey( "138c089a" )
	.execute();
payment = result.resource;
paymentID = payment.id;
```

## List payments

[API docs: Create a payment](https://developer.gocardless.com/api-reference/#payments-list-payments)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payments().list()
	.withMandate( "MD123" )
	.execute();
payments = result.data.payments;// an array
```

## Get a single payment

[API docs: Get a single payment](https://developer.gocardless.com/api-reference/#payments-get-a-single-payment)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payments().get( "PM123" ).execute();
payment = result.resource;
paymentID = payment.id;
```

## Update a payment

[API docs: Update a payment](https://developer.gocardless.com/api-reference/#payments-update-a-payment)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payments().update( "PM123" )
	.withMetadata( { key: "value" } )
	.execute();
```

## Cancel a payment

[API docs: Cancel a payment](https://developer.gocardless.com/api-reference/#payments-cancel-a-payment)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payments().cancel( "PM123" )
	.withMetadata( { key: "value" } )
	.execute();
payment = result.resource;
paymentStatus = payment.status;
```

## Retry a payment

[API docs: Retry a payment](https://developer.gocardless.com/api-reference/#payments-retry-a-payment)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.payments().retry( "PM123" ).execute();
payment = result.resource;
paymentStatus = payment.status;
```