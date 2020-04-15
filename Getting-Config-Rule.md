# Getting Config Rule
Use the Method `GetConfigByKey()` to get the specified config value.

To Convert a Config Value to Bool use the `ParseBoolean()` Method
for Float use `ParseFloat()`, integer uses `ParseInt()`, double uses `ParseDouble()`
for string Values the Default Value will suffice.

```
public string StringConfig 
{
    set => Manager.GetConfigByKey("a string key").Value = value;
    get => Manager.GetConfigByKey("a string key").Value;
}

public bool BooleanConfig 
{
    set => Manager.GetConfigByKey("a bool key").Value = value+"";
    get => Manager.GetConfigByKey("a bool key").ParseBoolean();
}

public float FloatConfig 
{
    set => Manager.GetConfigByKey("a float key").Value = value+"";
    get => Manager.GetConfigByKey("a float key").ParseFloat();
}

public int IntConfig 
{
    set => Manager.GetConfigByKey("an int key").Value = value+"";
    get => Manager.GetConfigByKey("an int key").ParseInt();
}
```