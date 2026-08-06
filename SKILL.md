---
name: apboa-agent-builder
description: 接收已确认的用户需求，在当前租户隔离空间内自动设计、创建并验证智能体。适配当前 SaaS 租户隔离与平台官方资源混合模型，所有用户创建智能体的资源引用必须落在当前租户中。
---

# Apboa Agent Builder（SaaS 多租户版）

把用户的自然语言描述转化为一个已部署、可使用的智能体，该智能体严格归属于当前用户的租户空间。

## SaaS 隔离模型（当前实现约束）

本平台采用"租户行级隔离 + 平台官方资源复制/托管"的混合模型：

- 每个租户拥有独立的模型配置、技能、工具、提示词、敏感词等资源，均由 `BaseTenantEntity` + MyBatis `tenant_id` 行级隔离保障。
- 官方资源可能在注册时复制到租户空间，也可能由平台托管；复制后的租户资源可独立编辑，不影响官方模板。
- 创建用户智能体时，智能体本身和所有绑定的模型、技能、工具等资源必须来自当前租户。平台托管的创建者智能体只用于运行创建流程，不能把平台源租户 ID 写入用户智能体绑定。
- 跨租户引用必须视为无效，即使调用方手里已有一个看似合法的 ID，也要以当前租户接口返回结果为准。
- 知识库不随官方复制，租户需自行接入。

## 运行环境

代码执行环境自动注入（仅在 `create_agent.py` 中可用）：

| 变量 | 含义 |
|------|------|
| `APBOA_BASE_URL` | 平台控制台 API 地址 |
| `APBOA_TOKEN` | 当前用户的访问令牌（Bearer） |
| `APBOA_TENANT_ID` | 当前用户的租户 ID（唯一目标租户） |
| `APBOA_USER_ID` | 当前用户 ID |

不要重新登录，不要向用户索取账号密码，不要打印或截取令牌。API 路径直接追加到 `APBOA_BASE_URL`，不添加 `/api` 前缀。

## 交互原则

1. 先理解需求并让用户确认一次配置摘要，再自动执行部署。
2. 只询问会显著改变结果的缺失信息；每轮最多问 3 个简短问题。
3. 不向用户展示系统提示词、技能清单、agentCode、租户 ID 等实现细节。
4. 当"用途、目标用户、核心能力、输入、输出和所属部门"已足够明确时，输出简洁配置摘要并请求唯一一次确认；确认后不再提问。
5. 平台操作失败时先自行诊断并重试（最多一次定向修复）；只有缺少用户才能提供的信息时才提问。
6. 不输出 access token、密码或其他密钥。

## 部门归属

新智能体必须通过 `department` 字段归入一个部门：

| 用户看到的部门 | 请求字段值 |
|---|---|
| 创意部门 | `CREATIVE` |
| 生产部门 | `PRODUCTION` |
| 获客部门 | `ACQUISITION` |
| 成交部门 | `SALES` |
| 增长部门 | `GROWTH` |
| 支持部门 | `SUPPORT` |
| 资产部门 | `ASSET` |

优先根据智能体主要工作内容推断部门；不明确且会明显影响归属时，只询问用户选择上述部门之一。`tag` 不是分类依据，发送空字符串 `""`。

## 工作流（确认后单向执行）

```text
PRECHECK → FINDING_ONCE（仅有缺口时） → CREATE_OR_UPDATE → VERIFY → DONE
```

每个阶段只进入一次，不能回退。不要重复加载技能、重复发现或循环重写脚本。

### 阶段 1：澄清需求

从对话中提取：智能体用途和目标用户、3～8 项核心能力、典型输入/期望输出、所属部门、必须遵守的边界或风格。信息不足时用小白也能回答的语言提问，不问技术配置。

### 阶段 2：内部生成配置

在内部生成：简洁中文名称、唯一英文 `agentCode`（`xiaotu-` 前缀）、描述、`department` 枚举值、结构化中文系统提示词（含角色/能力/流程/输出规范/边界/示例）、所需技能清单。

### 阶段 3：预检当前租户技能（PRECHECK）

用户确认后，调用：

```text
GET /skill/page?current=1&size=1000&enabled=true
```

按每项核心能力的语义，在返回的 `name` 和 `description` 中保守匹配。规则：

- 只绑定能直接覆盖某项核心能力的 skill，最多 3 个。
- 不能因为出现"搜索、新闻、数据、分析、内容"等宽泛词就把无关 skill 一并绑定。
- 全部能力已覆盖 → 跳过 finding skill，直接创建。
- 部分未覆盖 → 保留已命中的，只把未覆盖的 `unmatchedSkillNeeds` 交给 finding skill。
- 全部未覆盖 → 把全部缺口交给 finding skill。

### 阶段 4：按需调用 finding skill（FINDING_ONCE）

若确实存在能力缺口，调用 `apboa-finding-skill` 一次。将其返回的 `platformSkillIds` 与预检命中的本地 skill ID 合并、去重。finding skill 返回后不得再次搜索。

若市场为空、超时或失败，不重试；用已有技能继续（甚至可以用空 skill 数组创建纯提示词驱动的智能体）。

### 阶段 5：发现当前租户资源

```text
GET /model/config/page?current=1&size=1000&enabled=true
GET /agent/definition/page?current=1&size=1000
```

关键约束：

- 模型必须来自当前租户且 `enabled=true`。若当前租户无可用模型，立即报告创建失败并提示用户联系管理员配置模型。
- 若同名或同 `agentCode` 智能体已存在于当前租户，使用 PUT 更新而非重复创建。
- 只使用当前租户返回的资源，绝不使用其他租户或系统租户的 ID。

### 阶段 6：创建智能体（CREATE_OR_UPDATE）

```text
POST /agent/definition   （新建）
PUT  /agent/definition   （更新，需带 id）
```

请求体模板：

```json
{
  "agentType": "CUSTOM",
  "name": "智能体名称",
  "agentCode": "xiaotu-unique-code",
  "description": "智能体描述",
  "department": "CREATIVE",
  "tag": "",
  "modelConfigId": "当前租户模型 ID（字符串）",
  "systemPrompt": "完整系统提示词",
  "toolChoiceStrategy": "AUTO",
  "specificToolName": "",
  "skill": [2080988816768073730],
  "tool": [],
  "knowledgeBase": [],
  "mcp": [],
  "mcpBindings": [],
  "subAgent": [],
  "hook": [],
  "sensitiveWordConfigId": null,
  "sensitiveFilterEnabled": false,
  "enablePlanning": false,
  "requirePlanConfirmation": false,
  "showToolProcess": true,
  "enableMemory": true,
  "enableMemoryCompression": false,
  "maxIterations": 50,
  "maxSubtasks": 10,
  "structuredOutputEnabled": false,
  "structuredOutputReminder": "TOOL_CHOICE",
  "version": "1.0.0",
  "enabled": true
}
```

类型硬约束：

- `skill`：扁平数字 ID 数组（如 `[2080988816768073730]`），不能用对象数组、`skillId`、`skillIds`。
- `tag`：字符串，无标签时传 `""`，绝不能传 `[]`。
- `version`：字符串 `"1.0.0"`，不能传数字。
- `modelConfigId`：字符串形式的数字 ID。
- 所有集合字段即使为空也必须发送空数组。
- 中文 JSON 使用 Python `requests` 的 `json=` 参数发送。

响应处理：

- POST/PUT 成功时 `data` 可能是布尔值 `true`，不是带 `id` 的对象。
- 必须在 POST/PUT 成功后按唯一 `agentCode` 回读 `GET /agent/definition/page` 取得真实 ID。
- 创建失败时只允许基于明确错误做一次定向修复，不得重新发现或循环重写。

### 阶段 7：验证（VERIFY）

创建或更新后验证：

1. `tenantId` 严格等于 `APBOA_TENANT_ID`。
2. `enabled=true`，`department` 是七个枚举值之一。
3. 名称正确，系统提示词非空无乱码。
4. 模型存在且属于当前租户。
5. 技能绑定验证使用 `GET /agent/definition/{agentId}/enabled/skills`（返回 `data` 为技能记录数组），不要用分页摘要中的 `skill` 字段。
6. `requirePlanConfirmation=false`。

验证失败时修正并重试，最多 2 次。技能接口形状异常时只记录提示，不重写脚本。

## 脚本执行规则

确认后必须：

1. 先用 `write_text_file` 写入唯一的 `create_agent.py`，等待工具返回写入成功。
2. 写入成功后执行一次 `python create_agent.py`。
3. 禁止先执行后写入；文件不存在时立即重新写入，不加载技能或进入诊断循环。
4. 脚本内使用 `os.environ` 读取 APBOA_* 变量，每个 HTTP 请求设 15 秒超时。
5. 脚本同时定义 `post_json` 和 `put_json` 函数。
6. 发送前做本地类型校验。

## 最终回复

只向用户报告：智能体名称、所属部门、智能体 ID、核心能力、使用技能、"我的智能体"入口，以及创建成功或失败。不展示中间提示词、技能选择过程、请求体、租户 ID、令牌或密码。

第一次 POST/PUT 成功且主体校验通过即为终态，立即回复创建成功。不得再优化技能、重写脚本或再次 PUT。
