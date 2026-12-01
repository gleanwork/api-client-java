# PlatformReasoningEffort

How much reasoning a model applies to a turn, from least effort to most.


## Example Usage

```java
import com.glean.api_client.glean_api_client.models.components.PlatformReasoningEffort;

PlatformReasoningEffort value = PlatformReasoningEffort.NONE;

// Open enum: use .of() to create instances from custom string values
PlatformReasoningEffort custom = PlatformReasoningEffort.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `NONE`    | NONE      |
| `MINIMAL` | MINIMAL   |
| `LOW`     | LOW       |
| `MEDIUM`  | MEDIUM    |
| `HIGH`    | HIGH      |
| `XHIGH`   | XHIGH     |
| `MAX`     | MAX       |