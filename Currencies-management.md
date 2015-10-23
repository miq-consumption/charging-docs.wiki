**As per user case:** GR4

**Link:** https://github.com/rhus/charging-docs/wiki/Requirements:-Guiding-and-Rating

**Trello Card:** https://trello.com/c/fxJ9FoWx/9-currency-management

### Description: ###
Currently, the system only has the dollar as its currency so, we have added a new functionality. We are now able to choose the currency in which we do our rate. The current currencies are: Dollars, Euros, Pounds and Yens.

### Implementation: ###
New currency model has been created (chargeback_rate_detail_currency) with the different currencies established in the ISO 4217. 

The currencies are in a yml file and they will be loaded when we seed the database.

Every rate detail (chargeback_rate_detail) has a reference to these currencies in order to, the user can select and choose the currency what he want to use.

### It supports the following features: ###
* The view has been changed. Now, we can see the selected currency symbol and its code. i.e.: 0.02 $ [USD]
![](http://res.cloudinary.com/tledesma/image/upload/v1445597662/image01.png)

* When the user add a new rate, he’ll can select the currency of his new rate.
![](http://res.cloudinary.com/tledesma/image/upload/v1445597930/image02.png)
![](http://res.cloudinary.com/tledesma/image/upload/v1445597930/image03.png)

* Then, the user enters the values of the rates and click Add. 
The information will be saved in the database with the new values of the currencies.
![](http://res.cloudinary.com/tledesma/image/upload/v1445597930/image04.png)
![](http://res.cloudinary.com/tledesma/image/upload/v1445597930/image05.png)

* The user will can edit the currency of rates already stored too.
![](http://res.cloudinary.com/tledesma/image/upload/v1445597930/image06.png)
![](http://res.cloudinary.com/tledesma/image/upload/v1445597930/image07.png)
![](http://res.cloudinary.com/tledesma/image/upload/v1445597931/image08.png)



### To be done: ###
* Show the currency selected in the rate at report.