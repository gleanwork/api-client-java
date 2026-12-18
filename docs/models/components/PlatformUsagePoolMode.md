# PlatformUsagePoolMode

Pooled-budget mode of a configured IdP billing group. VISIBILITY_ONLY lists the group without enforcing a pooled limit or consuming a 100-pool cap slot. STANDARD and DEDICATED count toward the workspace 100-pool cap.


## Example Usage

```java
import com.glean.api_client.glean_api_client.models.components.PlatformUsagePoolMode;

PlatformUsagePoolMode value = PlatformUsagePoolMode.VISIBILITY_ONLY;

// Open enum: use .of() to create instances from custom string values
PlatformUsagePoolMode custom = PlatformUsagePoolMode.of("custom_value");
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `VISIBILITY_ONLY` | VISIBILITY_ONLY   |
| `STANDARD`        | STANDARD          |
| `DEDICATED`       | DEDICATED         |