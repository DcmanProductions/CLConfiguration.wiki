# Creating Config Rule
The First Value of the Config Object is the `Key` and the second value is the `Value`
For the initial `Value` should be the default value.
It will be overruled if a config entry is found.

```
    Manager.Add(new Config("a string key", "text"));
    Manager.Add(new Config("a bool key", "False"));
    Manager.Add(new Config("a float key", "1.0"));
    Manager.Add(new Config("an int key", "1"));
```