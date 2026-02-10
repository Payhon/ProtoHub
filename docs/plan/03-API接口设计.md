# ProtoHub 协议大全 - API 接口设计

> **文件名**: 03-API接口设计.md
> **创建时间**: 2026-01-22
> **作用**: RESTful API 规范和接口定义
> **作者**: payhon<payhon@qq.com>
> **GitHub**: https://github.com/Payhon

---

## 1. API 设计原则

### 1.1 RESTful 规范

- 使用 HTTP 动词表示操作：GET（查询）、POST（创建）、PUT（更新）、DELETE（删除）
- 使用名词复数表示资源：`/protocols`、`/users`、`/orders`
- 使用嵌套表示关系：`/protocols/{id}/documents`
- 使用查询参数进行过滤和分页：`?page=1&limit=20&status=published`

### 1.2 版本控制

```
基础路径: /api/v1
外部 API: /api/external/v1
```

### 1.3 统一响应格式

```typescript
// 成功响应
interface SuccessResponse<T> {
  code: number          // 业务状态码
  message: string       // 提示信息
  data: T               // 响应数据
  timestamp: number     // Unix 时间戳（毫秒）
}

// 分页响应
interface PaginatedResponse<T> {
  code: number
  message: string
  data: {
    items: T[]
    pagination: {
      page: number
      limit: number
      total: number
      total_pages: number
    }
  }
  timestamp: number
}

// 错误响应
interface ErrorResponse {
  code: number          // 错误码
  message: string       // 错误信息
  error?: string        // 错误详情（开发环境）
  errors?: {            // 字段级错误
    field: string
    message: string
  }[]
  timestamp: number
}
```

### 1.4 状态码规范

| HTTP 状态码 | 业务码范围 | 说明 |
|------------|-----------|------|
| 200 | 0 | 成功 |
| 400 | 40001-40099 | 请求参数错误 |
| 401 | 40101-40199 | 认证失败 |
| 403 | 40301-40399 | 权限不足 |
| 404 | 40401-40499 | 资源不存在 |
| 409 | 40901-40999 | 资源冲突 |
| 422 | 42201-42299 | 业务逻辑错误 |
| 429 | 42901 | 请求频率超限 |
| 500 | 50001-50099 | 服务器错误 |

### 1.5 业务错误码定义

```go
const (
    // 通用错误
    ErrCodeSuccess           = 0
    ErrCodeBadRequest        = 40001
    ErrCodeValidationFailed  = 40002
    
    // 认证错误
    ErrCodeUnauthorized      = 40101
    ErrCodeTokenExpired      = 40102
    ErrCodeTokenInvalid      = 40103
    ErrCodeRefreshTokenInvalid = 40104
    
    // 权限错误
    ErrCodeForbidden         = 40301
    ErrCodeInsufficientCredits = 40302
    ErrCodeQuotaExceeded     = 40303
    
    // 资源错误
    ErrCodeNotFound          = 40401
    ErrCodeUserNotFound      = 40402
    ErrCodeProtocolNotFound  = 40403
    ErrCodeOrderNotFound     = 40404
    
    // 业务错误
    ErrCodeEmailExists       = 40901
    ErrCodeUsernameExists    = 40902
    
    // 限流错误
    ErrCodeRateLimited       = 42901
    
    // 服务器错误
    ErrCodeInternalError     = 50001
    ErrCodeDatabaseError     = 50002
    ErrCodeLLMServiceError   = 50003
)
```

---

## 2. 认证 API

### 2.1 用户注册

```http
POST /api/v1/auth/register
Content-Type: application/json
```

**请求体**:
```json
{
  "email": "user@example.com",
  "username": "john_doe",
  "password": "SecurePass123!",
  "full_name": "John Doe"
}
```

**成功响应** (201):
```json
{
  "code": 0,
  "message": "注册成功，请查收验证邮件",
  "data": {
    "user": {
      "id": "uuid-xxx",
      "email": "user@example.com",
      "username": "john_doe",
      "full_name": "John Doe",
      "is_email_verified": false,
      "subscription_tier": "free",
      "created_at": "2026-01-22T10:00:00Z"
    }
  },
  "timestamp": 1737540000000
}
```

**错误响应** (400):
```json
{
  "code": 40002,
  "message": "参数验证失败",
  "errors": [
    {"field": "email", "message": "邮箱格式不正确"},
    {"field": "password", "message": "密码至少需要8个字符"}
  ],
  "timestamp": 1737540000000
}
```

### 2.2 用户登录

```http
POST /api/v1/auth/login
Content-Type: application/json
```

**请求体**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "登录成功",
  "data": {
    "user": {
      "id": "uuid-xxx",
      "email": "user@example.com",
      "username": "john_doe",
      "full_name": "John Doe",
      "avatar_url": "https://example.com/avatar.jpg",
      "role": "user",
      "subscription_tier": "pro",
      "subscription_expires_at": "2026-12-31T23:59:59Z",
      "credits_balance": 50000
    },
    "tokens": {
      "access_token": "eyJhbGciOiJIUzI1NiIs...",
      "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
      "token_type": "Bearer",
      "expires_in": 3600
    }
  },
  "timestamp": 1737540000000
}
```

### 2.3 刷新令牌

```http
POST /api/v1/auth/refresh
Content-Type: application/json
```

**请求体**:
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "刷新成功",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer",
    "expires_in": 3600
  },
  "timestamp": 1737540000000
}
```

### 2.4 找回密码

```http
POST /api/v1/auth/forgot-password
Content-Type: application/json
```

**请求体**:
```json
{
  "email": "user@example.com"
}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "重置邮件已发送，请查收",
  "data": null,
  "timestamp": 1737540000000
}
```

### 2.5 重置密码

```http
POST /api/v1/auth/reset-password
Content-Type: application/json
```

**请求体**:
```json
{
  "token": "reset-token-xxx",
  "password": "NewSecurePass123!"
}
```

### 2.6 退出登录

```http
POST /api/v1/auth/logout
Authorization: Bearer <access_token>
```

---

## 3. 用户 API

### 3.1 获取当前用户信息

```http
GET /api/v1/users/me
Authorization: Bearer <access_token>
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "uuid-xxx",
    "email": "user@example.com",
    "username": "john_doe",
    "full_name": "John Doe",
    "avatar_url": "https://example.com/avatar.jpg",
    "role": "user",
    "is_email_verified": true,
    "subscription_tier": "pro",
    "subscription_expires_at": "2026-12-31T23:59:59Z",
    "credits": {
      "balance": 50000,
      "total_granted": 100000,
      "total_consumed": 50000
    },
    "created_at": "2026-01-01T00:00:00Z",
    "last_login_at": "2026-01-22T10:00:00Z"
  },
  "timestamp": 1737540000000
}
```

### 3.2 更新用户信息

```http
PUT /api/v1/users/me
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "full_name": "John Smith",
  "avatar_url": "https://example.com/new-avatar.jpg"
}
```

### 3.3 修改密码

```http
PUT /api/v1/users/me/password
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "current_password": "OldPass123!",
  "new_password": "NewPass456!"
}
```

---

## 4. 协议 API

### 4.1 获取协议列表

```http
GET /api/v1/protocols
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | int | 否 | 页码，默认 1 |
| limit | int | 否 | 每页数量，默认 20，最大 100 |
| category_id | uuid | 否 | 分类 ID |
| dimension | string | 否 | 分类维度：industry, osi, tcpip |
| osi_layer | int | 否 | OSI 层级：1-7 |
| transport | string | 否 | 传输协议：TCP, UDP |
| status | string | 否 | 状态：published (默认) |
| search | string | 否 | 搜索关键词 |
| tags | string[] | 否 | 标签过滤 |
| sort | string | 否 | 排序：name, created_at, view_count |
| order | string | 否 | 排序方向：asc, desc |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "name": "TCP",
        "slug": "tcp",
        "full_name": "Transmission Control Protocol",
        "description": "传输控制协议，提供可靠的、面向连接的字节流服务",
        "category": {
          "id": "uuid-xxx",
          "name": "传输层",
          "slug": "layer4-transport"
        },
        "osi_layer": 4,
        "default_port": null,
        "transport": "TCP",
        "tags": ["core", "transport"],
        "is_featured": true,
        "view_count": 12500,
        "created_at": "2026-01-01T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 120,
      "total_pages": 6
    }
  },
  "timestamp": 1737540000000
}
```

### 4.2 获取协议详情

```http
GET /api/v1/protocols/{slug}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "uuid-xxx",
    "name": "TCP",
    "slug": "tcp",
    "full_name": "Transmission Control Protocol",
    "version": "RFC 793",
    "description": "传输控制协议，提供可靠的、面向连接的字节流服务",
    "introduction": "TCP 是互联网协议套件的核心协议之一...",
    "packet_format": "## TCP 报文格式\n\n```\n 0                   1                   2                   3\n 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1\n+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+\n|          Source Port          |       Destination Port        |\n+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+\n|                        Sequence Number                        |\n+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+\n...\n```",
    "specification": "详细规范文档内容...",
    "category": {
      "id": "uuid-xxx",
      "name": "传输层",
      "slug": "layer4-transport",
      "dimension": "osi"
    },
    "osi_layer": 4,
    "default_port": null,
    "transport": "TCP",
    "wikipedia_url": "https://en.wikipedia.org/wiki/Transmission_Control_Protocol",
    "rfc_number": "RFC 793",
    "official_doc_url": "https://www.ietf.org/rfc/rfc793.txt",
    "tags": ["core", "transport", "reliable"],
    "is_featured": true,
    "view_count": 12500,
    "documents": [
      {
        "id": "uuid-xxx",
        "name": "TCP 规范文档.pdf",
        "file_path": "/documents/tcp/rfc793.pdf",
        "file_size": 1048576,
        "doc_type": "specification",
        "is_primary": true
      }
    ],
    "parser_config": {
      "header_fields": [
        {"name": "source_port", "offset": 0, "length": 16, "type": "uint16"},
        {"name": "dest_port", "offset": 16, "length": 16, "type": "uint16"},
        {"name": "seq_number", "offset": 32, "length": 32, "type": "uint32"},
        {"name": "ack_number", "offset": 64, "length": 32, "type": "uint32"}
      ]
    },
    "created_at": "2026-01-01T00:00:00Z",
    "updated_at": "2026-01-15T10:00:00Z"
  },
  "timestamp": 1737540000000
}
```

### 4.3 获取分类列表

```http
GET /api/v1/protocols/categories
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| dimension | string | 否 | 分类维度：industry, osi, tcpip |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "industry": [
      {
        "id": "uuid-xxx",
        "name": "Web/互联网",
        "slug": "web-internet",
        "description": "Web 和互联网协议",
        "icon": "globe",
        "protocol_count": 25,
        "children": []
      }
    ],
    "osi": [
      {
        "id": "uuid-xxx",
        "name": "应用层",
        "slug": "layer7-application",
        "description": "OSI 第7层 - 应用层",
        "sort_order": 7,
        "protocol_count": 45
      }
    ],
    "tcpip": [
      {
        "id": "uuid-xxx",
        "name": "应用层",
        "slug": "tcpip-application",
        "description": "TCP/IP 应用层",
        "sort_order": 4,
        "protocol_count": 60
      }
    ]
  },
  "timestamp": 1737540000000
}
```

### 4.4 搜索协议

```http
GET /api/v1/protocols/search?q={keyword}
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| q | string | 是 | 搜索关键词 |
| limit | int | 否 | 返回数量，默认 10 |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "name": "HTTP",
        "slug": "http",
        "full_name": "Hypertext Transfer Protocol",
        "description": "超文本传输协议",
        "category_name": "Web/互联网",
        "match_type": "name",
        "relevance_score": 0.95
      }
    ],
    "total": 5
  },
  "timestamp": 1737540000000
}
```

---

## 5. 解析器 API

### 5.1 解析协议数据

```http
POST /api/v1/parser/parse
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "hex_data": "450000280001000040067c...",
  "protocol_type": "public",
  "protocol_id": "uuid-xxx",
  "options": {
    "include_raw": true,
    "validate_checksum": true,
    "explain": true
  }
}
```

**请求体 (私有协议)**:
```json
{
  "hex_data": "0102030405...",
  "protocol_type": "private",
  "protocol_id": "uuid-private-xxx",
  "options": {
    "include_raw": true,
    "explain": true
  }
}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "解析成功",
  "data": {
    "parse_id": "uuid-parse-xxx",
    "protocol": {
      "id": "uuid-xxx",
      "name": "TCP",
      "type": "public"
    },
    "result": {
      "header": {
        "source_port": {
          "value": 443,
          "hex": "01BB",
          "offset": 0,
          "length": 2,
          "description": "源端口号"
        },
        "dest_port": {
          "value": 52431,
          "hex": "CCEF",
          "offset": 2,
          "length": 2,
          "description": "目标端口号"
        },
        "seq_number": {
          "value": 3627857920,
          "hex": "D8347800",
          "offset": 4,
          "length": 4,
          "description": "序列号"
        },
        "ack_number": {
          "value": 1073758208,
          "hex": "40010800",
          "offset": 8,
          "length": 4,
          "description": "确认号"
        },
        "flags": {
          "value": {
            "syn": false,
            "ack": true,
            "fin": false,
            "rst": false,
            "psh": true,
            "urg": false
          },
          "hex": "18",
          "offset": 13,
          "length": 1,
          "description": "TCP 标志位"
        }
      },
      "payload": {
        "hex": "474554202F20485454502F312E310D0A...",
        "ascii": "GET / HTTP/1.1\r\n...",
        "length": 256,
        "description": "应用层数据"
      },
      "checksum": {
        "calculated": "7C00",
        "received": "7C00",
        "valid": true
      }
    },
    "explanation": "这是一个 TCP 报文，源端口 443（HTTPS），目标端口 52431。标志位显示 ACK 和 PSH 被设置，表示这是一个携带数据的确认报文。载荷部分包含一个 HTTP GET 请求。",
    "raw_input": "450000280001000040067c...",
    "credits_consumed": 100,
    "llm_info": {
      "provider": "openai",
      "model": "gpt-4o-mini",
      "tokens_used": 850,
      "response_time_ms": 1234
    },
    "parsed_at": "2026-01-22T10:00:00Z"
  },
  "timestamp": 1737540000000
}
```

**错误响应 (积分不足)** (403):
```json
{
  "code": 40302,
  "message": "积分不足",
  "data": {
    "required": 100,
    "available": 50,
    "recharge_url": "/pricing"
  },
  "timestamp": 1737540000000
}
```

### 5.2 封包编码

```http
POST /api/v1/parser/encode
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "protocol_type": "public",
  "protocol_id": "uuid-xxx",
  "fields": {
    "source_port": 443,
    "dest_port": 80,
    "seq_number": 1000,
    "ack_number": 2000,
    "flags": {
      "syn": true,
      "ack": false
    }
  },
  "payload": "48656C6C6F"
}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "编码成功",
  "data": {
    "hex_data": "01BB005000000003E8000007D0500200...",
    "formatted": "01 BB 00 50 00 00 03 E8 00 00 07 D0 50 02 00 ...",
    "length": 32,
    "breakdown": [
      {"field": "source_port", "hex": "01BB", "value": 443},
      {"field": "dest_port", "hex": "0050", "value": 80}
    ],
    "credits_consumed": 100,
    "encoded_at": "2026-01-22T10:00:00Z"
  },
  "timestamp": 1737540000000
}
```

### 5.3 获取解析历史

```http
GET /api/v1/parser/history
Authorization: Bearer <access_token>
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | int | 否 | 页码，默认 1 |
| limit | int | 否 | 每页数量，默认 20 |
| protocol_type | string | 否 | 协议类型：public, private |
| operation | string | 否 | 操作类型：parse, encode |
| status | string | 否 | 状态：success, failed |
| start_date | string | 否 | 开始日期 (ISO 8601) |
| end_date | string | 否 | 结束日期 (ISO 8601) |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "protocol": {
          "id": "uuid-xxx",
          "name": "TCP",
          "type": "public"
        },
        "operation": "parse",
        "hex_input_preview": "450000280001...",
        "result_status": "success",
        "credits_consumed": 100,
        "created_at": "2026-01-22T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "total_pages": 8
    }
  },
  "timestamp": 1737540000000
}
```

### 5.4 获取解析详情

```http
GET /api/v1/parser/history/{id}
Authorization: Bearer <access_token>
```

---

## 6. 私有协议 API

### 6.1 获取私有协议列表

```http
GET /api/v1/private-protocols
Authorization: Bearer <access_token>
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | int | 否 | 页码 |
| limit | int | 否 | 每页数量 |
| status | string | 否 | 状态：active, archived |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "name": "自定义设备协议 A",
        "description": "用于智能家居设备通信",
        "version": "1.0.0",
        "status": "active",
        "document_count": 3,
        "parse_count": 125,
        "last_parsed_at": "2026-01-22T08:00:00Z",
        "created_at": "2026-01-01T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 5,
      "total_pages": 1
    }
  },
  "timestamp": 1737540000000
}
```

### 6.2 创建私有协议

```http
POST /api/v1/private-protocols
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "name": "自定义设备协议 B",
  "description": "用于工业设备数据采集",
  "version": "1.0.0"
}
```

**成功响应** (201):
```json
{
  "code": 0,
  "message": "创建成功",
  "data": {
    "id": "uuid-xxx",
    "name": "自定义设备协议 B",
    "description": "用于工业设备数据采集",
    "version": "1.0.0",
    "status": "active",
    "created_at": "2026-01-22T10:00:00Z"
  },
  "timestamp": 1737540000000
}
```

### 6.3 获取私有协议详情

```http
GET /api/v1/private-protocols/{id}
Authorization: Bearer <access_token>
```

### 6.4 更新私有协议

```http
PUT /api/v1/private-protocols/{id}
Authorization: Bearer <access_token>
Content-Type: application/json
```

### 6.5 删除私有协议

```http
DELETE /api/v1/private-protocols/{id}
Authorization: Bearer <access_token>
```

### 6.6 上传协议文档

```http
POST /api/v1/private-protocols/{id}/documents
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

**请求体**:
```
file: (binary)
name: 协议规范文档.pdf
```

**成功响应** (201):
```json
{
  "code": 0,
  "message": "上传成功，正在处理",
  "data": {
    "id": "uuid-doc-xxx",
    "name": "协议规范文档.pdf",
    "file_size": 1048576,
    "mime_type": "application/pdf",
    "processing_status": "pending",
    "credits_consumed": 1000,
    "created_at": "2026-01-22T10:00:00Z"
  },
  "timestamp": 1737540000000
}
```

### 6.7 获取文档处理状态

```http
GET /api/v1/private-protocols/{id}/documents/{doc_id}
Authorization: Bearer <access_token>
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "uuid-doc-xxx",
    "name": "协议规范文档.pdf",
    "file_size": 1048576,
    "processing_status": "completed",
    "chunk_count": 25,
    "processed_at": "2026-01-22T10:05:00Z"
  },
  "timestamp": 1737540000000
}
```

### 6.8 删除协议文档

```http
DELETE /api/v1/private-protocols/{id}/documents/{doc_id}
Authorization: Bearer <access_token>
```

---

## 7. API 密钥 API

### 7.1 获取 API 密钥列表

```http
GET /api/v1/api-keys
Authorization: Bearer <access_token>
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "key_id": "pk_live_abc123...",
        "name": "生产环境密钥",
        "description": "用于生产服务器",
        "scopes": ["read", "parse"],
        "rate_limit_per_minute": 60,
        "rate_limit_per_day": 10000,
        "is_active": true,
        "last_used_at": "2026-01-22T09:00:00Z",
        "expires_at": null,
        "created_at": "2026-01-01T00:00:00Z"
      }
    ]
  },
  "timestamp": 1737540000000
}
```

### 7.2 创建 API 密钥

```http
POST /api/v1/api-keys
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "name": "测试环境密钥",
  "description": "用于开发测试",
  "scopes": ["read", "parse", "encode"],
  "rate_limit_per_minute": 30,
  "expires_at": "2026-12-31T23:59:59Z"
}
```

**成功响应** (201):
```json
{
  "code": 0,
  "message": "创建成功",
  "data": {
    "id": "uuid-xxx",
    "key_id": "pk_test_xyz789...",
    "secret": "sk_test_secret123...",
    "name": "测试环境密钥",
    "scopes": ["read", "parse", "encode"],
    "created_at": "2026-01-22T10:00:00Z"
  },
  "note": "请妥善保存 secret，它只会显示一次",
  "timestamp": 1737540000000
}
```

### 7.3 撤销 API 密钥

```http
DELETE /api/v1/api-keys/{id}
Authorization: Bearer <access_token>
```

### 7.4 获取 API 使用统计

```http
GET /api/v1/api-keys/{id}/usage
Authorization: Bearer <access_token>
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| period | string | 否 | 统计周期：today, week, month |
| start_date | string | 否 | 开始日期 |
| end_date | string | 否 | 结束日期 |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "summary": {
      "total_requests": 5000,
      "successful_requests": 4950,
      "failed_requests": 50,
      "total_credits_consumed": 495000,
      "avg_response_time_ms": 234
    },
    "by_endpoint": [
      {
        "endpoint": "/parse",
        "method": "POST",
        "count": 3000,
        "avg_response_time_ms": 280
      },
      {
        "endpoint": "/encode",
        "method": "POST",
        "count": 2000,
        "avg_response_time_ms": 160
      }
    ],
    "by_day": [
      {"date": "2026-01-22", "requests": 500, "credits": 50000},
      {"date": "2026-01-21", "requests": 480, "credits": 48000}
    ]
  },
  "timestamp": 1737540000000
}
```

---

## 8. 计费 API

### 8.1 获取积分余额

```http
GET /api/v1/credits/balance
Authorization: Bearer <access_token>
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "balance_cents": 5000000,
    "balance_display": "50000 点",
    "total_granted_cents": 10000000,
    "total_consumed_cents": 5000000,
    "blocks": [
      {
        "id": "uuid-xxx",
        "remaining_cents": 3000000,
        "source_type": "recharge",
        "expires_at": "2027-01-22T00:00:00Z",
        "granted_at": "2026-01-22T00:00:00Z"
      },
      {
        "id": "uuid-xxx",
        "remaining_cents": 2000000,
        "source_type": "promotion",
        "expires_at": "2026-06-22T00:00:00Z",
        "granted_at": "2026-01-22T00:00:00Z"
      }
    ]
  },
  "timestamp": 1737540000000
}
```

### 8.2 获取积分交易记录

```http
GET /api/v1/credits/transactions
Authorization: Bearer <access_token>
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | int | 否 | 页码 |
| limit | int | 否 | 每页数量 |
| type | string | 否 | 交易类型：grant, consume, expire, refund |
| start_date | string | 否 | 开始日期 |
| end_date | string | 否 | 结束日期 |

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "transaction_type": "consume",
        "amount_cents": -10000,
        "balance_after_cents": 4990000,
        "reference_type": "parse",
        "reference_id": "uuid-parse-xxx",
        "description": "解析 TCP 协议",
        "created_at": "2026-01-22T10:00:00Z"
      },
      {
        "id": "uuid-xxx",
        "transaction_type": "grant",
        "amount_cents": 5000000,
        "balance_after_cents": 5000000,
        "reference_type": "order",
        "reference_id": "ORD-2026012200001",
        "description": "充值 500 点",
        "created_at": "2026-01-22T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "total_pages": 8
    }
  },
  "timestamp": 1737540000000
}
```

### 8.3 获取积分套餐列表

```http
GET /api/v1/credits/packages
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": "uuid-xxx",
        "name": "入门包",
        "description": "100 点数",
        "price_cents": 1000,
        "price_display": "¥10.00",
        "credits_granted": 10000,
        "bonus_credits": 0,
        "total_credits": 10000,
        "validity_days": 365,
        "is_featured": false
      },
      {
        "id": "uuid-xxx",
        "name": "标准包",
        "description": "500 点数，赠送 50 点",
        "price_cents": 4500,
        "price_display": "¥45.00",
        "credits_granted": 50000,
        "bonus_credits": 5000,
        "total_credits": 55000,
        "validity_days": 365,
        "is_featured": true
      }
    ]
  },
  "timestamp": 1737540000000
}
```

### 8.4 创建充值订单

```http
POST /api/v1/orders/recharge
Authorization: Bearer <access_token>
Content-Type: application/json
```

**请求体**:
```json
{
  "package_id": "uuid-xxx",
  "payment_method": "stripe"
}
```

**成功响应** (201):
```json
{
  "code": 0,
  "message": "订单创建成功",
  "data": {
    "order": {
      "id": "uuid-xxx",
      "order_number": "ORD-2026012200001",
      "order_type": "recharge",
      "total_cents": 4500,
      "currency": "CNY",
      "status": "pending",
      "payment_status": "pending",
      "created_at": "2026-01-22T10:00:00Z"
    },
    "payment": {
      "payment_method": "stripe",
      "client_secret": "pi_xxx_secret_xxx",
      "publishable_key": "pk_live_xxx"
    }
  },
  "timestamp": 1737540000000
}
```

### 8.5 获取订单列表

```http
GET /api/v1/orders
Authorization: Bearer <access_token>
```

**查询参数**:
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | int | 否 | 页码 |
| limit | int | 否 | 每页数量 |
| status | string | 否 | 订单状态 |
| payment_status | string | 否 | 支付状态 |

### 8.6 获取订单详情

```http
GET /api/v1/orders/{order_number}
Authorization: Bearer <access_token>
```

---

## 9. 管理员 API

### 9.1 获取仪表盘数据

```http
GET /api/v1/admin/dashboard
Authorization: Bearer <access_token>
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "overview": {
      "total_users": 15000,
      "active_users_today": 1200,
      "new_users_today": 50,
      "total_protocols": 120,
      "total_parse_today": 8500,
      "revenue_today_cents": 450000,
      "revenue_month_cents": 12500000
    },
    "charts": {
      "users_trend": [
        {"date": "2026-01-22", "new": 50, "active": 1200},
        {"date": "2026-01-21", "new": 45, "active": 1150}
      ],
      "parse_trend": [
        {"date": "2026-01-22", "public": 7000, "private": 1500},
        {"date": "2026-01-21", "public": 6800, "private": 1400}
      ],
      "revenue_trend": [
        {"date": "2026-01-22", "amount": 450000},
        {"date": "2026-01-21", "amount": 420000}
      ]
    }
  },
  "timestamp": 1737540000000
}
```

### 9.2 协议管理

```http
# 创建协议
POST /api/v1/admin/protocols
Authorization: Bearer <access_token>
Content-Type: application/json

# 更新协议
PUT /api/v1/admin/protocols/{id}
Authorization: Bearer <access_token>
Content-Type: application/json

# 删除协议
DELETE /api/v1/admin/protocols/{id}
Authorization: Bearer <access_token>

# 发布协议
POST /api/v1/admin/protocols/{id}/publish
Authorization: Bearer <access_token>
```

### 9.3 用户管理

```http
# 获取用户列表
GET /api/v1/admin/users
Authorization: Bearer <access_token>

# 获取用户详情
GET /api/v1/admin/users/{id}
Authorization: Bearer <access_token>

# 更新用户状态
PUT /api/v1/admin/users/{id}/status
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "is_active": false,
  "reason": "违规操作"
}

# 调整用户积分
POST /api/v1/admin/users/{id}/credits/adjust
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "amount_cents": 10000,
  "reason": "补偿"
}
```

### 9.4 订单管理

```http
# 获取订单列表
GET /api/v1/admin/orders
Authorization: Bearer <access_token>

# 处理退款
POST /api/v1/admin/orders/{id}/refund
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "amount_cents": 4500,
  "reason": "用户申请",
  "return_credits": true
}
```

### 9.5 LLM 配置管理

```http
# 获取 LLM 配置列表
GET /api/v1/admin/llm-config
Authorization: Bearer <access_token>

# 更新 LLM 配置
PUT /api/v1/admin/llm-config/{id}
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "is_active": true,
  "is_default": true,
  "api_key": "sk-xxx",
  "max_tokens": 4096,
  "temperature": 0.7
}

# 测试 LLM 配置
POST /api/v1/admin/llm-config/{id}/test
Authorization: Bearer <access_token>
```

### 9.6 系统设置

```http
# 获取系统设置
GET /api/v1/admin/settings
Authorization: Bearer <access_token>

# 更新系统设置
PUT /api/v1/admin/settings
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "settings": [
    {"key": "free_daily_parse_limit", "value": "20"},
    {"key": "public_parse_cost", "value": "100"}
  ]
}
```

---

## 10. 外部 API (API Key 认证)

### 10.1 认证方式

```http
X-API-Key: pk_live_xxx.sk_live_xxx
```

或者使用 Bearer 格式：
```http
Authorization: Bearer pk_live_xxx.sk_live_xxx
```

### 10.2 解析协议

```http
POST /api/external/v1/parse
X-API-Key: pk_live_xxx.sk_live_xxx
Content-Type: application/json
```

**请求体**:
```json
{
  "hex_data": "450000280001000040067c...",
  "protocol": "tcp",
  "options": {
    "include_raw": true,
    "validate_checksum": true
  }
}
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "parse_id": "uuid-xxx",
    "protocol": "tcp",
    "result": {
      "header": {...},
      "payload": {...},
      "checksum": {...}
    },
    "credits_consumed": 100
  },
  "timestamp": 1737540000000
}
```

### 10.3 编码协议

```http
POST /api/external/v1/encode
X-API-Key: pk_live_xxx.sk_live_xxx
Content-Type: application/json
```

### 10.4 获取协议信息

```http
GET /api/external/v1/protocols/{slug}
X-API-Key: pk_live_xxx.sk_live_xxx
```

### 10.5 获取使用量

```http
GET /api/external/v1/usage
X-API-Key: pk_live_xxx.sk_live_xxx
```

**成功响应** (200):
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "today": {
      "requests": 500,
      "credits_consumed": 50000
    },
    "rate_limits": {
      "per_minute": {"limit": 60, "remaining": 55, "reset_at": "2026-01-22T10:01:00Z"},
      "per_hour": {"limit": 1000, "remaining": 900, "reset_at": "2026-01-22T11:00:00Z"},
      "per_day": {"limit": 10000, "remaining": 9500, "reset_at": "2026-01-23T00:00:00Z"}
    },
    "credits": {
      "balance": 5000000,
      "consumed_today": 50000
    }
  },
  "timestamp": 1737540000000
}
```

---

## 11. Webhook API

### 11.1 Stripe Webhook

```http
POST /api/v1/webhook/stripe
Stripe-Signature: t=xxx,v1=xxx
Content-Type: application/json
```

处理事件：
- `payment_intent.succeeded` - 支付成功
- `payment_intent.payment_failed` - 支付失败
- `customer.subscription.created` - 订阅创建
- `customer.subscription.updated` - 订阅更新
- `customer.subscription.deleted` - 订阅取消

### 11.2 支付宝 Webhook

```http
POST /api/v1/webhook/alipay
Content-Type: application/x-www-form-urlencoded
```

### 11.3 微信支付 Webhook

```http
POST /api/v1/webhook/wechat
Content-Type: application/xml
```

---

## 12. 限流策略

### 12.1 公共 API

| 端点 | 限制 |
|------|------|
| 未认证请求 | 30 次/分钟 |
| 认证请求 | 60 次/分钟 |
| 搜索 API | 20 次/分钟 |
| 登录 API | 5 次/分钟 |

### 12.2 解析 API (按用户)

| 订阅级别 | 限制 |
|---------|------|
| Free | 10 次/天 |
| Pro | 1000 次/天 |
| Enterprise | 无限制 |

### 12.3 外部 API (按 API Key)

默认限制可在创建 API Key 时配置：
- 每分钟：60 次
- 每小时：1000 次
- 每天：10000 次

### 12.4 限流响应

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1737540060
Retry-After: 30
```

```json
{
  "code": 42901,
  "message": "请求过于频繁，请稍后再试",
  "data": {
    "limit": 60,
    "remaining": 0,
    "reset_at": "2026-01-22T10:01:00Z",
    "retry_after": 30
  },
  "timestamp": 1737540000000
}
```

---

## 13. API 文档

### 13.1 OpenAPI 规范

API 文档遵循 OpenAPI 3.0 规范，提供：
- Swagger UI: `/docs/swagger`
- ReDoc: `/docs/redoc`
- OpenAPI JSON: `/docs/openapi.json`

### 13.2 SDK 支持

计划提供以下语言的 SDK：
- JavaScript/TypeScript (npm)
- Python (pip)
- Go (go get)
- Java (Maven)

---

*下一步：查看 `04-前端架构设计.md` 了解前端实现细节*
