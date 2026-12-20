# Campus Network Lab - MST, EtherChannel, HSRP

My CCNP ENCOR practice project. I built a small campus network in Cisco Modeling Labs (DevNet Sandbox) with 4 IOL-L2 switches and 2 Linux hosts, and tested what happens when a core switch fails.

![Topology](screenshots/01-topology.jpg)

## What I built

- 2 core switches (CORE1, CORE2) and 2 access switches (ACC1, ACC2)
- Each access switch connects to both cores
- VLAN 10 (users), VLAN 20 (servers), VLAN 99 (management)
- 802.1Q trunks between all switches
- LACP EtherChannel (Po1) between the cores
- MST: instance 1 = VLAN 10, 99 (root CORE1), instance 2 = VLAN 20 (root CORE2)
- Inter-VLAN routing with SVIs on the cores
- HSRP gateway .1 for each VLAN. CORE1 is active for 10 and 99, CORE2 for 20
- PortFast and BPDU Guard on the PC ports

| VLAN | Subnet | Gateway (HSRP) | CORE1 | CORE2 |
|---|---|---|---|---|
| 10 | 192.168.10.0/24 | .1 | .2 | .3 |
| 20 | 192.168.20.0/24 | .1 | .2 | .3 |
| 99 | 192.168.99.0/24 | .1 | .2 | .3 |

## Tests

- `show etherchannel summary`: Po1(SU), both ports (P)
- `show spanning-tree mst 1` / `mst 2` on ACC1: a different uplink is blocked in each instance, so both uplinks are used
- `show standby brief`: CORE1 active for VLAN 10/99, CORE2 active for VLAN 20
- Ping from PC10 (VLAN 10) to PC20 (VLAN 20): works

**Failover test:** I ran a ping from PC10 to PC20 and stopped CORE1. 8 pings were lost and then traffic went through CORE2. When CORE1 came back it became active again (preempt).

![Failover ping](screenshots/07-failover-ping.png)

## Problems I had and fixed

- Both cables from ACC1 went to CORE2. I saw it because the same uplink was forwarding in both MST instances. I fixed the cabling.
- I typed `standby priority 110` without the group number, so it went to group 0. Fixed with `standby 20 priority 110`.
- HSRP was stuck in Init. The SVI was administratively down, so I added `no shutdown`.
- On the Linux PC I typed `defualt` instead of `default`, so the ping failed.

## What I learned

- MST name, revision and VLAN mapping must be the same on all switches.
- The STP root and the HSRP active should be on the same switch.
- VLANs are saved in vlan.dat, not in the running config.
- Show commands are how you find mistakes.

## Files

- `configs/` - config of each switch and the PCs
- `screenshots/` - outputs from the lab
