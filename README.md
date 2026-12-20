# Enterprise Campus Network — MST, EtherChannel & HSRP (Cisco CML)

A redundant two-tier campus network built and tested in **Cisco Modeling Labs (CML)** with Cisco IOL-L2 switches.
The project covers CCNP ENCOR switching topics: **MST load balancing, LACP EtherChannel, inter-VLAN routing with SVIs, and first-hop redundancy with HSRP**, all verified with a live failover test.

**Author:** Lihi Moskovitz · CCNA · studying for CCNP ENCOR

---

## Topology

Each access switch has an uplink to **both** core switches, so there is no single point of failure.

![Topology in CML](screenshots/01-topology.jpg)

| Device | Role | Platform |
|---|---|---|
| CORE1, CORE2 | Distribution/Core, L3 (SVI + HSRP) | IOL-L2 |
| ACC1, ACC2 | Access, L2 | IOL-L2 |
| PC10, PC20 | End hosts | Linux (Tiny Core) |

## Addressing & design

| VLAN | Name | Subnet | Gateway (HSRP VIP) | CORE1 | CORE2 | MST Instance | Primary (STP Root + HSRP Active) |
|---|---|---|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | .1 | .2 | .3 | 1 | CORE1 |
| 20 | SERVERS | 192.168.20.0/24 | .1 | .2 | .3 | 2 | CORE2 |
| 99 | MGMT | 192.168.99.0/24 | .1 | .2 | .3 | 1 | CORE1 |

**Design principle:** the MST root bridge and the HSRP Active router are on the **same switch** for each VLAN group, so traffic takes the shortest path to its gateway.

## Technologies

- **VLANs and 802.1Q trunks.** Only VLANs 10, 20 and 99 are allowed on the trunks.
- **EtherChannel (LACP, `mode active`).** Two links between the cores form Port-channel1, so STP does not block either link.
- **MST (802.1s).** Region `CAMPUS`, revision 1. Instance 1 carries VLANs 10 and 99 with CORE1 as root; instance 2 carries VLAN 20 with CORE2 as root. Both uplinks of every access switch forward traffic, each for a different instance.
- **Inter-VLAN routing** with SVIs on the core switches (`ip routing`).
- **HSRP.** A virtual gateway (.1) per VLAN, with `priority 110` and `preempt` on the primary core.
- **Edge protection.** Access ports use `spanning-tree portfast` and `bpduguard enable`.

## Verification

| Test | Command | Result |
|---|---|---|
| Trunks | `show interfaces trunk` | All inter-switch links trunking, VLANs 10,20,99 |
| EtherChannel | `show etherchannel summary` | `Po1(SU) LACP Et0/0(P) Et0/1(P)` |
| MST roots | `show spanning-tree mst 1` / `mst 2` | CORE1 is root of MST1; CORE2 is root of MST2 |
| Load balancing | `show spanning-tree mst 1/2` on ACC1 | MST1: Et0/3 (to CORE1) FWD, Et0/2 BLK. MST2: the reverse |
| HSRP | `show standby brief` | CORE1 Active for VLAN 10 and 99; CORE2 Active for VLAN 20 |
| Inter-VLAN | `ping 192.168.20.10` from PC10 | 0% loss |

### Screenshots

| EtherChannel (CORE2) | MST2 root (CORE2) |
|---|---|
| ![](screenshots/02-etherchannel-summary-core2.jpg) | ![](screenshots/03-mst2-root-core2.jpg) |

| ACC1 uplinks in MST1 | HSRP on CORE1 | HSRP on CORE2 |
|---|---|---|
| ![](screenshots/04-acc1-mst1-uplinks.png) | ![](screenshots/05-hsrp-core1.png) | ![](screenshots/06-hsrp-core2.jpg) |

## Failover test

1. A continuous ping ran from PC10 (VLAN 10) to PC20 (VLAN 20).
2. CORE1, the HSRP Active gateway for VLAN 10, was shut down during the ping.
3. **Result:** 8 pings were lost (~8 s), then traffic resumed through CORE2 with no manual intervention.
4. When CORE1 came back, `preempt` made it Active again for VLANs 10 and 99.

![Failover ping: seq 5-12 lost, then recovered through CORE2](screenshots/07-failover-ping.png)

The ~8 s outage matches HSRP's default hold time (10 s). In production it can be reduced with `standby <grp> timers msec 200 msec 750` or BFD.

## Troubleshooting log (real issues found and fixed)

| Symptom | Root cause | Fix |
|---|---|---|
| ACC1 forwarded on the same uplink in both MST instances | Both ACC1 cables went to CORE2 (bad cabling) | Recabled so each access switch connects to both cores |
| `show standby brief` showed priority 100 and no `P` | `standby priority 110` was typed without a group number, so it went to group 0 | `no standby 0 ...`, then `standby 20 priority 110` / `preempt` |
| HSRP stuck in `Init` on VLAN 20 | SVI was `administratively down` | `no shutdown` on `interface vlan 20` |
| Ping: `Network is unreachable` on the Linux host | Typo `defualt` in the route command, and the IP was not set | Re-ran `ifconfig` and `route add default gw` |
| Trunk mode `auto` on ACC1 | Trunk formed only through DTP negotiation | Set `switchport mode trunk` explicitly |

## Files

- `configs/` contains the full configs of CORE1, CORE2, ACC1 and ACC2.
- `Campus-MST-Lihi.yaml` is the CML lab file (import it into CML to rebuild the lab).
- `screenshots/` contains verification outputs and the failover test.

## How to run

1. Reserve the free **Cisco DevNet Sandbox: Cisco Modeling Labs**.
2. Connect with the VPN, open CML and **Import** `Campus-MST-Lihi.yaml`, then start the lab.
3. Create VLANs 10, 20 and 99 on every switch (VLANs are stored in `vlan.dat`, not in the running config).
4. Configure the PCs:
   `sudo ifconfig eth0 192.168.10.10 netmask 255.255.255.0 up && sudo route add default gw 192.168.10.1`
