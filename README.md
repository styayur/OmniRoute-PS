# OmniRoute-PS

**Beta** · Route OpenAI-compatible and Anthropic requests through a local PowerShell 7 endpoint. Choose providers by alias, wildcard or name and fall back on eligible upstream errors.

[![CI](https://github.com/styayur/OmniRoute-PS/actions/workflows/ci.yml/badge.svg)](https://github.com/styayur/OmniRoute-PS/actions/workflows/ci.yml)
[简体中文](README.zh-CN.md) · [Releases](https://github.com/styayur/OmniRoute-PS/releases) · [Configuration](docs/configuration.md) · [Protocol scope](docs/protocols.md)

No database, provider SDK or third-party PowerShell module is required.

## Quick start

Run the scripts directly from a checkout or release archive. The optional installer in v0.2.0 has launcher and recovery defects. The [fixes](docs/installation.md#optional-installer-current-limitations) are in the current source.

Install PowerShell **7.4+**, then clone and inspect the scripts:

```powershell
git clone https://github.com/styayur/OmniRoute-PS.git
cd OmniRoute-PS
pwsh ./omniroute.ps1 check -ConfigPath ./omniroute.example.json
```

Actual configuration-check excerpt (2026-10-16; path and missing-key warnings omitted):

```text
valid     : True
errors    : {}
providers : 6
routes    : 6
aliases   : 3
```

This is an offline configuration check, not an authenticated inference test. Example model IDs must be checked against your provider. For a first run with OpenAI, copy the example once and edit it before starting the router. Disable unused providers and route `gpt-*` only to `openai`. For other providers, adapt the route, key variable and model ID together.

```powershell
Copy-Item ./omniroute.example.json ./omniroute.json
```

Edit `omniroute.json` before continuing. Use `apiKeyEnv` references and keep keys out of the file.

```powershell
$env:OPENAI_API_KEY = Read-Host 'OpenAI API key' -MaskInput
pwsh ./omniroute.ps1 check -ConfigPath ./omniroute.json
pwsh ./omniroute.ps1 serve -ConfigPath ./omniroute.json
```

**Keep the default loopback binding. There is no client authentication.** Check that `OMNIROUTE_HOST` does not override the loopback address. Starting the router opens a local HTTP listener and client requests may consume upstream quota. Stop with Ctrl+C. Back up configuration before edits; hot reload is not a disk backup.

## Everyday use

From another terminal in the repository directory, run the following commands. A key set in the first terminal is local to that session and its child processes. The second terminal may report a missing key during offline checks.

```powershell
pwsh ./omniroute.ps1 status -ConfigPath ./omniroute.json -Json
pwsh ./omniroute.ps1 models -ConfigPath ./omniroute.json -Json
pwsh ./omniroute.ps1 providers -ConfigPath ./omniroute.json -Json
pwsh ./omniroute.ps1 test -ConfigPath ./omniroute.json
pwsh ./omniroute.ps1 help
```

`models` lists configured IDs, not a live provider catalog. `status`/`providers` query the local router. `test` is offline unless you explicitly add `-Live` to probe upstreams. Use `http://127.0.0.1:20128/v1` for supported OpenAI requests; see [protocol examples](docs/protocols.md) before connecting a client.

## Requirements and limits

- PowerShell 7.4+; Windows is the primary target and core tests also run on Ubuntu. Windows PowerShell 5.1 is unsupported.
- OpenAI Chat, limited Responses and Anthropic Messages paths are tested with local mocks. This does not certify every desktop client or live provider.
- Streaming cannot fail over after response headers are sent. Health, metrics and circuit state are process-local and reset on restart.
- Listen address/port changes require restart. No client authentication or multi-user isolation is provided.

## Documentation

| Need | Guide |
| --- | --- |
| Download, verify, recover or remove | [Installation and recovery](docs/installation.md) |
| Configure routes, providers, health and reload | [Configuration](docs/configuration.md) · [JSON schema](schemas/omniroute.schema.json) |
| Send requests and understand compatibility | [Protocol scope and examples](docs/protocols.md) |
| Understand internals and measured benchmarks | [Architecture and source evidence](docs/architecture/README.md) |
| Review version changes | [Changelog](CHANGELOG.md) |

## License and contributing

[Apache-2.0](LICENSE) · [Contributing and tests](CONTRIBUTING.md) · [Security](SECURITY.md) · [Issues](https://github.com/styayur/OmniRoute-PS/issues)

Independent implementation inspired by [OmniRoute](https://github.com/diegosouzapw/OmniRoute). See [NOTICE](NOTICE) and [third-party attribution](THIRD_PARTY_NOTICES.md).
