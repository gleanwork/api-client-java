# GuardrailsViolationsExportStatus

Current lifecycle state of the export job.

## Example Usage

```java
import com.glean.api_client.glean_api_client.models.components.GuardrailsViolationsExportStatus;

GuardrailsViolationsExportStatus value = GuardrailsViolationsExportStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
GuardrailsViolationsExportStatus custom = GuardrailsViolationsExportStatus.of("custom_value");
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `PENDING`     | PENDING       |
| `IN_PROGRESS` | IN_PROGRESS   |
| `COMPLETED`   | COMPLETED     |
| `FAILED`      | FAILED        |