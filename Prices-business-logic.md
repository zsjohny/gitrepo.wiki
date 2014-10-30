### AFFILIATE PRICE AMOUNT DISCOUNT EXAMPLE

Initial data:
* Raw Price from Traveltek: $900
* 360youlun Discount from Cruiseline: 10%
* Affiliate Margin for Customers: 10%
* Affiliate Discount: 5%

Price from Cruiseline Before 360youlun discount:
```python
>>> raw_price = 900
>>> youlun_discount = 0.10
>>> raw_price / (1 - youlun_discount)
1000
```

Cabin Price (This is price that affiliate pays to 360youlun):
```python
>>> affiliate_discount = 0.05
>>> raw_price / (1 - youlun_discount) * (1 - affiliate_discount)
950
```

Final price for customer:
```python
>>> affiliate_margin = 0.10
>>> raw_price / (1 - youlun_discount) * (1 - affiliate_discount) * (1 + affiliate_margin)
1045
```
`Affiliate.get_booking_amount` method is responsible to calculate final value

More details about pricing structure is [here](https://docs.google.com/document/d/1t1rrB1U9AqB2Nj-FinDJkpqf8C-1LwaUQVQBzHoSKn8/edit#heading=h.cu25qqsoqnue)

### Minimal prices

1. Minimal prices (raw, final customer price and price per day) are shown for every cruise (in cruise-list page) grouped by cabin type (`inside`, `balcony`, etc.):
2. There are many methods for calculating minimum prices:
 * Method `Sailing.get_live_minimal_price_for_type` for a sailing. Returns minimal raw price for selected cabin type.
 * Method `Cruise.get_min_raw_prices` for sailings of specific cruise, filtered by date from today and within a selected month. Returns minimal raw prices of sailings grouped by cabin type (`inside`, `balcony`, `oceanview`, `suite`). These raw prices are used for tooltip inside Cruise detail page (only for staff users)
 * Method `Cruise.get_min_prices` for sailings of specific cruise and selected affiliate, filtered by date from today and within a selected month. Returns minimal final prices of sailings grouped by cabin type.
 * Method `Cruise.get_min_price` for specific cruise and selected affiliate, filtered by date from today and within a selected month. Returns minimal final price of cruise.
 * Method `Cruise.get_minimal_prices_for_affiliate` for sailings of specific cruise and selected affiliate, filtered by date from today and within a selected month. Returns minimal final prices of sailings grouped by cabin type and formatted for website presentation.

... TBD

### Naming conventions (proposal)
Fact: So far it's a mess. I can't really tell if the method is returning me the USD price or RBM. Price to display to the end-client (b2c customer) or raw price (from traveltek).

Suggestion: Let's keep things cleaner and decide upon a set of identifiers/names for each case:
1. Raw price
2. Booking price
Of course we need to mix this up with the other concepts:
1. Minimum price
2. Live price
3. Price currency
4. Price type

My suggestion is to make sure we add a piece of every concept into our methods/variables/fields names.

E.g. `get_raw_live_min_usd_price_for_type` - So it's clear that I get the raw live minimal price in USD, for a particular cabin type.
E.g. `get_booking_min_usd_price_for_suite` - So it's clear that I get the booking minimal price in USD for suite. Notice `live` is missing from the name => we don't provide live price.

And so on, I think you got the idea. Since Ruslan is working to refactor this and move the logic into another place, I think it's a good time to actually decide and have consistent names for this important important business logic, right?

