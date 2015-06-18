# Booking System 
### Roles
* **Supplier**: The one that supplies goods to YLLY, for example, packages.
* **Agent**:    The one that purchases products from YLLY, for example,cruises and packages, resell to his end-users.
* **Partner**:  The one that monitor bookings generated through his own Partner ID.

##### 1. Supplier Price 
Supplier price(Sprice) is the total price from the Supplier(Cruise Line) Directly, it will contain everything that it can contain from the supplier at each stage, and it will be in the Currency returned from the Supplier as well. But the supplier may not provide part of the taxes, then Sprice will not contain taxes. I.E. Sprice always contains Cruise Fare, may or may not contain Taxes, Port Fees or other Fees however, depends on the Suppilier.

##### 2. Cruise Fare - including two parts: 

* **Non-Commissionable Fare** - Non-Commissionable Fare (NCF) is part of the Cruise Fare, and it is not Commissionable. 
* **Gross Price** - Gross Price is another part of the Cruise Fare, and it is Commissionable. 

```python
Cruise Fare = Gross Price + NCF
```
##### 3. Commission 