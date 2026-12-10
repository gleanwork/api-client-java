# Client.Agents.Guardrails.Violations

## Overview

### Available Operations

* [create](#create) - Creates guardrails violations export
* [list](#list) - Lists guardrails violations exports
* [retrieve](#retrieve) - Gets guardrails violations export
* [download](#download) - Downloads guardrails violations export

## create

Creates a new guardrails violations export job. Returns immediately with status PENDING; poll GET /agents/guardrails/violations/exports/{id} until the job reaches a terminal state, then download the file.


### Example Usage

<!-- UsageSnippet language="java" operationID="createguardrailsviolationsexport" method="post" path="/rest/api/v1/agents/guardrails/violations/exports" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.ExportGuardrailsViolationsRequest;
import com.glean.api_client.glean_api_client.models.operations.CreateguardrailsviolationsexportResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        ExportGuardrailsViolationsRequest req = ExportGuardrailsViolationsRequest.builder()
                .fileName("example.file")
                .build();

        CreateguardrailsviolationsexportResponse res = sdk.client().agents().guardrails().violations().create()
                .request(req)
                .call();

        if (res.guardrailsViolationsExport().isPresent()) {
            System.out.println(res.guardrailsViolationsExport().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ExportGuardrailsViolationsRequest](../../models/shared/ExportGuardrailsViolationsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[CreateguardrailsviolationsexportResponse](../../models/operations/CreateguardrailsviolationsexportResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## list

Lists all guardrails violations exports ordered by start time descending.

### Example Usage

<!-- UsageSnippet language="java" operationID="listguardrailsviolationsexports" method="get" path="/rest/api/v1/agents/guardrails/violations/exports" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.operations.ListguardrailsviolationsexportsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        ListguardrailsviolationsexportsResponse res = sdk.client().agents().guardrails().violations().list()
                .call();

        if (res.listGuardrailsViolationsExportsResponse().isPresent()) {
            System.out.println(res.listGuardrailsViolationsExportsResponse().get());
        }
    }
}
```

### Response

**[ListguardrailsviolationsexportsResponse](../../models/operations/ListguardrailsviolationsexportsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## retrieve

Gets export metadata and polls the job status.

### Example Usage

<!-- UsageSnippet language="java" operationID="getguardrailsviolationsexport" method="get" path="/rest/api/v1/agents/guardrails/violations/exports/{id}" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.operations.GetguardrailsviolationsexportResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        GetguardrailsviolationsexportResponse res = sdk.client().agents().guardrails().violations().retrieve()
                .id("<id>")
                .call();

        if (res.guardrailsViolationsExport().isPresent()) {
            System.out.println(res.guardrailsViolationsExport().get());
        }
    }
}
```

### Parameters

| Parameter                      | Type                           | Required                       | Description                    |
| ------------------------------ | ------------------------------ | ------------------------------ | ------------------------------ |
| `id`                           | *String*                       | :heavy_check_mark:             | The ID of the export to fetch. |

### Response

**[GetguardrailsviolationsexportResponse](../../models/operations/GetguardrailsviolationsexportResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |

## download

Downloads the completed export file as an NDJSON stream (one violation per line).

### Example Usage

<!-- UsageSnippet language="java" operationID="downloadguardrailsviolationsexport" method="get" path="/rest/api/v1/agents/guardrails/violations/exports/{id}/download" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.operations.DownloadguardrailsviolationsexportResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        DownloadguardrailsviolationsexportResponse res = sdk.client().agents().guardrails().violations().download()
                .id("<id>")
                .call();

        if (res.res().isPresent()) {
            System.out.println(res.res().get());
        }
    }
}
```

### Parameters

| Parameter                         | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `id`                              | *String*                          | :heavy_check_mark:                | The ID of the export to download. |

### Response

**[DownloadguardrailsviolationsexportResponse](../../models/operations/DownloadguardrailsviolationsexportResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| models/errors/APIException | 4XX, 5XX                   | \*/\*                      |