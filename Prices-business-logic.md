### Introduction

`Per Stakeholders:  ALL PRICES SHOULD ROUNDED TO INTEGER (2014/11/6)`
`E.g: If the actual price is 3248.6666`
`Expected Results showing up on website is 3249`
`E.g: If the actual price is 3248.1111`
`Expected Results showing up on website is 3248`

These are the prices we're handling in our business logic:

* **Raw price** - The price taken from Traveltek that has cruise line's discount already applied as negotiated with each cruise line.
* **Vendor price** - The Raw price without cruise line's discount. Computed on our side.
* **Affiliate price** - The Vendor price with affiliate's discount applied. Computed on our side.
* **Customer price** - The Affiliate price with affiliate's margin applied. Computed on our side.

### Example

Initial data:
* **Raw Price** from Traveltek: $900
* Cruise Line's Discount for 360youlun: 10%
* Affiliate's Margin for Customers: 10%
* Affiliate's Discount from 360youlun: 5%

**Vendor Price** - Price from Cruise Line before applying its discount:
```python
>>> raw_price = 900
>>> vendor_discount = 0.10
>>> raw_price / (1 - vendor_discount)
1000
```

**Affiliate Price** - This is the price that affiliate pays to 360youlun:
```python
>>> affiliate_discount = 0.05
>>> raw_price / (1 - vendor_discount) * (1 - affiliate_discount)
950
```

**Customer Price** - Final price for Customer:
```python
>>> affiliate_margin = 0.10
>>> raw_price / (1 - vendor_discount) * (1 - affiliate_discount) * (1 + affiliate_margin)
1045
```

# Price status options
* **"available"** - The price `value` is available and `value_formatted` is displayed to the end-user. (i.e. the price amount with currency).
* **"sold"** - The price is not available (`value=0` or there is no price object) and `value_formatted` is displayed to the end-user. (i.e. "Sold out")
* **"call"** - The Cruise Line for which the price is for has no pricing source i.e. `pricing_source="no_price"` so `value_formatted` is displayed to the end-user. (i.e. "Call" as a link to Online Booking form)

***

**(below temp space for suggestions and proposals)**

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
_Fact_: So far it's a mess. I can't really tell if the method is returning me the USD price or RMB. Price is to be displayed to the end-client (b2c customer) or raw price (from traveltek) available only for staff.

_Suggestion_: Let's keep things cleaner and decide upon a set of identifiers/names for each case:
* **Raw price** - The price from Traveltek that has discounts already applied as negotiated with each cruise line.
* **Vendor price** - The raw price without cruise line's discount, computed on our side.
* **Affiliate price** - The price affiliate gets after the affiliate's discount has been applied to raw price.
* **Customer price** - The price available for end-customers after affiliate's margin has been applied to affiliate price.

Of course we need to mix this up with the other concepts:
* Minimum price
* Live price
* Price currency
* Cabin type (inside/oceanview/balcony/suite).

My suggestion is to make sure we add a piece of every concept into our methods/variables/fields names.

E.g. `get_raw_live_min_usd_price_for_type` - So it's clear that I get the raw live minimal price in USD, for a particular cabin type.

E.g. `get_booking_min_rmb_price_for_suite` - So it's clear that I get the booking minimal price in RMB for suite. Notice `live` is missing from the name, so the method don't provide live price.

E.g. `get_affiliate_rmb_price` - So it's clear that I get the affiliate price in RMB. Where affiliate's discount and youlun discount (CruiseLine.discount) were applied.

And so on, I think you guys got the idea. 
Since Ruslan is working to refactor this and move the logic into another place [PR#722](https://github.com/360youlun/youlun/pull/722), I think it's a good time to actually decide and have consistent names for this important business logic, right?