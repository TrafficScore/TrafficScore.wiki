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
v_make|false|Vehicle Make for the current page
v_model|false|Vehicle Model for the current page
v_year|false|Vehicle Year for the current page
v_trim|false|Vehicle Trim for the current page
v_body|false|Vehicle Body for the current page
v_color|false|Vehicle Color for the current page
v_price|false|Vehicle Price for the current page
v_condition|false|Vehicle Condition for the current page
v_dealer|false|Vehicle Dealer for the current page
v_dealer_name|false|Vehicle Dealer Name for the current page
v_region|false|Vehicle Dealer Region for the current page
v_vin|false|[VIN](https://en.wikipedia.org/wiki/Vehicle_identification_number)
v_msrp|false|[msrp](https://en.wikipedia.org/wiki/List_price)
zipcode|false|zipcode associated with the event
event_value|false|A value to identify campaign or any particularity of the event.
event_options|false|A JSON stringified object to add custom properties to the event. You could associate any property to your event, using this field.