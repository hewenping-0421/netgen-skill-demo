# 常见配置模式

## 目录
- VLAN + 端口配置
- 三层网关配置
- 静态路由配置
- OSPF 路由配置
- ACL 访问控制
- NAT 配置
- 安全配置

---

## 1. VLAN + 端口配置

### 场景
创建 VLAN 并将指定端口划入该 VLAN。

### 关键要素
- **VLAN ID**：范围 1-4094
- **端口编号格式**：
  - Cisco：`GigabitEthernet0/1`（无空格）
  - Huawei：`GigabitEthernet 0/0/1`（有空格）
- **端口范围**：
  - Cisco：`interface range Gig0/1 - 5`
  - Huawei：`interface Range GigabitEthernet 0/0/1 to GigabitEthernet 0/0/5`

---

## 2. 三层网关配置

### 场景
为 VLAN 配置三层网关 IP。

### Cisco
```cisco
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

### Huawei
```huawei
interface Vlanif 20
 ip address 192.168.20.1 24
 quit
```

### 注意点
- 三层交换机需要启用 IP 路由（Huawei 需要 `ip routing`）
- 管理 VLAN 通常使用 VLAN 1

---

## 3. 静态路由配置

### 场景
配置手动路由或默认路由。

### 命令格式
| 厂商 | 命令 |
|------|------|
| Cisco | `ip route <网段> <掩码> <下一跳>` |
| Huawei | `ip route-static <网段> <掩码> <下一跳>` |

### 默认路由
- 目标网段：`0.0.0.0`
- 子网掩码：`0.0.0.0`

---

## 4. OSPF 路由配置

### 场景
配置 OSPF 动态路由。

### 关键点
- **进程号**：本地有效，可自定义
- **Router-ID**：建议使用手动指定
- **网络宣告**：使用反掩码（wildcard mask）
- **区域**：Area 0 为骨干区域

### 反掩码对照
| 子网掩码 | 反掩码 |
|---------|--------|
| 255.255.255.0 (/24) | 0.0.0.255 |
| 255.255.0.0 (/16) | 0.0.0.255 |
| 255.255.255.192 (/26) | 0.0.0.63 |

---

## 5. ACL 访问控制

### 场景
限制特定流量访问。

### ACL 编号范围
| 类型 | Cisco | Huawei |
|------|-------|--------|
| 基本 ACL | 10-99 | 2000-2999 |
| 扩展 ACL | 100-199 | 3000-3999 |

### 应用方向
- `in` / `inbound`：入方向
- `out` / `outbound`：出方向

---

## 6. NAT 配置

### PAT（端口地址转换）
- Cisco：`ip nat inside source list <ACL> interface <接口> overload`
- Huawei：`nat outbound <ACL> interface <接口>`

### 静态 NAT
- Cisco：`ip nat inside source static <内网IP> <公网IP>`
- Huawei：`nat static global <公网IP> inside <内网IP>`

---

## 7. 安全配置

### SSH 配置
需要：
1. 配置域名
2. 生成 RSA 密钥
3. 创建本地用户
4. 配置 VTY 线路

### 端口安全
- 限制 MAC 地址数量
- 违规处理方式：shutdown / protect / restrict

---

## 常见错误与排查

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| VLAN 无法通信 | 未配置 Trunk | 检查交换机间链路配置 |
| SVI 无 IP | 接口未启用 | 添加 `no shutdown` |
| OSPF 邻居 Up 不了 | 区域不匹配 | 检查 area 配置 |
| ACL 不生效 | 未应用到接口 | 确认 `ip access-group` 或 `traffic-filter` |
| 端口范围报错 | 语法错误 | 检查空格和关键词 |
