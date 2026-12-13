# Enterprise Multi-VLAN Network with Centralized DHCP Relay & Static Routing

โปรเจกต์จำลองการออกแบบและตั้งค่าระบบเครือข่ายระดับองค์กรด้วย **Cisco Packet Tracer** โดยใช้เราเตอร์ **Cisco 2911** ร่วมกับโมดูลสวิตช์ **HWIC-4ESW** เพื่อแบ่งเครือข่ายออกเป็น 4 VLANs แยกตามแผนก พร้อมระบบแจก IP อัตโนมัติจากศูนย์กลางผ่าน **DHCP Relay (`ip helper-address`)** และการหาเส้นทางข้ามเครือข่ายด้วย **Static & Default Routing**

---

## สารบัญ
- [ภาพรวมสถาปัตยกรรมเครือข่าย (Network Architecture)](#ภาพรวมสถาปัตยกรรมเครือข่าย-network-architecture)
- [ตารางกำหนดหมายเลข IP (IP Addressing Scheme)](#ตารางกำหนดหมายเลข-ip-ip-addressing-scheme)
- [โครงสร้างไฟล์ใน Repository](#โครงสร้างไฟล์ใน-repository)
- [สรุปขั้นตอนการตั้งค่าและจุดสำคัญ (Key Configurations)](#สรุปขั้นตอนการตั้งค่าและจุดสำคัญ-key-configurations)
- [การแก้ไขปัญหาและผลทดสอบ (Troubleshooting & Verification)](#การแก้ไขปัญหาและผลทดสอบ-troubleshooting--verification)
- [คู่มือฉบับเต็ม (Documentation)](#คู่มือฉบับเต็ม-documentation)

---

## ภาพรวมสถาปัตยกรรมเครือข่าย (Network Architecture)

![Network Topology](screenshots/topology.png)

ระบบเครือข่ายประกอบด้วยเราเตอร์หลัก 3 ตัวเชื่อมต่อกันเป็นโครงสร้างสามเหลี่ยม (Triangle Topology) เพื่อรองรับเส้นทางเชื่อมต่อระหว่างสาขาและศูนย์กลาง:
1. **R1-WAN (Core / Centralized DHCP Server):** ทำหน้าที่เป็นเกตเวย์หลักเชื่อมต่อฝั่ง WAN และเป็น DHCP Server ศูนย์กลางสำหรับแจก IP ให้กับเครื่องลูกข่ายทุก VLAN
2. **R2 (Distribution / Access Edge - VLAN 20 & 21):** ดูแลเครือข่ายฝั่งซ้าย รองรับ **PC0** (VLAN 20) และ **PC1** (VLAN 21) ทำหน้าที่เป็น SVI Gateway และ DHCP Relay Agent
3. **R3 (Distribution / Access Edge - VLAN 10 & 11):** ดูแลเครือข่ายฝั่งขวา รองรับ **PC2** (VLAN 10) และ **PC3** (VLAN 11) ทำหน้าที่เป็น SVI Gateway และ DHCP Relay Agent

---

## ตารางกำหนดหมายเลข IP (IP Addressing Scheme)

| อุปกรณ์ / วงเครือข่าย | อินเทอร์เฟซ / VLAN | IP Address | Subnet Mask | Default Gateway | หน้าที่ในระบบ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1-WAN** | `GigabitEthernet0/0` | `203.0.113.2` | `255.255.255.252` (`/30`) | - | ขาเชื่อมต่อภายนอก (WAN) |
| **R1-WAN** | `GigabitEthernet0/1` | `10.0.12.1` | `255.255.255.252` (`/30`) | - | ลิงก์จุดต่อจุดเชื่อมไปยัง R2 |
| **R1-WAN** | `GigabitEthernet0/2` | `10.0.13.1` | `255.255.255.252` (`/30`) | - | ลิงก์จุดต่อจุดเชื่อมไปยัง R3 |
| **R2** | `GigabitEthernet0/1` | `10.0.12.2` | `255.255.255.252` (`/30`) | - | ลิงก์จุดต่อจุดเชื่อมไปยัง R1-WAN |
| **R2** | `GigabitEthernet0/0` | `10.0.23.1` | `255.255.255.252` (`/30`) | - | ลิงก์จุดต่อจุดเชื่อมไปยัง R3 |
| **R2** | `Vlan20` (`Fa0/3/0`) | `192.168.20.1` | `255.255.255.0` (`/24`) | - | Gateway & DHCP Relay วง VLAN 20 |
| **R2** | `Vlan21` (`Fa0/3/1`) | `192.168.21.1` | `255.255.255.0` (`/24`) | - | Gateway & DHCP Relay วง VLAN 21 |
| **R3** | `GigabitEthernet0/2` | `10.0.13.2` | `255.255.255.252` (`/30`) | - | ลิงก์จุดต่อจุดเชื่อมไปยัง R1-WAN |
| **R3** | `GigabitEthernet0/0` | `10.0.23.2` | `255.255.255.252` (`/30`) | - | ลิงก์จุดต่อจุดเชื่อมไปยัง R2 |
| **R3** | `Vlan10` (`Fa0/3/0`) | `192.168.10.1` | `255.255.255.0` (`/24`) | - | Gateway & DHCP Relay วง VLAN 10 |
| **R3** | `Vlan11` (`Fa0/3/1`) | `192.168.11.1` | `255.255.255.0` (`/24`) | - | Gateway & DHCP Relay วง VLAN 11 |
| **PC0** | `FastEthernet0` (VLAN 20) | `192.168.20.2` (DHCP) | `255.255.255.0` | `192.168.20.1` | เครื่องลูกข่ายแผนก VLAN 20 |
| **PC1** | `FastEthernet0` (VLAN 21) | `192.168.21.2` (DHCP) | `255.255.255.0` | `192.168.21.1` | เครื่องลูกข่ายแผนก VLAN 21 |
| **PC2** | `FastEthernet0` (VLAN 10) | `192.168.10.2` (DHCP) | `255.255.255.0` | `192.168.10.1` | เครื่องลูกข่ายแผนก VLAN 10 |
| **PC3** | `FastEthernet0` (VLAN 11) | `192.168.11.2` (DHCP) | `255.255.255.0` | `192.168.11.1` | เครื่องลูกข่ายแผนก VLAN 11 |

---

## โครงสร้างไฟล์ใน Repository

```text
ccna-vlan-dhcp-relay-static-routing/
├── README.md                          # สรุปโปรเจกต์ ผังเครือข่าย ผลทดสอบ และลิงก์ PDF
├── docs/
│   └── CCNA_Lab_Config_Guide.pdf      # ไฟล์ PDF คู่มือคอนฟิกฉบับสมบูรณ์
├── packet-tracer/
│   └── topology_lab.pkt               # ไฟล์จำลอง Cisco Packet Tracer ที่บันทึกค่าแล้ว
├── configs/
│   ├── R1-WAN_running-config.txt      # คอนฟิก R1-WAN (DHCP Pool + Static Routes)
│   ├── R2_running-config.txt          # คอนฟิก R2 (VLAN 20/21 + SVI + Helper + Routes)
│   └── R3_running-config.txt          # คอนฟิก R3 (VLAN 10/11 + SVI + Helper + Default Route)
└── screenshots/
    ├── topology.png                   # ภาพผังเครือข่าย R1-WAN, R2, R3 และ PC0-PC3
    ├── show_ip_dhcp_binding.png       # หลักฐานการแจก IP ครบทั้ง 4 วง
    ├── show_ip_route_r3.png           # ตารางเส้นทาง R3 หลังเพิ่ม Default Route
    └── ping_success_pc2_to_pc0.png    # หลักฐาน Ping ข้าม Subnet สำเร็จ (0% loss)
```

---

## สรุปขั้นตอนการตั้งค่าและจุดสำคัญ (Key Configurations)

1. **Layer 2 VLAN & Switchport Access (HWIC-4ESW):**
   - สร้างฐานข้อมูล VLAN (`vlan database`) บน R2 (`VLAN 20, 21`) และ R3 (`VLAN 10, 11`)
   - กำหนดพอร์ตโมดูลสวิตช์ `FastEthernet0/3/0` และ `0/3/1` เป็นโหมด `access` และผูกเข้ากับ VLAN ที่กำหนด
2. **Switch Virtual Interface (SVI) & DHCP Relay Agent:**
   - เปิดใช้งาน `interface Vlan` บน R2 และ R3 เพื่อทำหน้าที่เป็น Default Gateway ประจำแต่ละ Subnet
   - เพิ่มคำสั่ง `ip helper-address` (`10.0.12.1` บน R2 และ `10.0.13.1` บน R3) เพื่อแปลงแพ็กเก็ต DHCP Discover (Broadcast) จากเครื่องลูกข่ายให้เป็น Unicast ส่งข้ามเร้าเตอร์ไปยัง `R1-WAN`
3. **Centralized DHCP Pools (R1-WAN):**
   - สร้าง DHCP Pool แยก 4 วง (`VLAN10`, `VLAN11`, `VLAN20`, `VLAN21`) และกันหมายเลข IP ของ Gateway ออกจาก Pool ด้วย `ip dhcp excluded-address`
4. **Static & Default Routing:**
   - ตั้ง Static Route บน `R1-WAN` ชี้กลับไปยังเครือข่าย `/24` ทั้ง 4 วงผ่าน Next-hop ของ R2 (`10.0.12.2`) และ R3 (`10.0.13.2`)
   - ตั้ง Default Route (`0.0.0.0/0`) บน R2 และ R3 ชี้เข้าหา `R1-WAN` เพื่อให้แพ็กเก็ตข้ามเครือข่ายวิ่งไป-กลับได้ครบสมบูรณ์

---

## การแก้ไขปัญหาและผลทดสอบ (Troubleshooting & Verification)

### 1. การตรวจสอบการแจก IP อัตโนมัติ (`show ip dhcp binding`)
![DHCP Binding Verification](screenshots/show_ip_dhcp_binding.png)
- เครื่องลูกข่ายทั้ง 4 เครื่อง (`PC0`–`PC3`) ได้รับหมายเลข IP, Subnet Mask และ Default Gateway ครบถ้วนตรงตาม VLAN ของตนเอง

### 2. การแก้ปัญหา Ping ข้าม Subnet (`Request timed out` -> `0% loss`)
- **สาเหตุที่พบ:** ในช่วงทดสอบแรก การ Ping จาก `PC0` (`192.168.20.2`) ไปยัง `PC2` (`192.168.10.2`) เกิด `Request timed out` เนื่องจาก `R3` ยังไม่มีเส้นทางขากลับ (Default Route `0.0.0.0/0`) ไปยังวง `192.168.20.0/24`
- **วิธีแก้ไข:** เพิ่มคำสั่ง `ip route 0.0.0.0 0.0.0.0 10.0.13.1` บน `R3`
- **ผลลัพธ์:** ตารางเส้นทางบน `R3` แสดง `Gateway of last resort is 10.0.13.1 to network 0.0.0.0` และทดสอบ Ping ไป-กลับระหว่าง `PC0` และ `PC2` สำเร็จ 100% (`Sent = 4, Received = 4, Lost = 0`)

![R3 Routing Table](screenshots/show_ip_route_r3.png)
![Ping Success Verification](screenshots/ping_success_pc2_to_pc0.png)

---

## คู่มือฉบับเต็ม (Documentation)

สามารถอ่านขั้นตอนการตั้งค่าแบบละเอียด คำอธิบายคำสั่งทุกบรรทัด และสรุปประเด็นสำคัญสำหรับการเตรียมสอบ **CCNA** ได้ในเอกสาร [CCNA_Lab_Config_Guide.pdf](docs/CCNA_Lab_Config_Guide.pdf)