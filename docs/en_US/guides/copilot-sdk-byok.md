---
lang: en_US
title: "Copilot SDK BYOK"
description: Use the Copilot SDK with API keys from OpenAI, Azure, Anthropic, Ollama, Foundry Local, or another OpenAI-compatible provider.
permalink: /copilot-sdk-byok
---

BYOK (bring your own key) lets an application use a model provider directly instead of GitHub Copilot authentication. It is useful when your deployment manages its own provider credentials or requires direct provider billing.

## Supported providers

| Provider | `type` | Notes |
| --- | --- | --- |
| OpenAI | `openai` | OpenAI API and OpenAI-compatible endpoints |
| Microsoft Foundry / Azure OpenAI | `openai` or `azure` | Use `openai` for `/openai/v1/`; use `azure` for native Azure endpoints |
| Anthropic | `anthropic` | Claude models |
| Ollama | `openai` | Local models through an OpenAI-compatible API |
| Microsoft Foundry Local | `openai` | Local models through an OpenAI-compatible API |
| Other OpenAI-compatible providers | `openai` | Providers such as vLLM or LiteLLM |

## Microsoft Foundry quick start

Microsoft Foundry is a common BYOK target. Set `FOUNDRY_API_KEY` in your environment, then configure the provider with your resource endpoint and deployment name. Do not hardcode the key in source code.

The Python and Java samples use an approve-all permission handler for brevity. It automatically approves permission requests; use it only in a trusted environment. In production, use a handler that enforces your application's permission policy.

### Python

```python
import asyncio
import os
from copilot import CopilotClient
from copilot.session import PermissionHandler

FOUNDRY_MODEL_URL = "https://<resource-name>.openai.azure.com/openai/v1/"

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session(
        on_permission_request=PermissionHandler.approve_all,
        model="gpt-5.2-codex",
        provider={
            "type": "openai",
            "base_url": FOUNDRY_MODEL_URL,
            "wire_api": "responses",
            "api_key": os.environ["FOUNDRY_API_KEY"],
        },
    )

    done = asyncio.Event()

    def on_event(event):
        if event.type.value == "assistant.message":
            print(event.data.content)
        elif event.type.value == "session.idle":
            done.set()

    session.on(on_event)
    await session.send("What is 2+2?")
    await done.wait()

    await session.disconnect()
    await client.stop()

asyncio.run(main())
```

### TypeScript

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-5.2-codex",
    provider: {
        type: "openai",
        baseUrl: "https://<resource-name>.openai.azure.com/openai/v1/",
        wireApi: "responses",
        apiKey: process.env.FOUNDRY_API_KEY,
    },
});

session.on("assistant.message", (event) => {
    console.log(event.data.content);
});

await session.sendAndWait({ prompt: "What is 2+2?" });
await client.stop();
```

### Go

```go
package main

import (
    "context"
    "fmt"
    "os"

    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    ctx := context.Background()
    client := copilot.NewClient(nil)
    if err := client.Start(ctx); err != nil {
        panic(err)
    }
    defer client.Stop()

    session, err := client.CreateSession(ctx, &copilot.SessionConfig{
        Model: "gpt-5.2-codex",
        Provider: &copilot.ProviderConfig{
            Type:    "openai",
            BaseURL: "https://<resource-name>.openai.azure.com/openai/v1/",
            WireAPI: "responses",
            APIKey:  os.Getenv("FOUNDRY_API_KEY"),
        },
    })
    if err != nil {
        panic(err)
    }

    response, err := session.SendAndWait(ctx, copilot.MessageOptions{
        Prompt: "What is 2+2?",
    })
    if err != nil {
        panic(err)
    }

    if data, ok := response.Data.(*copilot.AssistantMessageData); ok {
        fmt.Println(data.Content)
    }
}
```

### .NET

```csharp
using GitHub.Copilot;

await using var client = new CopilotClient();
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5.2-codex",
    Provider = new ProviderConfig
    {
        Type = "openai",
        BaseUrl = "https://<resource-name>.openai.azure.com/openai/v1/",
        WireApi = "responses",
        ApiKey = Environment.GetEnvironmentVariable("FOUNDRY_API_KEY"),
    },
});

var response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "What is 2+2?",
});
Console.WriteLine(response?.Data.Content);
```

### Java

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.rpc.*;

var client = new CopilotClient();
client.start().get();

var session = client.createSession(new SessionConfig()
    .setModel("gpt-5.2-codex")
    .setOnPermissionRequest(PermissionHandler.APPROVE_ALL)
    .setProvider(new ProviderConfig()
        .setType("openai")
        .setBaseUrl("https://<resource-name>.openai.azure.com/openai/v1/")
        .setWireApi("responses")
        .setApiKey(System.getenv("FOUNDRY_API_KEY")))
).get();

var response = session.sendAndWait(new MessageOptions()
    .setPrompt("What is 2+2?")).get();
System.out.println(response.getData().content());

client.stop().get();
```

## Provider configuration reference

### Provider fields

| Field | Description |
| --- | --- |
| `type` | `openai`, `azure`, or `anthropic` |
| `baseUrl` / `base_url` | Required API endpoint URL |
| `apiKey` / `api_key` | API key; optional for local providers such as Ollama |
| `apiKeyCommand` / `api_key_command` | Command run before each provider request to obtain a fresh key |
| `bearerToken` / `bearer_token` | Static bearer token; takes precedence over `apiKey` |
| `bearerTokenProvider` / `bearer_token_provider` | Callback that obtains a bearer token on demand |
| `wireApi` / `wire_api` | `completions` or `responses` |
| `azure.apiVersion` / `azure.api_version` | Azure API version |

Keep provider keys in environment variables or a secret manager. Do not commit keys or log them.

If `apiKeyCommand` fails, the turn fails before a model request is sent. A `bearerTokenProvider` takes precedence over `apiKey`, `apiKeyCommand`, and `bearerToken`; when configured, the command is not run.

### Wire API format

`wireApi` determines which OpenAI API format to use:

- **`completions`** (default): Chat Completions API, for broad model compatibility.
- **`responses`**: Responses API, which supports multi-turn state management, tool namespacing, and reasoning features where supported by the model.

Anthropic models use the Anthropic Messages API regardless of this setting.

### Provider-specific notes

- **OpenAI (`type: "openai"`):** Works with OpenAI and compatible endpoints. Include the full path in `baseUrl`, such as `https://api.openai.com/v1`.
- **Native Azure OpenAI (`type: "azure"`):** Use for native Azure endpoints. The `baseUrl` can be a resource host or a supported project URL. Set `azure.apiVersion` when required; if omitted, the runtime uses the versionless GA `v1` route. Some project URLs require an updated Copilot CLI runtime.
- **Microsoft Foundry (`type: "openai"`):** For OpenAI-compatible `/openai/v1/` endpoints, use `type: "openai"`.
- **Anthropic (`type: "anthropic"`):** Uses the Anthropic Messages API.

## Example provider configurations

### OpenAI direct

```typescript
provider: {
    type: "openai",
    baseUrl: "https://api.openai.com/v1",
    apiKey: process.env.OPENAI_API_KEY,
}
```

### Native Azure OpenAI

```typescript
provider: {
    type: "azure",
    baseUrl: "https://my-resource.openai.azure.com",
    apiKey: process.env.AZURE_OPENAI_KEY,
    azure: {
        apiVersion: "2024-10-21",
    },
}
```

### Ollama

Start Ollama, then point the SDK at its local OpenAI-compatible endpoint:

```typescript
provider: {
    type: "openai",
    baseUrl: "http://localhost:11434/v1",
}
```

Verify that Ollama is running with:

```bash
curl http://localhost:11434/v1/models
ollama serve
```

### Microsoft Foundry Local

Foundry Local uses a dynamic port. Install it, start a model, and check the active port:

```bash
winget install Microsoft.FoundryLocal
foundry model list
foundry model run phi-4-mini
foundry service status
```

Use the port reported by `foundry service status` in the provider URL:

```typescript
provider: {
    type: "openai",
    baseUrl: "http://localhost:<PORT>/v1",
}
```

### Anthropic

```typescript
provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY,
}
```

### Bearer token authentication

Use `bearerToken` when your application already has a token:

```typescript
provider: {
    type: "openai",
    baseUrl: "https://<resource-name>.openai.azure.com/openai/v1/",
    bearerToken: process.env.MY_BEARER_TOKEN,
}
```

`bearerToken` is a static value and is not refreshed automatically. Use `bearerTokenProvider` when a token must be acquired on demand:

```typescript
provider: {
    type: "openai",
    baseUrl: "https://my-custom-endpoint.example.com/v1",
    bearerTokenProvider: async () => await acquireBearerToken(),
}
```

The provider callback or the identity library it uses is responsible for token caching and refresh.

## Custom model listing

When the provider's models are not known to the CLI, supply an `onListModels` handler to let the client report the models available from your provider:

```typescript
import { CopilotClient } from "@github/copilot-sdk";
import type { ModelInfo } from "@github/copilot-sdk";

const client = new CopilotClient({
    onListModels: () => [
        {
            id: "my-custom-model",
            name: "My Custom Model",
            capabilities: {
                supports: { vision: false, reasoningEffort: false },
                limits: { max_context_window_tokens: 128000 },
            },
        },
    ],
});
```

The handler replaces the CLI's model-list response; the CLI does not provide a fallback list.

## Limitations

- Only models supported by the configured provider are available.
- Requests are subject to the provider's rate limits and billing.
- BYOK usage is tracked by the provider and does not count against Copilot premium-request quotas.
- Local provider model availability depends on the hardware and model server.

## Troubleshooting

- **Model not specified:** BYOK sessions require an explicit `model`.
- **Wrong Azure type:** use `type: "azure"` for native Azure endpoints and `type: "openai"` for OpenAI-compatible `/openai/v1/` endpoints.
- **Authentication failed:** verify the key or token is valid and not expired, and confirm that `baseUrl` matches the provider's expected format.
- **Connection refused:** ensure Ollama or Foundry Local is running and update the port in `baseUrl`.

## Next steps

- [Configure GitHub OAuth authentication](/en/copilot/how-tos/copilot-sdk/setup/github-oauth)
- [Set up backend services](/en/copilot/how-tos/copilot-sdk/setup/backend-services)
- [Configure Azure Managed Identity](/en/copilot/how-tos/copilot-sdk/setup/azure-managed-identity)
