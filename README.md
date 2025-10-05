# EIGRP-Routing-in-cisco-packet-tracer
(Best CCNA-level project — shows routing, IP addressing, and troubleshooting skills)
📁 Project Folder Structure
EIGRP_Routing_Project/
 ┣ 📄 README.md
 ┣ 📄 router_configurations.txt
 ┗ 🧩 EIGRP_Routing_Topology.pkt
Step 1: Build the .pkt File in Cisco Packet Tracer

Create this topology:
 PC1 --- SW1 --- R1 --- R2 --- R3 --- SW2 --- PC2
Devices:

3 Routers (R1, R2, R3)

2 Switches (SW1, SW2)

2 PCs (PC1, PC2)

IP Address Plan Example:

Device	Interface	IP Address	Subnet Mask
R1	G0/0	10.0.0.1	255.255.255.0
R1	S0/0/0	192.168.1.1	255.255.255.252
R2	S0/0/0	192.168.1.2	255.255.255.252
R2	S0/0/1	192.168.2.1	255.255.255.252
R3	S0/0/1	192.168.2.2	255.255.255.252
R3	G0/0	172.16.0.1	255.255.255.0

Assign IPs to PCs:

PC1 → 10.0.0.10

PC2 → 172.16.0.10

⚙️ Step 2: Configure Routers

Copy these commands into your routers 👇

R1 Configuration

enable
configure terminal
hostname R1
interface g0/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
exit
interface s0/0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
exit
router eigrp 100
 network 10.0.0.0
 network 192.168.1.0
 no auto-summary
end
write


R2 Configuration

enable
configure terminal
hostname R2
interface s0/0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
exit
interface s0/0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
exit
router eigrp 100
 network 192.168.1.0
 network 192.168.2.0
 no auto-summary
end
write
R3 Configuration
enable
configure terminal
hostname R3
interface g0/0
 ip address 172.16.0.1 255.255.255.0
 no shutdown
exit
interface s0/0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
exit
router eigrp 100
 network 172.16.0.0
 network 192.168.2.0
 no auto-summary
end
write
🧾 Step 3: Verify Configuration

Use these commands to test:
show ip interface brief
show ip route
show ip eigrp neighbors
ping 172.16.0.10
✅ PC1 should successfully ping PC2

📄 Step 4: Create Your README.md

Create a file named README.md in your project folder and paste this 👇
# EIGRP Routing Project - Cisco Packet Tracer

## 📘 Overview
This project demonstrates **EIGRP (Enhanced Interior Gateway Routing Protocol)** configuration between three Cisco routers in a simulated network using **Cisco Packet Tracer**.

## 🧩 Topology
- 3 Routers (R1, R2, R3)
- 2 Switches
- 2 PCs
- Dynamic routing using EIGRP (AS 100)

## ⚙️ Configuration Summary
- IP Addressing, Subnetting
- EIGRP Neighbor Formation
- Route Propagation
- Connectivity Testing using Ping

## 🧠 Verification Commands
show ip interface brief
show ip route
show ip eigrp neighbors

## 🧰 Tools Used
- Cisco Packet Tracer  
- Cisco CLI  

## 👨‍💻 Author
**Anshu Kumar Sinha**  
Network Engineer | CCNA | Cisco Enthusiast  
🧠 Step 5: Upload to GitHub

Log in to your GitHub

Click “New Repository”

Name it EIGRP_Routing_Project

Click Upload files

Add:

#EIGRP_Routing_Topology.pkt

#router_configurations.txt

#README.md


