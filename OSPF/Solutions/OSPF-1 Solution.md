# OSPF Lab 1 - DR Control, Virtual Link, Stubby & NSSA - Verification & answers

## Task S - Layer 2 switching
- `show vlan brief` → VLAN 123 with the router-facing ports, VLAN 999 (PARKING) with the unused ports (trunk ports are not listed in `show vlan brief`).
- `show interfaces status` → unused ports *disabled*; router ports *connected* once both ends are up.
- `show spanning-tree vlan 123` → mode *rstp*; router ports show as **Edge** (PortFast).
- `show interfaces trunk` on SW1/SW2 → e0/3/e0/3 *Mode on, Encapsulation 802.1q, Status trunking, Native vlan 999*, allowed **123,999**.
- IOL-L2 needs `switchport trunk encapsulation dot1q` before `switchport mode trunk`. If your image rejects the command, it only supports 802.1Q, so leave it out.
- `show spanning-tree root` → SW1 is root for VLAN 123 and 999 (priority 4096 + VLAN ID).
- `show mac address-table vlan 123` → one MAC per connected router (learned on its access port, or on the trunk for routers behind the other switch).
- **Answers:** untagged frames on a trunk belong to the native VLAN, so a native VLAN that carries user traffic allows VLAN-hopping (double tagging) and leaks frames when the native VLANs mismatch. Moving it to an unused VLAN removes that risk. DTP lets an attacker or a misconfigured port negotiate a trunk. `switchport nonegotiate` with a static trunk turns that off.


> The solutions configure the OSPF processes **before** the interfaces, so that `ip ospf 1 area X` attaches to a
> process that already has the right router ID. If you enabled OSPF before setting the router ID, use
> `clear ip ospf process`.

## Task 1b - Link-local addresses
- Each IPv6 Ethernet interface has `ipv6 address FE80::X link-local` (X = router number). `show ipv6 interface brief` → e.g. *Ethernet0/0 [up/up] FE80::1, 2001:DB8:...*.
- From now on, IPv6 IGP neighbor tables and next hops show the **readable** link-local of the neighbor: `show ipv6 route` → `via FE80::2, Ethernet0/0`.
  EIGRP and OSPFv3 neighbor tables and IS-IS IPv6 next hops use the link-local address too.
- **Answers:** a link-local address is only valid on **one link** (scope link-local), and routers never forward packets sourced from or destined to FE80::/10.
  So it only has to be unique **per link**, and Duplicate Address Detection runs per link. The same FE80::1 on several interfaces is therefore fine.
  IGPs exchange packets and learn next hops on the local link, so they use the **link-local** address of the neighbor. Because a link-local address on its own
  is ambiguous (it could exist on any link), it's always paired with the **outgoing interface**.

## Task 2 - Baseline
- `show ip ospf neighbor` on R1: 2.2.2.2 and 3.3.3.3 on e0/0, 4.4.4.4 on e0/1.
- `show ip ospf interface brief` → costs: Ethernet (10 Mbps on IOL) = **100**, loopbacks = **1** with reference bandwidth 1000.
- R5 loopbacks with `ip ospf network point-to-point` are advertised as /24 (otherwise loopbacks are always /32).

## Task 3 - DR/BDR
- `show ip ospf neighbor` on R3 → R1 **FULL/DR**, R2 **FULL/BDR**. On R1 → R3 shows **FULL/DROTHER**.
- Priorities in the solution: R1 255, R2 100, R3 **0** (0 = never eligible).
- **The election is not preemptive.** If R2 or R3 was already DR, run `clear ip ospf process` (on R2/R3, or on all three) to force a new election.

## Task 4 - Authentication
- `show ip ospf interface e0/0` → *Cryptographic authentication enabled, Sending SA: Key 1, Algorithm HMAC-SHA-256 - key chain OSPF-KC*.
- **Answer:** `area 0 authentication` turns on authentication for **every area 0 interface, including the virtual
  link** (a virtual link is an area 0 interface). R4 would then need matching authentication on the virtual link,
  or the virtual link stays down.

## Task 5 - Network types
- `show ip ospf interface e0/1` on R1 → *Network Type POINT_TO_POINT*, and there is no DR/BDR line.
- **Answer:** broadcast (default on Ethernet), point-to-point, non-broadcast (NBMA, needs `neighbor`), point-to-multipoint,
  and point-to-multipoint non-broadcast (needs `neighbor`). Both sides must agree on whether there is a DR, and timers must match.

## Task 6 - Virtual link
- R1/R4: `area 1 virtual-link <other RID>` → `show ip ospf virtual-links` → *Virtual Link OSPF_VL0 to router 4.4.4.4 is up ... Transit area 1*.
- `show ip ospf neighbor` on R1 lists 4.4.4.4 twice (once on e0/1, once on OSPF_VL0).
- **Answer:** area 1 is the transit area; the virtual link itself belongs to **area 0**.

## Task 7 - Totally stubby
- R6 `show ip route ospf` → only **O*IA 0.0.0.0/0 via 10.0.26.2**, and no other O IA or E routes.
- R6 `show ip ospf database` → Router (type 1) LSAs plus **one** Summary Net (type 3) LSA for 0.0.0.0. No type 4/5.
- Only the ABR (R2) needs `no-summary`. R6 just needs `area 2 stub` (the stub flag must match, or no adjacency forms).

## Task 8 - NSSA
- R7 `show ip ospf database nssa-external` → 4 type-7 LSAs (192.168.16-19.0) **plus a type-7 default from R3**.
- R7 `show ip route` → **O*N2 0.0.0.0/0 via 10.0.37.3** (from `area 3 nssa default-information-originate` on R3).
- R3 `show ip ospf | include Translat` → R3 performs type-7 → type-5 translation.
- `show ip ospf database external` on R1 → advertising router **3.3.3.3** (the translator), not 7.7.7.7.

## Task 9 - Summarization
- Inter-area summary on the **ABR R4**: `area 5 range 172.20.0.0 255.255.252.0` → R1 shows **O IA 172.20.0.0/22**.
  (5.5.5.5/32 is outside the range and stays as a separate O IA route.)
- External summary on the **NSSA translator R3**: `summary-address 192.168.16.0 255.255.252.0` → R1 shows a single external
  **192.168.16.0/22**. **R3** (the translator) still has the four **O N1** /24s plus the `192.168.16.0/22 ... Null0` discard route. R7 has them as **C** (connected).
  The metric type of the translated summary is normally E1 when all components are N1 (it can differ by IOS version).
- Both summarizing routers install a **Null0** discard route for their summary.

## Task 10 - OSPFv3
- `show ospfv3 neighbor` on R2 → R1 and R3 (e0/0, area 0), R6 (e0/1, area 2).
- R6 `show ipv6 route ospf` → **OI ::/0** only (totally stubby), plus intra-area routes.
- `ping 2001:db8::1 source loopback0` from R6 succeeds.

## Task 11 - Path preference
Order (independent of cost): **intra-area (O) > inter-area (O IA) > external type 1 (E1/N1) > external type 2 (E2/N2)**.
Examples on R1: O 2.2.2.2/32, O IA 172.20.0.0/22, O E1 (or E2) 192.168.16.0/22.
