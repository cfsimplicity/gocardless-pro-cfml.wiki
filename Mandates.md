## Create a mandate

[API docs: Create a mandate](https://developer.gocardless.com/api-reference/#mandates-create-a-mandate)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.mandates().create()
	.withCreditor( "CR123" )
	.withCustomerBankAccount( "BA123" )
	.withIdemPotencyKey( "138c089a" )
	.withMetadata( { contract: "ABCD1234" } )
	.withReference( "REF-123" )
	.withScheme( "bacs" )
	.execute();
mandate = result.resource;
mandateID = mandate.id;
```

## List mandates

[API docs: List mandates](https://developer.gocardless.com/api-reference/#mandates-list-mandates)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.mandates()
	.withCreditor( "CR123")
	.withReference( "REF-123" )
	.withStatus( "pending_submission" )
	.execute();
mandates = result.data.mandates;// an array
```

## Get a single mandate

[API docs: Get a single mandate](https://developer.gocardless.com/api-reference/#mandates-get-a-single-mandate)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.mandates().get( "CU123" ).execute();
mandate = result.resource;
mandateID = mandate.id;
```

## Update a mandate

[API docs: Update a mandate](https://developer.gocardless.com/api-reference/#mandates-update-a-mandate)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.mandates().update( "MD123" )
	.withMetadata( { key: "value" } )
	.execute();
```

## Cancel a mandate

[API docs: Cancel a mandate](https://developer.gocardless.com/api-reference/#mandates-cancel-a-mandate)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.mandates().cancel( "MD123" )
	.withMetadata( { key: "value" } )
	.execute();
mandate = result.resource;
mandateStatus = mandate.status;
```

## Reinstate a mandate

[API docs: Reinstate a mandate](https://developer.gocardless.com/api-reference/#mandates-reinstate-a-mandate)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.mandates().reinstate( "MD123" )
	.withMetadata( { key: "value" } )
	.execute();
mandate = result.resource;
mandateStatus = mandate.status;
```