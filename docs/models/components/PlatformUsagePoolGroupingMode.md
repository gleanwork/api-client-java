# PlatformUsagePoolGroupingMode

Active workspace user-grouping mode for pooled budgets.

## Example Usage

```java
import com.glean.api_client.glean_api_client.models.components.PlatformUsagePoolGroupingMode;

PlatformUsagePoolGroupingMode value = PlatformUsagePoolGroupingMode.DEPARTMENT;

// Open enum: use .of() to create instances from custom string values
PlatformUsagePoolGroupingMode custom = PlatformUsagePoolGroupingMode.of("custom_value");
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `DEPARTMENT` | DEPARTMENT   |
| `IDP_GROUP`  | IDP_GROUP    |