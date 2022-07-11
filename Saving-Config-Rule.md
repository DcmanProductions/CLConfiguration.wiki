# Saving Config Rule
By setting the Config Value Equal to an appropriate value converted to string will automatically write to the config file

```csharp
Manager.GetOrCreate("a string key", "Default Value").Value = "Hello";

Manager.GetOrCreate("a bool key", false).Value = true;

Manager.GetOrCreate("a float key", 0.0f).Value = 1.5;

Manager.GetOrCreate("an int key",0).Value = 1;
```