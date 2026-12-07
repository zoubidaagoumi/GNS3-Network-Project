# GNS3 Network Project

A small routed-network simulation built with **GNS3**, using Cisco 3725 routers, Ethernet switches, and Virtual PCs (VPCS). The repository contains the GNS3 project file, router startup configurations, PC startup settings, and one packet-capture file.

## Topology

The saved topology contains:

- **3 routers:** R1, R2, and R3 (Cisco 3725)
- **3 Ethernet switches:** Switch1, Switch2, and Switch3
- **3 virtual PCs:** PC1, PC2, and PC3
- **8 network links** in the GNS3 project

The routers connect the LAN segments and use static routes to reach remote subnets.

## IP Addressing

| Device | Interface | IP address | Subnet mask |
|---|---|---:|---:|
| PC1 | Ethernet0 | 100.182.147.2 | 255.255.255.0 |
| R1 | FastEthernet0/0 | 100.182.147.1 | 255.255.255.0 |
| R1 | FastEthernet0/1 | 100.182.150.1 | 255.255.255.0 |
| R1 | FastEthernet1/0 | 100.182.152.1 | 255.255.255.0 |
| R2 | FastEthernet0/0 | 100.182.151.1 | 255.255.255.0 |
| R2 | FastEthernet0/1 | 100.182.150.2 | 255.255.255.0 |
| PC2 | Ethernet0 | 100.182.151.2 | 255.255.255.0 |
| R3 | FastEthernet0/0 | 100.182.153.1 | 255.255.255.0 |
| R3 | FastEthernet0/1 | 100.182.152.2 | 255.255.255.0 |
| PC3 | Ethernet0 | 100.182.153.2 | 255.255.255.0 |

Default gateways configured on the VPCS hosts are the corresponding router LAN interface addresses.

## Routing

The router startup configurations include manually configured IPv4 static routes for remote networks:

- **R1** has routes to 100.182.151.0/24 and 100.182.153.0/24.
- **R2** has routes to 100.182.147.0/24, 100.182.152.0/24, and 100.182.153.0/24.
- **R3** has routes to 100.182.147.0/24, 100.182.150.0/24, and 100.182.151.0/24.

## Repository Contents

```text
network-project/
├── GNS3-PROJECT.gns3
└── project-files/
    ├── captures/
    │   └── PC1_Ethernet0_to_Switch1_Ethernet0.pcap
    ├── dynamips/
    │   └── router folders and startup configurations
    └── vpcs/
        └── PC startup settings
```

The `.gns3` file stores the topology. The `dynamips` folders contain router-related files and startup configurations, while the `vpcs` folders contain the virtual PC startup settings. The `.pcap` file can be opened with Wireshark for packet inspection.

## How to Open

1. Install GNS3.
2. Clone or download this repository.
3. In GNS3, open `network-project/GNS3-PROJECT.gns3`.
4. Make sure the required Cisco IOS image for the Cisco 3725 routers is available in your local GNS3 installation. IOS images are not included in this repository.
5. Start the devices and inspect the router and VPCS configurations.

## Skills Practiced

- Building a multi-router network topology in GNS3
- Working with Cisco router interfaces
- IPv4 addressing and subnet masks
- Configuring static routes
- Connecting LAN segments through Ethernet switches
- Inspecting packet captures with Wireshark

## Notes

This repository preserves the saved GNS3 lab files and device startup configurations. The README describes the configuration present in those files; it does not claim that end-to-end connectivity tests have been rerun on a fresh GNS3 installation.

---

**Tools:** GNS3 · Cisco IOS (3725) · VPCS · Wireshark
