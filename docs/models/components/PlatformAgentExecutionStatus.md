# PlatformAgentExecutionStatus

Status of the agent run. `requires_input` means the run paused for user input; continue it by creating a run with `USER` messages and this run's `metadata.chat_session_id`. Tool approval pauses require DURABLE execution.


## Example Usage

```java
import com.glean.api_client.glean_api_client.models.components.PlatformAgentExecutionStatus;

PlatformAgentExecutionStatus value = PlatformAgentExecutionStatus.ERROR;

// Open enum: use .of() to create instances from custom string values
PlatformAgentExecutionStatus custom = PlatformAgentExecutionStatus.of("custom_value");
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `ERROR`          | error            |
| `SUCCESS`        | success          |
| `REQUIRES_INPUT` | requires_input   |