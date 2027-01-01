# Protocol scope

[Back to README](../README.md). Examples run from the repository root after configuring a provider and starting the router. Requests can consume paid upstream quota.

| Inbound API | Implemented scope | Evidence |
| --- | --- | --- |
| `/v1/chat/completions` | Core messages, function tools, streaming | Protocol and local HTTP mock tests |
| `/v1/responses` | Core input/instructions, function tools, streaming; limited fields | Protocol and local HTTP mock tests |
| `/v1/messages` | Core Anthropic messages, tools and SSE | Protocol and local HTTP mock tests |

These tests validate protocol paths, not end-to-end compatibility with every version of Codex, Claude Code, Cline, Continue or OpenCode. Configure clients only if their current version accepts the corresponding base URL and supported fields. The OpenAI examples use `gpt-5-mini` and the Messages example uses `claude-sonnet-4-5` from [the sample configuration](../omniroute.example.json). Replace them with IDs your configured providers support. For the OpenAI quick start, keep only `openai` in the `gpt-*` route. The Messages example assumes you have also configured Anthropic and its key. The `anthropic:` prefix pins that request to the configured `anthropic` provider.

The OpenAI-compatible base URL is `http://127.0.0.1:20128/v1`; the Anthropic base URL is `http://127.0.0.1:20128`. If a client requires a key, use a local placeholder, never an upstream secret. The router does not authenticate clients.

Advanced Responses features, hosted tools and provider-specific schemas are not generally supported. Unsupported fields/features produce errors; a mid-stream failure cannot transparently fail over. See [Protocol.ps1](../src/Protocol.ps1) and [protocol tests](../tests/Protocol.Tests.ps1) for the maintained implementation.

## OpenAI-compatible usage
### Chat Completions

```powershell
$body = @{
  model = 'gpt-5-mini'
  messages = @(
    @{ role = 'user'; content = 'Explain the difference between Open and HalfOpen.' }
  )
} | ConvertTo-Json -Depth 10

Invoke-RestMethod `
  -Uri 'http://127.0.0.1:20128/v1/chat/completions' `
  -Method Post `
  -ContentType 'application/json' `
  -Body $body
```

On Windows with `curl.exe`, request a stream as follows.

```powershell
curl.exe -N http://127.0.0.1:20128/v1/chat/completions `
  -H "Content-Type: application/json" `
  -d '{"model":"gpt-5-mini","stream":true,"messages":[{"role":"user","content":"Count to three."}]}'
```

### Responses API compatibility

The `/v1/responses` implementation is intentionally limited. It accepts `model`,
`input`, `instructions`, `stream`, `temperature`, `top_p`, `max_output_tokens`, `stop`,
`metadata`, `user`, `seed`, `tools`, and `tool_choice`. An unknown top-level field returns HTTP 400 with code `unsupported_feature`.
Passing input validation does not guarantee forwarding. The canonical request
omits `user` and `seed`, and the adapters do not forward `metadata`.

```powershell
Invoke-RestMethod `
  -Uri 'http://127.0.0.1:20128/v1/responses' `
  -Method Post `
  -ContentType 'application/json' `
  -Body '{"model":"gpt-5-mini","input":"Say hello in one sentence."}'
```

### Anthropic Messages / Claude Code

Send a request to the Anthropic Messages endpoint.

```powershell
Invoke-RestMethod `
  -Uri 'http://127.0.0.1:20128/v1/messages' `
  -Method Post `
  -ContentType 'application/json' `
  -Body '{"model":"anthropic:claude-sonnet-4-5","max_tokens":256,"messages":[{"role":"user","content":[{"type":"text","text":"Hello"}]}]}'
```

Streaming uses Anthropic event names:

```text
event: message_start
event: content_block_delta
event: message_delta
event: message_stop
```

For Claude Code, point its Anthropic base URL at `http://127.0.0.1:20128` if the
client version allows a custom Messages API base URL. OmniRoute-PS translates the
Messages request into the internal request format and then to the selected upstream provider.

## SSE implementation
When a client requests server-sent events (SSE) with `stream: true`, the router follows these steps.

1. OmniRoute-PS opens the upstream response with `HttpCompletionOption.ResponseHeadersRead`.
2. It reads incrementally with `StreamReader`.
3. It parses `event:` and `data:` fields into complete events.
4. It converts provider events into Canonical streaming events.
5. It renders OpenAI `data:` chunks, Responses events, or Anthropic SSE events.
6. It flushes every event immediately.
7. It cancels/disposes upstream work if the client stops reading.

Once the router starts streaming to the client, it cannot switch providers.
A later error may end the stream before the client receives a complete response.
