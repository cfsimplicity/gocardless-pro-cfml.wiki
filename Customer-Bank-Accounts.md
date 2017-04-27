## Create a customer bank account

[API docs: Create a customer bank account](https://developer.gocardless.com/api-reference/#customer-bank-accounts-create-a-customer-bank-account)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customers().createCustomerBankAccount()
	.withAccountHolderName( "Frank Osborne" )
	.withAccountNumber( "55779911" )
	.withBranchCode( "200000" )
	.withCountryCode( "GB" )
	.withCurrency( "GBP" )
	.withCustomer( "CU123" )
	.withIdemPotencyKey( 123 )
	.execute();
customerBankAccount = result.resource;
customerBankAccountID = customerBankAccount.id;
```

## List customer bank accounts

[API docs: List customer bank accounts](https://developer.gocardless.com/api-reference/#customer-bank-accounts-list-customer-bank-accounts)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customerBankAccounts().list()
	.withEnabled( "true" )
	.execute();
customerBankAccounts = result.data.customer_bank_accounts;// an array
```

## Get a single customer bank account

[API docs: Get a single customer bank account](https://developer.gocardless.com/api-reference/#customer-bank-accounts-get-a-single-customer-bank-account)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customerBankAccounts().get( "BA123" ).execute();
customerBankAccount = result.resource;
```

## Update a customer bank account

[API docs: Update a customer bank account](https://developer.gocardless.com/api-reference/#customer-bank-accounts-update-a-customer-bank-account)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customerBankAccounts().update( "BA123" )
	.withMetaData( { key: "value" } )
	.execute();
```

## Disable a customer bank account

[API docs: Dislabe a customer bank account](https://developer.gocardless.com/api-reference/#customer-bank-accounts-disable-a-customer-bank-account)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.customerBankAccounts().disable( "BA123" ).execute();
```