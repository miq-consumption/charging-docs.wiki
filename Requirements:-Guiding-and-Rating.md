#Guiding, Rating#
##GR1 - Associate rating to user / group##

As an administrator, I need to be able to associate rates to a group. I have created before a selection of rates that need to be associated to users.
The associated rate is the only one applied to the group of users, although several a single item (i.e. a VM or a service) can be charged several times in different groups.

* _Demo 1_ - The administrator associates a defined rate to a group of users. This rate is applied to all the users in the group (Including groups with only one member).

* _Demo 2_ - The administrator associates a rate to a subgroup of an already defined group of users and the rate applied to them is the last one associated.

* _Demo 3_ - The user can be rated based on different rates, one specific for him, another shared with a group. The higher priority one is selected.

* _Demo 4_. The administrator selects a group, tag or user id and associate a tariff to it. A message is shown if some of the groups/accounts has already a tariff associated to it.

##GR2 - Annually/Monthly/weekly/daily billing##

As a system administrator I want to select how often the application generates bills (Annually, monthly, weekly, daily…)

* _Demo 1_ - The administrator can select the bill frequency amongst different options. The bills are generated with the selected frequency.

* _Demo 2_ - Each cycle for all configured users the accumulated charges are added to generate a bill. Billing time discounts are applied in this stage.

##GR3 - Billing time discounts##

As a system administrator I want to apply discounts that will be applied to the bill and correctly displayed. The discounts may be applied to individual services or to the total cost.

* _Demo 1_ - The administrator can add a new discount, associate it to a service or to the total amount. The discount rate is applied correctly and it is displayed in the generated bill.

Specifically business discounts, tiered discounts, rappels,  should be supported. Other discounts should be evaluated (like cross-product discounts)

##GR4 - Currency management##

As an administrator, I want different currencies to be defined in the system:

    System currency: the currency to be used for accumulating charges

    User currency: the currency to be used to display billing to the customer

    Service currency: the currency used to define the service

Currency exchange need to be defined by time period. There is no rebilling (no change of tariff applied if currencies or tariffs are updated)

As a user, I want to be able to select the currency to be displayed in reports and bills.

* _Demo 1_ - The administrator can define the system and service currency and operations and results are displayed accordingly.

* _Demo 2_ - The user can select the user currency to be displayed in the application. The currency translation is done accordingly to the currency exchange rate defined in the system. If the exchange rate is not defined, the charges are shown as two different rates applied, and not a sum of both of them.

* _Demo 3_ - The user selects to be rated in EUR, tariffs are associated based on EUR. Either a tariff in EUR is selected for the user, or a chage rate is used to calculate rates from base currency.

##GR5 - Wholesale / retail##

In situations where CF is used for public cloud rating, i.e (AWS using CF for charging their customers), an administrator needs to be able to:

    Create two different rate plans/tariffs/discounts (wholesale + retail)
    Assign different rates planes to different users
    Create two rate tables / one per user. Each one will reflect the costs and income of the user (wholesale/retail)
    Create two bills / show two reports
    Generate different non-legal invoices (one per customer)
Wholesale user should be able to see their retail users bills to help them when a questions around billing is raised. See Tenant for that

##GR6 - Rate definition##

Rates can be defined using different characteristics:
Rates can be positive or negative.
Rate definition includes a minimum step.

- Flat rate: a rate is defined based on the following calculation:

            Fixed + Variable*Time

        Variable is a modified version of any parameter of the service (resource, amount,etc)

- Tiered rate: the rate varies depending on an additional parameter. For instance:

        Memory:

            512 MB = 0.010€/month, minimum step 1 day

            1024 MB= 0.018€/month, minimum step 1 day

            2048 MB= 0.035€/month, minimum step 1 day

        CPU:

            1-4  vCPU=5€/month/cpu minimum step 1 day

            5-8  vCPU =4€/month/cpu minimum step 1 day

            1-4  vCPU=3.5€/month/cpu minium step full month

 - Accumulated elements:

            CPU tariff A when account has less or equal than X instances, tariff B when account has more than X instances. 

            Example:
               Tier 1: 1-5 CPU rate = 4€/CPU/Month
               Tier 2: 6-10 CPU rate = 3.5€/CPU/Month
               Tier 3: 11-Infinite CPU rate = 3.0 €/CPU/Month

    Double measure rate:

        A rate can increase/decrease two measures. (i.e. to be able to charge per user and allow discounting)

Applicability:

    Wholesale

    Retail

    Parts of the rate to be applied to the group, and parts to the user

A rate can be applied at the same time to several paying parties:

    Wholesale and retail are processed at the same time for the same events. (should wholesale worker be differentiated?)

    What do we do with VAS?

_All this rates should be supported:_

https://aws.amazon.com/es/ec2/pricing/

https://cloud.google.com/compute/pricing

http://azure.microsoft.com/en-us/pricing/

##GR7 - Being able to rate different levels##

As an administrator, I want to be able to rate at different levels for any domain:

-    Envelope (i.e. what has been asked for in the request, CPU, etc)

-    Usage

-    Service

-    Management

-    Containers

-    Stacks

-    Additional services

* _Demo 1_ - The user asks for a service in a new domain, where U&C is not configured. A tariff is applied to the envelope and only those options available are reflected.

##GR 8. Define acceptable currencies in the system##
As an administrator, I want to be able to limit the number of currencies acceptable for the user to choose.

* _Demo 1_ - The administrator sets up that USD, EUR, are acceptable in the system. When users select currencies, only USD and EUR are available to be chosen.

##GR 9. Define rates based on contract length##
As an administrator, I want to be able to specify tariffs that depend on the length of the contract:
* _Demo 1_ - Example of tariffs:
 * 4€/month if duration is less than 1 month
 * 3.5 €/month if duration is between 1 month and 6 months
 * 3 € if duration is longer than one year.

## GR 10. Define minimum step for charging ##
As an administrator, I want to be able to charge based on minimum steps:
* _Demo 1_ - Example of tariffs
  * 3€/month, minimum step is one hour
  * 3€/month, minimum step is one day

Customer is rated for 2 days and 3 hours. In case 1 he would be charged 27h, in case 2 he would be charged 2 days.

## GR 11. Copy rate tiers from another rate ##
As an administrator, I want to reuse tiers from another definitions of rates. One I am creating a new rate, I want to be able to copy it from another one. 
This is complementary to the existing functionality of copying a complete rate table.

## GR12. Add rate definitions one by one ##
Currently a user is able to see all the possible rates and assign a number to them (0 or a positive one). As an administrator, I want to be able to add rates as needed to a rate description.
* _Demo 1_ - Adding rate information
The rate table is empty, there is no definition of rates at all or show of what can be charged. As an administraor, I press a plus button and a new line is added. In that I define group, measurement type, etc and it appears in the definition.
In this way, I can add new rating types without modifying the interface, and I can have a long list of possibilities without showing them all. It also helps me transition into wholesale/retail rates

## GR13. Time constrained rates ##
Currently rates are defined once and associated to a user. As an administraor, I want to define when rates are available:
* _Demo 1_ - Example 1.
A rate is defined from January 1st to December 31st, 2015. Another rate is defined for 2016. You use one rate or another depending on the start or end of the billing cycle.
* _Demo 2_ - Example 2.
The rate is defined from today up to forever (no end date). As an administrator, it is decided that rates will change in January first. I define a new rate time constrained and the system applies it in January 1st, with the start of the billing cycle.


## GR 14. Currencies in rates ##
As a user, I want to be able to create, edit and save rates in different currencies. To that end, it will be necessary define and add new currencies to the system.
* _Demo 1_ - Example 1.
The user choose "Euros" how its default currency. In this case, the user can introduce the value of his rates in this currency and he doesn't have to do the currency conversion.


## GR 15. Add a new currency column ##
When the user modify the default currency, a new column with currency selected will be showed.
* _Demo 1_ - Example 1.
The system has "Dollars" how its default currency and the user want to change it. In this case, the user will select the new currency and "Currency" column will be changed. Now, it will show the new currency selected by the user.


## GR 16. Edit the rates view ##
Show the rates in a different way, more clear and easy to understand. For instance:

       - Now, a rate is showed in this way:
           
             * Description:   Used CPU 	

             * Rate:      0.02 $ [USD] 	

             * Per time:         daily 	

             * Per unit:           MHz 

      - New format:

             * Description:   Used CPU 	

             * Rate:     0.02$/Day/MHz 	


## GR 17. Currencies for each rate ##
The user will be able to choose the currency of each rate defined. 
This feature allow don't have to do the currency conversion of the rate by the user, if this rate is in other currency. For instance: 

       * Allocated CPU Count: 	  0 $ [USD]
       * Used CPU: 	           0.02 € [EUR] 	
       * Used Disk I/O:   	  0.005 $ [USD]

## GR 18. Costs calculation ##
As an administrator, I want to be able to associate costs to different elements on the appliance.
1. To hardware elements. Both cloud and virtual infrastructure
2. To services
3. To configuration elements
4. To tags (i.e. if tagged as "manages" add a cost).
5. License/subscription costs


Costs can be calculated as follows:
- Fixed + Variable cost
- Percentage increase

Costs are accrued as:
- Amount per element (i.e 5+3u €/month)
- Amount per group of elements (i.e. satellite management is 50 €/month)
- Amount per physical supporting element (i.e. 1.000€ per pair of sockets per year).

## GR19. Costs distribution ##
As a user and administrator, I want to be able to see costs associated to different levels. Costs will sum up all the associated costs:
- If the costs is per element it will be possible to see costs grouped (i.e. all VM owned by a group).
- If the costs are per group or per physical element, it will be possible to know which costs will be associated with which element (i.e. 1000€/month/year unlimited VM will show the exact amount accrued for each VM calculating the yearly mean)