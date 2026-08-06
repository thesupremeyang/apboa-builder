# Apboa Platform API Reference（SaaS 多租户版）

创建者智能体运行时环境注入 `APBOA_BASE_URL`、`APBOA_TOKEN`、`APBOA_TENANT_ID`、`APBOA_USER_ID`。
脚本使用提供的令牌，不要求用户重新登录。

```http
Authorization: Bearer $APBOA_TOKEN
```

路径直接追加到 `APBOA_BASE_URL`，不添加 `/api` 前缀。所有响应统一包在 `{"code": 200, "success": true, "data": ...}` 中。

## 租户隔离说明

平台采用租户行级隔离与平台官方资源复制/托管并存的混合模型。以下用户资源接口按当前令牌对应的租户过滤：

- 返回的资源（模型、技能、智能体）均属于当前租户。
- 创建/导入操作的结果自动写入当前租户空间。
- 用户创建智能体不得引用平台源租户或其他租户的资源 ID；即使 ID 格式合法，也必须以当前租户接口返回结果为准。

## Skills（技能）

### 列出当前租户技能

```http
GET /skill/page?current=1&size=1000&enabled=true
```

创建流程的第一步技能解析。按核心能力语义匹配 `name` 和 `description`，保守选择（最多 3 个），保留匹配 ID。已覆盖的能力不发送市场搜索。

分页记录从 `response.json()["data"]["records"]` 读取。每条记录包含 `id`（数字）、`name`、`description`、`enabled`。

### 市场导入技能

```http
POST /skill/import/market
Content-Type: application/json; charset=utf-8

{
  "queries": ["english semantic query"],
  "limit": 3
}
```

平台在当前租户上下文中完成搜索→审计→下载→验证→写入。导入后的技能自动归属当前租户。

从 `response.json()["data"]["skills"]` 读取导入结果，使用每项的 `skillId`。导入后重新调用 `GET /skill/page` 确认 ID 存在且启用。

## Models（模型）

### 列出当前租户模型配置

```http
GET /model/config/page?current=1&size=1000&enabled=true
```

分页记录从 `data.records` 读取。每条包含 `id`（字符串形式数字）、`name`、`enabled`。

只能使用当前租户返回的模型。若列表为空，创建失败并提示用户配置模型。

## Agents（智能体）

### 列出当前租户智能体

```http
GET /agent/definition/page?current=1&size=1000
```

用于检查同名/同 agentCode 智能体是否已存在（决定 POST 还是 PUT），以及创建后按 agentCode 回读真实 ID。

### 创建智能体

```http
POST /agent/definition
Content-Type: application/json; charset=utf-8
```

请求体见 SKILL.md 中的模板。关键类型约束：

- `skill`：扁平数字 ID 数组 `[2080988816768073730]`
- `tag`：字符串（无标签传 `""`）
- `version`：字符串 `"1.0.0"`
- `department`：七枚举之一
- `toolChoiceStrategy`：`"AUTO"`
- `modelConfigId`：字符串形式数字 ID

成功时 `data` 可能是 `true`（布尔值），不是对象。不要从 `data` 读取 `id`。

### 更新智能体

```http
PUT /agent/definition
Content-Type: application/json; charset=utf-8
```

同创建，但必须包含 `id` 字段。

### 验证技能绑定

```http
GET /agent/definition/{agentId}/enabled/skills
```

返回 `data` 为技能记录数组（不是 `data.records`）。读取方式：

```python
skill_records = resp.json().get("data", [])
if isinstance(skill_records, dict):
    skill_records = skill_records.get("records", [])
```

不要使用 `GET /agent/definition/page` 返回记录中的 `skill` 字段判断绑定（该分页摘要不展开关联，可能固定为空数组）。

## 通用注意事项

- 每个 HTTP 请求设 15 秒超时。
- 中文 JSON 使用 Python `requests` 的 `json=` 参数（自动 UTF-8）。
- 不打印、截取或转换令牌。
- HTTP 200 + `success=false` 是业务失败，需检查 `msg` 字段。
- 雪花 ID 在 JSON 中可能被序列化为字符串，比较时统一转 `str()` 或 `int()`。
