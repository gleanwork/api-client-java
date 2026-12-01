# Models

## Overview

### Available Operations

* [list](#list) - List models

## list

Lists the models that the deployment configures for the caller. `endpoints` reports which Platform endpoints accept each model. For a caller that passes the access check, a model without `endpoints.chat` is rejected at `/model`. Other request checks still apply.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-models-list" method="get" path="/api/models" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformModelsListResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformModelsListResponse res = sdk.models().list()
                .pageSize(20L)
                .call();

        if (res.platformModelsListResponse().isPresent()) {
            System.out.println(res.platformModelsListResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `pageSize`                                                                 | *Optional\<Long>*                                                          | :heavy_minus_sign:                                                         | Maximum number of models to return. Defaults to 20. Maximum is 100.        |
| `cursor`                                                                   | *Optional\<String>*                                                        | :heavy_minus_sign:                                                         | Opaque pagination cursor from a previous response. Cursors do not expire.<br/> |

### Response

**[PlatformModelsListResponse](../../models/operations/PlatformModelsListResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |