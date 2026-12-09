# PlatformAgentRunTrigger

What started an agent run. MANUAL is a user or API request, SCHEDULE is a recurring schedule, CONTENT_CHANGE is a change to indexed content, and CONTENT_SCHEDULE is a time relative to a content event such as a meeting.


## Example Usage

```java
import com.glean.api_client.glean_api_client.models.components.PlatformAgentRunTrigger;

PlatformAgentRunTrigger value = PlatformAgentRunTrigger.MANUAL;

// Open enum: use .of() to create instances from custom string values
PlatformAgentRunTrigger custom = PlatformAgentRunTrigger.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `MANUAL`           | MANUAL             |
| `SCHEDULE`         | SCHEDULE           |
| `CONTENT_CHANGE`   | CONTENT_CHANGE     |
| `CONTENT_SCHEDULE` | CONTENT_SCHEDULE   |