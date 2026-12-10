# Agents

## Overview

### Available Operations

* [create](#create) - Create agent
* [search](#search) - Search agents
* [get](#get) - Get agent
* [update](#update) - Update agent
* [delete](#delete) - Delete agent
* [getSchemas](#getschemas) - Get agent schemas
* [listRuns](#listruns) - List agent runs
* [createRun](#createrun) - Create agent run
* [getRun](#getrun) - Get agent run
* [cancelRun](#cancelrun) - Cancel an agent run
* [respondToRun](#respondtorun) - Respond to agent run approvals
* [listVersions](#listversions) - List agent versions
* [createVersion](#createversion) - Create agent version
* [getVersion](#getversion) - Get agent version
* [deleteVersion](#deleteversion) - Delete agent version
* [createRunStream](#createrunstream) - Create a streaming agent run

## create

Create an agent from its complete definition. The agent is published unless `draft` is true.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-create" method="post" path="/api/agents" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.PlatformAgentCreateRequest;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentCreateRequest req = PlatformAgentCreateRequest.builder()
                .name("HR Policy Agent")
                .instructions("Answer employee questions about HR policies and benefits.")
                .build();

        PlatformAgentsCreateResponse res = sdk.agents().create()
                .request(req)
                .call();

        if (res.platformAgentGetResponse().isPresent()) {
            System.out.println(res.platformAgentGetResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [PlatformAgentCreateRequest](../../models/shared/PlatformAgentCreateRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[PlatformAgentsCreateResponse](../../models/operations/PlatformAgentsCreateResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 409, 413, 422, 429  | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## search

Search agents available to the authenticated user by agent name. Results come one page at a time. When has_more is true, send next_cursor as cursor, with the same name, to get the next page.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-search" method="post" path="/api/agents/search" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.PlatformAgentsSearchRequest;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsSearchResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsSearchRequest req = PlatformAgentsSearchRequest.builder()
                .name("HR Policy Agent")
                .build();

        PlatformAgentsSearchResponse res = sdk.agents().search()
                .request(req)
                .call();

        if (res.platformAgentsSearchResponse().isPresent()) {
            System.out.println(res.platformAgentsSearchResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [PlatformAgentsSearchRequest](../../models/shared/PlatformAgentsSearchRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[PlatformAgentsSearchResponse](../../models/operations/PlatformAgentsSearchResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 413, 429            | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## get

Retrieve details for an agent available to the authenticated user.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-get" method="get" path="/api/agents/{agent_id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsGetResponse;
import com.glean.api_client.glean_api_client.models.operations.State;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsGetResponse res = sdk.agents().get()
                .agentId("{agent_id}")
                .state(State.PUBLISHED)
                .call();

        if (res.platformAgentGetResponse().isPresent()) {
            System.out.println(res.platformAgentGetResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                | Type                                                                                                                                                                                                                                                                                                     | Required                                                                                                                                                                                                                                                                                                 | Description                                                                                                                                                                                                                                                                                              | Example                                                                                                                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agentId`                                                                                                                                                                                                                                                                                                | *String*                                                                                                                                                                                                                                                                                                 | :heavy_check_mark:                                                                                                                                                                                                                                                                                       | ID of the agent to retrieve.                                                                                                                                                                                                                                                                             | {agent_id}                                                                                                                                                                                                                                                                                               |
| `state`                                                                                                                                                                                                                                                                                                  | [Optional\<State>](../../models/operations/State.md)                                                                                                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                                                                                       | Which version of the agent to return, case-insensitive. `DRAFT` returns the working draft if it exists and the caller can edit it, and otherwise the published version. Editors get a never-published agent's draft with either value. Has no effect when the response includes only the agent summary.<br/> |                                                                                                                                                                                                                                                                                                          |

### Response

**[PlatformAgentsGetResponse](../../models/operations/PlatformAgentsGetResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## update

Update an agent. Draft saves use the working draft, or the published definition if no draft exists. Publishing uses the published definition, or the draft of a never-published agent, and replaces the working draft with the result. Omitted fields are kept from the selected version. Returns the saved definition.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-update" method="patch" path="/api/agents/{agent_id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.PlatformAgentUpdateRequest;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsUpdateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsUpdateResponse res = sdk.agents().update()
                .agentId("{agent_id}")
                .platformAgentUpdateRequest(PlatformAgentUpdateRequest.builder()
                    .instructions("Answer questions using the latest HR policies.")
                    .build())
                .call();

        if (res.platformAgentGetResponse().isPresent()) {
            System.out.println(res.platformAgentGetResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         | Example                                                                             |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `agentId`                                                                           | *String*                                                                            | :heavy_check_mark:                                                                  | The ID of the agent to update.                                                      | {agent_id}                                                                          |
| `platformAgentUpdateRequest`                                                        | [PlatformAgentUpdateRequest](../../models/components/PlatformAgentUpdateRequest.md) | :heavy_check_mark:                                                                  | N/A                                                                                 | {<br/>"instructions": "Answer questions using the latest HR policies."<br/>}        |

### Response

**[PlatformAgentsUpdateResponse](../../models/operations/PlatformAgentsUpdateResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 409, 413, 422, 429  | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## delete

Delete an agent.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-delete" method="delete" path="/api/agents/{agent_id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsDeleteResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsDeleteResponse res = sdk.agents().delete()
                .agentId("{agent_id}")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                      | Type                           | Required                       | Description                    | Example                        |
| ------------------------------ | ------------------------------ | ------------------------------ | ------------------------------ | ------------------------------ |
| `agentId`                      | *String*                       | :heavy_check_mark:             | The ID of the agent to delete. | {agent_id}                     |

### Response

**[PlatformAgentsDeleteResponse](../../models/operations/PlatformAgentsDeleteResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## getSchemas

Retrieve an agent's input and output JSON schemas.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-get-schemas" method="get" path="/api/agents/{agent_id}/schemas" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsGetSchemasResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsGetSchemasResponse res = sdk.agents().getSchemas()
                .agentId("{agent_id}")
                .includeTools(false)
                .call();

        if (res.platformAgentSchemasResponse().isPresent()) {
            System.out.println(res.platformAgentSchemasResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                          | Type                                               | Required                                           | Description                                        | Example                                            |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `agentId`                                          | *String*                                           | :heavy_check_mark:                                 | ID of the agent whose schemas should be retrieved. | {agent_id}                                         |
| `includeTools`                                     | *Optional\<Boolean>*                               | :heavy_minus_sign:                                 | Whether to include tool metadata in the response.  |                                                    |

### Response

**[PlatformAgentsGetSchemasResponse](../../models/operations/PlatformAgentsGetSchemasResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## listRuns

List the authenticated user's persisted runs of an agent, newest first. Each result holds run metadata only


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-list-runs" method="get" path="/api/agents/{agent_id}/runs" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsListRunsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsListRunsResponse res = sdk.agents().listRuns()
                .agentId("{agent_id}")
                .pageSize(50L)
                .call();

        if (res.platformListAgentRunsResponse().isPresent()) {
            System.out.println(res.platformListAgentRunsResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                          | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `agentId`                                                                                                          | *String*                                                                                                           | :heavy_check_mark:                                                                                                 | ID of the agent whose runs should be listed.                                                                       | {agent_id}                                                                                                         |
| `pageSize`                                                                                                         | *Optional\<Long>*                                                                                                  | :heavy_minus_sign:                                                                                                 | Maximum number of runs to return. Defaults to 50. Maximum is 100.                                                  |                                                                                                                    |
| `cursor`                                                                                                           | *Optional\<String>*                                                                                                | :heavy_minus_sign:                                                                                                 | Opaque pagination cursor from a previous response. Send it with the same agent_id that the previous request used.<br/> |                                                                                                                    |

### Response

**[PlatformAgentsListRunsResponse](../../models/operations/PlatformAgentsListRunsResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## createRun

Execute an agent run. By default, set `stream` to true to receive server-sent events; otherwise the response contains the final agent messages. Set `execution_mode` to `DURABLE` to persist a new run and return its initial snapshot with HTTP 201 without waiting for execution. Poll the agent-scoped GET run endpoint for progress. Durable execution continues after an HTTP disconnect, but is not automatically resumed after a QE restart or crash. An active turn becomes overdue more than 40 minutes after acceptance (a 30-minute execution timeout plus 10 minutes of grace). The next GET of the run marks the overdue turn FAILED without replay; there is no periodic sweep. Without a GET, the stored run can remain RUNNING. Failure does not prove that external tool work has stopped. Paused runs are not expired; an accepted approval continuation starts a fresh deadline. Each POST creates a new run; retrying a POST can create another execution. Submit pending approval decisions through the run responses endpoint, and cancellation can be requested through the run cancellations endpoint. A run tracks one workflow execution; automatic background-subagent wake turns are separate executions, not continuations tracked by this run ID.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-create-run" method="post" path="/api/agents/{agent_id}/runs" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.*;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.errors.PlatformUnauthorizedAgentToolsProblemException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateRunRequestBody;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateRunResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws PlatformUnauthorizedAgentToolsProblemException, PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsCreateRunResponse res = sdk.agents().createRun()
                .agentId("{agent_id}")
                .requestBody(PlatformAgentsCreateRunRequestBody.builder()
                    .messages(List.of(
                        PlatformMessageInput.builder()
                            .role(PlatformMessageRole.USER)
                            .content(List.of(
                                PlatformMessageTextBlockInput.builder()
                                    .text("What is our parental leave policy?")
                                    .type(PlatformContentType.TEXT)
                                    .build()))
                            .build()))
                    .build())
                .call();

        if (res.platformAgentRunWaitResponse().isPresent()) {
            System.out.println(res.platformAgentRunWaitResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                               | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             | Example                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `agentId`                                                                                                               | *String*                                                                                                                | :heavy_check_mark:                                                                                                      | ID of the agent to run.                                                                                                 | {agent_id}                                                                                                              |
| `requestBody`                                                                                                           | [PlatformAgentsCreateRunRequestBody](../../models/operations/PlatformAgentsCreateRunRequestBody.md)                     | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | {<br/>"messages": [<br/>{<br/>"role": "USER",<br/>"content": [<br/>{<br/>"text": "What is our parental leave policy?",<br/>"type": "text"<br/>}<br/>]<br/>}<br/>]<br/>} |

### Response

**[PlatformAgentsCreateRunResponse](../../models/operations/PlatformAgentsCreateRunResponse.md)**

### Errors

| Error Type                                                   | Status Code                                                  | Content Type                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| models/errors/PlatformUnauthorizedAgentToolsProblemException | 422                                                          | application/problem+json                                     |
| models/errors/PlatformProblemDetailException                 | 400, 401, 403, 404, 408, 409, 413, 429                       | application/problem+json                                     |
| models/errors/PlatformProblemDetailException                 | 500, 503                                                     | application/problem+json                                     |
| models/errors/APIException                                   | 4XX, 5XX                                                     | \*/\*                                                        |

## getRun

Retrieve a persisted workflow execution owned by the authenticated user. The run must belong to the specified agent, and the user must still have access to that agent. Unknown runs, runs owned by another user, and mismatched agent/run identifiers return 404. Requires the agents.run scope. Executions without a persisted workflow record are not available through this endpoint.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-get-run" method="get" path="/api/agents/{agent_id}/runs/{run_id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsGetRunResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsGetRunResponse res = sdk.agents().getRun()
                .agentId("{agent_id}")
                .runId("{run_id}")
                .call();

        if (res.platformAgentRunResponse().isPresent()) {
            System.out.println(res.platformAgentRunResponse().get());
        }
    }
}
```

### Parameters

| Parameter                          | Type                               | Required                           | Description                        | Example                            |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `agentId`                          | *String*                           | :heavy_check_mark:                 | ID of the agent that owns the run. | {agent_id}                         |
| `runId`                            | *String*                           | :heavy_check_mark:                 | ID of the durable run to retrieve. | {run_id}                           |

### Response

**[PlatformAgentsGetRunResponse](../../models/operations/PlatformAgentsGetRunResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## cancelRun

Request cooperative cancellation of the durable agent run identified by `run_id` in the JSON body. Requires ownership, current agent access, and the agents.run scope. Sending a cancellation signal does not itself change an active run from RUNNING; poll GET run for the final state. Paused runs become CANCELLED without resuming execution. Repeated requests and requests for terminal runs return the current snapshot. Completion may win a race with cancellation. Completed tool side effects cannot be undone, and external work may continue if a tool does not support cancellation. Cancellation targets this run, not separate background-subagent executions. An active run without a cancellation registration returns 409. Cancellation signaling requires Redis. An interrupted active run can instead become FAILED through deadline cleanup; this does not verify that external tool work has stopped.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-cancel-run" method="post" path="/api/agents/{agent_id}/cancellations" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.PlatformAgentRunCancellationRequest;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCancelRunResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsCancelRunResponse res = sdk.agents().cancelRun()
                .agentId("{agent_id}")
                .platformAgentRunCancellationRequest(PlatformAgentRunCancellationRequest.builder()
                    .runId("{run_id}")
                    .build())
                .call();

        if (res.platformAgentRunResponse().isPresent()) {
            System.out.println(res.platformAgentRunResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           | Example                                                                                               |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `agentId`                                                                                             | *String*                                                                                              | :heavy_check_mark:                                                                                    | ID of the agent that owns the run.                                                                    | {agent_id}                                                                                            |
| `platformAgentRunCancellationRequest`                                                                 | [PlatformAgentRunCancellationRequest](../../models/components/PlatformAgentRunCancellationRequest.md) | :heavy_check_mark:                                                                                    | N/A                                                                                                   | {<br/>"run_id": "{run_id}"<br/>}                                                                      |

### Response

**[PlatformAgentsCancelRunResponse](../../models/operations/PlatformAgentsCancelRunResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 409, 413, 429       | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## respondToRun

Submit decisions for every pending tool approval in the paused run's current batch. The run is identified by `run_id` in the JSON body. Decisions apply only to the stored invocations and arguments; argument edits, authentication responses, and session-wide grants are not supported. The caller must own the run, still have agent access, and have the agents.run scope. Acceptance persists the decisions before resuming the same run and chat session. Identical accepted decisions return the current snapshot without another continuation. Conflicting, stale, incomplete, or non-pending decisions return 409. Cancellation registration failure returns 503 without accepting the decisions; retry the same approval batch. This retry guarantee does not cover an indeterminate database commit outcome. Go workflow approval resumes currently support one tool invocation and one approval response. Unsupported multi-tool or multi-decision Go resumes fail without executing tools. The resumed action must resolve to the tool identified by the stored approval request and paused checkpoint. Missing or inconsistent identity fails without executing tools. Execution continues after HTTP disconnects, but is not automatically resumed after a QE crash. Each accepted continuation starts a fresh 30-minute execution timeout and 40-minute cleanup deadline. Identical retries do not extend that deadline. Waiting for approval does not expire a run. The next GET marks an overdue active turn FAILED without replaying execution.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-create-run-responses" method="post" path="/api/agents/{agent_id}/responses" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.*;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateRunResponsesResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsCreateRunResponsesResponse res = sdk.agents().respondToRun()
                .agentId("{agent_id}")
                .platformAgentRunResponsesRequest(PlatformAgentRunResponsesRequest.builder()
                    .runId("{run_id}")
                    .responses(List.of(
                        PlatformAgentRunApprovalDecision.builder()
                            .interactionId("{interaction_id}")
                            .decision(Decision.APPROVE)
                            .build()))
                    .build())
                .call();

        if (res.platformAgentRunResponse().isPresent()) {
            System.out.println(res.platformAgentRunResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                | Example                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `agentId`                                                                                                  | *String*                                                                                                   | :heavy_check_mark:                                                                                         | ID of the agent that owns the run.                                                                         | {agent_id}                                                                                                 |
| `platformAgentRunResponsesRequest`                                                                         | [PlatformAgentRunResponsesRequest](../../models/components/PlatformAgentRunResponsesRequest.md)            | :heavy_check_mark:                                                                                         | N/A                                                                                                        | {<br/>"run_id": "{run_id}",<br/>"responses": [<br/>{<br/>"interaction_id": "{interaction_id}",<br/>"decision": "APPROVE"<br/>}<br/>]<br/>} |

### Response

**[PlatformAgentsCreateRunResponsesResponse](../../models/operations/PlatformAgentsCreateRunResponsesResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 409, 413, 429       | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## listVersions

List saved versions of an agent, newest first. Requires permission to edit the agent.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-list-versions" method="get" path="/api/agents/{agent_id}/versions" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsListVersionsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsListVersionsResponse res = sdk.agents().listVersions()
                .agentId("{agent_id}")
                .pageSize(20L)
                .call();

        if (res.platformAgentVersionsListResponse().isPresent()) {
            System.out.println(res.platformAgentVersionsListResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            | Example                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `agentId`                                                              | *String*                                                               | :heavy_check_mark:                                                     | ID of the agent whose versions to list.                                | {agent_id}                                                             |
| `pageSize`                                                             | *Optional\<Long>*                                                      | :heavy_minus_sign:                                                     | Maximum number of versions to return. Defaults to 20. Maximum is 50.   |                                                                        |
| `cursor`                                                               | *Optional\<String>*                                                    | :heavy_minus_sign:                                                     | Opaque pagination cursor returned as next_cursor by the previous page. |                                                                        |

### Response

**[PlatformAgentsListVersionsResponse](../../models/operations/PlatformAgentsListVersionsResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## createVersion

Save a complete agent as a named version without publishing it. The agent's published definition is unchanged. When the agent already has 50 saved versions, the oldest one is deleted. Requires permission to edit the agent.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-create-version" method="post" path="/api/agents/{agent_id}/versions" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.PlatformAgentCreateRequest;
import com.glean.api_client.glean_api_client.models.components.PlatformAgentVersionCreateRequest;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateVersionResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsCreateVersionResponse res = sdk.agents().createVersion()
                .agentId("{agent_id}")
                .platformAgentVersionCreateRequest(PlatformAgentVersionCreateRequest.builder()
                    .displayName("Stricter HR policy wording")
                    .agent(PlatformAgentCreateRequest.builder()
                        .name("HR Policy Agent")
                        .instructions("Answer only from the 2026 HR policy handbook.")
                        .build())
                    .build())
                .call();

        if (res.platformAgentVersionGetResponse().isPresent()) {
            System.out.println(res.platformAgentVersionGetResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       | Example                                                                                           |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `agentId`                                                                                         | *String*                                                                                          | :heavy_check_mark:                                                                                | ID of the agent to save a version of.                                                             | {agent_id}                                                                                        |
| `platformAgentVersionCreateRequest`                                                               | [PlatformAgentVersionCreateRequest](../../models/components/PlatformAgentVersionCreateRequest.md) | :heavy_check_mark:                                                                                | N/A                                                                                               |                                                                                                   |

### Response

**[PlatformAgentsCreateVersionResponse](../../models/operations/PlatformAgentsCreateVersionResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 413, 429            | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## getVersion

Retrieve a saved version of an agent, including the complete agent it saved.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-get-version" method="get" path="/api/agents/{agent_id}/versions/{version_id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsGetVersionResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsGetVersionResponse res = sdk.agents().getVersion()
                .agentId("{agent_id}")
                .versionId("{version_id}")
                .call();

        if (res.platformAgentVersionGetResponse().isPresent()) {
            System.out.println(res.platformAgentVersionGetResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     | Example                                                                         |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `agentId`                                                                       | *String*                                                                        | :heavy_check_mark:                                                              | ID of the agent.                                                                | {agent_id}                                                                      |
| `versionId`                                                                     | *String*                                                                        | :heavy_check_mark:                                                              | Opaque ID of the agent version to retrieve, as returned by List agent versions. | {version_id}                                                                    |

### Response

**[PlatformAgentsGetVersionResponse](../../models/operations/PlatformAgentsGetVersionResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## deleteVersion

Delete a saved version of an agent. The agent itself is unchanged. Requires permission to edit the agent.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-delete-version" method="delete" path="/api/agents/{agent_id}/versions/{version_id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsDeleteVersionResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsDeleteVersionResponse res = sdk.agents().deleteVersion()
                .agentId("{agent_id}")
                .versionId("{version_id}")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   | Example                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `agentId`                                                                     | *String*                                                                      | :heavy_check_mark:                                                            | ID of the agent.                                                              | {agent_id}                                                                    |
| `versionId`                                                                   | *String*                                                                      | :heavy_check_mark:                                                            | Opaque ID of the agent version to delete, as returned by List agent versions. | {version_id}                                                                  |

### Response

**[PlatformAgentsDeleteVersionResponse](../../models/operations/PlatformAgentsDeleteVersionResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## createRunStream

SDK-only logical operation. HTTP clients must call the base path; the URL fragment is not sent. Execute an agent run as server-sent events. HTTP clients request this mode by setting `stream` to true in the JSON body. Streaming is not supported in DURABLE mode.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-agents-create-run-stream" method="post" path="/api/agents/{agent_id}/runs#stream" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.*;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.errors.PlatformUnauthorizedAgentToolsProblemException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateRunStreamRequestBody;
import com.glean.api_client.glean_api_client.models.operations.PlatformAgentsCreateRunStreamResponse;
import com.glean.api_client.glean_api_client.utils.EventStream;
import java.lang.Exception;
import java.util.List;
import java.util.stream.Stream;

public class Application {

    public static void main(String[] args) throws PlatformUnauthorizedAgentToolsProblemException, PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAgentsCreateRunStreamResponse res = sdk.agents().createRunStream()
                .agentId("{agent_id}")
                .requestBody(PlatformAgentsCreateRunStreamRequestBody.builder()
                    .messages(List.of(
                        PlatformMessageInput.builder()
                            .role(PlatformMessageRole.USER)
                            .content(List.of(
                                PlatformMessageTextBlockInput.builder()
                                    .text("What is our parental leave policy?")
                                    .type(PlatformContentType.TEXT)
                                    .build()))
                            .build()))
                    .build())
                .call();

        // handle event stream, must be closed after use!
        try (EventStream<PlatformAgentRunStreamEvent> events = res.events()) {
            // Option 1: Use for-each loop
            for (PlatformAgentRunStreamEvent event : events) {
                System.out.println(event);
            }

            // Option 2: Use Stream API
            try (Stream<PlatformAgentRunStreamEvent> stream = events.stream()) {
                 stream.forEach(System.out::println);
            }
        }
    }
}
```

### Parameters

| Parameter                                                                                                               | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             | Example                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `agentId`                                                                                                               | *String*                                                                                                                | :heavy_check_mark:                                                                                                      | ID of the agent to run.                                                                                                 | {agent_id}                                                                                                              |
| `requestBody`                                                                                                           | [PlatformAgentsCreateRunStreamRequestBody](../../models/operations/PlatformAgentsCreateRunStreamRequestBody.md)         | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | {<br/>"messages": [<br/>{<br/>"role": "USER",<br/>"content": [<br/>{<br/>"text": "What is our parental leave policy?",<br/>"type": "text"<br/>}<br/>]<br/>}<br/>]<br/>} |

### Response

**[PlatformAgentsCreateRunStreamResponse](../../models/operations/PlatformAgentsCreateRunStreamResponse.md)**

### Errors

| Error Type                                                   | Status Code                                                  | Content Type                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| models/errors/PlatformUnauthorizedAgentToolsProblemException | 422                                                          | application/problem+json                                     |
| models/errors/PlatformProblemDetailException                 | 400, 401, 403, 404, 408, 409, 413, 429                       | application/problem+json                                     |
| models/errors/PlatformProblemDetailException                 | 500, 503                                                     | application/problem+json                                     |
| models/errors/APIException                                   | 4XX, 5XX                                                     | \*/\*                                                        |