<div align="center">

# 💻 Cybersecurity Virtual Lab

## Installation and Configuration Report

![Cybersecurity](https://img.shields.io/badge/CYBERSECURITY-LAB-111827?style=for-the-badge&logo=hackthebox&logoColor=white)
![Kali Linux](https://img.shields.io/badge/KALI_LINUX-2025.1-06B6D4?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VIRTUALBOX-7.2.14-2563EB?style=for-the-badge&logo=virtualbox&logoColor=white)

![Linux Networking](https://img.shields.io/badge/LINUX-NETWORKING-111827?style=for-the-badge&logo=linux&logoColor=white)
![Penetration Testing](https://img.shields.io/badge/PENETRATION-TESTING-6D28D9?style=for-the-badge&logo=hackthebox&logoColor=white)
![Ethical Hacking](https://img.shields.io/badge/ETHICAL-HACKING-4F46E5?style=for-the-badge)

![Lab Network](https://img.shields.io/badge/LAB_NETWORK-10.0.0.0%2F24-0284C7?style=for-the-badge)
![Virtualization](https://img.shields.io/badge/VIRTUAL-LAB-4338CA?style=for-the-badge&logo=virtualbox&logoColor=white)

![NetworkWalks](https://img.shields.io/badge/NETWORKWALKS-MENTOR-111827?style=for-the-badge)
![Mentor](https://img.shields.io/badge/WAQAS_KARIM-CCIE-111827?style=for-the-badge)

![Author](https://img.shields.io/badge/CREATED_BY-PRAISE_TESTIMONY-008B8B?style=for-the-badge&logo=github&logoColor=white)

<br>

### networkwalks-B082-week1-Cybersecurity-lab-setup


**VirtualBox • Kali Linux • Virtual Networking • Linux Administration**

</div>

---

## 📋 Project Overview

This project documents the setup and configuration of a virtual cybersecurity laboratory using Oracle VirtualBox and Kali Linux.

The lab provides a safe and controlled environment for practising Linux administration, virtual networking, ethical hacking, and authorised penetration testing.

A private `10.0.0.0/24` NAT Network is used to support communication between the virtual machines while keeping laboratory activities separated from production systems. This environment provides a practical foundation for future networking, system-administration, and cybersecurity exercises.

---

## 🎯 Project Objectives

The main objectives of this laboratory project are to:

- Configure Oracle VirtualBox as the laboratory hypervisor
- Prepare Kali Linux as the primary security-testing operating system
- Create a dedicated NAT Network for the virtual machines
- Understand IPv4 addressing and subnet notation
- Assign a static IP address to the Kali Linux machine
- Configure the default gateway and DNS server
- Verify network and internet connectivity
- Create a snapshot for system recovery
- Establish a safe environment for future cybersecurity exercises

---

## 🧪 Purpose of the Lab

The purpose of this lab is to create a safe, isolated, and controlled virtual environment for learning and practising cybersecurity.

It allows me to configure Kali Linux, explore Linux networking, manage virtual machines, and develop practical security skills without affecting production systems or unauthorised devices.

### Activities Supported by the Lab

This virtual laboratory can be used for:

- Practising Linux commands and system administration
- Configuring IP addresses and virtual networks
- Testing connectivity between virtual machines
- Analysing network traffic with Wireshark
- Performing host discovery and port scanning
- Conducting vulnerability assessments
- Testing web-application vulnerabilities
- Practising authorised penetration-testing techniques
- Learning basic security monitoring and incident response
- Completing TryHackMe, Hack The Box, and PortSwigger labs

---

## ⚠️ Disclaimer

> This laboratory is intended strictly for educational purposes and authorised cybersecurity testing.
>
> Security testing must only be performed on systems, networks, applications, and devices that I own or have explicit permission to assess. The tools and techniques documented in this report must not be used to access, disrupt, modify, or damage systems without authorisation.
>
> The project creator accepts no responsibility for misuse or damage resulting from unauthorised activities.

---

## ⚙️ Lab Configuration

| 🧩 Component | ⚙️ Configuration |
|:---|:---|
| 🖥️ **Host Operating System** | Windows 11 Pro |
| 🧠 **Host RAM** | 16 GB |
| ⚡ **Processor** | Intel Core i5 |
| 🧰 **Hypervisor** | Oracle VirtualBox 7.2.14 |
| 🐉 **Security Operating System** | Kali Linux 2025.1 |
| 🧠 **Kali Linux RAM** | 4096 MB |
| 🌐 **Virtual Network Type** | NAT Network |
| 📡 **Network Address** | `10.0.0.0/24` |
| 🐧 **Kali Linux IP Address** | `10.0.0.2/24` |
| 🚪 **Default Gateway** | `10.0.0.1` |
| 🌍 **DNS Server** | `8.8.8.8` |

---

## 🛠️ Lab Setup Requirements

The following software and configuration tasks are required for the lab:

1. 7-Zip
2. Oracle VirtualBox
3. Kali Linux
4. VirtualBox NAT Network configuration
5. Kali Linux static IP configuration
6. Virtual-machine snapshot creation

> **📝 Note:** 7-Zip, Oracle VirtualBox, and Kali Linux were already installed on my system before this lab began. Therefore, this report verifies the existing installations and focuses primarily on configuring the NAT Network, assigning a static IP address to Kali Linux, testing connectivity, and creating a recovery snapshot.

---

# 🪜 Lab Setup Procedure

## 1️⃣ 7-Zip Verification

### What I Did

I confirmed that 7-Zip was already installed and functioning correctly on the Windows host computer.

### Why It Was Required

7-Zip is used to extract compressed files, including downloaded Kali Linux virtual-machine images and other laboratory resources.

```text
Software : 7-Zip
Purpose  : Archive extraction
Status   : Already installed
```

---

## 2️⃣ Oracle VirtualBox Verification

### What I Did

I confirmed that Oracle VirtualBox was already installed and ready to host the cybersecurity laboratory.

### Why It Was Required

Oracle VirtualBox acts as the hypervisor for this project. It provides the virtual environment required to run Kali Linux and other laboratory machines on the host computer.

```text
Software : Oracle VirtualBox
Version  : 7.2.14
Type     : Type-2 hypervisor
Status   : Already installed
```

### Evidence

![Oracle VirtualBox installation](virtualbox.png)

---

## 3️⃣ Kali Linux Verification

### What I Did

I verified that the Kali Linux virtual machine was already installed, imported, and available in Oracle VirtualBox.

### Why It Was Required

Kali Linux serves as the main security-testing operating system for this laboratory. It provides a Linux environment and a collection of tools for networking, security analysis, and authorised penetration testing.

```text
Operating System : Kali Linux
Version          : 2025.1
Platform         : Oracle VirtualBox
Purpose          : Cybersecurity testing
Status           : Already installed
```

### Evidence

![Kali Linux virtual machine](kalilinux.png)

---

## 4️⃣ NAT Network Configuration

### What I Did

I created a dedicated NAT Network in Oracle VirtualBox and connected the Kali Linux virtual machine to it.

### Why It Was Required

The NAT Network provides a controlled virtual networking environment. It enables the laboratory machines to communicate with one another while also allowing internet access through the host computer.

```text
Network Type : NAT Network
Network CIDR : 10.0.0.0/24
Gateway      : 10.0.0.1
DHCP         : Enabled
```

### Evidence

![VirtualBox NAT Network configuration](Natnetwork.png)

---

## 5️⃣ Kali Linux IP Address Configuration

### What I Did

I assigned a static IPv4 address to the Kali Linux virtual machine and configured its default gateway and DNS server.

### Why It Was Required

A static IP address ensures that the Kali Linux machine retains a predictable network address. This makes the system easier to identify, access, and use during laboratory exercises.

```text
IP Address      : 10.0.0.2/24
Default Gateway : 10.0.0.1
DNS Server      : 8.8.8.8
Addressing Type : Static
```

### Configuration Evidence

![Kali Linux static IP configuration](configure.png)

### Connectivity Verification

The configuration was verified to confirm that Kali Linux received the correct address and could communicate through the NAT Network.

![Kali Linux connectivity verification](proof.png)

---

## 6️⃣ Virtual Machine Snapshot Creation

### What I Did

I created a snapshot after completing and verifying the Kali Linux virtual-machine configuration.

### Why It Was Required

The snapshot provides a recovery point for the virtual machine. If a future configuration change or laboratory exercise causes a problem, the machine can be restored to this working state.

```text
Snapshot Name : Current State
Machine       : Kali Linux
Purpose       : Backup and recovery
Status        : Successfully created
```

### Evidence

![Kali Linux virtual-machine snapshot](snapshot.png)

---

## ✅ Lab Verification

The laboratory setup was considered successful after confirming that:

- Oracle VirtualBox launched correctly
- Kali Linux started successfully
- The virtual machine was connected to the NAT Network
- Kali Linux used the static address `10.0.0.2/24`
- The default gateway was configured as `10.0.0.1`
- The DNS server was configured as `8.8.8.8`
- Network and internet connectivity were available
- A working recovery snapshot was created

---

## 🧠 Skills and Knowledge Gained

By completing this lab, I developed practical knowledge and experience in:

- Setting up and managing virtual machines
- Using Oracle VirtualBox as a hypervisor
- Configuring a Kali Linux virtual machine
- Creating and managing a NAT Network
- Understanding IPv4 addressing and subnet notation
- Assigning a static IP address in Kali Linux
- Configuring a default gateway and DNS server
- Testing network connectivity and DNS resolution
- Documenting technical procedures with supporting evidence
- Creating snapshots for backup and recovery

---

## 🔐 Responsible and Ethical Use

This cybersecurity laboratory was created strictly for education, personal development, and authorised security testing.

All tools and techniques used in this environment must only be applied to systems, networks, and applications that I own or have received explicit permission to test. Unauthorised access, scanning, disruption, testing, or modification of computer systems is prohibited.

---

## 🏁 Conclusion

The cybersecurity virtual lab was successfully configured using Oracle VirtualBox and Kali Linux.

A dedicated NAT Network was created using the `10.0.0.0/24` subnet, and Kali Linux was assigned the static IP address `10.0.0.2/24`. The default gateway and DNS server were also configured, after which network connectivity was verified.

Finally, a virtual-machine snapshot was created to preserve the working configuration and provide a reliable recovery point for future cybersecurity exercises.

---

## 👨‍🏫 Acknowledgement

**Mentor:** Waqas Karim (CCIE)

Special appreciation goes to my mentor for providing the technical guidance, practical knowledge, and learning opportunity required to complete this laboratory project successfully.

---

<div align="center">

### Report prepared by Praise Testimony

**Cybersecurity Virtual Lab • Week 1**

</div>