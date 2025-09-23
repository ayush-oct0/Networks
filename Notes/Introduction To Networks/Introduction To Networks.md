# **Introduction To Networks**

## **Computer Networks:**

### **What Is a Network?**

<!-- -->

- The devices which have the ability to communicate with each other.

<!-- -->

- A computer network is a set of computers sharing resources located on or provided by network nodes.

<!-- -->

- Nodes can be Computer, Server, End Devices or any other device that you have connected to network could be routers and switches.

<!-- -->

- They are identified by network addresses and may have host names. Hostnames serve as memorable labels for the nodes and are rarely changed after initial assignment.

<!-- -->

- Network addresses serve for locating and identifying the nodes by communication protocols such as the Internet Protocol.

<!-- -->

- Computers use common protocols over digital interconnections to communicate with each other.

<!-- -->

- These interconnections are made up of telecommunication network technologies based on physically wired, optical, and wireless radio-frequency methods that may be arranged in a variety of network topologies.

<!-- -->

- A **network** is a system of interconnected devices or entities that communicate and share resources with each other. The term can apply to various contexts, but it's most used in **computer science** and **telecommunications.**

<!-- -->

- **For Example:** Smart Phone, Computer, Ip Phone, Servers, Printers.

<!-- -->

- **Note:** If we talk about **Fridge** which have not ability to communicate with other devices then it is not the part of network, until unless it is smart fridge.

<!-- -->

- **Computer Network: Computer Network** – A group of computers, servers, networking devices (like routers and switches), or other devices that are linked together to share data and resources.

<!-- -->

- **Host:** A network host is a computer or other device connected to a computer network. A host may work as a server offering information resources, services, and applications to users or other hosts on the network. Hosts are assigned at least one network address.

<!-- -->

- A computer participating in networks that use the Internet protocol suite may also be called an IP host. Specifically, computers participating in the Internet are called Internet hosts. Internet hosts and other IP hosts have one or more IP addresses assigned to their network interfaces. The addresses are configured either manually by an administrator, automatically at startup by means of the Dynamic Host Configuration Protocol (DHCP), or by stateless address autoconfiguration methods.

<!-- -->

- DHCP when a device connects to the Wi-fi network as an example, your home Wi-Fi router gets allocated an IP Address.

<!-- -->

- Sharing resources are connected by different means Fiber Optic, Ethernet Cables, Wi-Fi – Access Point, or Satellite Technology (Star Link).

<!-- -->

### **Key Components of Network:**

<!-- -->

- **Nodes**: Devices connected to the network (e.g., computers, smartphones, printers).

<!-- -->

- **Links**: The communication paths (wired or wireless) that connect nodes.

<!-- -->

- **Protocols**: Rules that define how data is transmitted (e.g., TCP/IP, HTTP).

<img src="./media/media/image12.png" style="width:4.54167in;height:2.23611in" alt="Network" />

Plex Server is software which provides a service or a resource to a client. It provides videos.

<img src="./media/media/image22.png" style="width:6.26772in;height:4.02778in" />

**Note:** My laptop is acting as server and my phone is acting as client, the resources is streamed in this case from the laptop to the phone through Wi-Fi.

A **Port Number** is a way to identify a specific process to which a network message is to be forwarded when it arrives at a server.

**NIC =** Network interface controller also known as a network interface card network adapter, LAN adapter or physical network interface. It gives you access to the network.

1.  3com Network Card connected with RJ 45 UTP, also with old Ethernet (10bas2) 10MBPS Speed and 185M Distance, or Ethernet (10base5) 10MBPS Speed and 500M Distance. This is a very old method to connect to the ethernet.

<!-- -->

2.  Modern NIC runs on 1GBPS, and connector is RJ 45.

<!-- -->

3.  Another Modern NIC runs on 25GBPS, and there connection is different. These are SFP (**Small Form-Factor Pluggable**) and then we connect PC to the network using fiber (LC LC Connector).

<!-- -->

4.  Wireless Adaptor, we can connect it with computer using USB, C Type, etc...

<!-- -->

5.  NIC is known by **MAC** (Media Access Control) Address.

### **Types Of Networks:**

> Usually there are only two networks which is important:

- **LAN** (Local Area Network): Connect to the computer inside the building or inside the specific area.

<!-- -->

- **Note:** Smallest **LAN** network is connecting two devices with Bluetooth.

<!-- -->

- **WAN** (Wide Area Network): Connect the multiple **LAN** networks.

<!-- -->

- **Example:** We send messages on **WhatsApp** to connect or talk to others.

<img src="./media/media/image3.png" style="width:4.125in;height:2.90278in" alt="LAN" />

> **If want to know more about the types of networks those are mentioned below:**

> **1. Personal Area Network (PAN)**

- **Range:** A few meters

<!-- -->

- **Purpose:** Connects devices for personal use

<!-- -->

- **Examples:** Bluetooth between phone & headphones, USB connections

> **2. Local Area Network (LAN)**

- **Range:** A single building or small area

<!-- -->

- **Purpose:** Connects computers in homes, offices, or schools

 Example: Office network connecting PCs, printers, and servers
>
> **3. Metropolitan Area Network (MAN)**

- **Range:** A city or large campus

<!-- -->

- **Purpose:** Connects multiple LANs within a metropolitan area

<!-- -->

- **Example:** City-wide Wi-Fi network

> **4. Wide Area Network (WAN)**

- **Range:** Country or worldwide

<!-- -->

- **Purpose:** Connects multiple LANs and MANs over large distances

<!-- -->

- **Example:** The Internet

> **5. Wireless Networks**

- **Includes:** WLAN, WWAN

<!-- -->

- **Purpose:** Uses wireless technology instead of cables

<!-- -->

- **Example:** Wi-Fi, 4G/5G

### **Basic Network:**

<img src="./media/media/image7.png" style="width:6.26772in;height:1.33333in" />

### **Bus Network:**

<img src="./media/media/image25.png" style="width:6.26772in;height:3.01389in" alt="Group 1, Grouped object" />

This red part can be connect from PC to the network using what was called a drop cable.

<img src="./media/media/image28.png" style="width:4.68229in;height:4.06158in" /><img src="./media/media/image8.png" style="width:2.89063in;height:3.27067in" />

In Black spot we can pierce the cable and connect your devices to the network.

### **Bus Topology Using 10base2 Cable.**

<img src="./media/media/image5.png" style="width:5.33333in;height:3.15278in" />

Put Terminator On The Top Of The Cable.

<img src="./media/media/image9.png" style="width:5.53125in;height:3.55208in" alt="Group 1, Grouped object" />

Only one speak at a time, if two devices speak then it will have Collison.

### **Star Topology** (**HUB**):

<img src="./media/media/image1.png" style="width:6.26772in;height:3.375in" />

**HUB:** (Connect Different Computer with RJ 45 Connector) (Traffic Flooded or Replicate to Other Ports) (Collision Occurs, if more than one computer sends traffic)

<img src="./media/media/image24.png" style="width:3.40278in;height:3.13889in" />

In Network there are three ways to communicate:

1.  **Unicast:** A message sent to one device.

<!-- -->

2.  **Broadcast:** A message sent to everyone.

<!-- -->

3.  **Multicast:** A message sent from subgroup to people.

### **Bridged Network:**

<img src="./media/media/image4.png" style="width:5.29167in;height:2.86111in" />

### **Switched Network:**

<img src="./media/media/image19.png" style="width:5.33333in;height:2.55556in" />

### **Routed Network:**

<img src="./media/media/image10.png" style="width:6.26772in;height:1.83333in" />

### **Firewall:**

<img src="./media/media/image6.png" style="width:6.26772in;height:1.80556in" />


### **Wi-Fi:**
<img src="./media/media/image11.png" style="width:6.26772in;height:1.875in" />

### **Cables:**

<img src="./media/media/image23.png" style="width:6.26772in;height:3.58333in" />

**RJ 45:**

<img src="./media/media/image13.png" style="width:6.26772in;height:2.45833in" />

<img src="./media/media/image15.png" style="width:2.88889in;height:2.375in" /><img src="./media/media/image16.png" style="width:2.68056in;height:2.375in" />

**Fiber:**

<img src="./media/media/image14.png" style="width:6.26772in;height:2.43056in" />

<img src="./media/media/image29.png" style="width:6.26772in;height:3.33333in" />

### **Modulation:**

Modulation is the process of varying one or more properties of a periodic waveform, called the carrier signal, with a modulating signal that typically contains information to be transmitted.

### **DHCP:**

The Dynamic Host Configuration Protocol (DHCP) is a network management protocol used on Internet Protocol networks whereby a DHCP server dynamically assigns an IP address and other network configuration parameters to each device on a network so they can communicate with other IP networks.

### **Repeater:**

In telecommunications, a repeater is an electronic device that receives a signal and retransmits it. Repeaters are used to extend transmissions so that the signal can cover longer distances or be received on the other side of an obstruction.

<img src="./media/media/image20.png" style="width:6.26772in;height:3.47222in" />

### **Hub:**

An Ethernet hub, active hub, network hub, repeater hub, multiport repeater, or simply hub is a network hardware device for connecting multiple Ethernet devices together and making them act as a single network segment.

<img src="./media/media/image27.png" style="width:6.26772in;height:1.75in" />

### **Switch:**

A network switch is networking hardware that connects devices on a computer network by using frame switching to receive and forward data to the destination device.

<img src="./media/media/image2.png" style="width:6.26772in;height:1.06944in" />

### **Router:**

A router is a networking device that forwards data packets between computer networks.

Routers perform the traffic directing functions on the Internet. Data sent through the internet, such as a web page or email, is in the form of data packets. A packet is typically forwarded from one router to another router through the networks that constitute an internetwork (e.g. the Internet) until it reaches its destination node

<img src="./media/media/image26.png" style="width:6.26772in;height:2.36111in" />

### **LAN:**

A local area network (LAN) is a computer network that interconnects computers within a limited area such as a residence, school, laboratory, university campus or office building.

<img src="./media/media/image21.png" style="width:6.26772in;height:2.23611in" />

### **WAN:**

A wide area network (WAN) is a telecommunications network that extends over a large geographical area for the primary purpose of computer networking.

### **Firewall:**

In computing, a firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predetermined security rules.

<img src="./media/media/image18.png" style="width:6.26772in;height:2.875in" />

### **IDS:**

An intrusion detection system (IDS) is a device or software application that monitors a network or systems for malicious activity or policy violations.

<img src="./media/media/image17.png" style="width:6.26772in;height:1.43056in" />

### **IPS:**

Intrusion prevention systems (IPS), also known as intrusion detection and prevention systems (IDPS), are network security appliances that monitor network or system activities for malicious activity.
