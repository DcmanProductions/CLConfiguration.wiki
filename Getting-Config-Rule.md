# Getting Config Rule
Use the Method `GetConfigByKey()` to get the specified config value.

To Convert a Config Value to Bool use the `ParseBoolean()` Method
for Float use `ParseFloat()`, integer uses `ParseInt()`, double uses `ParseDouble()`
for string Values the Default Value will suffice.

```
public string StringConfig = Manager.GetConfigByKey("a string key").Value;


public bool BooleanConfig = Manager.GetConfigByKey("a bool key").ParseBoolean();


public float FloatConfig = Manager.GetConfigByKey("a float key").ParseFloat();


public int IntConfig = Manager.GetConfigByKey("an int key").ParseInt();

```