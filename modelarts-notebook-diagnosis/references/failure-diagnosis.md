# 创建/启动失败根因定位与解决方案

> 本文件基于华为云官方文档精炼，所有错误码和解决方案以官方文档为准。

## 一、创建失败诊断

### 1.1 错误码速查表

| 错误码 | 错误信息 | 根因 | 解决方案 |
|--------|---------|------|---------|
| ModelArts.0113 | Quota: {} is exhausted | Notebook 配额耗尽（上限10个） | 删除不用的 Notebook 实例；配额不支持调整 |
| ModelArts.0118 | QuotaInsufficient | 资源使用超过配额限制 | 释放未使用资源；申请扩大 ECS/EVS 配额 |
| ModelArts.6316 | The param 'storage' is needed | 创建实例缺少 storage 参数 | 增加 storage 参数 |
| ModelArts.6317 | The 'path' parameter is required | 创建实例缺少 path 参数 | 增加 path 参数 |
| ModelArts.6318 | The param 'path' needs to end with / | path 参数格式错误 | 确保 path 以 "/" 结尾 |
| ModelArts.6319 | There is no ak/sk in the global settings | 未配置 AK/SK | 在全局配置中添加正确的 AK/SK |
| ModelArts.6320 | Access obs error | 访问 OBS 错误 | 确认 OBS 路径正确且与 ModelArts 同区域 |
| ModelArts.6323 | The flavor is not supported | 规格不支持 | 检查 flavor 配置是否正确 |
| ModelArts.6324 | This location type is not supported | 存储类型不支持 | 检查存储类型配置 |
| ModelArts.6333 | The notebook is being restored | 实例过负载故障 | 刷新页面等待恢复；减少内存占用或升级规格 |
| ModelArts.6334 | Invalid value for name or description | description 参数非法 | 检查 description 参数，不能包含 `&<>"'/` |
| ModelArts.6353 | Failed to verify the AK/SK | AK/SK 验证失败 | 在全局配置中添加正确的 AK/SK |
| ModelArts.6354 | The AK/SK do not belong to the user | AK/SK 不属于该用户 | 添加当前用户的 AK/SK |
| ModelArts.6355 | The resource is initializing | 专属资源池资源初始化中 | 等待初始化完成后重试 |
| ModelArts.6357 | The operation is not allowed | 操作不被允许（实例状态冲突） | 稍后重试 |
| ModelArts.6358 | The path parameter is incorrect | OBS path 不能是桶根目录 | 使用 OBS 桶内具体目录路径 |
| ModelArts.6360 | Failed to start due to insufficient resources | 后台资源不足 | 稍后重试或使用专属资源池 |
| ModelArts.6361 | ModelArts internal service error | 内部服务错误 | 联系技术支持提工单 |
| ModelArts.6371 | Notebooks support only Standard Storage Class OBS | OBS 桶类型非标准 | 使用标准类型 OBS 桶 |
| ModelArts.6376 | Please make sure agency exists | IAM 委托不存在 | 确认 IAM 委托存在 |
| ModelArts.6379 | No IAM agency created in Settings | 全局配置未创建委托 | 在全局配置中创建 IAM 委托 |
| ModelArts.6528 | No EVS available | EVS 盘售罄 | 稍后重试或联系技术支持 |
| ModelArts.6716 | The specified flavor is already sold out | 指定规格已售罄 | 选择其他规格、空闲时间重试或使用专属资源池 |
| ModelArts.6967 | The dew secret is empty | DEW 密钥校验失败 | 重新挂载对应的 OBS 桶 |

### 1.2 创建失败诊断决策树

```
创建失败
    ├── 有明确错误码？
    │   ├── ModelArts.0113 → 配额超限 → 删除多余实例
    │   ├── ModelArts.6319/6353/6354 → AK/SK 问题 → 全局配置添加 AK/SK
    │   ├── ModelArts.6379/6376 → 委托问题 → 全局配置创建委托
    │   ├── ModelArts.6316/6317/6318/6358 → 存储参数问题 → 修正参数
    │   ├── ModelArts.6323 → 规格不支持 → 检查规格配置
    │   ├── ModelArts.6324/6371 → 存储类型问题 → 使用支持的存储类型
    │   ├── ModelArts.6716 → 规格售罄 → 更换规格或专属资源池
    │   ├── ModelArts.6360 → 后台资源不足 → 稍后重试
    │   ├── ModelArts.6528 → EVS 售罄 → 稍后重试
    │   ├── ModelArts.6361 → 内部服务错误 → 升级技术支持
    │   ├── ModelArts.6967 → DEW 密钥问题 → 重新挂载 OBS
    │   └── 其他 → 查阅官方文档或升级
    │
    └── 无明确错误码？
        ├── 检查账号状态 → 欠费？冻结？未实名认证？
        ├── 检查全局配置 → AK/SK？委托？
        ├── 检查区域一致性 → ModelArts 与 OBS 同区域？
        ├── 检查资源池 → 专属资源池已初始化？热备节点？
        ├── 检查镜像 → 驱动匹配？自定义镜像规范？
        ├── 检查存储 → 类型兼容？OBS 桶标准类型？
        └── 检查网络 → VPC/子网/安全组存在？
```

### 1.3 创建失败常见场景详解

#### 场景 A：专属资源池未初始化

| 项目 | 内容 |
|------|------|
| **现象** | 已购买专属资源池但创建 Notebook 时无法选择，提示"未初始化开发环境" |
| **根因** | 专属资源池未设置"开发环境"作业类型 |
| **解决方案** | 进入"专属资源池"页面 → "更多 > 设置作业类型" → 勾选"开发环境" → 等待状态变为"已启用" |
| **MCP 验证** | 调用 `model_arts_list_os_pools` 确认资源池存在，`model_arts_get_pool_detail` 确认状态 |
| **文档** | https://support.huaweicloud.com/trouble-modelarts/modelarts_13_0288.html |

#### 场景 B：AK/SK 未配置

| 项目 | 内容 |
|------|------|
| **现象** | 创建时报 ModelArts.6319 / ModelArts.6353 / ModelArts.6354 |
| **根因** | 全局配置中未配置 AK/SK 或 AK/SK 错误 |
| **解决方案** | ModelArts 控制台 → 全局配置 → 添加正确的 AK/SK → 重新创建 |
| **文档** | https://support.huaweicloud.com/qs-modelarts/modelarts_06_0006.html |

#### 场景 C：委托未创建

| 项目 | 内容 |
|------|------|
| **现象** | 创建时报 ModelArts.6379 |
| **根因** | 全局配置中未创建 IAM 委托 |
| **解决方案** | ModelArts 控制台 → 全局配置 → 创建委托 → 重新创建 |
| **文档** | https://support.huaweicloud.com/permission-modelarts/modelarts_24_0085.html |

#### 场景 D：规格与存储不兼容

| 项目 | 内容 |
|------|------|
| **现象** | 创建挂载 EVS 的 Notebook 失败 |
| **根因** | Snt9b2x / D310P-300 单卡规格不支持 EVS；A5 规格不支持 EVS |
| **解决方案** | 更换存储类型为 OBS 或 SFS Turbo，或更换实例规格 |
| **文档** | https://support.huaweicloud.com/productdesc-modelarts/modelarts_01_0062.html |

#### 场景 E：配额超限

| 项目 | 内容 |
|------|------|
| **现象** | 创建报 ModelArts.0113 或 ModelArts.0118 |
| **根因** | Notebook 实例数量超过上限（10个）或资源配额超限 |
| **解决方案** | 删除不用的 Notebook 实例（配额不支持调整）；释放未使用的 ECS/EVS 资源；申请扩大配额 |
| **文档** | https://support.huaweicloud.com/productdesc-modelarts/modelarts_01_0018.html |

## 二、启动失败诊断

### 2.1 启动失败诊断决策树

```
启动失败
    ├── 有明确错误码？
    │   ├── ModelArts.6716 → 规格售罄 → 更换规格/专属资源池/空闲重试
    │   ├── ModelArts.6360 → 后台资源不足 → 稍后重试/专属资源池
    │   ├── ModelArts.6528 → EVS 盘售罄 → 稍后重试
    │   ├── ModelArts.6967 → DEW 密钥校验失败 → 重新挂载 OBS 桶
    │   ├── ModelArts.6355 → 资源初始化中 → 等待完成
    │   ├── ModelArts.6357 → 操作冲突 → 稍后重试
    │   ├── ModelArts.6361 → 内部服务错误 → 升级技术支持
    │   └── 其他 → 查阅官方文档
    │
    └── 无明确错误码？
        ├── 检查账号欠费 → 费用中心查看余额
        ├── 检查账号冻结 → 解冻后重试
        ├── 检查资源池节点 → MCP 查询节点状态
        │   ├── 节点不可用 → 重启/替换节点
        │   ├── 热备节点 → 关闭热备
        │   └── 节点下电 → 上电
        ├── 检查镜像 → OS 版本匹配？权限 750？
        ├── 检查 EVS → 文件系统损坏？fsck 修复
        └── 检查资源池缩容 → 缩容影响？
```

### 2.2 启动失败常见场景详解

#### 场景 F：资源规格售罄

| 项目 | 内容 |
|------|------|
| **现象** | ModelArts.6716: The specified flavor is already sold out |
| **根因** | 公共资源池所选规格资源不足 |
| **解决方案** | 1. 选择其他可用规格；2. 在空闲时段重试；3. 使用专属资源池 |
| **MCP 验证** | 调用 `model_arts_list_os_pools` 查看资源池状态 |

#### 场景 G：自定义镜像权限错误

| 项目 | 内容 |
|------|------|
| **现象** | CrashLoopBackOff: back-off 5m0s restarting failed container |
| **根因** | `/home/ma-user` 目录权限为 777（应为 750） |
| **解决方案** | 修改 Dockerfile：`USER root; RUN chmod -R 750 /home/ma-user` → 重新构建并保存镜像 → 变更镜像后重启 |
| **文档** | https://support.huaweicloud.com/docker-modelarts/docker-modelarts_6024.html |

#### 场景 H：EVS 磁盘文件系统损坏

| 项目 | 内容 |
|------|------|
| **现象** | contains a file system with errors |
| **根因** | EVS 磁盘文件系统损坏 |
| **解决方案** | 登录节点执行 `fsck -y /dev/sda` 修复文件系统，然后重新启动 Notebook |
| **文档** | https://support.huaweicloud.com/intl/zh-cn/cce_faq/cce_faq_00200.html |

#### 场景 I：热备节点限制

| 项目 | 内容 |
|------|------|
| **现象** | 专属资源池节点为热备节点，Notebook 启动失败 |
| **根因** | 热备节点不支持运行 Notebook 实例 |
| **解决方案** | 进入专属资源池管理 → 找到对应节点 → 关闭热备节点设置 → 重新启动 |
| **MCP 验证** | 调用 `model_arts_list_pool_nodes`，检查节点 label 是否包含 `os.modelarts.node/node.backup` |

#### 场景 J：账号欠费/冻结

| 项目 | 内容 |
|------|------|
| **现象** | 启动失败，无明确错误码，或资源售罄但日志显示 FROZEN 状态 |
| **根因** | 账号欠费或被冻结 |
| **解决方案** | 登录华为云控制台 → 费用中心 → 充值/解冻 → 重新启动实例 |

#### 场景 K：DEW 密钥校验失败

| 项目 | 内容 |
|------|------|
| **现象** | ModelArts.6967: The dew secret is empty |
| **根因** | 跨物理资源池启动时 OBS 挂载信息校验不通过 |
| **解决方案** | 重新挂载对应的 OBS 桶 → 重新启动实例 |

## 三、运行异常诊断

### 3.1 运行异常速查表

| 异常现象 | 根因 | 解决方案 |
|---------|------|---------|
| **磁盘空间已满** | `No Space left on Device` 或 `Disk quota exceeded` | 清理回收站；EVS 可扩容存储（只能增不能减） |
| **Kernel Restart** | 资源使用率超过限制（常见内存占用满） | 减少 batch_size 等参数；更换更高规格资源 |
| **ModelArts.6333** | 实例过负载（常见内存占用满） | 刷新页面等待自动恢复；更换更高规格或减少内存占用 |
| **无法执行 npu-smi/nvidia-smi** | 驱动异常、节点问题 | 联系技术支持排查节点 |
| **MoXing 拷贝报 403** | 全局配置中 AK/SK 已被删除 | 重新生成 AK/SK 并在全局配置中授权 |
| **NoSuchBucket 报错** | OBS 桶不存在或跨区域 | 检查 OBS 桶信息正确性及与 ModelArts 同区域 |
| **JupyterLab 404 / ipynb 无法加载** | Chrome 浏览器 SameSite 限制 | `chrome://flags` → 搜索 "samesite" → 设为 "Disabled" |
| **Python 依赖安装超时** | 网络问题或包不存在 | 检查网络；更换 pip 源 |
| **wget 下载跨区域 OBS 超时** | 跨区域走外网，默认环境变量走内网 | 修改环境变量 |
| **matplotlib 导入 hang 住** | 容器内无 X11 环境 | 在代码头部设置 `matplotlib.use('Agg')` |
| **CUDA/驱动不匹配** | 镜像 CUDA 版本与节点驱动不匹配 | 执行 `nvcc -V` 和 `nvidia-smi` 对照；选择匹配镜像 |
| **CANN 版本不匹配** | CANN 版本与 NPU 驱动不匹配 | 升级 CANN 或更换匹配镜像 |
| **CLOSE_WAIT 问题** | 连接未正确关闭 | 参考 Notebook 实例 CLOSE_WAIT 问题自查文档 |
| **高 IO/高 CPU/高内存导致容器崩溃** | Notebook 不适合执行重型训练 | 将训练任务迁移至训练平台执行 |

### 3.2 运行异常排查步骤

```
1. 收集信息：Notebook ID + 错误截图 + 错误码
2. 确认实例状态：运行中 / 运行错误
3. 查看日志：通过实例详情页查看事件信息和失败原因
4. 资源监控：查看 CPU 使用率、内存使用率、GPU 使用率、磁盘使用率
5. 根因定位：根据错误码或现象匹配故障分支
6. 解决方案：执行对应处理步骤
```

### 3.3 镜像/驱动匹配诊断

**三层依赖栈模型**：
```
基础镜像层（OS + 驱动）
    ↕ 严格版本绑定
框架层（PyTorch/TensorFlow 版本）
    ↕ 严格版本绑定
用户代码层（requirements.txt + 自定义包）
```

**排查步骤**：
1. 远程登录 Notebook → 执行 `nvcc -V` 查看镜像 CUDA 版本
2. 执行 `nvidia-smi` 查看 GPU 驱动版本
3. 对照 ModelArts 镜像兼容性矩阵
4. 确认 cuDNN 版本：`python -c "import torch; print(torch.backends.cudnn.version())"`

**核心原则**：镜像不是越新越好，而是与本地环境"最小公分母"越接近越好。

## 四、资源池节点故障处理

### 4.1 节点故障诊断

通过 MCP 工具诊断节点故障：

```
1. model_arts_list_pool_nodes（cluster_name, region）
   → 检查节点状态：可用 / 不可用 / 热备 / 下电
   → 检查节点标签：os.modelarts.node/node.backup（备机）

2. model_arts_get_node_detail（node_name, region）
   → 获取节点完整 CR 详情
   → 提取 SN 号和 BMC IP 信息

3. model_arts_list_pool_events（region, resource="pools", name=cluster_name）
   → 查询资源池事件，定位节点故障事件
```

### 4.2 节点故障处理方案

| 故障类型 | 处理方式 | 注意事项 |
|---------|---------|---------|
| 节点不可用 | 重启节点（首选） | 仅"可用"或"不可用"状态可重启 |
| 重启无效 | 替换节点（删除故障节点，资源池自动补充） | 删除前确认无运行中的任务 |
| 热备节点 | 关闭热备设置 | 关闭后节点可运行 Notebook |
| 节点下电 | 给节点上电 | 上电后组件自动恢复 |
| 驱动升级中 | 等待升级完成 | 升级期间无法重启节点 |

## 五、官方文档参考

| 文档名称 | 链接 |
|---------|------|
| 创建 Notebook 实例 | https://support.huaweicloud.com/devtool-modelarts/devtool-modelarts_3495.html |
| 功能约束与限制 | https://support.huaweicloud.com/productdesc-modelarts/modelarts_01_0062.html |
| 自定义镜像故障排除 | https://support.huaweicloud.com/docker-modelarts/docker-modelarts_6024.html |
| ModelArts.6333 错误处理 | https://support.huaweicloud.com/trouble-modelarts/modelarts_13_0042.html |
| 资源池创建失败解决 | https://support.huaweicloud.com/trouble-modelarts/modelarts_13_0288.html |
| Notebook 常见问题 FAQ | https://support.huaweicloud.com/modelarts_faq/modelarts_05_0020.html |
| 重装的包与镜像 CUDA 版本不匹配 | https://support.huaweicloud.com/trouble-modelarts/modelarts_trouble_0047.html |
| 创建后无法打开页面 | https://support.huaweicloud.com/intl/zh-cn/trouble-modelarts/modelarts_05_0021.html |
| CCE 磁盘文件系统修复 | https://support.huaweicloud.com/intl/zh-cn/cce_faq/cce_faq_00200.html |
| 委托授权配置 | https://support.huaweicloud.com/permission-modelarts/modelarts_24_0085.html |
| 配额与限制 | https://support.huaweicloud.com/intl/zh-cn/productdesc-modelarts/modelarts_01_0018.html |
| ModelArts 错误码参考 | https://support.huaweicloud.com/api-modelarts/modelarts_03_0095.html |
