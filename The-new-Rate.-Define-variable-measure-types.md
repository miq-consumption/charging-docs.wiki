As per user case: IUC10<br>
__Link:__ https://github.com/rhus/charging-docs/wiki/Requirements:-Collection-and-Mediation<br>
__Trello card:__ https://trello.com/c/vxZVQPCe/8-define-measurement-types
***
# Description: 
As an administrator, I want to be able to rate by different measurements units.<br>
For instance: I want to be able to define a rates of €0.0049 per hour per MB or their equivalence __5€__ per hour per __GB__
***
# Implementation:
We have created a model measure (chargeback_rate_detail_measure) that has the attributes: name, units, units_display and step. Units is an arrangement of units of measurement eg. B, KB, MB .... A step reference to the distance between units, this then facilitates conversion between measurements. The Measures are loaded from a yml file, later when the Develop do a seed, this data are loaded from the yml and saved on the ManageIQ bd.<br>
Every rate detail (chargeback_rate_detail) has a reference to its measure. As soon as you create or edit a rapid rate it is now possible to define a rate value in response to these new units of measure.<br> 
The cost is then calculated taking into account the conversion of the units designated by the user and the defaults units in which the metrics are rated by ManageIQ. We decided that don't modify the default metrics of the rate detail ("cpu_usagemhz_rate_average", "derived_vm_numvcpus", "derived_memory_used"....). 
Instead we scale the rate considering the per_unit defined by the user. In the scale process we assumed that the rate details metrics are measure by default in the following way:
It showing the default units of the metrics:
*   cpu_usagemhz_rate_average --> megahertz
*   derived_memory_used --> megabytes
*   derived_memory_available -->megabytes
*   net_usage_rate_average --> kbps
*   disk_usage_rate_average --> kbps
*   derived_vm_allocated_disk_storage --> bytes
*   derived_vm_used_disk_storage --> bytes

# New functionality
This new functionality able to define (new, edit and copy) a rate with different measurement units:
![](https://res.cloudinary.com/ddtbdqfq7/image/upload/v1445518889/Captura_de_pantalla_de_2015-10-19_10-33-34_m08com.png)

A report with a rate __$0.02 daily per MHz__ on the entity Used CPU the appliance generate the following report. In this report the cost of this resource was __$0.81__.
![](https://res.cloudinary.com/ddtbdqfq7/image/upload/v1445519013/Captura_de_pantalla_de_2015-10-16_14-38-31_w3eqig.png)


If we change the rate to __$0.02 daily per KHz__ the appliance generate the following report. In this report the cost of this resource was $829.07, where __$0.81 * 1024 = $829.44__

![](http://res.cloudinary.com/ddtbdqfq7/image/upload/q_100/v1445519272/Captura_de_pantalla_de_2015-10-16_14-46-50_bz3ox3.png)