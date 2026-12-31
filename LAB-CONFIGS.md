# Lab Configurations — Aditya Mishra

Key configuration for each lab in this repository. Full topology is in the .pkt file and screenshot of the same name.

## 1. Normal NAT Lab
File: `01-normal-nat-lab.pkt`
Private LAN IPs are translated to a public IP so LAN devices can reach the internet (permit any source).
```
access-list 1 permit any
ip nat inside source list 1 interface GigabitEthernet0/1 overload
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
```

## 2. NAT with ACL (Permit Specific IP)
File: `02-nat-acl-permit-specific-ip.pkt`
Only the specific permitted IP/network is allowed for NAT; other traffic is not translated.
```
access-list 1 permit host 192.168.1.10
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

## 3. Double NAT Lab
File: `03-double-nat-lab.pkt`
NAT is performed two times: first at the LAN router, then again at the next router towards the ISP.

## 4. Dual ISP Failover Lab
File: `04-dual-isp-failover-lab.pkt`
Two routers work as two ISPs. If the primary ISP goes down, internet is accessed from the secondary router by changing the default gateway/default route.
```
ip route 0.0.0.0 0.0.0.0 <primary-isp-next-hop>
ip route 0.0.0.0 0.0.0.0 <secondary-isp-next-hop> 10
```

## 5. Router-on-a-Stick (Inter-VLAN Routing)
File: `05-router-on-a-stick-inter-vlan.pkt`
One router interface with sub-interfaces routes between VLANs. DHCP pools give automatic IP per VLAN.
```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
interface GigabitEthernet0/0
 no ip address
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

## 6. Switch Configuration Lab
File: `06-switch-configuration-lab.pkt`
Basic switch configuration with router and PCs: VLAN creation, access ports, trunk port.
```
vlan 10
 name SALES
vlan 20
 name IT
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface GigabitEthernet0/1
 switchport mode trunk
```

## 7-8. Multi-Router Switch Networks
Files: `07-multi-router-switch-network-2.pkt`, `08-multi-router-switch-network-3.pkt`
End-to-end connectivity between multiple routers and switches using static and default routes.
```
ip route <destination-network> <mask> <next-hop>
ip route 0.0.0.0 0.0.0.0 <next-hop>
show ip route
```

## 9-12. Multilayer Switch Labs
Files: `09-multilayer-switch-network.pkt`, `10-multilayer-switch-lab-1-1.pkt`, `11-multilayer-switch-lab-2-1.pkt`, `12-multilayer-switch-lab-3-1.pkt`
L2 switch used as L3: SVI per VLAN with IP routing enabled, connecting different networks with VLANs, end-to-end connectivity without trunk where required.
```
ip routing
vlan 10
vlan 20
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

## 13. ISP Routing Lab
File: `13-isp-routing-lab.pkt`
LAN networks reach the ISP router through intermediate routers using static/default routes and NAT at the edge.

## Verification Commands
```
show ip route
show ip nat translations
show vlan brief
show interfaces trunk
show ip dhcp binding
ping <destination-ip>
```
