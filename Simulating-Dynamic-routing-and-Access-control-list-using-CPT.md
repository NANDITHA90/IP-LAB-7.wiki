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


- **5)**  All the systems from different networks communicate with each other.


### **Simulation** (Laptop-0 to Laptop-1) : 
- **1)** Laptop-0 to Switch-0
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/d287818a-d6ee-4565-8b80-70507b79b65b)
- **2)** Switch-0 to Router-0
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/d287818a-d6ee-4565-8b80-70507b79b65b)
- **3)** Router-0 to Router-1
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/18419fb8-52b5-4c2e-8035-6853efd960ac)
- **4)** Router-1 to Switch-1
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/18419fb8-52b5-4c2e-8035-6853efd960ac)
- **5)** Switch-1 to Laptop-1
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/e41161ec-1bef-4571-aac2-0f8353b37f21)

- Then it Returns : 
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/4a491ffa-4fa5-48d8-ad89-69024df76b52)


### **Simulation** (Laptop-1 to Laptop-3) : 
- **1)** Laptop-1 to Switch-1
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/9d6f58f4-b1ce-48a8-85a4-be1c692296f4)
- **2)** Switch-1 to Router-1
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/9d6f58f4-b1ce-48a8-85a4-be1c692296f4)
- **3)** Router-1 to Router-2
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/9d50d840-6500-4270-b2c6-359df1ee5d85)
- **4)** Router-2 to Router-3
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/2b5b2043-0ee5-44e4-8ad8-6c8be0c73f86)
- **5)** Router-3 to Switch-3
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/34508cac-b923-48f4-a046-a3ce9e5d4473)
- **6)** Switch-3 to Laptop-3
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/b031506b-fbdc-4b1d-a95b-72ae868b092f)

- Then it Returns :
  - ![image](https://github.com/NANDITHA90/IP-LAB6/assets/85455463/8edd2fed-9756-413d-8023-9a4d0e59321c)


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


