# Cisco Packet Tracer Labs — Ready Config Pack
**Aditya Mishra** | Apni `.pkt` file khud banane ke liye ready commands

> Har lab mein pehle topology banao, phir commands copy-paste karo, ping se verify karo, phir File > Save As karke `.pkt` save karo.

---

## Lab 1: VLAN Configuration
**Topology:** 1 Switch, 4 PC (PC1-PC2 VLAN 10, PC3-PC4 VLAN 20)
**IP:** PC1 192.168.10.11, PC2 192.168.10.12, PC3 192.168.20.11, PC4 192.168.20.12 (mask 255.255.255.0)

Switch par:
```
enable
configure terminal
vlan 10
name SALES
exit
vlan 20
name IT
exit
interface range fa0/1-2
switchport mode access
switchport access vlan 10
exit
interface range fa0/3-4
switchport mode access
switchport access vlan 20
end
show vlan brief
```
**Verify:** PC1 se PC2 ping hoga, PC1 se PC3 nahi (alag VLAN = alag broadcast domain).

## Lab 2: Inter-VLAN Routing (Router on a Stick)
**Topology:** PC1 (VLAN 10) — Switch — Router, PC2 (VLAN 20) — Switch
**IP:** PC1 192.168.10.10/24 gateway 192.168.10.1 | PC2 192.168.20.10/24 gateway 192.168.20.1

Switch:
```
enable
configure terminal
vlan 10
name SALES
exit
vlan 20
name IT
exit
interface fa0/1
switchport mode access
switchport access vlan 10
exit
interface fa0/2
switchport mode access
switchport access vlan 20
exit
interface fa0/3
switchport mode trunk
switchport trunk allowed vlan 10,20
end
show interfaces trunk
```
Router (fa0/3 se connected port, maan lo gi0/0):
```
enable
configure terminal
interface gi0/0
no shutdown
exit
interface gi0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gi0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
end
show ip interface brief
```
**Verify:** PC1 se PC2 ping successful.

## Lab 3: End-to-End Communication
**Topology:** PC1 — Switch — Router — Switch — PC2
**IP:** PC1 192.168.1.10/24 gw 192.168.1.1 | PC2 192.168.2.10/24 gw 192.168.2.1
Router ke dono interface:
```
enable
configure terminal
interface gi0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gi0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
end
show ip route
```
**Verify:** PC1 se PC2 ping. Concept: alag network mein packet router/gateway se jata hai.

## Lab 4: Multilayer Switch (Inter-VLAN with SVI)
**Topology:** PC1, PC2 — Multilayer Switch (3560)
**IP:** PC1 192.168.10.10/24 gw 192.168.10.1 | PC2 192.168.20.10/24 gw 192.168.20.1
```
enable
configure terminal
ip routing
vlan 10
name SALES
exit
vlan 20
name IT
exit
interface fa0/1
switchport mode access
switchport access vlan 10
exit
interface fa0/2
switchport mode access
switchport access vlan 20
exit
interface vlan 10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 192.168.20.1 255.255.255.0
no shutdown
end
show ip route
```
**Verify:** PC1 se PC2 ping — bina router ke, multilayer switch khud routing karta hai.

## Lab 5: Automatic IP (DHCP)
**Topology:** PC(s) — Switch — Router (DHCP server)
Router gi0/0 = 192.168.1.1/24
```
enable
configure terminal
interface gi0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
ip dhcp pool LAN-POOL
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit
ip dhcp excluded-address 192.168.1.1 192.168.1.10
end
show ip dhcp binding
```
PC par: Desktop > IP Configuration > **DHCP** select karo.
**Verify:** PC ko automatic IP milega (192.168.1.11 se shuru).

## Lab 6: Static Routing
**Topology:** PC1 — R1 — R2 — PC2
**IP:** PC1 192.168.1.10 gw 192.168.1.1 | R1-R2 link 10.0.0.0/30 (R1 .1, R2 .2) | PC2 192.168.2.10 gw 192.168.2.1
R1:
```
enable
configure terminal
interface gi0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gi0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
```
R2:
```
enable
configure terminal
interface gi0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
interface gi0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
show ip route
```
**Verify:** PC1 se PC2 ping.

## Lab 7: NAT (PAT / Overload)
**Topology:** PC1 — Router — Server/PC2 (outside)
**IP:** Inside PC1 192.168.1.10/24 gw 192.168.1.1 | Router outside gi0/1 203.0.113.1/24
```
enable
configure terminal
interface gi0/0
ip address 192.168.1.1 255.255.255.0
ip nat inside
no shutdown
exit
interface gi0/1
ip address 203.0.113.1 255.255.255.0
ip nat outside
no shutdown
exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface gi0/1 overload
end
show ip nat translations
```
**Verify:** PC1 se bahar ping ke baad translation table mein entry dikhegi.

## Lab 8: ACL (Traffic Filtering)
**Topology:** PC1, PC2 — Router — Server
**Goal:** PC1 ko server access mile, PC2 block ho.
```
enable
configure terminal
access-list 100 permit ip host 192.168.1.10 host 192.168.2.10
access-list 100 deny ip host 192.168.1.11 host 192.168.2.10
access-list 100 permit ip any any
interface gi0/0
ip access-group 100 in
end
show access-lists
```
**Verify:** PC1 ping karega, PC2 ka ping fail hoga.

---

## Upload checklist
1. Har lab ki `.pkt` apne naam se save karo: `01-vlan-lab.pkt`, `02-inter-vlan-lab.pkt` ...
2. Topology screenshot lo (ping output ke saath)
3. Files Mithu ko bhej do — repo + README + upload Mithu kar dega
