---
name: netgen
description: 将中文网络需求描述转换为可直接运行的 Cisco/Huawei 配置脚本。支持 VLAN、端口、路由协议、ACL、NAT 等配置。当用户提到"网络配置"、"交换机配置"、"华为配置"、"Cisco配置"、"VLAN配置"、"netgen"时使用。输出带注解的配置脚本、验证命令、风险提示和拓扑说明。
---

# NetGen — 网络配置生成器

## 工作流程

当用户提出网络配置需求时，按以下步骤执行：

### 1. 解析需求

从用户描述中提取关键要素：
- **设备类型**：二层交换机 / 三层交换机 / 路由器
- **厂商**：Cisco / Huawei / 未指定（输出双版本）
- **配置要素**：VLAN、端口、IP、路由协议、ACL、NAT、安全等

### 2. 生成配置脚本

参考 [references/cisco-ios.md](references/cisco-ios.md) 和 [references/huawei-vrp.md](references/huawei-vrp.md)，生成带中文注解的配置脚本。

### 3. 生成验证命令

输出对应的 `show`（Cisco）/ `display`（Huawei）验证命令。

### 4. 分析风险

检查以下风险并列出提示：
- IP 地址冲突（同网段重复）
- VLAN ID 范围（1-4094）
- 端口编号范围
- 路由环路风险
- 配置覆盖风险

### 5. 生成拓扑说明

以表格形式展示设备-端口-VLAN-IP 对应关系。

### 6. 保存配置文件

将配置写入 `.cfg` 文件，命名格式：`netgen-<设备名>-<日期>.cfg`

---

## 输出格式模板

```markdown
## 配置脚本

### Cisco IOS
\`\`\`
! 注解：说明命令用途
命令
\`\`\`

### Huawei VRP
\`\`\`
! 注解：说明命令用途
命令
\`\`\`

## 验证命令
...

## 风险提示
- [ ] 风险项1
- [ ] 风险项2

## 拓扑说明
| 设备 | 端口 | 模式 | VLAN | IP |
|------|------|------|------|-----|
| ...  | ...  | ...  | ...  | ... |
```

---

## 厂商判断规则

| 关键词 | 默认厂商 |
|--------|----------|
| 华为、Huawei、VRP | Huawei |
| Cisco、思科、IOS | Cisco |
| 未指定 | 输出双版本 |

---

## 支持的功能类型

参考 [references/patterns.md](references/patterns.md) 获取详细配置模式：
- VLAN 与端口配置
- 静态路由 / 默认路由
- OSPF / RIP / EIGRP
- ACL 访问控制
- NAT 网络地址转换
- 端口安全 / SSH
