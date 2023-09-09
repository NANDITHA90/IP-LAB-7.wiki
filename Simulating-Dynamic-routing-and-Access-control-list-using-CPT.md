# PACKET TRACER

## Creating a Network 

- **1)** Attach **3** Routers - Connecting the **Routers** with **Serial Cable**.
- **2)** Attaching **3** Switches - Connecting the **Switches** with **Routers & Laptops** with **Copper Straight-Through Cable**.
- **3)** Attaching **2** End Devices per Network - Connecting the **PCs and Server** with the **Switches** with **Copper Straight-Through Cable**.

### Attaching the above to create a Network 
- ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/0eb05292-8cf6-4cba-8ece-c4e10156bbed)


## Concept

**1)** Using **RIP protocol** to enable the communications between all the systems.

- **Router - 0** (Connection from Router-0 to **Router-1, Router-2** (all other Routers))
  - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/44e32668-598b-46ff-be53-c8daeb5f0553)

- **Router - 1** (Connection from Router-1 to **Router-0, Router-2** (all other Routers))
  - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/9dea2772-a424-49fa-9aae-1ac73a3134d5)

- **Router - 2** (Connection from Router-2 to **Router-0, Router-1** (all other Routers))
  - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/7a400b11-3f76-4bc1-9dea-a72aa5275dae)


**All the systems from different networks communicate with each other.**


### **Simulation** (PC0 to PC4) : **(BLUE PACKET)**
- **1)** PC0 to Switch-0
  - ![Screenshot (368)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/3f651f48-d317-463c-8d1c-b1530b9d3393)

- **2)** Switch-0 to Router-0
  - ![Screenshot (370)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/365ba950-7cf6-4cfa-9c93-480d77adbcb9)

- **3)** Router-0 to Router-1
  - ![Screenshot (371)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/cfb54a1e-a8d3-47fb-bb6b-9dfa85359a95)

- **4)** Router-1 to Router-2
  - ![Screenshot (372)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/1c69b725-85f0-4a82-9479-8c059fece19c)

- **5)** Router-2 to Switch-2
  - ![Screenshot (373)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/f5698a9e-be82-4fa1-9fdc-6611a7592e18)

- **6)** Switch-2 to PC4
  - ![Screenshot (374)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/c2f378d8-321e-4a70-a212-aa5595d8c82a)


- Then it Returns : 
  - ![Screenshot (376)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/7fce7ed3-7cef-47f7-a320-a4dbe2512843)
  - ![Screenshot (377)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/c8d0deb0-537a-42fb-8b0f-4021056bf79d)



### **Simulation** (PC1 to PC3) : **(VIOLET PACKET)**
- **1)** PC1 to Switch-1
  - ![Screenshot (378)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/c675ceda-8d2d-4693-a660-c213315dbafc)

- **2)** Switch-1 to Router-1
  - ![Screenshot (379)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/0314fd24-a530-4e86-b18d-086e1eaa4149)

- **3)** Router-1 to Router-2
  - ![Screenshot (380)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/ff23ceb0-4d36-4e6f-bd32-70cda1bd4938)

- **4)** Router-2 to Switch-2
  - ![Screenshot (381)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/89efdd6e-c2aa-457f-b480-35a58820ac16)

- **5)** Switch-2 to PC3
  - ![Screenshot (383)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/70855407-8032-42d3-a2ef-ebdecd656a3d)


- Then it Returns :
  - ![Screenshot (384)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/fc18cdcf-e88c-4933-82d1-b6dd622cdccb)
  - ![Screenshot (385)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/cdd84c74-8e60-4f77-9c18-d6d34107c277)


### The ICMP Packet Travels from **LAPTOP-0** to **LAPTOP-1**, **LAPTOP-2**, **LAPTOP-3** :
- ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/819f9d1a-138d-465d-a81c-9a20fa1c43f7) 

### The ICMP Packet Travels from **LAPTOP-1** to **LAPTOP-0**, **LAPTOP-2**, **LAPTOP-3** :
- ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/056c4163-2a74-4d0e-84ca-9859f761cffa)

### The ICMP Packet Travels from **LAPTOP-2** to **LAPTOP-0**, **LAPTOP-1**, **LAPTOP-3** :
- ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/b1fd8a0a-accc-441d-9bdd-5db2c5ec6a39)

### The ICMP Packet Travels from **LAPTOP-3** to **LAPTOP-0**, **LAPTOP-1**, **LAPTOP-2** :
- ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/23a8eded-9bdb-4593-8bac-baa3f600bc78)

### The Whole Network 
- ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/168bd81a-eda5-4743-a770-599e6fccbc39)


