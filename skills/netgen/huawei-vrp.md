# Huawei VRP 命令速查

## 目录
- 设备基础配置
- VLAN 配置
- 端口配置
- 路由配置
- ACL 配置
- NAT 配置
- 验证命令

---

## 设备基础配置

```huawei
system-view                                  ! 进入系统视图
sysname SW1                                  ! 设置设备名称
!
! 配置管理 IP
interface Vlanif1
 ip address 192.168.1.2 24
 quit
!
! 配置默认网关
ip route-static 0.0.0.0 0.0.0.0 192.168.1.1
```

---

## VLAN 配置

### 创建 VLAN
```huawei
! 单个 VLAN
vlan 20
 description STUDENT
 quit
!
! 批量 VLAN
vlan batch 10 20 30 40
!
! 批量连续 VLAN
vlan batch 20 to 30
!
! 删除 VLAN
undo vlan 20
```

---

## 端口配置

### Access 端口
```huawei
! 单个端口
interface GigabitEthernet 0/0/1
 port link-type access
 port default vlan 20
 quit
!
! 批量端口
interface Range GigabitEthernet 0/0/1 to GigabitEthernet 0/0/24
 port link-type access
 port default vlan 20
 quit
```

### Trunk 端口
```huawei
interface GigabitEthernet 0/0/24
 port link-type trunk
 port trunk allow-pass vlan 10 20 30 40
 quit
```

### Hybrid 端口（华为特色）
```huawei
interface GigabitEthernet 0/0/1
 port link-type hybrid
 port hybrid vlan 10 untagged
 port hybrid vlan 20 tagged
 quit
```

---

## 路由配置

### 静态路由
```huawei
! 静态路由
ip route-static 10.0.0.0 255.0.0.0 192.168.1.2
!
! 默认路由
ip route-static 0.0.0.0 0.0.0.0 192.168.1.1
!
! 浮动静态路由
ip route-static 10.0.0.0 255.0.0.0 192.168.1.2 preference 60
ip route-static 10.0.0.0 255.0.0.0 192.168.2.2 preference 70
```

### OSPF
```huawei
ospf 1 router-id 1.1.1.1
 area 0
  network 192.168.1.0 0.0.0.255
  network 10.0.0.0 0.0.0.255
 quit
 quit
!
! 被动接口
ospf 1
 area 0
  passive-interface Vlanif10
 quit
 quit
```

### RIP
```huawei
rip 1
 network 192.168.0.0
 network 10.0.0.0
 quit
```

---

## ACL 配置

### 基本 ACL（2000-2999）
```huawei
acl 2000
 rule 5 permit source 192.168.1.0 0.0.0.255
 rule 10 deny source any
 quit
!
! 应用到接口
interface GigabitEthernet 0/0/1
 traffic-filter 2000 inbound
 quit
```

### 高级 ACL（3000-3999）
```huawei
acl 3000
 rule 5 permit tcp source 192.168.1.0 0.0.0.255 destination any port eq 80
 rule 10 permit tcp source 192.168.1.0 0.0.0.255 destination any port eq 443
 rule 15 deny ip source any destination any
 quit
!
! 应用到接口
interface GigabitEthernet 0/0/1
 traffic-filter 3000 inbound
 quit
```

### ACL 常用端口
| 服务 | 端口 |
|------|------|
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| Telnet | 23 |
| DNS | 53 |
| FTP | 21 |

---

## NAT 配置

### NAT Inside/Outside
```huawei
acl 2000
 rule 5 permit source 192.168.1.0 0.0.0.255
 quit
!
nat outbound 2000 alias 1
!
interface GigabitEthernet 0/0/0
 nat outbound 2000
 quit
```

### Easy IP（出接口 NAT）
```huawei
acl 2000
 rule 5 permit source 192.168.1.0 0.0.0.255
 quit
!
nat outbound 2000 interface GigabitEthernet 0/0/1
```

### 静态 NAT
```huawei
nat static global 203.0.113.10 inside 192.168.1.10
```

---

## 安全配置

### SSH 配置
```huawei
aaa
 local-user admin password cipher Admin@123
 local-user admin service-type ssh
 local-user admin level 3
 quit
!
user-interface vty 0 15
 authentication-mode aaa
 protocol inbound ssh
 quit
!
ssh user admin authentication-type password
```

### 端口安全
```huawei
interface GigabitEthernet 0/0/1
 port-security enable
 port-security max-mac-num 2
 port-security protect-action shutdown
 quit
```

---

## 保存配置

```huawei
save
```

---

## 验证命令

```huawei
# VLAN 相关
display vlan 20
display vlan brief
display port vlan

# 端口相关
display interface GigabitEthernet 0/0/1
display port vlan interface GigabitEthernet 0/0/1

# 路由相关
display ip routing-table
display ip routing-table protocol static
display ip routing-table protocol ospf

# ACL 相关
display acl 2000
display traffic-filter applied-record

# NAT 相关
display nat session
display nat static

# OSPF 相关
display ospf peer
display ospf interface

# 保存配置
display current-configuration
display saved-configuration
```
