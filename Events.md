## List events

[API docs: List events](https://developer.gocardless.com/api-reference/#events-list-events)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.events().list()
	.withMandate( "MD123" )
	.execute();
events = result.data.events;// an array
```

## Get a single event

[API docs: Get a single event](https://developer.gocardless.com/api-reference/#events-get-a-single-event)

```
gocardless = New gocardless( access_token="your_access_token_here", environment="sandbox" );
result = gocardless.events().get( "EV123" ).execute();
event = result.resource;
eventID = event.id;
```