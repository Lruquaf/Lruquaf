# Yavuz Selim Tunçer

**Software Engineer · Backend & Full-Stack · Blockchain · Linux & Networking**

I’m a computer engineer with 3+ years of experience building software. I’ve taken products from definition through production, building the interfaces, APIs, and background services behind them. I’m especially interested in how systems behave when traffic grows, an event goes missing, or a deployment fails.

[Public projects](#public-projects) · [Production work](#production-work) · [Networking labs](#networking-labs) · [LinkedIn](https://www.linkedin.com/in/yavuz-selim-tun%C3%A7er-6634581b4/)

## Public projects

**[ScoreLogic](https://github.com/Lruquaf/score-logic-app)** is a daily football logic puzzle app built with Next.js and PostgreSQL. I built a publishing workflow that validates puzzles, stages revisions for review, and lets editors schedule releases or roll them back. The repository also includes automated tests, request tracing, and Redis-backed rate limiting.

**[ZKBoys](https://github.com/Lruquaf/ZKBoys)** is an NFT minting contract with whitelist and public sale flows. I tested it on zkSync Era testnet before deploying it to mainnet. The repository includes the contract address and explains the differences between the local and zkSync test setups.

**[Smart contract security reviews](https://github.com/Lruquaf/my-security-reviews)** collects my practice reviews of smart contracts. It complements my development work with a focus on contract behavior, failure cases, and security assumptions.

**[Walmart M5 forecasting](https://github.com/Lruquaf/walmart-m5-forecasting)** is the companion repository for my bachelor’s thesis at Turkish-German University. I developed and evaluated FCNN and LightGBM pipelines for retail sales forecasting, including time-series feature engineering and analysis of model performance and resource use.

## Production work

**ProtoHQ · Dashone Tech.** As product owner and sole software engineer, I built a multi-tenant Web3 operations platform for contract monitoring, alerts, and transaction workflows. I moved event processing to background workers and reworked the live feed with WebSockets, bringing observed update latency from about 17 seconds to 2–2.5 seconds. In production, a TLS reverse proxy handled public traffic while the API, PostgreSQL, and Redis stayed on the internal Docker network.

**ArtSense · Dashone Tech.** I built the smart contract protocol and the application used to manage artwork sales, inventory, and refunds. A worker verified signed webhooks and recovered missed events before sending live updates to the dashboard. I deployed the stack to an Ubuntu host through an SSH bastion.

**Choz.** I built TypeScript REST APIs for quizzes and scoring and used Redis-backed jobs to process results. I integrated Mina-based rewards and kept payout status synchronized with application records.

**Fluton Labs.** I helped build a prototype for confidential cross-chain token transfers between Fhenix and Zama. I implemented the Zama-side fully homomorphic encryption (FHE) integration.

## Networking labs

I completed the lab syllabus of the Jeremy’s IT Lab CCNA 200-301 course in Cisco Packet Tracer, alongside Tanenbaum’s *Computer Networks*. **[My-Networking-Labs](https://github.com/Lruquaf/My-Networking-Labs)** holds 48 labs, each with its topology file, a diagram and a written report, plus a 75-page book of course notes built from Markdown.

- **CCNA Mega Lab.** Built a 31-device, two-office campus network with redundant core switches and two internet links: EtherChannel, Rapid PVST+ and HSRP aligned per VLAN, OSPF, DHCP relay, NAT, ACLs, port security, DHCP snooping, Dynamic ARP Inspection, IPv6 and a controller-managed WLAN. I compared every device configuration with the answer network in the activity file and traced the mistakes I had fixed along the way.
- **Troubleshooting.** Diagnosed static routing and OSPF faults across multi-router topologies, from wrong next hops to timer and network-type mismatches, and checked both directions of each path.
- **Switching.** Calculated root bridges and spanning-tree port roles by hand, then tuned per-VLAN load sharing across distribution switches.
- **Services and security.** Configured DHCP, DNS, NTP, SNMP, Syslog, SSH, NAT and PAT, standard and extended ACLs, QoS, GRE tunnels and wireless LAN controllers.

Outside Packet Tracer, I use Wireshark and tcpdump to inspect traffic, VirtualBox and VMware Workstation for lab virtual machines, and PuTTY and SecureCRT for SSH and console access.

I’m interested in network automation because it builds on work I already do with Python, REST APIs, and shell scripts. My deployment work has also given me experience with SSH, container networking, and service health checks. I bring the same habit of checking observable system state to my routing and switching labs.

## Tools I work with

| Area | Tools and practices |
| --- | --- |
| Application development | TypeScript, Node.js, React, Next.js, NestJS, Python, Flask |
| Backend and infrastructure | REST APIs, PostgreSQL, Redis, MongoDB, Linux, Docker Compose, GitHub Actions |
| Blockchain and quality | Solidity, EVM, Foundry, Safe, fuzz and invariant testing, API integration tests |
| Networking | Cisco IOS, Packet Tracer, TCP/IP, subnetting, VLANs, STP, EtherChannel, OSPF, EIGRP, HSRP, ACLs, NAT, IPv6 |
| Network tools and labs | Wireshark, tcpdump, VirtualBox, VMware Workstation, PuTTY, SecureCRT |

I co-founded and taught at TAU Blockchain. I use AI coding tools to help plan changes, explore implementations, and test behavior. I own the architecture decisions and verify the results.
