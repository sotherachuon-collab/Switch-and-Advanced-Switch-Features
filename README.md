# **Topic 1: Switch and Advanced Switch Features**

**Research Report and Presentation**

## **Introduction**

Nowadays, computer networks play an important role in homes, schools, businesses, and organizations. To connect multiple devices within a Local Area Network (LAN), we use a networking device called a **Network Switch**.

A switch helps computers, printers, servers, and other network devices communicate with each other efficiently. In addition, advanced switch features such as VLAN, STP, and Port Security help network administrators improve network performance, prevent network problems, and protect network resources.

Studying switches and their advanced features helps IT students understand how modern networks are designed, configured, and managed.

## **1. What is a switch, and how does it work when forwarding a frame?**

A **Network Switch** is a networking device that connects multiple devices within a Local Area Network (LAN). It allows connected devices to communicate and exchange data with each other.

A switch mainly operates at **Layer 2 (Data Link Layer)** of the OSI Model and uses MAC addresses to forward Ethernet frames to the correct destination.

**How does a switch work?**

1. **Receives a Frame:** The switch receives an Ethernet frame from a connected device.
2. **Learns the MAC Address:** It reads the source MAC address and records it in its MAC Address Table.
3. **Checks the Destination MAC Address:** It looks up the destination MAC address in its MAC Address Table.
4. **Forwards the Frame:** If the destination MAC address is known, the switch forwards the frame through the correct port.
5. **Floods the Frame:** If the destination MAC address is unknown, the switch sends the frame to all ports in the same VLAN except the port where it was received.

**In conclusion:** A switch improves network communication by forwarding data to the correct destination instead of sending every frame to all connected devices.

## **2. What is a managed switch, and how is it different from a regular switch?**

A **Managed Switch** is a network switch that allows network administrators to configure, monitor, and control network traffic through a management interface.

A regular switch, commonly called an **Unmanaged Switch**, works automatically without requiring advanced configuration.

### **Types of Switches**

**1. Managed Switch**

- Allows administrators to configure network settings.
- Supports VLAN configuration.
- Provides network monitoring and management.
- Supports advanced security features.
- Can configure port speed and other network settings.

**2. Unmanaged Switch**

- Easy to install and use.
- Does not require manual configuration.
- Usually operates automatically.
- Has limited management and security features.
- Suitable for small home or office networks.

### **Comparison Table**

| Features           | Managed Switch                   | Unmanaged Switch        |
| ------------------ | -------------------------------- | ----------------------- |
| Configuration      | Advanced                         | Automatic               |
| VLAN Support       | Yes                              | Usually No              |
| Network Monitoring | Yes                              | Limited                 |
| Security Features  | Advanced                         | Basic                   |
| Management         | Web, CLI, SNMP (model-dependent) | No management interface |
| Usage              | Businesses and organizations     | Homes and small offices |

**In conclusion:** Managed switches are suitable for large networks that require advanced control and security, while unmanaged switches are suitable for simple networks.

## **3. What is a VLAN, and why do network administrators use it?**

**VLAN (Virtual Local Area Network)** is a technology that allows network administrators to divide one physical network into multiple logical networks.

Each VLAN creates a separate broadcast domain, even when devices are connected to the same physical switch.

**Why do network administrators use VLANs?**

1. **Improve Security:** Separate different groups of users to prevent unauthorized access.
2. **Reduce Broadcast Traffic:** Limit broadcast traffic to devices within the same VLAN.
3. **Improve Network Management:** Organize devices according to departments or user groups.
4. **Increase Network Performance:** Reduce unnecessary network traffic.
5. **Flexible Network Design:** Allow administrators to separate networks without installing separate physical switches.

**Example of VLAN Configuration:**

| VLAN ID | VLAN Name      | Department |
| ------- | -------------- | ---------- |
| VLAN 10 | Administration | Admin      |
| VLAN 20 | IT Department  | IT Staff   |
| VLAN 30 | Students       | Students   |
| VLAN 40 | Guest          | Visitors   |

For example, a school can use VLAN 10 for administrators, VLAN 20 for IT staff, VLAN 30 for students, and VLAN 40 for guests.

This configuration helps separate network traffic and improve security.

## **4. Which IEEE standard governs VLANs, and what is VLAN trunking?**

The IEEE standard that governs VLAN tagging is **IEEE 802.1Q**.

IEEE 802.1Q is a networking standard that allows multiple VLANs to travel through a single physical Ethernet connection by adding a VLAN tag to Ethernet frames.

**What is VLAN Trunking?**

VLAN Trunking is a method of carrying traffic from multiple VLANs over a single network connection between switches or between a switch and another network device.

**How does it work?**

1. A switch creates multiple VLANs.
2. A trunk port is configured to carry traffic from multiple VLANs.
3. IEEE 802.1Q adds VLAN tags to identify which VLAN each frame belongs to.
4. The receiving device reads the VLAN tag and forwards the frame to the appropriate VLAN.

**Example:**

- VLAN 10 – Administration
- VLAN 20 – IT Department
- VLAN 30 – Students

Instead of using three separate cables between two switches, one trunk link can carry traffic for all three VLANs.

**In conclusion:** IEEE 802.1Q and VLAN Trunking help network administrators manage multiple VLANs efficiently through a single physical connection.

## **5. What problem does Spanning Tree Protocol (STP) solve, and how does it work?**

**STP (Spanning Tree Protocol)** is a network protocol designed to prevent Layer 2 switching loops in Ethernet networks.

A switching loop happens when there are multiple active paths between switches, causing Ethernet frames to circulate continuously.

**Problems caused by switching loops:**

- Broadcast storms.
- Duplicate frames.
- MAC address table instability.
- Network performance problems.
- Network outages.

**How does STP work?**

1. **Elects a Root Bridge:** Switches exchange Bridge Protocol Data Units (BPDUs) to elect a root bridge.
2. **Calculates the Best Path:** Each switch calculates the best path toward the root bridge based on path cost.
3. **Blocks Redundant Paths:** STP places unnecessary redundant paths into a blocking state to prevent switching loops.
4. **Maintains Network Stability:** If an active path fails, STP can activate an alternative path to restore connectivity.

**Example:**

Imagine three switches connected in a triangle. Without STP, data frames may circulate continuously. With STP, one redundant connection is blocked to prevent the loop.

**In conclusion:** STP protects network stability by preventing switching loops while maintaining backup paths for network recovery.

## **6. How does Switch Port Security protect a network at Layer 2?**

**Switch Port Security** is a security feature available on many managed switches that controls which devices are allowed to connect through a specific switch port.

It works at **Layer 2 (Data Link Layer)** by checking the MAC addresses of connected devices.

**How does Port Security work?**

1. An administrator enables Port Security on a switch port.
2. The administrator specifies which MAC addresses are allowed.
3. The switch checks the source MAC address of incoming frames.
4. If the MAC address is authorized, the device can communicate normally.
5. If an unauthorized MAC address is detected, the switch applies the configured security action.

**Main functions of Port Security:**

- Restricts unauthorized devices.
- Limits the number of MAC addresses allowed on a port.
- Allows administrators to configure trusted MAC addresses.
- Helps prevent unauthorized network access.
- Improves Layer 2 network security.

**Example:**

A company configures a switch port to allow only one authorized computer with a specific MAC address. If another computer connects to that port, Port Security detects the unauthorized MAC address and takes action according to the configured violation mode.

## **7. What happens when an unauthorized MAC address tries to connect to a secured port?**

When an unauthorized MAC address attempts to communicate through a secured switch port, the switch detects a **Port Security Violation**.

The switch can respond in three main ways:

### **1. Protect Mode**

- Drops frames from unauthorized MAC addresses.
- Keeps the port active.
- Does not send a violation notification.
- Does not increase the security violation counter.

### **2. Restrict Mode**

- Drops frames from unauthorized MAC addresses.
- Keeps the port active.
- Can send a notification or log the violation.
- Increases the security violation counter.

### **3. Shutdown Mode**

- Places the switch port into an error-disabled state.
- Blocks all traffic through that port.
- Increases the security violation counter.
- Requires administrator action or configured recovery to restore the port.

### **Comparison Table**

| Violation Mode | Unauthorized Traffic | Port Status    | Notification |
| -------------- | -------------------- | -------------- | ------------ |
| Protect        | Dropped              | Active         | No           |
| Restrict       | Dropped              | Active         | Yes          |
| Shutdown       | Blocked              | Error-disabled | Yes          |

**In conclusion:** Port Security helps protect a network by preventing unauthorized devices from accessing the network through secured switch ports.

## **Conclusion**

Through researching Switch and Advanced Switch Features, we can understand that a network switch is an essential device for connecting computers and other devices within a Local Area Network (LAN).

Furthermore, we have learned about how switches forward Ethernet frames, the differences between managed and unmanaged switches, VLAN configuration, IEEE 802.1Q, VLAN Trunking, Spanning Tree Protocol (STP), and Switch Port Security.

These technologies help network administrators improve network performance, organize network traffic, prevent switching loops, and protect networks from unauthorized access.

Therefore, understanding switches and their advanced features is important for IT students and anyone who wants to become a Network Engineer, Network Administrator, or IT Support Specialist.

## **References**

The following resources can be used for further research and study:

1. [Cisco – LAN Switching](https://www.cisco.com/?utm_source=chatgpt.com)
2. [Cisco – VLAN Configuration](https://www.cisco.com/c/en/us/support/docs/lan-switching/vlans/?utm_source=chatgpt.com)
3. [IEEE – 802.1Q Standard](https://standards.ieee.org/ieee/802.1Q/6844/?utm_source=chatgpt.com)
4. [Cisco – Spanning Tree Protocol](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/?utm_source=chatgpt.com)
5. [Cisco – Port Security Configuration](https://www.cisco.com/c/en/us/support/docs/lan-switching/port-security/?utm_source=chatgpt.com)

## **Presentation Tips**

When presenting this topic in class, consider the following points:

- Start by explaining what a network switch is.
- Show how a switch forwards Ethernet frames using MAC addresses.
- Compare managed and unmanaged switches.
- Explain VLANs with an example of school or company departments.
- Demonstrate IEEE 802.1Q and VLAN Trunking.
- Explain how STP prevents network loops.
- Demonstrate how Port Security protects switch ports.

**This topic contains seven main questions and can be organized into approximately 9–12 PowerPoint slides for a classroom presentation.**
