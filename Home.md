**Reface.AppStarter** is a **FRAMEWORK** that support your spread your application into modules.

It looks like *SpringBoot* , you can register your components to  **IOC/DI** container by **Attribute** .

*EXAMPLE*

```csharp
[Component]
public class SomeService : IService
{

}
```

The code above will register *SomeService* to **IOC/DI** container as *IService* .

---

**Reface.AppStarter** also provide 

It also provide a function that you can create a class for **Config** .
*Reface.AppStarter* can read the *Config File* and map to your **Config Class**

*EXAMPLE*

```csharp
[Config("MyApp")]
public class MyAppConfig
{
    public int ItemA { get; set; }

    public string ItemB { get; set; }
}
```

It is mapped from a config file like this 
```json
{
    "MyApp" : {
        "ItemA" : 100,
        "ItemB" : "SomeText"
    }
}
```

you can inject *MyAppConfig* to any component that created by **IOC/DI** container : 

```csharp
public class SomeService : IService
{
    private readonly MyAppConfig config;

    public SomeService(MyAppConfig config)
    {
        this.config config;
    }
}
```

