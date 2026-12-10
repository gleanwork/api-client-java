# State

Which version of the agent to return, case-insensitive. `DRAFT` returns the working draft if it exists and the caller can edit it, and otherwise the published version. Editors get a never-published agent's draft with either value. Has no effect when the response includes only the agent summary.


## Example Usage

```java
import com.glean.api_client.glean_api_client.models.operations.State;

State value = State.PUBLISHED;
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PUBLISHED` | PUBLISHED   |
| `DRAFT`     | DRAFT       |