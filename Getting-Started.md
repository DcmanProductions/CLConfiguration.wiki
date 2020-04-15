# Getting Started
```
public ConfigManager Manager;

public void HandleConfig(){

    Manager = ConfigManager.Singleton;
    Manager.Init("File Location For Config");

}
```