# Admin.Usage

## Overview

### Available Operations

* [getPools](#getpools) - Get pooled budget settings and capacity
* [updatePools](#updatepools) - Update pooled budget modes, dedicated rankings, and default alerts

## getPools

Retrieve pooled-budget configuration, 100-pool cap usage, configured IdP group modes and dedicated priority rankings, pooled departments, and workspace-wide POOLED_BUDGET_DEFAULT alert thresholds. Requires admin.usage.limits:read and permission to read workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-admin-usage-pools-get" method="get" path="/api/admin/usage/pools" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAdminUsagePoolsGetResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAdminUsagePoolsGetResponse res = sdk.admin().usage().getPools()
                .call();

        if (res.platformUsagePoolsResponse().isPresent()) {
            System.out.println(res.platformUsagePoolsResponse().get());
        }
    }
}
```

### Response

**[PlatformAdminUsagePoolsGetResponse](../../models/operations/PlatformAdminUsagePoolsGetResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |

## updatePools

Update pooled IdP group modes (VISIBILITY_ONLY, STANDARD, or DEDICATED), dedicated pool priority ordering, and workspace-wide POOLED_BUDGET_DEFAULT notification thresholds. When both idp_group_updates and dedicated_rankings are supplied, mode updates are applied before priority ranking updates. Adding STANDARD or DEDICATED IdP groups beyond the 100-pool cap returns 409 Conflict. Requires admin.usage.limits:write and permission to edit workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-admin-usage-pools-update" method="patch" path="/api/admin/usage/pools" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.components.*;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAdminUsagePoolsUpdateResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformUpdateUsagePoolsRequestUnion req = PlatformUpdateUsagePoolsRequestUnion.of(PlatformUpdateUsagePoolsRequest1.builder()
                .idpGroupUpdates(List.of(
                    PlatformUsageIdpGroupPoolUpdate.builder()
                        .idpGroupId("g1.T0tUQTplbmdpbmVlcmluZw")
                        .mode(PlatformUsagePoolMode.DEDICATED)
                        .build()))
                .dedicatedRankings(List.of(
                    "g1.T0tUQTplbmdpbmVlcmluZw"))
                .pooledBudgetDefaultActions(List.of(
                    PlatformUsagePoolNotifyAction.builder()
                        .type(PlatformUsagePoolNotifyActionType.NOTIFY)
                        .atPercent(80f)
                        .build()))
                .build());

        PlatformAdminUsagePoolsUpdateResponse res = sdk.admin().usage().updatePools()
                .request(req)
                .call();

        if (res.platformUsagePoolsResponse().isPresent()) {
            System.out.println(res.platformUsagePoolsResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [PlatformUpdateUsagePoolsRequestUnion](../../models/shared/PlatformUpdateUsagePoolsRequestUnion.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[PlatformAdminUsagePoolsUpdateResponse](../../models/operations/PlatformAdminUsagePoolsUpdateResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 409, 413, 429       | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |