[Return To Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events)

### Event Information
**[Game Event]** This event is triggered when the Auto Field Maintenance Unit completes its repair cycle on a target ships module.

### Event Trigger & Variables
Create a command named "EVENT - AfmuRepairs" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `AfmuRepairs_Name` The name of the module that was repaired.
  * `AfmuRepairs_Health` The name of the module that was repaired.
  * `AfmuRepairs_Item` The name of the module that was repaired.

### Journal Entry Example

`{ "timestamp":"2018-10-17T08:06:45Z", "event":"AfmuRepairs", "Module":"$int_powerdistributor_size8_class5_name;", "Module_Localised":"Power Distributor", "FullyRepaired":true, "Health":1.000000 }`