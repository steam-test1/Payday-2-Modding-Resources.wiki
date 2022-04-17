**Custom Packages for Maps Instructions**

First step is to make a separate add.xml and rename it to something unique for example custom_insert_mapname.xml

Second step is to add assets to the custom_insert_mapname.xml that can't be loaded by load from database 

Third step is to add the custom package definition to your map
For example

Add this below the following the following section

`<table name="name of custom map">`

```xml
<Package id="packages/custom_insert_mapname" file="custom_insert_mapname.xml"/>
```

Fourth step is to add it to packages list for your custom level(s)

You can do this in BeardLib Editor by searching for example custom_insert_mapname in the load with packages option

Or by adding the following to the packages section
```xml
<packages>
    <value_node value="packages/custom_insert_mapname"/>
</packages>
```

