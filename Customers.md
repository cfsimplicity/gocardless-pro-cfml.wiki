## Create a customer

[API docs: Create a customer](https://developer.gocardless.com/api-reference/#customers-create-a-customer)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customers().create()
	.withAddressLine1( "27 Acer Road" )
	.withAddressLine2( "Brixton" )
	.withCity( "London" )
	.withCountryCode( "GB" )
	.withEmail( "name@example.com" )
	.withFamilyName( "Osborne" )
	.withGivenName( "Frank" )
	.withLanguage( "en" )
	.withMetaData( { key: "value" } )
	.withPostalCode( "SW9 1AB" )
	.withIdemPotencyKey( "138c089a" )
	.execute();
customer = result.resource;
customerID = customer.id;
```

## List customers

[API docs: List customers](https://developer.gocardless.com/api-reference/#customers-list-customers)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customers().list().execute();
customers = result.data.customers;// an array
```

## Get a single customer

[API docs: Get a single customer](https://developer.gocardless.com/api-reference/#customers-get-a-single-customer)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customers().get( "CU123" ).execute();
customer = result.resource;
customerID = customer.id;
```

## Update a customer

[API docs: Update a customer](https://developer.gocardless.com/api-reference/#customers-update-a-customer)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customers().update( "CU123" )
	.withFamilyName( "Jones" )
	.execute();
```