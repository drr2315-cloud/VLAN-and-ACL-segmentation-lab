# VLAN Segmentation & Inter-VLAN ACL Lab (Cisco Packet Tracer)

A router-on-a-stick lab that segments a small office network into four VLANs
(Admin, HR, IT, Guest) and enforces traffic policy between them using extended
IP access control lists. Built and validated in Cisco Packet Tracer 9.0.

The project demonstrates VLAN design, 802.1Q trunking, subinterface-based
inter-VLAN routing, and least-privilege network segmentation — with a
deliberate focus on *why* each control exists and how it would be hardened for
production.

---

## Topology

```
                        ISR4331 (Router)
                   Gi0/0/0  ── 802.1Q trunk ──┐
              ┌── .10  .20  .30  .40           │
              │  (subinterfaces, one per VLAN) │
              │                                │
                                          Fa0/24 (trunk)
                                    ┌───────────────────┐
                                    │   2960 Switch     │
                                    └─┬───┬───┬───┬─────┘
                                  Fa0/1 0/2 0/3 0/4
                                    │   │   │   │
                                  Admin HR  IT  Guest
                                  V10  V20 V30  V40
```

```mermaid
graph TD
    R[ISR4331 Router<br/>Gi0/0/0 - 802.1Q trunk<br/>.10 .20 .30 .40 subinterfaces]
    SW[2960 Switch<br/>Fa0/24 = trunk]
    R ---|trunk| SW
    SW ---|Fa0/1 access V10| A[Admin PC<br/>192.168.10.10]
    SW ---|Fa0/2 access V20| H[HR PC<br/>192.168.20.10]
    SW ---|Fa0/3 access V30| I[IT PC<br/>192.168.30.10]
    SW ---|Fa0/4 access V40| G[Guest PC<br/>192.168.40.10]
```

---

## Addressing & VLAN plan

| VLAN | Role  | Subnet            | Gateway (router subif) | Host        | Switch port |
|------|-------|-------------------|------------------------|-------------|-------------|
| 10   | Admin | 192.168.10.0/24   | 192.168.10.1 (Gi0/0/0.10) | 192.168.10.10 | Fa0/1 |
| 20   | HR    | 192.168.20.0/24   | 192.168.20.1 (Gi0/0/0.20) | 192.168.20.10 | Fa0/2 |
| 30   | IT    | 192.168.30.0/24   | 192.168.30.1 (Gi0/0/0.30) | 192.168.30.10 | Fa0/3 |
| 40   | Guest | 192.168.40.0/24   | 192.168.40.1 (Gi0/0/0.40) | 192.168.40.10 | Fa0/4 |

Each VLAN is a separate broadcast domain and a separate /24. The router's
physical `Gi0/0/0` carries no IP; all routing happens on four 802.1Q
subinterfaces, one per VLAN (the "router-on-a-stick" model).

---

## Security policy (inter-VLAN ACLs)

Three extended ACLs are applied **inbound** on the router subinterfaces to
control which VLANs may reach which. The intent is least privilege: Guest is
isolated from everything internal, HR is walled off from Admin and IT, and IT
is left open as the support/management segment.

**`ADMIN_IN`** — applied inbound on Gi0/0/0.10 (VLAN 10)
```
deny   ip 192.168.10.0 0.0.0.255  192.168.40.0 0.0.0.255   ! Admin -> Guest blocked
permit ip 192.168.10.0 0.0.0.255  any                       ! Admin -> everything else
```

**`HR_IN`** — applied inbound on Gi0/0/0.20 (VLAN 20)
```
deny   ip 192.168.20.0 0.0.0.255  192.168.10.0 0.0.0.255   ! HR -> Admin blocked
deny   ip 192.168.20.0 0.0.0.255  192.168.30.0 0.0.0.255   ! HR -> IT blocked
permit ip 192.168.20.0 0.0.0.255  any                       ! HR -> everything else
```

**`GUEST_IN`** — applied inbound on Gi0/0/0.40 (VLAN 40)
```
deny   ip 192.168.40.0 0.0.0.255  192.168.10.0 0.0.0.255   ! Guest -> Admin blocked
deny   ip 192.168.40.0 0.0.0.255  192.168.20.0 0.0.0.255   ! Guest -> HR blocked
deny   ip 192.168.40.0 0.0.0.255  192.168.30.0 0.0.0.255   ! Guest -> IT blocked
permit ip 192.168.40.0 0.0.0.255  any                       ! Guest -> upstream only
```

VLAN 30 (IT) has **no inbound ACL** — it is the trusted management segment and
can initiate to any VLAN.

### Effective reachability

| From ↓ / To → | Admin (10) | HR (20) | IT (30) | Guest (40) |
|---------------|:---------:|:-------:|:-------:|:----------:|
| **Admin (10)** | —         | ⚠️*     | ✅       | ❌ |
| **HR (20)**    | ❌         | —       | ❌       | ✅ |
| **IT (30)**    | ✅         | ✅       | —        | ✅ |
| **Guest (40)** | ❌         | ❌       | ❌       | — |

`⚠️*` See the stateless-ACL note below — Admin→HR looks permitted but breaks in
practice.

---

## Key design lessons (interview talking points)

**1. Stateless ACLs create asymmetric-reachability bugs.**
`ADMIN_IN` permits `Admin → any`, so an Admin-initiated flow to HR is allowed
outbound. But the return traffic enters the router on VLAN 20, where `HR_IN`
matches `deny 192.168.20.0 → 192.168.10.0` and drops it. Because IOS ACLs are
stateless (no connection tracking), permitting one direction is meaningless if
the reply path is denied — the session never completes. The takeaway: policy
has to be reasoned about as *bidirectional flows*, not per-interface rules. A
stateful firewall (ZBF / reflexive ACLs / `established`) is the right tool when
you want "allow initiated, allow the replies."

**2. Least privilege via explicit deny-then-permit.**
Each ACL lists specific `deny` pairs before a broad `permit ip <local> any`.
Guest is a clean example of correct isolation: denied to all three internal
VLANs, permitted only upstream — exactly what a guest network should do.

**3. Implicit deny is doing real work.**
There's no `permit ip any any`; the implicit deny at the end of each ACL means
anything not explicitly permitted is dropped. Worth stating out loud in a
review because it's easy to forget it's there.

---

## Hardening backlog (what I'd fix for production)

These are intentionally out of scope for the lab's learning goal but are the
first things I'd flag in a real assessment:

- **Layer 2 / VLAN hopping**
  - Trunk `Fa0/24` leaves the **native VLAN as VLAN 1** — change it to an
    unused/parking VLAN to close the double-tagging vector.
  - No `switchport nonegotiate` on the trunk (DTP still active) and access
    ports don't pin `switchport mode access` + `switchport nonegotiate`.
  - No `switchport trunk allowed vlan` list — the trunk carries every VLAN by
    default.
- **Access-port protection** — no `switchport port-security`, no
  `spanning-tree bpduguard enable` / portfast on edge ports.
- **Management plane** — `line vty 0 4` uses `login` with no password and no
  SSH (`transport input ssh`, `crypto key generate rsa`, local user + `enable
  secret`). No `service password-encryption`.
- **Hygiene** — devices left on default hostnames (`Router`, `Switch`); VLANs
  aren't named in the VLAN database (`vlan 10 / name ADMIN`).
- **ACL correctness** — resolve the Admin↔HR asymmetry above (either make the
  policy consistent in both directions or move to a stateful model).

---

## How to reproduce

1. Open `VLAN_and_ACL_config.pkt` in Cisco Packet Tracer 8.x/9.x.
2. Verify inter-VLAN routing: `Admin` can ping `IT` (192.168.30.10); `Guest`
   cannot ping any internal host.
3. On the router: `show ip interface brief`, `show ip access-lists`,
   `show run | section GigabitEthernet0/0/0`.
4. On the switch: `show vlan brief`, `show interfaces trunk`.

---

## Verification (`show` command output)

Reference output derived from the saved device configurations — this is what
each command should return once the lab converges. Use these to confirm
inter-VLAN routing, ACL placement, and trunk state.

**Router — `show ip interface brief`**
```
Interface                  IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0       unassigned      YES manual up                    up
GigabitEthernet0/0/0.10    192.168.10.1    YES manual up                    up
GigabitEthernet0/0/0.20    192.168.20.1    YES manual up                    up
GigabitEthernet0/0/0.30    192.168.30.1    YES manual up                    up
GigabitEthernet0/0/0.40    192.168.40.1    YES manual up                    up
GigabitEthernet0/0/1       unassigned      YES manual administratively down down
GigabitEthernet0/0/2       unassigned      YES manual administratively down down
Vlan1                      unassigned      YES manual administratively down down
```

**Router — `show ip access-lists`**
```
Extended IP access list ADMIN_IN
    10 deny ip 192.168.10.0 0.0.0.255 192.168.40.0 0.0.0.255
    20 permit ip 192.168.10.0 0.0.0.255 any
Extended IP access list HR_IN
    10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
    20 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
    30 permit ip 192.168.20.0 0.0.0.255 any
Extended IP access list GUEST_IN
    10 deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
    20 deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
    30 deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
    40 permit ip 192.168.40.0 0.0.0.255 any
```

**Switch — `show vlan brief`**
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, ... Gig0/1, Gig0/2
10   VLAN0010                         active    Fa0/1
20   VLAN0020                         active    Fa0/2
30   VLAN0030                         active    Fa0/3
40   VLAN0040                         active    Fa0/4
```
> Note: VLANs are unnamed in the VLAN database, so they display as `VLAN0010`
> etc. Adding `vlan 10 / name ADMIN` (see hardening backlog) makes this output
> self-documenting. `Fa0/24` is a trunk and so does not appear as an access
> port here.

**Switch — `show interfaces trunk`**
```
Port      Mode    Encapsulation  Status        Native vlan
Fa0/24    on      802.1q         trunking      1

Port      Vlans allowed on trunk
Fa0/24    1-1005

Port      Vlans allowed and active in management domain
Fa0/24    1,10,20,30,40
```
> Native VLAN `1` and the unrestricted `1-1005` allowed range are the two trunk
> findings called out in the hardening backlog.

**Reachability spot-checks (from the PCs)**
```
Admin  > ping 192.168.30.10   ! IT     -> success  (Admin can reach IT)
Guest  > ping 192.168.10.10   ! Admin  -> fails    (blocked by GUEST_IN)
Guest  > ping 192.168.30.10   ! IT     -> fails    (blocked by GUEST_IN)
HR     > ping 192.168.10.10   ! Admin  -> fails    (blocked by HR_IN)
Admin  > ping 192.168.20.10   ! HR     -> reply dropped by HR_IN (asymmetry bug)
```

---

## Skills demonstrated

VLAN design & segmentation · 802.1Q trunking · router-on-a-stick inter-VLAN
routing · extended IP ACLs & least-privilege policy · reasoning about stateless
vs. stateful filtering · Layer 2 hardening awareness (VLAN hopping,
port-security, native VLAN) · Cisco IOS CLI.
