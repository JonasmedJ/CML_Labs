# OSPF Lab 3 - P2MP, Authenticated Virtual Link, E1 vs E2 - Verification & answers

## Task S - Layer 2 switching
- `show vlan brief` → VLAN 100 with the router-facing ports, VLAN 999 (PARKING) with the unused ports.
- `show interfaces status` → unused ports *disabled*; router ports *connected* once both ends are up.
- `show spanning-tree vlan 100` → mode *rstp*; router ports show as **Edge** (PortFast).
- `show mac address-table vlan 100` → one MAC per connected router (learned on its access port).
- **Answer:** PortFast moves the port straight to forwarding (no listening/learning delay), so the routing protocol's hellos aren't held up for ~30 s. It's safe because a router port never creates a bridging loop. Use BPDU Guard on edge ports facing untrusted devices.


> Costs: reference bandwidth 100000 Mbps → IOL Ethernet (10 Mbps) cost **10000**, loopback (8 Gbps) cost **12**.

## Task 1b - Link-local addresses
- Each IPv6 Ethernet interface has `ipv6 address FE80::X link-local` (X = router number). `show ipv6 interface brief` → e.g. *Ethernet0/0 [up/up] FE80::1, 2001:DB8:...*.
- From now on, IPv6 IGP neighbor tables and next hops show the **readable** link-local of the neighbor: `show ipv6 route` → `via FE80::2, Ethernet0/0`.
  EIGRP and OSPFv3 neighbor tables and IS-IS IPv6 next hops use the link-local address too.
- **Answers:** a link-local address is only valid on **one link** (scope link-local), and routers never forward packets sourced from or destined to FE80::/10.
  So it only has to be unique **per link**, and Duplicate Address Detection runs per link. The same FE80::1 on several interfaces is therefore fine.
  IGPs exchange packets and learn next hops on the local link, so they use the **link-local** address of the neighbor. Because a link-local address on its own
  is ambiguous (it could exist on any link), it's always paired with the **outgoing interface**.

## Task 3 - Point-to-multipoint
- `show ip ospf interface e0/0` → *Network Type POINT_TO_MULTIPOINT*, *Hello 30, Dead 120*, no DR/BDR lines.
- `show ip ospf neighbor` on R1 → R2 and R3 in state **FULL/  -** (no DR role).
- R4 `show ip route ospf | include 10.10.0` → **O IA 10.10.0.1/32, 10.10.0.2/32, 10.10.0.3/32** (host routes), and no 10.10.0.0/24.
- **Answer:** P2MP treats the segment as a set of point-to-point links. Each router advertises its own interface address as a /32 (stub link) so
  that the other routers can reach it through the right neighbor, even on NBMA clouds where not every router can talk to every other.

## Task 4 - Area authentication
- `area 0 authentication message-digest` under OSPF + `ip ospf message-digest-key 1 md5 AREA0-KEY` on e0/0 (R1-R3).
- `show ip ospf | section Area BACKBONE` → *Area has message digest authentication*.
- `show ip ospf interface e0/0` → *Message digest authentication enabled, Youngest key id is 1*.

## Task 5 - Authenticated virtual link
- R2: `area 1 virtual-link 10.0.0.4 message-digest-key 1 md5 AREA0-KEY`. R4: `area 1 virtual-link 10.0.0.2 message-digest-key 1 md5 AREA0-KEY`.
- **R4 also needs `area 0 authentication message-digest`.** The virtual link makes R4 an area 0 router, and the authentication *type* for area 0
  must match R2's. Without it the virtual link stays down, and `debug ip ospf adj` on R2 shows *Mismatched Authentication type*.
- Also accepted: setting the type on the virtual link itself, i.e. `area 1 virtual-link 10.0.0.2 authentication message-digest message-digest-key 1 md5 AREA0-KEY`.
- `show ip ospf virtual-links` → *Virtual Link OSPF_VL0 to router 10.0.0.4 is up ... Message digest authentication enabled*.
- R5 `ping 10.0.0.1` → success. R1 has **O IA 10.0.0.5/32** and **O IA 10.10.45.0/24**.

## Task 6 - Totally stubby + range cost
- R3: `area 2 stub no-summary` + `area 2 range 10.6.0.0 255.255.252.0 cost 50`. R6: `area 2 stub`.
- R6 `show ip route ospf` → only **O*IA 0.0.0.0/0**.
- R1 `show ip route 10.6.0.0 255.255.252.0` → **O IA 10.6.0.0/22**, metric = 10000 (R1 e0/0) + **50** = **10050**.
  (Without `cost`, the summary would use the highest component cost: 12 + 10000 → **10012** on R1.)

## Task 7 - NSSA with ABR+ASBR
- R1: `area 3 nssa no-redistribution default-information-originate`.
- R7 `show ip route ospf` → **O*N2 0.0.0.0/0**, O IA routes for the rest of the network, and **no 198.19.x** routes.
- R7 `show ip ospf database nssa-external` → its own 198.18.0.0 (type 1 metric) + the default from 10.0.0.1. **No 198.19.0.0**.

## Task 8 - ASBR summary
- R1: `summary-address 198.19.0.0 255.255.254.0` → R2 `show ip route 198.19.0.0 255.255.254.0` → **O E2 198.19.0.0/23**. No /24s anywhere.

## Task 9 - E1 vs E2
- R4 `show ip route 198.18.0.0` → **O E1** via **10.10.24.2** (toward R2 → R1 → R7), even though R5 is directly connected and offers an **E2** route.
- **Explanation:** OSPF route preference is **O > O IA > E1/N1 > E2/N2**, and it is checked **before** any metric. Every E1 route beats every E2 route.
  The type-7 N1 from R7 is translated by R1 into a type-5 E1.
- **Bonus:** with both as E2 (metric 20), the tie-break is the **forward metric** (the cost to the ASBR/forwarding address), so R4 picks **R5**.

## Task 10 - OSPFv3 AF
- `show ospfv3 neighbor` on R1 → 10.0.0.2 and 10.0.0.3, **FULL/  -** on Et0/0.
- `show ospfv3 interface e0/0` → *Network Type POINT_TO_MULTIPOINT*.
- R1 `ping 2001:db8:c::3` → success.

## Task 11 - Answers
1. Broadcast: DR/BDR, multicast discovery, 10/40. Non-broadcast: DR/BDR, **manual neighbors**, 30/120. Point-to-point: no DR, multicast, 10/40.
   Point-to-multipoint: no DR, multicast, 30/120, /32 host routes. P2MP non-broadcast: no DR, **manual neighbors**, 30/120.
2. The type-7 LSAs an ABR/ASBR would create for its own redistribution are generated automatically into the NSSA. `no-redistribution` stops that
   generation for the NSSA while still sending the same routes as type-5 into normal areas. A route-map on `redistribute` would block them everywhere.
3. The **P (propagate) bit** tells the NSSA ABR whether to translate the type-7 into a type-5. A type-7 created by an ABR into its own NSSA has P=0.
