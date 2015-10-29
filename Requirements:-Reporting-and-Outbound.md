#Reporting and Outbound#

##CUC1 - Report generation##

As a user, I want to be able to define reports of the charges accrued, as any other report on the system. Reports for monthly billing are generated monthly (as a bill)

* _Demo 1_ - The user selects a report on chargeback to be created. He also selects the report is generated every day.

User report is generated with the selected frequency and shown to the user in the standard way.

##CUC2 - Report generation (up to day x)##
As a user, I want to be able to define report of the charges accrued, as the billing period finished in a defined date (x), < period end

##CUC3 - Advice of Charge##

As a user, I want to be able to know how much a service will cost me (with or without discounts), an API call will let me know for my user which tariff is used.

* _Demo 1_- The user has a defined tariff, ask for the service charge, it is shown in the service definition.

* _Demo 2_ - The user asks for a parametrized service (with 5-10 VM), a charge is shown

* _Demo 3_ - The user asks for a price on a service, he has not defined any service, but the group he belongs to has a price definition. He is shown the price for the group

* _Demo 4_ - The user asks for a price on a service, he has not defined any service, but the group he belongs to has a price definition. He is not shown the price because he doesn’t have permissions for that.
##CUC4 - Bill Generation##

As a user, I want to be able to see an bill with the billing time discounts. With a watermark explaining that the invoice is only informative and has no legal binding. A pdf can be generated.
##CUC7 - Graphical show of accrued charges##

As a user, I want to be able to see a timeline of the accrued charges per month, graphically, against the budget and thresholds
##CUC8 - Bill search and show##

As a user, I want to be able to see rated events, bills and invoices, and I want to be able to see the detail of all the them
##CUC9 - Budget configuration##

As a user, I want to be able to set up a budget allocation and be able to define thresholds (soft and hard)

* _Demo 1_ - The user sets up a budget (a maximum amount charge and a timeframe for it). Charges can be shown against the budget. Different accounts can be taken into account (i.e. a budget for the same user by production, pre-production, type of workload, and anything we are able to charge by). Budget is divide in months (10.000 $ yearly evenly distributed).

Charges billed are considered fix. Charges non-billed are not considered fix as billing time discounts have not been applied.

* _Demo 2_ - The user sets up a threshold (a maximum amount to be expended without timeframe), and the threshold is active until a given date. In this case charges are not distributed in time, but the full buget is shown as a constant line (10.000 $ whenever you reach it)

* _Demo 3_ - The administrator sets up a soft limit 1 at 50% of the budget. When the user reaches the 50% of the threshold an event is raised and an email is sent to the customer explaining the fact.

* _Demo 4_ - The administrator sets up a soft limit at 120% of the target. When the monthly expenses reach 120% of the budget for the month, an event is raised explaining that fact.

* _Demo 5_ - The administrator sets up a soft limit at 100% of the threshold. A differnt message is sent explaining the fact to the user.

* _Demo 6_ - The administrator sets up a hard limit at 200% of the threshold (or at 100.000$). When the user reaches that level of expense, all services are stopped and no other service is allowed (i.e quota is set to 0 or similar)


##CUC10 - Balance statement##

As a user, I want to be able to know my balance statement (how much debt I have accrued in my billing period)

##CUC11 - Hierarchy definition##

As a user, I want to be able to define the hierarchy of my company, so charges are presented and accrued at different levels.

* _Demo 1_ - The user defines different users in his group to be part of a department, that information is used to show all their charges together. Several levels in hierachy are possible.

* _Demo 2_ - The department level is shown one bill, where discounts are done with all the charges from the different account. The user is shown an invoice for this charges. The administrator can define whether the charges in the user are shown with the real discount or with the user discount.
##CUC12 - Define billing cycle##

As a user, I want to define my billing cycle:

1-31 (natural month)

Day 5 of every monthWeekly, etc



##CUC13. Create CFME alerts for thresholds##

Events should be generated automatically when thresholds are surpassed. Currently there are 6 different sources (cluster, datastore, host, provider, server, VM and instances), possibly there will be the need to add a new one.


##CUC14. Visibility of reports##
As a user, I want to be able to see different reports for the same events. For instance, wholesale, provider and consumer should be able to see accrued charges for users, visibility should be done in alignment with others

##CUC15. Create several reports at the same time##
As a user and administration, I would like to be able to create a group of reports related in a single interface:
* _Demo 1_. As a manager, I want to be able to create similar reports for all the employees in my team.
* _Demo 2_. As a service provider, I want to be able to create reports so when new customers are created the report is automatically added, or it is easy to do.

##CUC16. Create reports that include more than one concept##
Currently, you can only rate based on tags, etc. However, sometimes is important to being able to define different rates for different elements, and group them together. MiQ should allow rates to be defined as a group of different tariffs.
Customer would like the ability to have a chargeback reports calculate multiple tags as one (add one rate to another). They have VMs with multiple disks that are on different tiered storages but can't run a report that calculates the full details of that VM (since the disks are different rates). The user has to create multiple reports in order to add the total of one VM which is very confusing and cumbersome.

*_Demo 1_. As a user, I want to be able to tag by different tags and sum up the rates. For instance, I could charge by storage and CPU at the same time
*_Demo 2_. As a user, I want to be able to define different storage tiers and get a report for all the tiers together as a single report

##CUC17. Currency in reports##

If the user choose a different currency in the rates, reports must be showed in this new currency. For instance: 
  - An user select "Pounds" how the default currency and define these rates:

        * Allocated CPU Count		0 £ [GBP]		daily		Cpu
        * Used CPU	         		0.02 £ [GBP]	weekly		MHz
        * Used Disk I/O		        0.005 £ [GBP]	hourly		KBps

  - Report should show the cost in this currency too:

        * CPU Total Cost		£2.18	
        * CPU Total				3 GHz	
        * CPU Used Cost			£2.18	
        * CPU Used				3 GHz	
        * Disk I/O Used Cost	£0.00
        * Disk I/O Used			0 KBps


##NUC1 - Choose export format##

As a system administrator, I can select the output format of the files to be exported.

* _Demo 1_ - The administrator chooses between those fields available for charging and selects how they will be mapped to the output format.

i.e. User id -> capitalize → user_id


* _Demo 2_. The user can change the name of the output fields

When generating the output field, the administrator can decide header and footer of the file, and within it the name of the columns


* _Demo 3_. The user can select the format of the name of the output file


* _Demo 4_. THe user can select the output format (xls, csv, xml, json, binary, etc), and the options within (csv can be separated by commas, colon, semi-colons, tabs, etc)
##NUC2- Export data to external system##

The administrator has selected to output csv files every hour. He then selects the method to export the data and push it to the external system.

* _Demo 1_. The user selects ftp to an external system. He enters user and password for the ftp server. He can also choose to do upload in 2 phases (first you copy it to a stage area, then the file is moved to the final area in one step)

* _Demo 2_. The configuration of export systems is retrieved and updated.

* _Demo 3_. The user chooses to send an XML file via email.

* _Demo 4_. The user chooses both email and ftp for exporting.
##NUC3 - CDR file generation##

As an administrator, I want CDR files to be generated in the proper format, with the proper information, in a timeline manner.

I also want to make sure that all the information selected, both internal and external is present

##NUC4 -P/L Account file generation##
As an administrator, I want to make sure that I can export a file with the definition of Profit and Loss accounts used in the system.