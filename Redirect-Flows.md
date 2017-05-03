## Create a redirect flow

[API docs: Create a redirect flow](https://developer.gocardless.com/api-reference/#redirect-flows-create-a-redirect-flow)

Create a redirect flow object which can then be used to redirect your customer to the GoCardless hosted payment pages.

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.redirectFlows().create()
	.withSessionToken( "123" )
	.withSuccessRedirectUrl( "https://example.com/pay/confirm" )
	.withDescription( "Wine boxes" )
	// Optionally, prefill customer details on the payment page
	.withPrefilledCustomerGivenName("Tim")
	.withPrefilledCustomerFamilyName("Rogers")
	.withPrefilledCustomerEmail("tim@gocardless.com")
	.withPrefilledCustomerAddressLine1("338-346 Goswell Road")
	.withPrefilledCustomerCity("London")
	.withPrefilledCustomerPostalCode("EC1V 7LQ")
	.execute();
redirectFlow = result.resource;
redirectFlowID = redirectFlow.id;
userID = redirectFlow.session_token;
mandateFormUrl = redirectFlow.redirect_url;
```

A successful result struct will include a redirect flow resource (as an embedded `resource` struct). You'll want to associate its `id` with the user's database record and then redirect them to the object's `redirect_url` so they can complete their mandate on GoCardless's website.

## Complete a redirect flow

[API docs: Complete a redirect flow](https://developer.gocardless.com/api-reference/#redirect-flows-complete-a-redirect-flow)

Complete a redirect flow having received a callback from GoCardless to indicate success and receive the newly created object IDs:

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.redirectFlows().complete( "RE123" )
	.withSessionToken( userID )
	.execute();
redirectFlow = result.resource;
mandateID = redirectFlow.links.mandate;
customerID = redirectFlow.links.customer;
customerBankAccountID = redirectFlow.links.customer_bank_account;
creditorID = redirectFlow.links.creditor;
```

## Get a redirect flow

[API docs: Get a single redirect flow](https://developer.gocardless.com/api-reference/#redirect-flows-get-a-single-redirect-flow)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.redirectFlows().get( "RE123" ).execute();
redirectFlow = result.resource;
```