## Create a subscription

[API docs: Create a subscription](https://developer.gocardless.com/api-reference/#subscriptions-create-a-subscription)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.subscriptions().create()
	.withAmount( 100 )
	.withCurrency( "GBP" )
	.withIntervalUnit( "monthly")
	.withMandate( "MD123" )
	.withIdemPotencyKey( "138c089a" )
	.execute();
subscription = result.resource;
subscriptionID = subscription.id;
```

## List subscriptions

[API docs: List subscriptions](https://developer.gocardless.com/api-reference/#subscriptions-list-subscriptions)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.subscriptions().list()
	.withCustomer( "CU123" )
	.execute();
subscriptions = result.data.subscriptions;// an array
```

## Get a single subscription

[API docs: Get a single subscription](https://developer.gocardless.com/api-reference/#subscriptions-get-a-single-subscription)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.subscriptions().get( "SB123" ).execute();
subscription = result.resource;
subscriptionID = subscription.id;
```

## Update a subscription

[API docs: Update a subscription](https://developer.gocardless.com/api-reference/#subscriptions-update-a-subscription)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.subscriptions().update( "SB123" )
	.withName( "new name" )
	.withMetadata( { key: "value" } )
	.execute();
```

## Cancel a subscription

[API docs: Cancel a subscription](https://developer.gocardless.com/api-reference/#subscriptions-cancel-a-subscription)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.subscriptions().cancel( "SB123" )
	.withMetadata( { key: "value" } )
	.execute();
subscription = result.resource;
subscriptionStatus = subscription.status;
```