# Business Connector Specification

## 版本

- **Version**: 2.1.0
- **Status**: Stable
- **Last Updated**: 2026-06-06

## 概述

`BusinessConnector`（业务连接器）是数字员工与第三方系统（SaaS、API、数据库、消息队列等）之间的适配层。连接器封装了认证、请求构造、错误处理、速率限制和数据转换等逻辑，使数字员工能够以统一的方式与外部系统交互。

## 核心定义

```yaml
BusinessConnector:
  id: string
  name: string
  version: string
  description: string
  platform: PlatformInfo
  authentication: Authentication
  operations: Operation[]
  webhooks: WebhookConfig?
  error_handling: ConnectorErrorHandling
  rate_limits: RateLimit[]
  metadata: ConnectorMetadata
```

## 字段详解

### `id`

- **类型**: `string`
- **格式**: 小写蛇形，以 `connector-` 为前缀
- **示例**: `connector-taobao-open`, `connector-feishu`, `connector-notion`

### `name`

- **类型**: `string`
- **约束**: 1-50 个字符
- **示例**: `淘宝开放平台连接器`, `Feishu Connector`

### `platform`

```yaml
PlatformInfo:
  name: string               # 平台名称
  type: string               # "ecommerce", "crm", "office", "social", "payment", "ai-model", "database", "messaging"
  website: string            # 平台官网
  api_docs: string           # API 文档链接
  developer_portal: string?    # 开发者门户
```

### `authentication`

```yaml
Authentication:
  type: string               # "api_key", "oauth2", "basic_auth", "bearer_token", "custom"
  config_schema: JSONSchema  # 认证配置参数 schema
  config_example: object     # 配置示例（不含真实凭证）
  token_refresh: TokenRefresh?
```

#### TokenRefresh

```yaml
TokenRefresh:
  enabled: boolean
  endpoint: string
  method: string             # "POST", "GET"
  interval_seconds: number
  expiry_buffer_seconds: number
```

### `operations`

- **类型**: `Operation[]`

```yaml
Operation:
  id: string                 # 操作标识，如 "get_order", "send_message"
  name: string
  description: string
  method: string             # "GET", "POST", "PUT", "DELETE", "PATCH"
  path: string               # API 路径，支持模板变量如 "/orders/{order_id}"
  input_schema: JSONSchema
  output_schema: JSONSchema
  headers: object?           # 固定请求头
  query_params: QueryParam[]?
  body_template: object?     # 请求体模板
  pagination: Pagination?
  retry_policy: RetryPolicy?
```

#### QueryParam

```yaml
QueryParam:
  name: string
  required: boolean
  type: string               # "string", "number", "boolean", "array"
  description: string
```

#### Pagination

```yaml
Pagination:
  type: string               # "offset", "cursor", "page"
  offset_param: string?        # 偏移量参数名
  limit_param: string?         # 每页数量参数名
  cursor_param: string?        # 游标参数名
  total_path: string?          # 总数量 JSONPath
  data_path: string            # 数据列表 JSONPath
```

#### RetryPolicy

```yaml
RetryPolicy:
  max_retries: number
  backoff_type: string       # "fixed", "exponential", "linear"
  backoff_base_ms: number
  max_backoff_ms: number
  retry_on_status: number[]    # 需要重试的 HTTP 状态码
```

### `webhooks`

- **类型**: `WebhookConfig?`（可选）

```yaml
WebhookConfig:
  supported: boolean
  events: WebhookEvent[]
  signature_verification: SignatureVerification?
```

#### WebhookEvent

```yaml
WebhookEvent:
  name: string
  description: string
  payload_schema: JSONSchema
  trigger_conditions: string[]
```

#### SignatureVerification

```yaml
SignatureVerification:
  enabled: boolean
  header_name: string
  algorithm: string            # "hmac-sha256", "rsa-sha256"
  secret_config_key: string    # 密钥在配置中的字段名
```

### `error_handling`

```yaml
ConnectorErrorHandling:
  default_retry: RetryPolicy
  error_codes: ErrorCodeMapping[]
  circuit_breaker: CircuitBreaker?
```

#### ErrorCodeMapping

```yaml
ErrorCodeMapping:
  http_status: number
  platform_code: string?
  description: string
  action: string             # "retry", "fail", "refresh_token", "notify"
```

#### CircuitBreaker

```yaml
CircuitBreaker:
  enabled: boolean
  failure_threshold: number
  recovery_timeout_seconds: number
  half_open_max_calls: number
```

### `rate_limits`

- **类型**: `RateLimit[]`

```yaml
RateLimit:
  scope: string              # "global", "per_operation", "per_user"
  max_requests: number
  window_seconds: number
  burst_allowance: number?
```

### `metadata`

```yaml
ConnectorMetadata:
  author: string
  created_at: string         # ISO 8601
  updated_at: string         # ISO 8601
  tags: string[]
  tested_platform_versions: string[]
  documentation_url: string?
```

## 验证规则

1. `id` 必须以 `connector-` 开头
2. `operations` 必须至少包含 1 个操作
3. 所有 `operations.path` 必须以 `/` 开头
4. `authentication.type` 必须是预定义值之一
5. `rate_limits` 中每个限制的 `window_seconds` 必须 > 0
6. `webhooks.signature_verification.algorithm` 必须是预定义值之一

## 示例

参见 [`examples/connector/`](../examples/connector/) 目录下的最小可运行示例。

## 变更日志

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.1.0 | 2026-06-06 | 增加 circuit_breaker 配置 |
| 2.0.0 | 2025-12-01 | 重构为 BusinessConnector 概念 |
| 1.0.0 | 2025-06-01 | 初始版本 |
