# 场景十五：带宽超限慢/丢包

### 故障排查链路

1. **查EIP带宽监控**：通过getMetricData查询 network_vm_bandwidth_out / network_vm_bandwidth_in（SYS.ECS），确认带宽利用率是否超限
   - 带宽利用率100%超限 → **根因明确**：带宽超限导致丢包/断连/慢
2. **查Agent监控**：若已安装Agent，查询 net_bitRecv / net_bitSent（AGT.ECS）获取细粒度带宽数据
3. **查丢包指标**：查询 net_dropin / net_dropout（AGT.ECS）确认丢包率
4. **查TCP重传**：查询 net_tcp_retrans（AGT.ECS）确认TCP重传率，高重传率说明网络质量差
5. **查CPU/内存负载**：查询 cpu_util（SYS.ECS）或 cpu_usage / mem_usedPercent（AGT.ECS），排除主机资源瓶颈
6. **登录OS排查带宽占用进程**：Linux用 `nethogs` / `iftop`，Windows用资源监视器查看占用带宽的进程
7. **建议提升带宽**：确认带宽不足后，建议客户在控制台提升EIP带宽上限

### 常见问题与回复要点

- **带宽利用率100%导致丢包**：带宽超限时超出部分流量会被丢弃，导致丢包/断连/慢
- **带宽不足**：需提升EIP带宽上限，按需计费可在线变更
- **排查带宽占用进程**：登录服务器用nethogs/iftop查看哪个进程占用带宽
- **带宽超限+端口未放通组合问题**：需同时解决带宽超限和端口放通问题

### 搜索关键词

- **搜索关键词**：`ECS 带宽超限 丢包 {具体问题}` / `ECS 带宽利用率 监控` / `EIP 带宽 提升`
