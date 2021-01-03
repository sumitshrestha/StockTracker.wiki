Backend Tasks.

- When the finnhub websocket disconnects, reconnect after 5 seconds and keep trying to reconnect. Done
- While subscribing and unsubscribing, the current websocket stream should work accordingly by adding or removing. Done
- Get List of All Subscribed symbols object List with a new Endpoint. Done
- Get status on symbol response object, status=1(new), 2(positive), 3(negative). Done
- Create api to subscribe back to the list of configured Symbols. Pending
- Send a date and time in string format as well in the existing api. Currently only returning miliseconds time. Need both. format (2021-01-02 06:57:52PM)
- Autocomplete API. Pending.
- Settings API for theme, it should be generic.

UI Tasks.
- Doing animations after getting positive and negative from top. Pending
- Auto complete api and subscribe all api integration. Pending