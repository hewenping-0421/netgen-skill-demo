# Cisco IOS 命令速查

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

```cisco
enable                              ! 进入特权模式
configure terminal                   ! 进入全局配置模式
hostname SW1                         ! 设置设备名称
!
! 配置管理 IP（三层交换机）
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
! 配置默认网关
ip default-gateway 192.168.1.1
```

---

## VLAN 配置

### 创建 VLAN
```cisco
! 单个 VLAN
vlan 20
 name STUDENT
!
! 批量 VLAN
vlan 10,20,30,40
 name USERS
 name STUDENT
 name TEACHER
 name GUEST
!
! 删除 VLAN
no vlan 20
```

---

## 端口配置

### Access 端口
```cisco
! 单个端口
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 20
 no shutdown
!
! 批量端口（连续）
interface range GigabitEthernet0/1 - 24
 switchport mode access
 switchport access vlan 20
 no shutdown
!
! 批量端口（不连续）
interface range Gig0/1 , Gig0/3 , Gig0/5
 switchport mode access
 switchport access vlan 20
```

### Trunk 端口
```cisco
interface GigabitEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
 switchport trunk native vlan 99
!
! 允许所有 VLAN（不推荐生产环境）
switchport trunk allowed vlan all
```

---

## 路由配置

### 静态路由
```cisco
! 静态路由
ip route 10.0.0.0 255.0.0.0 192.168.1.2
!
! 默认路由
ip route 0.0.0.0 0.0.0.0 192.168.1.1
!
! 浮动静态路由（备用）
ip route 10.0.0.0 255.0.0.0 192.168.1.2 10
ip route 10.0.0.0 255.0.0.0 192.168.2.2 20
```

### OSPF
```cisco
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.255 area 0
!
! 被动接口（不发送 OSPF 邻居）
passive-interface Vlan10
```

### EIGRP
```cisco
router eigrp 100
 network 192.168.0.0
 no auto-summary
```

---

## ACL 配置

### 标准 ACL（基于源 IP）
```cisco
! 创建 ACL
access-list 10 permit 192.168.1.0 0.0.0.255
access-list 10 deny any
!
! 应用到接口
interface GigabitEthernet0/1
 ip access-group 10 in
```

### 扩展 ACL（基于源/目的 IP、协议、端口）
```cisco
! 创建扩展 ACL
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 80
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 443
access-list 100 deny ip any any
!
! 应用到接口
interface GigabitEthernet0/1
 ip access-group 100 in
```

### ACL 常用端口号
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

### PAT（端口地址转换）
```cisco
! 定义内网访问范围
access-list 10 permit 192.168.1.0 0.0.0.255
!
! 配置 NAT
ip nat inside source list 10 interface GigabitEthernet0/0 overload
!
! 标记接口
interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1
 ip nat inside
```

### 静态 NAT
```cisco
ip nat inside source static 192.168.1.10 203.0.113.10
```

---

## 安全配置

### SSH 配置
```cisco
! 配置域名
ip domain-name example.com
!
! 生成密钥
crypto key generate rsa modulus 2048
!
! 配置 VTY 线路
line vty 0 15
 transport input ssh
 login local
!
! 创建本地用户
username admin secret Admin@123
```

### 端口安全
```cisco
interface GigabitEthernet0/1
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
```

---

## 验证命令

```cisco
! VLAN 相关
show vlan brief
show vlan id 20
!
! 端口相关
show interfaces status
show interfaces GigabitEthernet0/1 switchport
!
! 路由相关
show ip route
show ip route static
show ip route ospf
!
! ACL 相关
show access-lists
show ip access-lists
!
! NAT 相关
show ip nat translations
show ip nat statistics
!
! OSPF 相关
show ip ospf neighbor
show ip ospf interface
!
! 保存配置
write memory
copy running-config startup-config
```
