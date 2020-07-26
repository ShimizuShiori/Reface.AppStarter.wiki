# How to start your application

**Reface.AppStarter** is working for starting **Multi Module Applications** .

According to *Reface.AppStarter* , **Multi Modules Application** should likes a tree that made of by several modules . The **ROOT OF TREE** is our **START MODULE** .

```shell
- StartModule
    - UsesModule
        + WebApiModule
        + AutoConfigModule
        - RepositoryModule
            + AutoConfigModule
    - OrdersModule
        + WebApiModule
        + AutoConfigModule
        - RepositoryModule
            + AutoConfigModule
    + PermissionModule
```

Every module depend on other modules . 
Module can provide function and enchance other module that depence on it.

*FOR EXAMPLE*

* *WebApiModule* collect all the *ApiControllers* in *UsersModule* and *OrdersModule* and make them work .
* *AutoConfigModule* can read **CONFIG FILE** and map the values to corresponding **CONFIG CLASS** in *UsesModule* , *RepositoryModule* , *OrdersModule* .
* *UsersModule* , *OrdersModule* and *PermissionModule* can provide their functions to the whole application .

---

### Defining A Module

In **Reface.AppStarter** , you can use *Reface.AppStarter.AppModules.AppModule* to define a module 

```csharp
public class MyAppModule : AppModule
{

}
```

### Defining Modules Dependencies

Module should depend on other modules.

Mark other modules as *Attribute* can specifie other modules that are depended by current module .

```csharp
[ComponentScanAppModule]
[AutoConfigAppModule]
public class MyAppModule : AppModule
{

}
```

Now , *MyAppModule* is depending on *ComponentScanAppModule* and *AutoConfigAppModule* .

* ComponentScanAppModule will scan all the types in *MyAppModule* , and register them to **IOC / DI** container if the class is marked *ComponentAttribute* .
* AutoConfigAppModule will read **Config File** and map the values to any class in *MyAppModule* that marked *ConfigAttribute* .

---

Start **MyAppModule**

Take a console project as an example .

You can write the following code in *Main* function to start *MyAppModule* .

```csharp
public static void Main(String[] args)
{
    var app = AppSetup.Start<MyAppModule>();
}
```

---

[Next : Register Component To **IOC/DI** container and use it](RegisterAndUseComponent)