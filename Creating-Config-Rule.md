# Creating Config Rule
The First Value of the Config Object is the `Key` and the second value is the `Value`
For the initial `Value` should be the default value.
It will be overruled if a config entry is found.

You do NOT need to create a config item, you can just call GetOrCreate and It will create an option

```csharp
    Manager.Add("a string key", "text");
    Manager.Add("a bool key", false);
    Manager.Add("a float key", 1.0);
    Manager.Add("an int key", 1);
```