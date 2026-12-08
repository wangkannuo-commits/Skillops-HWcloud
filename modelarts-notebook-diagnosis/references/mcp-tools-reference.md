# MCP 工具调用参考与数据流设计

> 本文件定义 Notebook 诊断中可用的 MCP 工具清单、参数映射、调用规则与数据流。
> **重要：MCP 工具名称和参数必须严格使用以下定义，禁止虚构工具或参数。**

## 一、MCP 工具清单

### 1.1 资源池相关工具

#### 工具 1：model_arts_list_os_pools

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_os_pools |
| **Function** | 查询资源池列表 |
| **Trigger** | 需要获取客户所有资源池信息，定位目标资源池 |
| **Required Parameters** | `region`（string，区域 ID，如 cn-north-7） |
| **Optional Parameters** | `resource_version`（资源版本号，默认 0） |
| **Parameter Source** | region 从用户输入或工单字段获取 |
| **Return Fields** | 资源池名称列表、各资源池状态、metadata.name（UUID格式） |
| **Evidence Value** | 资源池是否存在、资源池状态是否正常 |
| **Dependencies** | 无 |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，降级至官方文档指导 |

#### 工具 2：model_arts_get_pool_detail

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_get_pool_detail |
| **Function** | 查询指定资源池的详细信息 |
| **Trigger** | 已知资源池名称，需要获取资源池详细状态 |
| **Required Parameters** | `cluster_name`（string，集群名称，UUID格式）、`region`（string，区域 ID） |
| **Optional Parameters** | 无 |
| **Parameter Source** | cluster_name 从 `model_arts_list_os_pools` 返回的 metadata.name 获取；region 从用户输入获取 |
| **Return Fields** | 资源池状态、节点数量、规格信息、网络配置、作业类型 |
| **Evidence Value** | 资源池是否已初始化开发环境、资源池是否正常 |
| **Dependencies** | 需先调用 `model_arts_list_os_pools` 获取 cluster_name |
| **Call Limit** | 3 次/诊断任务（每个资源池最多 1 次） |
| **Fallback** | 若调用失败，使用 `model_arts_list_pool_events` 获取事件信息 |

#### 工具 3：model_arts_list_pool_nodes

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_pool_nodes |
| **Function** | 查询指定资源池的节点列表 |
| **Trigger** | 怀疑节点异常导致 Notebook 创建/启动失败 |
| **Required Parameters** | `cluster_name`（string，UUID格式）、`region`（string） |
| **Optional Parameters** | `label_selector`（K8s标签选择器）、`resource_version`（默认0） |
| **Parameter Source** | cluster_name 从资源池列表获取；region 从用户输入获取 |
| **Return Fields** | 节点名称、节点状态、节点标签（含备机/保留标签） |
| **Evidence Value** | 节点是否可用、是否为热备节点、是否已下电 |
| **Dependencies** | 需先确认 cluster_name |
| **Call Limit** | 3 次/诊断任务 |
| **Fallback** | 若调用失败，通过 `model_arts_list_pool_events` 获取节点相关事件 |

**label_selector 用法**：
- `os.modelarts.node/node.backup`：筛选备机节点
- `os.modelarts.node/node.retain`：筛选已替换故障机

#### 工具 4：model_arts_list_pool_workloads

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_pool_workloads |
| **Function** | 查询指定资源池的工作负载列表 |
| **Trigger** | 需要查看资源池上的工作负载情况 |
| **Required Parameters** | `cluster_name`（string，UUID格式）、`region`（string） |
| **Optional Parameters** | `offset`（默认0）、`limit`（默认500）、`sort`（默认create_time）、`ascend`（默认false） |
| **Parameter Source** | cluster_name 从资源池列表获取；region 从用户输入获取 |
| **Return Fields** | 工作负载名称、状态、创建时间 |
| **Evidence Value** | 资源池是否过载、是否有异常工作负载 |
| **Dependencies** | 需先确认 cluster_name |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，跳过工作负载分析 |

#### 工具 5：model_arts_list_pool_events

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_pool_events |
| **Function** | 查询指定资源池的事件列表 |
| **Trigger** | 需要获取资源池事件日志，定位故障事件 |
| **Required Parameters** | `region`（string）、`resource`（string，固定值 "pools"）、`name`（string，集群名称 UUID格式） |
| **Optional Parameters** | `limit`（默认500） |
| **Parameter Source** | region 从用户输入获取；resource 固定 "pools"；name 从资源池列表获取 |
| **Return Fields** | 事件类型、事件原因、事件消息、事件时间 |
| **Evidence Value** | 资源池是否有 Failed/Warning 事件、故障发生时间和原因 |
| **Dependencies** | 需先确认 cluster_name |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，降级至官方文档指导 |

### 1.2 节点详情工具

#### 工具 6：model_arts_get_node_detail

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_get_node_detail |
| **Function** | 查询节点完整 CR 详情 |
| **Trigger** | 节点列表接口未返回 SN 号时，需要获取节点详细信息 |
| **Required Parameters** | `node_name`（string，节点名称）、`region`（string） |
| **Optional Parameters** | `resource_version`（默认0） |
| **Parameter Source** | node_name 从 `model_arts_list_pool_nodes` 返回的 metadata.name 获取 |
| **Return Fields** | 节点完整信息、metadata.labels 中的 SN 号和BMC IP |
| **Evidence Value** | 节点硬件信息、SN 号（os.modelarts.node/series.number）、BMC IP（os.modelarts.node/bmc.ip） |
| **Dependencies** | 需先调用 `model_arts_list_pool_nodes` 获取 node_name |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，使用节点列表接口返回的信息 |

### 1.3 巡检告警工具

#### 工具 7：model_arts_show_om_inspection_alarms

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_show_om_inspection_alarms |
| **Function** | 查询巡检作业告警列表 |
| **Trigger** | 需要获取巡检告警信息辅助诊断 |
| **Required Parameters** | `region`（string）、`job_id`（string，作业ID，32位英文字符数字组合） |
| **Optional Parameters** | `offset`（默认0）、`limit`（默认10）、`business_types`、`alarm_object`、`alarm_level` |
| **Parameter Source** | region 从用户输入获取；job_id 从用户输入或巡检作业列表获取 |
| **Return Fields** | 告警列表、告警级别、告警对象、告警内容 |
| **Evidence Value** | 是否存在影响 Notebook 的告警 |
| **Dependencies** | 需已知巡检作业 job_id |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若无 job_id 则跳过此工具 |

**alarm_level 取值**：
- COMMON：提示
- MEDIUM：一般
- IMPORTANT：重要
- EMERGENCY：紧急

### 1.4 诊断任务工具

#### 工具 8：model_arts_list_om_diagnosis_task

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_om_diagnosis_task |
| **Function** | 查询诊断任务列表 |
| **Trigger** | 需要获取诊断任务列表，查找相关诊断结果 |
| **Required Parameters** | `region`（string） |
| **Optional Parameters** | `offset`（默认0）、`limit`（默认20）、`train_job_id`、`task_name`、`task_status`、`result`、`creator` |
| **Parameter Source** | region 从用户输入获取；train_job_id 从用户输入获取 |
| **Return Fields** | 诊断任务列表、任务ID、任务状态、诊断结果 |
| **Evidence Value** | 是否存在诊断结果为 ABNORMAL 的任务 |
| **Dependencies** | 无 |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，跳过诊断任务分析 |

**task_status 取值**：CREATING / PENDING / RUNNING / SUCCEEDED / FAILED / TIMEOUT 等
**result 取值**：ABNORMAL / NORMAL

#### 工具 9：model_arts_show_om_diagnosis_task_conclusion

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_show_om_diagnosis_task_conclusion |
| **Function** | 获取诊断任务结果概览 |
| **Trigger** | 已知诊断任务 ID，需要获取诊断结论 |
| **Required Parameters** | `region`（string）、`task_id`（string，诊断任务ID） |
| **Optional Parameters** | 无 |
| **Parameter Source** | task_id 从 `model_arts_list_om_diagnosis_task` 返回获取 |
| **Return Fields** | 诊断结论概览 |
| **Evidence Value** | 诊断结论是否指向具体故障原因 |
| **Dependencies** | 需先调用 `model_arts_list_om_diagnosis_task` 获取 task_id |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，使用 `model_arts_show_om_diagnosis_task` 获取详情 |

#### 工具 10：model_arts_show_om_diagnosis_task

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_show_om_diagnosis_task |
| **Function** | 获取诊断任务详情 |
| **Trigger** | 需要获取诊断任务详细信息 |
| **Required Parameters** | `region`（string）、`task_id`（string，诊断任务ID） |
| **Optional Parameters** | 无 |
| **Parameter Source** | task_id 从 `model_arts_list_om_diagnosis_task` 返回获取 |
| **Return Fields** | 诊断任务完整详情 |
| **Evidence Value** | 诊断任务详细信息 |
| **Dependencies** | 需先调用 `model_arts_list_om_diagnosis_task` 获取 task_id |
| **Call Limit** | 2 次/诊断任务 |
| **Fallback** | 若调用失败，降级至官方文档指导 |

### 1.5 CCE 集群工具

#### 工具 11：model_arts_get_cluster_detail

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_get_cluster_detail |
| **Function** | 通过资源池名称获取 CCE 集群详情 |
| **Trigger** | 需要获取底层 CCE 集群信息 |
| **Required Parameters** | `region`（string）、`label_selector`（string，格式：`os.modelarts.pool={集群UUID}`） |
| **Optional Parameters** | 无 |
| **Parameter Source** | region 从用户输入获取；label_selector 使用 `os.modelarts.pool={cluster_name}` 格式 |
| **Return Fields** | CCE 集群详情、集群状态 |
| **Evidence Value** | 底层 CCE 集群是否正常 |
| **Dependencies** | 需先确认 cluster_name |
| **Call Limit** | 1 次/诊断任务 |
| **Fallback** | 若调用失败，跳过 CCE 集群分析 |

### 1.6 存储诊断工具

#### 工具 12：model_arts_list_om_store_diagnosis_jobs

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_om_store_diagnosis_jobs |
| **Function** | 查询存储诊断作业列表 |
| **Trigger** | 怀疑存储问题导致 Notebook 故障 |
| **Required Parameters** | `region`（string） |
| **Optional Parameters** | `offset`（默认0）、`limit`（默认20）、`job_id`、`name`、`result`、`creator` |
| **Parameter Source** | region 从用户输入获取 |
| **Return Fields** | 存储诊断作业列表、诊断结果 |
| **Evidence Value** | 是否存在存储异常 |
| **Dependencies** | 无 |
| **Call Limit** | 1 次/诊断任务 |
| **Fallback** | 若调用失败，跳过存储诊断 |

### 1.7 网络诊断工具

#### 工具 13：model_arts_list_om_network_diagnosis_job_root_causes

| 字段 | 内容 |
|------|------|
| **Tool Name** | model_arts_list_om_network_diagnosis_job_root_causes |
| **Function** | 查询网络诊断作业根因 |
| **Trigger** | 怀疑网络问题导致 Notebook 故障 |
| **Required Parameters** | `region`（string）、`job_id`（string，网络诊断作业ID） |
| **Optional Parameters** | `offset`（默认0）、`limit`（默认20）、`direction`、`failure_mode`、`root_cause_object` |
| **Parameter Source** | region 从用户输入获取；job_id 从用户输入获取 |
| **Return Fields** | 网络诊断根因列表、根因方向、故障模式 |
| **Evidence Value** | 是否存在网络连通性问题 |
| **Dependencies** | 需已知网络诊断作业 job_id |
| **Call Limit** | 1 次/诊断任务 |
| **Fallback** | 若无 job_id 则跳过此工具 |

## 二、MCP 数据流设计

### 2.1 标准诊断数据流

```
用户输入（region + 问题描述）
    │
    ▼
model_arts_list_os_pools（region）
    │ → 返回资源池列表
    │ → 提取 cluster_name（metadata.name）
    ▼
model_arts_get_pool_detail（cluster_name, region）
    │ → 返回资源池详情
    │ → 检查资源池状态、作业类型
    ▼
model_arts_list_pool_nodes（cluster_name, region）
    │ → 返回节点列表
    │ → 检查节点状态、热备标签
    ├── 节点异常 → model_arts_get_node_detail（node_name, region）
    │                 → 获取节点硬件信息
    │
    ▼
model_arts_list_pool_events（region, "pools", cluster_name）
    │ → 返回事件列表
    │ → 提取 Failed/Warning 事件
    ▼
model_arts_show_om_inspection_alarms（region, job_id）
    │ → 返回告警列表
    │ → 检查影响 Notebook 的告警
    ▼
model_arts_list_om_diagnosis_task（region, ...）
    │ → 返回诊断任务列表
    │ → 提取 task_id
    ▼
model_arts_show_om_diagnosis_task_conclusion（region, task_id）
    │ → 返回诊断结论
    │ → 确认故障根因
    ▼
输出诊断结论 + 解决方案
```

### 2.2 条件调用规则

| 条件 | 调用工具 | 目的 |
|------|---------|------|
| 需要定位资源池 | model_arts_list_os_pools | 获取资源池列表 |
| 已知资源池名称 | model_arts_get_pool_detail | 确认资源池状态 |
| 怀疑节点异常 | model_arts_list_pool_nodes | 检查节点状态 |
| 节点列表缺少 SN | model_arts_get_node_detail | 获取节点详情 |
| 需要事件证据 | model_arts_list_pool_events | 获取故障事件 |
| 需要告警信息 | model_arts_show_om_inspection_alarms | 获取巡检告警 |
| 需要诊断结论 | model_arts_list_om_diagnosis_task → model_arts_show_om_diagnosis_task_conclusion | 获取诊断结果 |
| 怀疑存储问题 | model_arts_list_om_store_diagnosis_jobs | 检查存储诊断 |
| 怀疑网络问题 | model_arts_list_om_network_diagnosis_job_root_causes | 检查网络根因 |
| 需要 CCE 集群信息 | model_arts_get_cluster_detail | 获取底层集群状态 |
| 需要工作负载信息 | model_arts_list_pool_workloads | 检查工作负载 |

### 2.3 返回结果处理规则

| 返回状态 | 处理方式 |
|---------|---------|
| 成功且有效 | 提取证据并推进诊断 |
| 成功但结果为空 | 判断是否存在资源定位、时间范围或数据缺失问题 |
| 参数错误 | 修正参数后在预算内有限重试 |
| 权限不足 | 停止相关查询，进入安全降级或人工升级 |
| 超时或不可用 | 依据重试规则处理，最多重试 1 次 |
| 返回冲突 | 核对时间、资源范围及字段含义 |

**重要**：工具返回为空不等于资源正常。工具调用失败不等于客户资源故障。

## 三、调用异常处理

### 3.1 常见异常及处理

| 异常类型 | 处理方式 |
|---------|---------|
| region 参数错误 | 向用户确认正确的 region ID |
| cluster_name 格式错误 | 确认使用 UUID 格式而非简写名称 |
| 工具返回空列表 | 检查参数是否正确，确认资源是否存在 |
| 权限不足 | 告知用户需要相应权限，降级至文档指导 |
| 工具超时 | 最多重试 1 次，仍失败则降级 |
| 工具不可用 | 使用替代工具或官方文档 |

### 3.2 降级策略

当 MCP 工具无法提供有效证据时，按以下顺序降级：

1. **第一级降级**：使用其他可用 MCP 工具替代
2. **第二级降级**：使用官方文档和已知故障模式进行诊断
3. **第三级降级**：提供通用排查建议并建议升级技术支持

## 四、参数格式说明

### 4.1 region 格式

region 使用华为云区域 ID，常见值：
- `cn-north-7`：华北-北京四
- `cn-north-4`：华北-北京一
- `cn-south-1`：华南-广州
- `cn-east-3`：华东-上海一
- `cn-southwest-2`：西南-贵阳一

### 4.2 cluster_name 格式

cluster_name 必须使用 metadata.name 的 UUID 格式，非简写资源池名称。
例如：`os-pool-xxxxx-xxxxx-xxxxx-xxxxx`

### 4.3 label_selector 格式

K8s 标签选择器格式：
- 资源池过滤：`os.modelarts.pool={集群UUID}`
- 备机节点：`os.modelarts.node/node.backup`
- 已替换故障机：`os.modelarts.node/node.retain`
