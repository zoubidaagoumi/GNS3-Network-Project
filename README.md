# GNS3 Network Project

A routed-network lab built in **GNS3** using Cisco 3725 routers, Ethernet switches, and Virtual PCs (VPCS). The repository includes the saved topology, device startup configurations, and a packet capture.

## Topology

The saved project contains:

- **3 routers:** R1, R2, and R3 (Cisco 3725)
- **3 Ethernet switches:** Switch1, Switch2, and Switch3
- **3 virtual PCs:** PC1, PC2, and PC3
- **8 network links** in the GNS3 project

The routers connect the LAN segments and use manually configured IPv4 static routes to reach remote subnets.

## IP addressing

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

Each VPCS host uses its corresponding router LAN interface as its default gateway.

## Static routing

The saved router startup configurations include these routes:

- **R1:** 100.182.151.0/24 and 100.182.153.0/24
- **R2:** 100.182.147.0/24, 100.182.152.0/24, and 100.182.153.0/24
- **R3:** 100.182.147.0/24, 100.182.150.0/24, and 100.182.151.0/24

## Repository layout

```text
.
├── README.md
└── network-project/
    ├── GNS3-PROJECT.gns3
    └── project-files/
        ├── captures/
        │   └── PC1_Ethernet0_to_Switch1_Ethernet0.pcap
        ├── dynamips/
        │   └── router UUID folders and startup configurations
        └── vpcs/
            └── VPCS UUID folders and startup settings
```

**Important:** Keep `GNS3-PROJECT.gns3` together with its `project-files/` directory. GNS3 refers to device files through its internal project structure, so the UUID-based folders should not be renamed or rearranged independently.

## Open the project

1. Install GNS3.
2. Clone or download this repository.
3. Open `network-project/GNS3-PROJECT.gns3` in GNS3.
4. Ensure the required Cisco IOS image for the Cisco 3725 routers is available in your local GNS3 installation. IOS images are not included.
5. Start the devices and inspect the router and VPCS configurations.

The packet capture can be opened separately with Wireshark.

## Skills demonstrated

- Building a multi-router topology in GNS3
- IPv4 addressing and subnetting
- Router interface configuration
- Static routing
- Connecting LAN segments through Ethernet switches
- Packet-capture inspection with Wireshark

## Verification note

This repository preserves the saved GNS3 topology and device startup configurations. End-to-end connectivity has not been independently re-tested on a fresh GNS3 installation as part of this repository update.

**Tools:** GNS3 · Cisco IOS (3725) · VPCS · Wireshark
