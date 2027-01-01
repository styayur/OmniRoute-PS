# OmniRoute-PS

**Beta** · 用 PowerShell 7 在本机转发 OpenAI 兼容请求和 Anthropic 请求。可按别名、通配符或提供商名称路由。遇到支持故障转移的上游错误时，路由器会尝试其他可用的提供商。

[English](README.md) · [发布记录](https://github.com/styayur/OmniRoute-PS/releases) · [配置说明](docs/configuration.md) · [协议范围](docs/protocols.md)

无需数据库、提供商 SDK 或第三方 PowerShell 模块。

## 快速开始

建议直接运行仓库或发行压缩包里的脚本。v0.2.0 可选安装器的启动和恢复功能存在缺陷，修复已纳入当前源码。详见[安装限制](docs/installation.md#optional-installer-current-limitations)。

安装 **PowerShell 7.4+**，克隆并检查脚本：

```powershell
git clone https://github.com/styayur/OmniRoute-PS.git
cd OmniRoute-PS
pwsh ./omniroute.ps1 check -ConfigPath ./omniroute.example.json
```

示例配置的离线检查应显示 `valid : True`。此步骤不验证密钥，也不发起推理请求。请向提供商核对模型 ID。下面以 OpenAI 为例。仅在首次配置时复制示例文件，启动前禁用不用的提供商，并把 `gpt-*` 路由的目标设为 `["openai"]`。使用其他提供商时，请一并调整路由、密钥环境变量和模型 ID。

```powershell
Copy-Item ./omniroute.example.json ./omniroute.json
```

先编辑 `omniroute.json`，用 `apiKeyEnv` 指定密钥所在的环境变量，保存后再继续。

```powershell
$env:OPENAI_API_KEY = Read-Host 'OpenAI API key' -MaskInput
pwsh ./omniroute.ps1 check -ConfigPath ./omniroute.json
pwsh ./omniroute.ps1 serve -ConfigPath ./omniroute.json
```

**服务不验证客户端身份，请保留默认的本机回环地址。** 检查 `OMNIROUTE_HOST` 是否覆盖了该地址。请求可能消耗提供商额度。按 Ctrl+C 停止服务。热重载无法恢复磁盘上的文件，请在修改前备份配置。

## 日常使用

另开一个终端，进入仓库目录后运行以下命令。上一步设置的密钥仅在原终端及其子进程中生效，所以新终端的离线检查可能提示缺少密钥。

```powershell
pwsh ./omniroute.ps1 status -ConfigPath ./omniroute.json -Json
pwsh ./omniroute.ps1 models -ConfigPath ./omniroute.json -Json
pwsh ./omniroute.ps1 providers -ConfigPath ./omniroute.json -Json
pwsh ./omniroute.ps1 test -ConfigPath ./omniroute.json
pwsh ./omniroute.ps1 help
```

`models` 列出配置的模型，不是提供商的实时目录。`status` / `providers` 查询本地路由服务。`test` 默认离线，只有显式加入 `-Live` 才探测上游。支持的 OpenAI 请求使用 `http://127.0.0.1:20128/v1`；连接客户端前阅读[协议示例](docs/protocols.md)。

## 平台、测试与限制

- Windows 是主要平台，核心测试也在 Ubuntu 运行；不支持 Windows PowerShell 5.1。
- OpenAI Chat、有限的 Responses 和 Anthropic Messages 使用本地模拟上游测试；不能据此保证所有桌面客户端或真实提供商兼容。
- 流式响应发送头部后不能故障转移。健康状态、指标和熔断状态保存在当前进程，重启后重置。
- 修改监听地址或端口需要重启；没有客户端认证或多用户隔离。

## 文档与贡献

[安装、恢复与移除](docs/installation.md) · [配置](docs/configuration.md) · [JSON Schema](schemas/omniroute.schema.json) · [架构和测量依据](docs/architecture/README.md) · [变更记录](CHANGELOG.md)

[贡献及测试](CONTRIBUTING.md)包含 Pester、PSScriptAnalyzer 和架构验证命令。现有 CI 保留 Windows、Ubuntu 及架构检查。通过 [Issues](https://github.com/styayur/OmniRoute-PS/issues) 提交可复现问题；漏洞按 [SECURITY.md](SECURITY.md) 处理。

## 许可证

[Apache-2.0](LICENSE)。这是受 [OmniRoute](https://github.com/diegosouzapw/OmniRoute) 启发的独立实现，来源说明见 [NOTICE](NOTICE) 和[第三方声明](THIRD_PARTY_NOTICES.md)。
