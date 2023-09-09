# PACKET TRACER

## Creating a Network 

- **1)** Attach **3** Routers - Connecting the **Routers** with **Serial Cable**.
- **2)** Attaching **3** Switches - Connecting the **Switches** with **Routers & Laptops** with **Copper Straight-Through Cable**.
- **3)** Attaching **2** End Devices per Network - Connecting the **PCs and Server** with the **Switches** with **Copper Straight-Through Cable**.

### Attaching the above to create a Network 
- ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/0eb05292-8cf6-4cba-8ece-c4e10156bbed)


# CONCEPT

## **1)** Using **RIP protocol** to enable the communications between all the systems.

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


## **2)** Using **ACL** to **Block the traffic** from one whole **network (A)** to an **individual host (B1)** in the other **network(B)**. 

- **Network(A)** --------**/**(packet should not communicate)--------> **Network(B)[B1]**
 ![eScreenshot (364)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/a12e3644-de4e-4f98-825a-2293efdf41ad)

- **Network(A)** --------(packet should be received)---------> **Network(B)[B2]**
 ![e1Screenshot (364)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/c0eef303-251d-48fc-a1dd-a36f1ca7e648)

- At **Router0**, where the **packets enter through 12.1.1.1**, should be **Blocked**.
- The Packets of **Network(A)** **(192.168.2.0)** should be Blocked which are going to **get received** by **Host (B1)** **(192.168.1.11)** :
  - **access-list 110 deny ip 192.168.2.0 0.0.0.255 host 192.168.1.11**

![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/926d1089-f8c4-4545-a436-7e4d5b471d09)

- But, the **Host (B2)** should receive Packets from the **Network(A)**.
- Have to **Permit access** from **Network(A)** to **Host (B2)**.
  - **access-list 110 permit ip any any**  (permitting/allowing access for IP traffic from both the Source and the Destination)
  - **interface serial 0/1/0**  ( for entering into the configuration mode for a specific serial interface)
  - **ip access-group 110 in**  ( The keyword **"in"** specifies that the ACL should be applied to incoming traffic on the interface.)

- Now, we can observe that the IP Traffic **CANNOT TRAVEL** to **Network(B)** at **Host (B1)** from **Network(A)**:
![Screenshot (394)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/2754d95d-6457-46eb-8255-bb0ef4c7755e)
![Screenshot (395)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/6c4b930f-b031-461b-871e-aa0015abedb2)
![Screenshot (396)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/f71ae3a2-77d1-467c-9d3d-88f65dda90cb)
![Screenshot (397)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/3ca7ad61-6e3e-43d4-aab6-987638bf500a)
  - Here the **packet travels back** to the source :
![Screenshot (398)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/4985337c-aab4-4c4b-bd6f-1c6b1d919f1e)

- Now, we can also observe that the **IP Traffic CAN TRAVEL** to **Network(B)** at **Host (B2)** from **Network(A)**:
![Screenshot (400)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/0b32ba10-947d-4d37-b13f-af99267c53f8)
![Screenshot (401)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/c6de3dbd-9811-4e36-8d60-d15b647e4b2f)
![Screenshot (402)](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/f630865a-c2d6-4398-8eea-2b207513ff36)


## **3)** Configuring telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router.
- Setting a Telnet password to control access. (This password will be required when connecting to the router via Telnet.)
  - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/8c688550-dd7e-4088-889e-6a74925d4832)
- Now **all the Systems can take Telnet of that Router**.
  - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/f20e22bb-79ca-44f5-8fd6-773d9eebdf88)
 

## **4)** Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule. 

- (**Blocking** any one network from accessing only the telnet protocol of that router)
![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/20329c7a-10f5-482b-b509-61e6ecff6391)

  - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/103876d2-3cc4-43be-bef1-1b1e01372014)

  - Getting an **error message** ( Network(B) is supposed to be blocked from Telnet access, this Telnet attempt should fail with an error message.)
    - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/a746df19-d79c-4a66-8f28-47df9c198491)

  - Now trying from another **Router0** to the same router which got blocked : **(Now it **Works** from this Router )**
    - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/e6022f1b-7beb-469f-a538-0e13b6436338)

  - Now trying from another Router3 to the same router which got blocked : **(Now it Works from this Router )**
    - ![image](https://github.com/NANDITHA90/IP-LAB-7/assets/85455463/91b76c1d-6376-4b7d-b84a-a8bdcc3602e9)


