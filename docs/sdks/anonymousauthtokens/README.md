# Anonymousauthtokens

## Overview

### Available Operations

* [create](#create) - Create an anonymous auth token

## create

Creates a short-lived auth token for anonymous external search, for example with the [Web SDK](https://developers.glean.com/web). Call this from your backend with an API token that has anonymous permissions and the anonymous_auth_tokens:write scope, then pass the returned token to the browser. The returned token acts as no user and expires at expires_at. Any other caller gets 403, and so does a deployment where anonymous external search is off.


### Example Usage

<!-- UsageSnippet language="java" operationID="platform-anonymous-auth-tokens-create" method="post" path="/api/anonymous-auth-tokens" -->
```java
package hello.world;

import com.glean.api_client.glean_api_client.Glean;
import com.glean.api_client.glean_api_client.models.errors.PlatformProblemDetailException;
import com.glean.api_client.glean_api_client.models.operations.PlatformAnonymousAuthTokensCreateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws PlatformProblemDetailException, Exception {

        Glean sdk = Glean.builder()
                .apiToken(System.getenv().getOrDefault("GLEAN_API_TOKEN", ""))
            .build();

        PlatformAnonymousAuthTokensCreateResponse res = sdk.anonymousauthtokens().create()
                .call();

        if (res.platformCreateAnonymousAuthTokenResponse().isPresent()) {
            System.out.println(res.platformCreateAnonymousAuthTokenResponse().get());
        }
    }
}
```

### Response

**[PlatformAnonymousAuthTokensCreateResponse](../../models/operations/PlatformAnonymousAuthTokensCreateResponse.md)**

### Errors

| Error Type                                   | Status Code                                  | Content Type                                 |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| models/errors/PlatformProblemDetailException | 400, 401, 403, 404, 408, 429                 | application/problem+json                     |
| models/errors/PlatformProblemDetailException | 500, 503                                     | application/problem+json                     |
| models/errors/APIException                   | 4XX, 5XX                                     | \*/\*                                        |