# Test Data
Separate class library with Factories and Scenarios:

```text
tests/
    VirtTail.UnitTests/
    VirtTail.IntegrationTests/
    VirtTail.TestData/
        Factories/
        Scenarios/
```

## Factories
Provide reusable, representative default entities illustrating fields, typical values and relationships. Each invocation creates fresh entities and required related entities, without persistence, shared mutable state or reused instances. Tests may use factories directly when scenarios are unnecessary.

```csharp
public static class DeviceEntitiesFactory
{
    public static DeviceModel CreateDeviceModel()
    {
        return new DeviceModel
        {
            Name = "TEST_DEVICE_MODEL",
            // Default properties and related entities
        };
    }

    public static DeviceVersion CreateDeviceVersion()
    {
        return new DeviceVersion
        {
            Name = "TEST_DEVICE_VERSION",
            DeviceModel = CreateDeviceModel()
        };
    }

    public static Device CreateDevice()
    {
        return new Device
        {
            Name = "TEST_DEVICE",
            DeviceVersion = CreateDeviceVersion(),
            // Other default properties and related entities
        };
    }

    // Other entity factory methods
}
```

## Scenarios
Use the Scenario Builder pattern for reusable test configurations:
- Builders implement `IScenarioBuilder<TScenario>`; scenarios implement `IScenario<TScenario>`.
- Fluent `With...` methods configure overrides and return the builder; construct entities from factories, apply overrides and optionally persist only in `BuildScenario()`.
- Expose required entities via read-only properties. Support optional persistence via nullable database context; use it directly, without repository wrappers.
- `DisposeAsync()` removes persisted scenario-owned entities (including factory-created entities), respecting relationships and cascade deletion. Prefer deleting owned roots with configured cascades; never delete externally owned entities or dispose the supplied context.
- Always use `await using` for scenarios, including test failures; await explicit `DisposeAsync()` calls.

Pattern example (C# 12 primary constructors; assumes ownership of both model entities and configured cascade deletion of dependents):

```csharp
public interface IScenario<TScenario> : IAsyncDisposable
    where TScenario : IScenario<TScenario>
{
    DatabaseContext? Db { get; set; }
}

public interface IScenarioBuilder<TScenario>
    where TScenario : IScenario<TScenario>
{
    DatabaseContext? Db { get; set; }

    Task<TScenario> BuildScenario();
}

public class DeviceScenarioBuilder(DatabaseContext? db = null)
    : IScenarioBuilder<DeviceScenario>
{
    public DatabaseContext? Db { get; set; } = db;

    // Scenario configuration fields
    // Fluent configuration methods (With...)

    public async Task<DeviceScenario> BuildScenario()
    {
        var device = DeviceEntitiesFactory.CreateDevice();

        // Apply scenario-specific configuration

        if (Db is not null)
        {
            Db.Add(device);
            await Db.SaveChangesAsync();
        }

        return new DeviceScenario(device, Db);
    }
}

public class DeviceScenario(Device device, DatabaseContext? db = null)
    : IScenario<DeviceScenario>
{
    public DatabaseContext? Db { get; set; } = db;

    public Device Device { get; } = device;

    public async ValueTask DisposeAsync()
    {
        if (Db is null)
            return;

        Db.Remove(Device.DeviceVersion.DeviceModel);
        Db.Remove(Device.Controller.ControllerVersion.ControllerModel);

        await Db.SaveChangesAsync();
    }
}
```

Unit test (non-persisted):

```csharp
await using var scenario = await new DeviceScenarioBuilder()
    // .With...
    .BuildScenario();
```

Integration test (persisted):

```csharp
await using var scenario = await new DeviceScenarioBuilder(db)
    // .With...
    .BuildScenario();
```
