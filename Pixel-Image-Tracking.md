You should generate the url. This is the basic form of tracking 
```
http://track.trafficscore.com/itrack/?account_id=NNNNN&event=test
```
SSL
```
https://track.trafficscore.com/itrack/?account_id=NNNNN&event=test
```
Then use it as image tag in any place you would like to track:

    <img src="http://track.trafficscore.com/itrack/?account_id=NNNNN&event=test" />

A complete list of parameters is below:


Parameter | Required | Value
---------- | ---------- | -----------
event|true|The event name: PAGEVIEW, IMPRESSION, VDP, CUSTOM EVENT
account_id|true|The account id of the account associate with the event
event_value|false|A value to identify campaign or any particularity of the event.
event_options|false|A JSON stringified object to add custom properties to the event. You could associate any property to your event, using this field.
