# Saving Config Rule
By setting the Config Value Equal to an appropriate value converted to string will automatically write to the config file

```
Manager.GetConfigByKey("a string key").Value = "Hello";

Manager.GetConfigByKey("a bool key").Value = true + "";

Manager.GetConfigByKey("a float key").Value = 1.5 + "";

Manager.GetConfigByKey("an int key").Value = 1 + "";
```