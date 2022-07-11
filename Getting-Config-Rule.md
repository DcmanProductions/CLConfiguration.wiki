# Getting Config Rule
Use the Method `GetOrCreate([name], [default value])` to get the specified config value or have it created.

```csharp
public string StringConfig = Manager.GetOrCreate("a string key", "default value").Value;


public bool BooleanConfig = Manager.GetOrCreate("a bool key", false).Value;


public float FloatConfig = Manager.GetOrCreate("a float key", 0.0f).Value;


public int IntConfig = Manager.GetOrCreate("an int key",0).Value;

```