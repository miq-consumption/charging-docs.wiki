#Collection and mediation#
##IUC1 - Choose data sources for charging/rating##

As an administrator, the customer will be able to choose which information will be used for charging from that existing in the database.There will be a default number of fields pre-selected in the appliance on installation, that can be updated by the administrator.

For each data source, administrator can select how to measure it (event, by Mhz, by time, by number, speed).

* _Demo 1_ -The administrator goes to the showback configuration field in the interface. He then chooses internal information as a data source and is presented with a list of elements that can be used for charging. Defaults fields to be used for reports. (tags, CPU, server type, system administration, storage (DASD)). User can select or deselect between those fields those that will be presented in rating/showback.

* _Demo 2_ - By default, the application shows the last configuration selected by the user.

* _Demo 3_ - The user can configure for each data source type, the options for measurement (i.e event, Mhz, time, number of occurrences, speed of CPU, etc)


##IUC3 - Choose output frequency##

As an administrator, I can select how often the information is updated.

1.For internal showback and representation (fine graining)

2.For export file generation

Generation of CDR should be possible in near-real-time (less than 1 minute), and other options (hourly, weekly, monthly, etc)

* _Demo 1_. The user decides to configure charging data information to be populated every hour, and CDR files to be generated every 24h.
##IUC5 - Correlation##

The user can define a hierarchy within the database of manageiq. Output file includes correlation ids (i.e. all the information is marked with a higher level id to be able to put the information together).

* _Demo 1_. VM is identified with the unique service ID. Two CDR are created, and both are identified with a shared id.

##IUC6 - Support for sessions and events##

As a user, I can be charged by events (i.e. configuration changes, creation of elements, support cases), or sessions (VM monthly, service annually)

* _Demo 1_. The user is charged a one time event

The user asks for a VM and is charged by it independently of the duration of the service (i.e. perpetual license cost)
* _Demo 2_. The user is charged a recurring charge (every month), the service continues


##IUC7. Choose data sources from database##

As IU1. User can select from most elements in the database those to be charged upon.

* _Demo 1_ - The application displays a menu with different fields that can be selected by the user to be shown in the billing report. The default fields are initially selected.

##IUC8. Generation of custom items##

**Following IU1**. The user will be able to generate custom items to be charged upon (i.e. support case), and generate events based on them

* _Demo 1_ - The user is capable  creating a new charging element

* _Demo 2_ - The user can select that element for charging

* _Demo 3_ - The custom item is included in the export file and showback data



##IUC9. Include charging data from external systems##

**Following UI1**. The administrator can select external data sources (not from CF), that will be used for charging (i.e. get charging information from a firewall and integrate it in CF). Specifically, it should be possible to integrate data from other PaaS

The external data sources needs to be configured, to know what fields are used in an example file, and how those fields are matched against the internal representation.

There must be some way to match users with the external data sources.

##IUC10. Define measurement types##
As an administrator, I want to be able to define new measurements and their relationship.
For instance:
I want to be able to measure in MB, and I relate that to KB and B.
I can also measure in MiB, KiB.
* _Demo 1_ - The user can modify the measurement units yaml file graphically

##IUC11. Selectable metrics for a rate
At present, the CF rate has a predefined rate metrics in a table way. This use case pretend that the admin can choose the metrics that he want in the CF rate:
* _Demo 1_ -. A compute rate is defined with Allocated CPU Metrics and DiskIO metric.

_Mockup:_
![](http://res.cloudinary.com/ddtbdqfq7/image/upload/v1446564408/VariableMetricsVersion2_hapw2l.png)

This use case has the problem that the current mechanism to create a report based on Chargeback, columns are chosen to show in the report. If any of these user-defined columns are not as rate_detail in the rate, will not find that metric in the rate and should give errors.

__Temporal Solution:__
The rate details that dont are define in the rate are recorded on BD with rate = 0

__Final Solution:__
See the IUC12 use case

__This use case are divided__
###IUC11.1
First of all we will change the rate view to show one rate that groups the compute metrics and the storage metrics. It is maintained the actual allocation metrics process. This implies changes in the accordion and the rate view.

##IUC12. Selectable columns for a Chargeback report
In a report based on Chargeback the columns that are shown must be the same that are selected on a rate
* _Demo 1_ - A compute rate is defined with Allocated CPU Metrics and DiskIO metric. This columns are the only that the chargeback report show for select