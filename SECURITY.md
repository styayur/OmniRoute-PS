# Security

Keep the listener on `127.0.0.1`: client authentication is not implemented. CORS is disabled by default and is not an authentication mechanism. Do not expose this router to untrusted users or networks. Requests and configured credentials are sent to your selected upstreams.

Use environment-variable references (`apiKeyEnv`), not literal secrets in JSON. Logging has redaction and body-exclusion paths, but review diagnostics before sharing them. Never include keys, prompts or private provider URLs in public reports.

The optional installer in the v0.2.0 archive has defects in the non-Windows launcher and failure recovery. For the installer, use a reviewed checkout of the current source, which includes both fixes and regression tests. See [installation details](docs/installation.md#optional-installer-current-limitations).

Report suspected vulnerabilities using [GitHub private reporting](https://github.com/styayur/OmniRoute-PS/security/advisories/new) when available. Do not post exploit details or credentials to a public issue. There is no guaranteed response time or security certification.
