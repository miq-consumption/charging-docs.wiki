
# Chargeback. Defining rates with variable measures
*_This document is a modification of the official documentation of CloudForms, public in https://access.redhat.com/documentation/en-US/Red_Hat_CloudForms/3.2/html/User_Guide/chap-Chargeback_and_Timelines.html_
***
4.1. CHARGEBACK
* 4.1.1. Chargeback Rates
* 4.1.2. Creating Chargeback Rates
* 4.1.3. Assigning Chargeback Rates
* 4.1.4. Creating a Chargeback Report

##4.1. CHARGEBACK

The chargeback feature allows you to calculate monetary virtual machine charges based on owner or company tag. To use this feature you must be collecting capacity and utilization data. For information on server control settings and capacity & utilization collection settings, see [CloudForms Management Engine Settings and Operations Guide](https://access.redhat.com/documentation/en-US/Red_Hat_CloudForms/3.2/html/Settings_and_Operations_Guide/index.html)

###4.1.1. Chargeback Rates
ManageIQ Management Engine provides a default set of rates for calculating chargeback costs, but you can create your own set of computing and storage costs by navigating to Cloud Intelligence → Chargeback and clicking the Rates accordion.

Chargeback costs are computed using a set formula based on hourly cost per unit and hourly usage. For example, calculating the Memory Used Cost in dollars ($) for a day can be expressed in the following ways:

* Memory allocation per hour (in MB) * __Hourly Allocation cost per UNIT__ * Number of Memory Allocation metrics available for the day
* Sum of Memory allocation for the day (in MB) * __Hourly Allocation cost per UNIT__
* Sum of Memory allocation for the day (in MB) * __Daily Allocation cost per UNIT__ / 24

In this case the __Hourly Allocation cost per UNIT__ and the __Daily Allocation cost per UNIT__ are cost define in the rate. Thus the admin can define a cost in differents values of __UNIT__ like (B, KB, MB or GB). The system translates this units to the defaults measure (MB in this case) 

With this new functionality is possible to define (new, edit and copy) a rate selecting the measurement units by metrics:
![](http://res.cloudinary.com/ddtbdqfq7/image/upload/v1445604777/Captura_de_pantalla_de_2015-10-19_10-33-34_ug5qek.png)

##Example 4.1. Memory Used Cost

In a scenario where 9.29 GB of memory is used in a day with the chargeback rate set at one dollar ($1) per megabyte per day, the Memory Used Cost would be $396.42.
* 9.29 GB = 9514.08 MB
* 9514.08 MB *  (per MB per day) = 514.08
* 514.08 / 24 = 96.42 Memory Used Cost





![](https://res.cloudinary.com/ddtbdqfq7/image/upload/v1445518889/Captura_de_pantalla_de_2015-10-19_10-33-34_m08com.png)

A report with a rate __$0.02 daily per MHz__ on the entity Used CPU the appliance generate the following report. In this report the cost of this resource was __$0.81__.
![](https://res.cloudinary.com/ddtbdqfq7/image/upload/v1445519013/Captura_de_pantalla_de_2015-10-16_14-38-31_w3eqig.png)


If we change the rate to __$0.02 daily per KHz__ the appliance generate the following report. In this report the cost of this resource was $829.07, where __$0.81 * 1024 = $829.44__

![](http://res.cloudinary.com/ddtbdqfq7/image/upload/q_100/v1445519272/Captura_de_pantalla_de_2015-10-16_14-46-50_bz3ox3.png)