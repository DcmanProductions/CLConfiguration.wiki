# Getting Started
```
public ConfigManager Manager;

public void HandleConfig(){

    Manager = ConfigManager.Singleton;
    Manager.Init("File Location For Config")
    Manager.Add(new Config("a string key", "text"));
    Manager.Add(new Config("a bool key", "False"));
    Manager.Add(new Config("a float key", "1.0"));
    Manager.Add(new Config("an int key", "1"));

}
```