**Custom Packages for Maps Instructions**

To setup a custom package you need the latest BeardLib version

First step is to make a copy of a existing add.xml and rename it to something unique for example custom_insert_mapname.xml

Second step is to add the custom package definition to your map or mod
For example

Add this below the following

`<table name="name of custom map">`

```xml
<Package id="packages/custom_insert_mapname" file="custom_insert_mapname.xml"/>
```

Third step is to add it to packages list for your custom level(s)

You can do this in BeardLib Editor by searching for example custom_insert_mapname in the load with packages option

Or by adding the following to the packages section
```xml
<packages>
    <value_node value="packages/custom_insert_mapname"/>
</packages>
```

