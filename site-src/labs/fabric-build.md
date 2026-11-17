# Fabric Build — Helix-B from Blank Switches to EVPN

!!! abstract "Companion to the NCP-AIN Certification Guide"
    This free lab is part of the hands-on companion to *NCP-AIN Certification Guide* by Vakeesan Thevarajah (Cloudfoxy Ltd). The book explains the theory, design choices and hardware behaviour behind every step.

    [Get the book on Leanpub](https://leanpub.com/nvidiancp-aincertificationguide){ .md-button .md-button--primary } [Paperbacks](../book.md){ .md-button } [Free sample](../sample/NCP-AIN_Sample.pdf){ .md-button }


This page builds the whole Helix-B Ethernet fabric on one page, in the order you would build it on real switches. You start with blank Cumulus VX switches and finish with an eBGP unnumbered underlay, a BGP-EVPN overlay, two isolated tenants and four servers that can reach each other across it.

Labs 1, 2 and 5 teach the same build one piece at a time, with the reasoning, the alternatives and the break-and-fix exercises. This page is the **run sheet**: every command for every device, in order, with a short check after each stage. Use it when you want to:

- see the whole build end to end before you study the parts,
- rebuild the fabric quickly after a free-trial simulation has expired or been deleted,
- reach the starting point of Labs 7, 9, 10, 12 or 13 without repeating the earlier labs, or
- revise the build from memory before the exam, using this page to check yourself.

!!! info "Read the walkthrough first"
    The blog post [Build an AI fabric from blank switches to EVPN](https://cloudfoxy.co.uk/blog/ai-fabric-build/) explains every stage of this build with animated diagrams: how an unnumbered session comes up, why there are two paths between leaves, how the spines relay EVPN routes, and what each proof test shows.

!!! tip "Exam focus"
    The NCP-AIN exam now includes a hands-on lab. Being able to build this fabric from a blank switch, without looking anything up, is good preparation for it. Try Stage 4 from memory once you have done it with the page.


## Build at a glance

| | |
|---|---|
| What you build | 2 spines, 4 rail leaves, 4 GPU servers: eBGP unnumbered underlay, BGP-EVPN overlay with symmetric IRB, tenants AURORA and BOREALIS |
| Book chapters | Chapter 2 (rail-optimised leaf–spine), Chapter 4 (Cumulus Linux, NVUE, BGP unnumbered), Chapter 7 (multi-tenancy with BGP-EVPN) |
| Exam objectives | 2.1 Configure Spectrum-X switches · 2.3 Multi-tenant BGP-EVPN · 1.2 Rail-optimised topologies · 2.4 NVIDIA Air |
| Time | About 2 hours the first time; under an hour once you know it |
| Air resources used | Simulation `helix-b-air`: hxb-spine01–02, hxb-leaf-r1–r4, hxb-gpu01–04 and oob-mgmt-server. hxa-ibsim is not used and can stay idle. |
| Same result as | Lab 0 + Lab 1 Task 5 + Lab 2 + Lab 5 (without the break-and-fix exercises) |
| Not included | Lossless RoCE QoS (Lab 3), adaptive routing and telemetry (Lab 4). You can add both on top afterwards; see [Where to go next](#where-to-go-next). |

## The design

Before you type anything, know what you are building and why. Every value on this page comes from the tables in this section.

<figure markdown>

![Figure L2.1: Helix-B underlay in Air](img/fig-L2_1.png){ loading=lazy }

<figcaption><strong>The Helix-B underlay.</strong> Each leaf connects swp31 to hxb-spine01 and swp32 to hxb-spine02. Every leaf has its own ASN and both spines share AS 65100. Every fabric link is an eBGP unnumbered session, and each switch advertises only its loopback.</figcaption>

</figure>

### Design decisions

| Decision | Choice in Helix-B | Why |
|---|---|---|
| Topology | Two-tier leaf–spine, every leaf to every spine | Any two leaves are two hops apart, and each spine adds one more equal-cost path |
| Underlay protocol | eBGP, one private ASN per leaf, one shared ASN for the spines | The shared spine ASN makes BGP's own loop prevention block leaf-to-spine-to-leaf "valley" paths, with no extra policy |
| Fabric link addressing | **Unnumbered**: no IPv4 on the links, BGP peers over IPv6 link-local | No /31 plan to maintain, and every leaf's BGP configuration is identical except for three values |
| What the underlay carries | Only the /32 loopbacks | The loopbacks become the VXLAN tunnel endpoints (VTEPs), so that is all the underlay has to reach |
| MTU | 9216 on fabric and server ports, 9000 on the hosts | Leaves room for about 50 bytes of VXLAN overhead on top of a 9000-byte tenant frame |
| Overlay | BGP-EVPN over the same eBGP sessions, VXLAN data plane | One control plane for underlay and overlay; the spines only relay EVPN routes |
| Routing between subnets | **Symmetric IRB** with a distributed anycast gateway | Each leaf only needs its local VLANs plus one L3 VNI per tenant, and every host's gateway is its own leaf |
| Tenant isolation | One VRF and L3 VNI per tenant, separated by route targets | A tenant's VRF never imports another tenant's routes, even on the same switch |
| Server attachment | **Rail-aligned**: one NIC on an odd rail leaf, one on an even rail leaf | This is how GPU servers are cabled in an AI factory. There is no MLAG or server bond: each NIC is its own path |

!!! info "Field note"
    If you have built an enterprise EVPN fabric before, the missing piece here is **MLAG**. Enterprise servers usually bond two NICs to a leaf pair. GPU servers in an AI fabric use one NIC per rail instead, each on a different leaf, so the leaves are independent and there is no peer link to configure. The book's Chapter 2 explains why.

### Switch plan

| Switch | ASN | Loopback and router ID | Fabric ports | Server ports |
|---|---|---|---|---|
| hxb-spine01 | 65100 | 10.255.0.1/32 | swp1–swp4 → leaf-r1…r4 swp31 | – |
| hxb-spine02 | 65100 | 10.255.0.2/32 | swp1–swp4 → leaf-r1…r4 swp32 | – |
| hxb-leaf-r1 | 65101 | 10.255.0.11/32 | swp31 → spine01 swp1, swp32 → spine02 swp1 | swp1 → hxb-gpu01 eth1, swp2 → hxb-gpu03 eth1 |
| hxb-leaf-r2 | 65102 | 10.255.0.12/32 | swp31 → spine01 swp2, swp32 → spine02 swp2 | swp1 → hxb-gpu01 eth2, swp2 → hxb-gpu03 eth2 |
| hxb-leaf-r3 | 65103 | 10.255.0.13/32 | swp31 → spine01 swp3, swp32 → spine02 swp3 | swp1 → hxb-gpu02 eth1, swp2 → hxb-gpu04 eth1 |
| hxb-leaf-r4 | 65104 | 10.255.0.14/32 | swp31 → spine01 swp4, swp32 → spine02 swp4 | swp1 → hxb-gpu02 eth2, swp2 → hxb-gpu04 eth2 |

### Tenant plan

<figure markdown>

![Figure 5.1: Tenant plan on helix-b-air](img/fig-5_1.png){ loading=lazy }

<figcaption><strong>The tenant plan.</strong> Each server has one NIC on an odd rail (VLAN 110 or 210) and one on an even rail (VLAN 111 or 211). AURORA and BOREALIS share every leaf and spine but live in separate VRFs with separate L3 VNIs.</figcaption>

</figure>

| Tenant | VRF / L3 VNI | VLAN / L2 VNI | Subnet | Anycast gateway | Leaves | Leaf port |
|---|---|---|---|---|---|---|
| AURORA | AURORA / 104001 | 110 / 10110 | 172.16.10.0/24 | 172.16.10.1 | r1, r3 | swp1 |
| AURORA | AURORA / 104001 | 111 / 10111 | 172.16.11.0/24 | 172.16.11.1 | r2, r4 | swp1 |
| BOREALIS | BOREALIS / 104002 | 210 / 10210 | 172.17.10.0/24 | 172.17.10.1 | r1, r3 | swp2 |
| BOREALIS | BOREALIS / 104002 | 211 / 10211 | 172.17.11.0/24 | 172.17.11.1 | r2, r4 | swp2 |

Each leaf's SVI also has a **unique** address that ends in the leaf's loopback octet (`.11` on leaf-r1 up to `.14` on leaf-r4). The anycast gateway MAC is `00:00:5e:00:01:01` on every leaf.

### Server plan

| Server | Tenant | eth1 (odd rail) | eth2 (even rail) | Tenant supernet |
|---|---|---|---|---|
| hxb-gpu01 | AURORA | 172.16.10.101/24 on leaf-r1 | 172.16.11.101/24 on leaf-r2 | 172.16.0.0/16 |
| hxb-gpu02 | AURORA | 172.16.10.102/24 on leaf-r3 | 172.16.11.102/24 on leaf-r4 | 172.16.0.0/16 |
| hxb-gpu03 | BOREALIS | 172.17.10.103/24 on leaf-r1 | 172.17.11.103/24 on leaf-r2 | 172.17.0.0/16 |
| hxb-gpu04 | BOREALIS | 172.17.10.104/24 on leaf-r3 | 172.17.11.104/24 on leaf-r4 | 172.17.0.0/16 |

### The build order

| Stage | What you configure | Where | Check before moving on |
|---|---|---|---|
| 0 | Air simulation, logins, SSH keys | Air console, oob-mgmt-server | You reach every node by name |
| 1 | Hostnames, port descriptions, MTU 9216, loopbacks | All 6 switches | LLDP matches the plan |
| 2 | eBGP unnumbered underlay | All 6 switches | 8 sessions up, two paths between leaves |
| 3 | EVPN route relay | Both spines | Address family enabled |
| 4 | VTEPs, tenant VRFs, VNIs, anycast gateways, access ports | All 4 leaves | VNIs present, EVPN sessions up |
| 5 | Server addressing and per-NIC routing | All 4 servers | Each server reaches both gateways |
| 6 | End-to-end proof | Servers and leaves | Bridged, routed and isolated, as designed |

Each stage builds on the one before. Do not start a stage until the previous stage's check passes: a missing loopback route in Stage 2 shows up as a confusing EVPN fault in Stage 6.

!!! note "Version note"
    The commands were checked against Cumulus Linux 5.16 (Cumulus VX 5.16.1) and Ubuntu 24.04. From Cumulus Linux 5.15, SVI addressing lives under an `ipv4` object (`nv set interface vlan110 ipv4 address …`). Earlier 5.x releases use `ip` instead, as the book's Chapter 7 shows. If NVUE rejects a command on your release, press **Tab** after the last word it accepts to see what it expects.

## Stage 0 — Air simulation and first login

If your `helix-b-air` simulation is already running and you can log in to every switch, skip to Stage 1. Lab 0 covers each of these steps in detail.

1. Sign in to [NVIDIA DSX Air](https://dsx-air.nvidia.com) and make sure the free trial is active (Lab 0, Task 1).
2. Download [`helix-b-air.json`](../lab-files/helix-b-air.json) (also printed in Appendix A).
3. In Air, open **Simulations** → **Create Simulation**. Name it `helix-b-air`, choose **JSON**, upload the file, leave **Apply ZTP Template** unticked, and click **Create**.
4. Click **Start** and wait for the simulation to reach **Active** (5–15 minutes).
5. Open the **oob-mgmt-server** console and log in as `ubuntu` (Air's Ubuntu images commonly use the password `nvidia`).
6. Log in to each switch once to change its password. The default is `cumulus`, and this guide uses `CumulusLinux!` everywhere:

    ```
    ubuntu@oob-mgmt-server:~$ ssh cumulus@hxb-spine01
    cumulus@hxb-spine01's password:            # cumulus
    Current password:                          # cumulus
    New password:                              # CumulusLinux!
    Retype new password:                       # CumulusLinux!
    ```

    Repeat for hxb-spine02 and hxb-leaf-r1 to hxb-leaf-r4.

7. Set up key-based SSH from the jump host so the rest of the build has no password prompts:

    ```
    ubuntu@oob-mgmt-server:~$ ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
    ubuntu@oob-mgmt-server:~$ for h in hxb-spine01 hxb-spine02 hxb-leaf-r1 hxb-leaf-r2 hxb-leaf-r3 hxb-leaf-r4; do ssh-copy-id cumulus@$h; done
    ubuntu@oob-mgmt-server:~$ for h in hxb-gpu01 hxb-gpu02 hxb-gpu03 hxb-gpu04; do ssh-copy-id ubuntu@$h; done
    ```

8. Install an LLDP agent on each server so the leaves can see them in Stage 1:

    ```
    ubuntu@hxb-gpu01:~$ sudo apt-get update && sudo apt-get install -y lldpd
    ```

    Repeat on hxb-gpu02, hxb-gpu03 and hxb-gpu04.

**Check**

- [ ] `ssh cumulus@hxb-leaf-r1` from the oob-mgmt-server logs in without a password prompt.
- [ ] All six switch passwords are changed.

## Stage 1 — Hostnames, ports, MTU and loopbacks

Every switch gets its name in NVUE, a description on every cabled port, MTU 9216, and its loopback. Paste each block into the matching switch. The workflow is always the same: `nv set` stages changes, `nv config diff` shows them, and `nv config apply -y` makes them live (and, with auto-save on by default, saves them to startup).

**hxb-spine01**

```
cumulus@hxb-spine01:mgmt:~$ nv set system hostname hxb-spine01
cumulus@hxb-spine01:mgmt:~$ nv set interface swp1 description to-hxb-leaf-r1-swp31
cumulus@hxb-spine01:mgmt:~$ nv set interface swp2 description to-hxb-leaf-r2-swp31
cumulus@hxb-spine01:mgmt:~$ nv set interface swp3 description to-hxb-leaf-r3-swp31
cumulus@hxb-spine01:mgmt:~$ nv set interface swp4 description to-hxb-leaf-r4-swp31
cumulus@hxb-spine01:mgmt:~$ nv set interface swp1-4 link state up
cumulus@hxb-spine01:mgmt:~$ nv set interface swp1-4 link mtu 9216
cumulus@hxb-spine01:mgmt:~$ nv set interface lo ip address 10.255.0.1/32
cumulus@hxb-spine01:mgmt:~$ nv config diff
cumulus@hxb-spine01:mgmt:~$ nv config apply -y
```

**hxb-spine02**

```
cumulus@hxb-spine02:mgmt:~$ nv set system hostname hxb-spine02
cumulus@hxb-spine02:mgmt:~$ nv set interface swp1 description to-hxb-leaf-r1-swp32
cumulus@hxb-spine02:mgmt:~$ nv set interface swp2 description to-hxb-leaf-r2-swp32
cumulus@hxb-spine02:mgmt:~$ nv set interface swp3 description to-hxb-leaf-r3-swp32
cumulus@hxb-spine02:mgmt:~$ nv set interface swp4 description to-hxb-leaf-r4-swp32
cumulus@hxb-spine02:mgmt:~$ nv set interface swp1-4 link state up
cumulus@hxb-spine02:mgmt:~$ nv set interface swp1-4 link mtu 9216
cumulus@hxb-spine02:mgmt:~$ nv set interface lo ip address 10.255.0.2/32
cumulus@hxb-spine02:mgmt:~$ nv config diff
cumulus@hxb-spine02:mgmt:~$ nv config apply -y
```

**hxb-leaf-r1**

```
cumulus@hxb-leaf-r1:mgmt:~$ nv set system hostname hxb-leaf-r1
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp31 description to-hxb-spine01-swp1
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp32 description to-hxb-spine02-swp1
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp1 description hxb-gpu01-eth1
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp2 description hxb-gpu03-eth1
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp1-2,swp31-32 link state up
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp1-2,swp31-32 link mtu 9216
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface lo ip address 10.255.0.11/32
cumulus@hxb-leaf-r1:mgmt:~$ nv config diff
cumulus@hxb-leaf-r1:mgmt:~$ nv config apply -y
```

**hxb-leaf-r2**

```
cumulus@hxb-leaf-r2:mgmt:~$ nv set system hostname hxb-leaf-r2
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp31 description to-hxb-spine01-swp2
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp32 description to-hxb-spine02-swp2
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp1 description hxb-gpu01-eth2
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp2 description hxb-gpu03-eth2
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp1-2,swp31-32 link state up
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp1-2,swp31-32 link mtu 9216
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface lo ip address 10.255.0.12/32
cumulus@hxb-leaf-r2:mgmt:~$ nv config diff
cumulus@hxb-leaf-r2:mgmt:~$ nv config apply -y
```

**hxb-leaf-r3**

```
cumulus@hxb-leaf-r3:mgmt:~$ nv set system hostname hxb-leaf-r3
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp31 description to-hxb-spine01-swp3
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp32 description to-hxb-spine02-swp3
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp1 description hxb-gpu02-eth1
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp2 description hxb-gpu04-eth1
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp1-2,swp31-32 link state up
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp1-2,swp31-32 link mtu 9216
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface lo ip address 10.255.0.13/32
cumulus@hxb-leaf-r3:mgmt:~$ nv config diff
cumulus@hxb-leaf-r3:mgmt:~$ nv config apply -y
```

**hxb-leaf-r4**

```
cumulus@hxb-leaf-r4:mgmt:~$ nv set system hostname hxb-leaf-r4
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp31 description to-hxb-spine01-swp4
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp32 description to-hxb-spine02-swp4
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp1 description hxb-gpu02-eth2
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp2 description hxb-gpu04-eth2
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp1-2,swp31-32 link state up
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp1-2,swp31-32 link mtu 9216
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface lo ip address 10.255.0.14/32
cumulus@hxb-leaf-r4:mgmt:~$ nv config diff
cumulus@hxb-leaf-r4:mgmt:~$ nv config apply -y
```

On each server, bring the data NICs up so the leaves see link and LLDP:

```
ubuntu@hxb-gpu01:~$ sudo ip link set eth1 up && sudo ip link set eth2 up
```

**Check** (on every switch)

```
cumulus@hxb-leaf-r1:mgmt:~$ nv show interface
```

**Expected output** (illustrative, trimmed):

```
Interface  Admin Status  Oper Status  Speed  MTU    Type      Remote Host  Remote Port  Summary
---------  ------------  -----------  -----  -----  --------  -----------  -----------  ---------------------------
lo         up            up                  65536  loopback                            IP Address:  10.255.0.11/32
swp1       up            up           1G     9216   swp       hxb-gpu01    eth1
swp2       up            up           1G     9216   swp       hxb-gpu03    eth1
swp31      up            up           1G     9216   swp       hxb-spine01  swp1
swp32      up            up           1G     9216   swp       hxb-spine02  swp1
```

- [ ] Every cabled port is admin **up**, oper **up**, MTU **9216**.
- [ ] **Remote Host** and **Remote Port** (from LLDP) match the switch plan on every switch. Fix any mismatch now: BGP cannot fix cabling.
- [ ] The loopback shows the planned 10.255.0.x/32.

!!! info "Field note"
    Cumulus VX reports a nominal port speed, often 1G. A real Spectrum-X leaf would show 400G or 800G. MTU is what matters here, and it is real.

## Stage 2 — Underlay: eBGP unnumbered

Each switch gets its ASN, a router ID equal to its loopback, one unnumbered neighbour per fabric port, and a `network` statement for its loopback. `remote-as external` means "any ASN other than mine", which is why the same neighbour line works on every port. Configure the spines first, then the leaves.

**hxb-spine01**

```
cumulus@hxb-spine01:mgmt:~$ nv set router bgp autonomous-system 65100
cumulus@hxb-spine01:mgmt:~$ nv set router bgp router-id 10.255.0.1
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp1 remote-as external
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp2 remote-as external
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp3 remote-as external
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp4 remote-as external
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.255.0.1/32
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast multipaths ebgp 64
cumulus@hxb-spine01:mgmt:~$ nv config diff
cumulus@hxb-spine01:mgmt:~$ nv config apply -y
```

**hxb-spine02**

```
cumulus@hxb-spine02:mgmt:~$ nv set router bgp autonomous-system 65100
cumulus@hxb-spine02:mgmt:~$ nv set router bgp router-id 10.255.0.2
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp1 remote-as external
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp2 remote-as external
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp3 remote-as external
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp4 remote-as external
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.255.0.2/32
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast multipaths ebgp 64
cumulus@hxb-spine02:mgmt:~$ nv config diff
cumulus@hxb-spine02:mgmt:~$ nv config apply -y
```

**hxb-leaf-r1**

```
cumulus@hxb-leaf-r1:mgmt:~$ nv set router bgp autonomous-system 65101
cumulus@hxb-leaf-r1:mgmt:~$ nv set router bgp router-id 10.255.0.11
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp neighbor swp31 remote-as external
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp neighbor swp32 remote-as external
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.255.0.11/32
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast multipaths ebgp 64
cumulus@hxb-leaf-r1:mgmt:~$ nv config diff
cumulus@hxb-leaf-r1:mgmt:~$ nv config apply -y
```

**hxb-leaf-r2**

```
cumulus@hxb-leaf-r2:mgmt:~$ nv set router bgp autonomous-system 65102
cumulus@hxb-leaf-r2:mgmt:~$ nv set router bgp router-id 10.255.0.12
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp neighbor swp31 remote-as external
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp neighbor swp32 remote-as external
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.255.0.12/32
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast multipaths ebgp 64
cumulus@hxb-leaf-r2:mgmt:~$ nv config diff
cumulus@hxb-leaf-r2:mgmt:~$ nv config apply -y
```

**hxb-leaf-r3**

```
cumulus@hxb-leaf-r3:mgmt:~$ nv set router bgp autonomous-system 65103
cumulus@hxb-leaf-r3:mgmt:~$ nv set router bgp router-id 10.255.0.13
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp neighbor swp31 remote-as external
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp neighbor swp32 remote-as external
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.255.0.13/32
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast multipaths ebgp 64
cumulus@hxb-leaf-r3:mgmt:~$ nv config diff
cumulus@hxb-leaf-r3:mgmt:~$ nv config apply -y
```

**hxb-leaf-r4**

```
cumulus@hxb-leaf-r4:mgmt:~$ nv set router bgp autonomous-system 65104
cumulus@hxb-leaf-r4:mgmt:~$ nv set router bgp router-id 10.255.0.14
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp neighbor swp31 remote-as external
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp neighbor swp32 remote-as external
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.255.0.14/32
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp address-family ipv4-unicast multipaths ebgp 64
cumulus@hxb-leaf-r4:mgmt:~$ nv config diff
cumulus@hxb-leaf-r4:mgmt:~$ nv config apply -y
```

!!! note "Version note"
    On some releases BGP also needs `nv set router bgp state enabled` before it starts. If `nv show router bgp` shows the state as disabled after you apply, set it to `enabled` and apply again. The `multipaths ebgp 64` line only makes the default explicit; if your release rejects it, leave it out and ECMP still works.

Wait 10–30 seconds after the last leaf applies, then check.

**Check**

```
cumulus@hxb-spine01:mgmt:~$ sudo vtysh -c "show ip bgp summary"
cumulus@hxb-leaf-r1:mgmt:~$ sudo vtysh -c "show ip route bgp"
cumulus@hxb-leaf-r1:mgmt:~$ ping -c 3 -M do -s 8972 -I 10.255.0.11 10.255.0.14
```

**Expected output on hxb-leaf-r1** (illustrative; link-local addresses will differ):

```
B>* 10.255.0.1/32 [20/0] via fe80::4638:39ff:fe00:1, swp31, weight 1, 00:01:30
B>* 10.255.0.2/32 [20/0] via fe80::4638:39ff:fe00:2, swp32, weight 1, 00:01:28
B>* 10.255.0.12/32 [20/0] via fe80::4638:39ff:fe00:1, swp31, weight 1, 00:01:05
  *                       via fe80::4638:39ff:fe00:2, swp32, weight 1, 00:01:05
B>* 10.255.0.13/32 [20/0] via fe80::4638:39ff:fe00:1, swp31, weight 1, 00:00:58
  *                       via fe80::4638:39ff:fe00:2, swp32, weight 1, 00:00:58
B>* 10.255.0.14/32 [20/0] via fe80::4638:39ff:fe00:1, swp31, weight 1, 00:00:50
  *                       via fe80::4638:39ff:fe00:2, swp32, weight 1, 00:00:50
```

- [ ] Each spine has four Established neighbours (AS 65101–65104), and each leaf has two (AS 65100): 8 sessions in total.
- [ ] Every leaf has **two** next hops, one per spine, to every other leaf loopback. That is ECMP, and the `fe80::` next hops show the sessions are unnumbered.
- [ ] The spines have no route to each other's loopback. That is the shared spine ASN blocking valley paths, as designed, not a fault.
- [ ] The 9000-byte ping with `-M do` succeeds from every leaf to every other leaf loopback, so MTU 9216 is in place end to end.

!!! warning "Warning"
    Do not start Stage 3 until every leaf has two paths to every other leaf. The leaf loopbacks are the VTEP addresses, so VXLAN tunnels ride on exactly these routes.

## Stage 3 — EVPN on the spines

The spines are not VTEPs. They carry no tenant VRFs and no VNIs. They only need the `l2vpn-evpn` address family on their leaf sessions, so that they relay EVPN routes from one leaf to the others.

**hxb-spine01**

```
cumulus@hxb-spine01:mgmt:~$ nv set evpn state enabled
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp address-family l2vpn-evpn state enabled
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp1 address-family l2vpn-evpn state enabled
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp2 address-family l2vpn-evpn state enabled
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp3 address-family l2vpn-evpn state enabled
cumulus@hxb-spine01:mgmt:~$ nv set vrf default router bgp neighbor swp4 address-family l2vpn-evpn state enabled
cumulus@hxb-spine01:mgmt:~$ nv config diff
cumulus@hxb-spine01:mgmt:~$ nv config apply -y
```

**hxb-spine02**

```
cumulus@hxb-spine02:mgmt:~$ nv set evpn state enabled
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp address-family l2vpn-evpn state enabled
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp1 address-family l2vpn-evpn state enabled
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp2 address-family l2vpn-evpn state enabled
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp3 address-family l2vpn-evpn state enabled
cumulus@hxb-spine02:mgmt:~$ nv set vrf default router bgp neighbor swp4 address-family l2vpn-evpn state enabled
cumulus@hxb-spine02:mgmt:~$ nv config diff
cumulus@hxb-spine02:mgmt:~$ nv config apply -y
```

!!! note "Version note"
    Some releases relay EVPN on a spine with the address family alone. Setting `nv set evpn state enabled` on a spine is harmless, because without a VXLAN source address and VNIs the spine never becomes a VTEP. If NVUE rejects it on your release, leave it out.

**Check**

- [ ] `nv config diff` showed only the `evpn` and `l2vpn-evpn` lines, with no change to the IPv4 underlay.
- [ ] `nv show vrf default router bgp neighbor swp1 address-family` lists `l2vpn-evpn` as enabled. The EVPN sessions only come up once the leaves join in Stage 4.

## Stage 4 — Leaves: VTEPs, tenants and anycast gateways

This is the largest stage. Each leaf becomes a VTEP on its loopback, enables EVPN on both uplinks, creates both tenant VRFs with their L3 VNIs, creates its two **local** VLANs with their L2 VNIs and anycast gateways, and puts its two server ports into those VLANs. Each leaf block is complete: paste it, read the diff, and apply once.

| Commands | What they do |
|---|---|
| `evpn state`, `nve vxlan source address`, `l2vpn-evpn` on swp31–32 | Makes the leaf a VTEP on its loopback and runs EVPN over the existing underlay sessions |
| `vrf … evpn vni` | Creates the tenant VRF and maps it to its L3 VNI (NVUE creates the hidden L3 VNI VLAN for you) |
| `redistribute connected` + `route-export to-evpn` | Advertises each tenant subnet as an EVPN type-5 route |
| `bridge domain br_default vlan … vni …` | Creates the VLAN and maps it to its L2 VNI |
| `interface vlanX vrf`, `ipv4 address`, `ipv4 vrr …` | The SVI in the tenant VRF, with a unique address and the anycast gateway `.1` |
| `interface swpX bridge domain br_default access …` | The server-facing access port |

**hxb-leaf-r1** (VLANs 110 and 210, SVI addresses end in `.11`)

```
cumulus@hxb-leaf-r1:mgmt:~$ nv set evpn state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set nve vxlan source address 10.255.0.11
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp neighbor swp31 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf default router bgp neighbor swp32 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf AURORA evpn vni 104001
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf BOREALIS evpn vni 104002
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set bridge domain br_default vlan 110 vni 10110
cumulus@hxb-leaf-r1:mgmt:~$ nv set bridge domain br_default vlan 210 vni 10210
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan110 vrf AURORA
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan110 ipv4 address 172.16.10.11/24
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan110 ipv4 vrr address 172.16.10.1/24
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan110 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan110 ipv4 vrr state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan210 vrf BOREALIS
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan210 ipv4 address 172.17.10.11/24
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan210 ipv4 vrr address 172.17.10.1/24
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan210 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface vlan210 ipv4 vrr state enabled
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp1 bridge domain br_default access 110
cumulus@hxb-leaf-r1:mgmt:~$ nv set interface swp2 bridge domain br_default access 210
cumulus@hxb-leaf-r1:mgmt:~$ nv config diff
cumulus@hxb-leaf-r1:mgmt:~$ nv config apply -y
```

**hxb-leaf-r2** (VLANs 111 and 211, SVI addresses end in `.12`)

```
cumulus@hxb-leaf-r2:mgmt:~$ nv set evpn state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set nve vxlan source address 10.255.0.12
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp neighbor swp31 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf default router bgp neighbor swp32 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf AURORA evpn vni 104001
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf BOREALIS evpn vni 104002
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set bridge domain br_default vlan 111 vni 10111
cumulus@hxb-leaf-r2:mgmt:~$ nv set bridge domain br_default vlan 211 vni 10211
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan111 vrf AURORA
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan111 ipv4 address 172.16.11.12/24
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan111 ipv4 vrr address 172.16.11.1/24
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan111 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan111 ipv4 vrr state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan211 vrf BOREALIS
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan211 ipv4 address 172.17.11.12/24
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan211 ipv4 vrr address 172.17.11.1/24
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan211 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface vlan211 ipv4 vrr state enabled
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp1 bridge domain br_default access 111
cumulus@hxb-leaf-r2:mgmt:~$ nv set interface swp2 bridge domain br_default access 211
cumulus@hxb-leaf-r2:mgmt:~$ nv config diff
cumulus@hxb-leaf-r2:mgmt:~$ nv config apply -y
```

**hxb-leaf-r3** (VLANs 110 and 210, SVI addresses end in `.13`)

```
cumulus@hxb-leaf-r3:mgmt:~$ nv set evpn state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set nve vxlan source address 10.255.0.13
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp neighbor swp31 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf default router bgp neighbor swp32 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf AURORA evpn vni 104001
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf BOREALIS evpn vni 104002
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set bridge domain br_default vlan 110 vni 10110
cumulus@hxb-leaf-r3:mgmt:~$ nv set bridge domain br_default vlan 210 vni 10210
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan110 vrf AURORA
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan110 ipv4 address 172.16.10.13/24
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan110 ipv4 vrr address 172.16.10.1/24
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan110 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan110 ipv4 vrr state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan210 vrf BOREALIS
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan210 ipv4 address 172.17.10.13/24
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan210 ipv4 vrr address 172.17.10.1/24
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan210 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface vlan210 ipv4 vrr state enabled
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp1 bridge domain br_default access 110
cumulus@hxb-leaf-r3:mgmt:~$ nv set interface swp2 bridge domain br_default access 210
cumulus@hxb-leaf-r3:mgmt:~$ nv config diff
cumulus@hxb-leaf-r3:mgmt:~$ nv config apply -y
```

**hxb-leaf-r4** (VLANs 111 and 211, SVI addresses end in `.14`)

```
cumulus@hxb-leaf-r4:mgmt:~$ nv set evpn state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set nve vxlan source address 10.255.0.14
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp neighbor swp31 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf default router bgp neighbor swp32 address-family l2vpn-evpn state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf AURORA evpn vni 104001
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf BOREALIS evpn vni 104002
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf AURORA router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast redistribute connected state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set vrf BOREALIS router bgp address-family ipv4-unicast route-export to-evpn state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set bridge domain br_default vlan 111 vni 10111
cumulus@hxb-leaf-r4:mgmt:~$ nv set bridge domain br_default vlan 211 vni 10211
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan111 vrf AURORA
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan111 ipv4 address 172.16.11.14/24
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan111 ipv4 vrr address 172.16.11.1/24
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan111 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan111 ipv4 vrr state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan211 vrf BOREALIS
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan211 ipv4 address 172.17.11.14/24
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan211 ipv4 vrr address 172.17.11.1/24
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan211 ipv4 vrr mac-address 00:00:5e:00:01:01
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface vlan211 ipv4 vrr state enabled
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp1 bridge domain br_default access 111
cumulus@hxb-leaf-r4:mgmt:~$ nv set interface swp2 bridge domain br_default access 211
cumulus@hxb-leaf-r4:mgmt:~$ nv config diff
cumulus@hxb-leaf-r4:mgmt:~$ nv config apply -y
```

!!! warning "Warning"
    The four leaf blocks differ in only a handful of values: the VTEP address, the two VLAN and VNI numbers, the two SVI addresses and the access VLANs. One wrong digit in a VNI breaks one tenant subnet and nothing else, which makes it hard to spot. Compare each `nv config diff` with the tenant plan before you apply. Labs 11 and 12 show how to generate these blocks from one template so this cannot happen.

**Check** (on each leaf)

```
cumulus@hxb-leaf-r1:mgmt:~$ sudo vtysh -c "show bgp l2vpn evpn summary"
cumulus@hxb-leaf-r1:mgmt:~$ sudo vtysh -c "show evpn vni"
```

**Expected output on hxb-leaf-r1** (illustrative; the MAC and ARP counts are low until the servers are up in Stage 5):

```
Neighbor           V   AS   MsgRcvd MsgSent  Up/Down State/PfxRcd PfxSnt
hxb-spine01(swp31) 4 65100      96      88 00:12:40           18     10
hxb-spine02(swp32) 4 65100      95      88 00:12:38           18     10

VNI        Type VxLAN IF              # MACs   # ARPs   # Remote VTEPs  Tenant VRF
10110      L2   vxlan48               3        4        1               AURORA
10210      L2   vxlan48               3        4        1               BOREALIS
104001     L3   vxlan48               4        4        n/a             AURORA
104002     L3   vxlan48               4        4        n/a             BOREALIS
```

- [ ] Two Established EVPN sessions on every leaf, one per spine.
- [ ] Every leaf lists its two local L2 VNIs and both L3 VNIs, each tied to the right VRF.
- [ ] Each L2 VNI has exactly **one** remote VTEP: leaf-r1 and leaf-r3 see each other for 10110 and 10210, and leaf-r2 and leaf-r4 see each other for 10111 and 10211. Each VLAN only lives on two leaves, so one remote VTEP is correct.

## Stage 5 — Servers

Each server has one NIC in each of its tenant's two subnets. By default, Linux would reach the other rail's subnet directly through the other NIC and never use the fabric's routing. To make each NIC behave like a rail-aligned GPU NIC, each one gets its own routing table and a source-based rule: traffic from eth1's address leaves through eth1's anycast gateway, and traffic from eth2's address leaves through eth2's. The management NIC, eth0, and its default route are not touched.

<figure markdown>

![Figure 5.2: Per-NIC routing on hxb-gpu01](img/fig-5_2.png){ loading=lazy }

<figcaption><strong>Per-NIC routing on hxb-gpu01.</strong> Source-based rules pick a routing table per NIC. Traffic from 172.16.10.101 leaves eth1 towards leaf-r1's anycast gateway, so a packet to the other rail is routed through the tenant's L3 VNI.</figcaption>

</figure>

On each server, create `/etc/netplan/60-fabric.yaml` with the file below for that server, then apply it:

```
ubuntu@hxb-gpu01:~$ sudo nano /etc/netplan/60-fabric.yaml
ubuntu@hxb-gpu01:~$ sudo chmod 600 /etc/netplan/60-fabric.yaml
ubuntu@hxb-gpu01:~$ sudo netplan try
ubuntu@hxb-gpu01:~$ sudo netplan apply
```

`netplan try` rolls the change back after 120 seconds unless you press Enter, so a typo cannot cut you off. Press Enter when it asks.

**hxb-gpu01** (AURORA)

```yaml
network:
  version: 2
  ethernets:
    eth1:
      mtu: 9000
      addresses: [172.16.10.101/24]
      routes:
        - to: 172.16.0.0/16          # rest of AURORA, main table
          via: 172.16.10.1
          metric: 200
        - to: 172.16.0.0/16          # rest of AURORA, eth1-sourced traffic
          via: 172.16.10.1
          on-link: true
          table: 101
      routing-policy:
        - from: 172.16.10.101
          to: 172.16.10.0/24
          table: 254                 # own subnet stays on the main table (bridged)
          priority: 100
        - from: 172.16.10.101
          table: 101
          priority: 110
    eth2:
      mtu: 9000
      addresses: [172.16.11.101/24]
      routes:
        - to: 172.16.0.0/16
          via: 172.16.11.1
          on-link: true
          table: 102
      routing-policy:
        - from: 172.16.11.101
          to: 172.16.11.0/24
          table: 254
          priority: 100
        - from: 172.16.11.101
          table: 102
          priority: 110
```

**hxb-gpu02** (AURORA)

```yaml
network:
  version: 2
  ethernets:
    eth1:
      mtu: 9000
      addresses: [172.16.10.102/24]
      routes:
        - to: 172.16.0.0/16
          via: 172.16.10.1
          metric: 200
        - to: 172.16.0.0/16
          via: 172.16.10.1
          on-link: true
          table: 101
      routing-policy:
        - from: 172.16.10.102
          to: 172.16.10.0/24
          table: 254
          priority: 100
        - from: 172.16.10.102
          table: 101
          priority: 110
    eth2:
      mtu: 9000
      addresses: [172.16.11.102/24]
      routes:
        - to: 172.16.0.0/16
          via: 172.16.11.1
          on-link: true
          table: 102
      routing-policy:
        - from: 172.16.11.102
          to: 172.16.11.0/24
          table: 254
          priority: 100
        - from: 172.16.11.102
          table: 102
          priority: 110
```

**hxb-gpu03** (BOREALIS)

```yaml
network:
  version: 2
  ethernets:
    eth1:
      mtu: 9000
      addresses: [172.17.10.103/24]
      routes:
        - to: 172.17.0.0/16
          via: 172.17.10.1
          metric: 200
        - to: 172.17.0.0/16
          via: 172.17.10.1
          on-link: true
          table: 101
      routing-policy:
        - from: 172.17.10.103
          to: 172.17.10.0/24
          table: 254
          priority: 100
        - from: 172.17.10.103
          table: 101
          priority: 110
    eth2:
      mtu: 9000
      addresses: [172.17.11.103/24]
      routes:
        - to: 172.17.0.0/16
          via: 172.17.11.1
          on-link: true
          table: 102
      routing-policy:
        - from: 172.17.11.103
          to: 172.17.11.0/24
          table: 254
          priority: 100
        - from: 172.17.11.103
          table: 102
          priority: 110
```

**hxb-gpu04** (BOREALIS)

```yaml
network:
  version: 2
  ethernets:
    eth1:
      mtu: 9000
      addresses: [172.17.10.104/24]
      routes:
        - to: 172.17.0.0/16
          via: 172.17.10.1
          metric: 200
        - to: 172.17.0.0/16
          via: 172.17.10.1
          on-link: true
          table: 101
      routing-policy:
        - from: 172.17.10.104
          to: 172.17.10.0/24
          table: 254
          priority: 100
        - from: 172.17.10.104
          table: 101
          priority: 110
    eth2:
      mtu: 9000
      addresses: [172.17.11.104/24]
      routes:
        - to: 172.17.0.0/16
          via: 172.17.11.1
          on-link: true
          table: 102
      routing-policy:
        - from: 172.17.11.104
          to: 172.17.11.0/24
          table: 254
          priority: 100
        - from: 172.17.11.104
          table: 102
          priority: 110
```

Finally, on every server, ping both anycast gateways, one from each NIC. This fills the leaves' ARP and MAC tables, so every host is advertised in EVPN before the tests in Stage 6:

```
ubuntu@hxb-gpu01:~$ ping -c 2 -I 172.16.10.101 172.16.10.1
ubuntu@hxb-gpu01:~$ ping -c 2 -I 172.16.11.101 172.16.11.1
```

On hxb-gpu03 and hxb-gpu04 the gateways are 172.17.10.1 and 172.17.11.1.

**Check** (on each server)

- [ ] Both gateway pings succeed with 0% loss.
- [ ] `ip rule show` lists the four rules at priorities 100 and 110.
- [ ] `ip route` still shows the default route on eth0.

## Stage 6 — Prove the fabric end to end

A fabric is not built until you have proved it does what the design says. These four tests cover the three kinds of traffic it carries, plus jumbo frames.

| Test | From hxb-gpu01 | Expected | What it proves |
|---|---|---|---|
| Same rail, same subnet | `ping -c 3 -I 172.16.10.101 172.16.10.102` | Replies with **TTL 64** | Bridged across the fabric in L2 VNI 10110; no router touched the packet |
| Across rails, same tenant | `ping -c 3 -I 172.16.10.101 172.16.11.102` | Replies with **TTL 62** | Routed twice, by the ingress and egress leaf, through L3 VNI 104001: symmetric IRB |
| Jumbo frames | `ping -c 2 -M do -s 8972 -I 172.16.10.101 172.16.10.102` | Replies, no fragmentation | A 9000-byte tenant frame plus VXLAN overhead fits the 9216-byte underlay |
| Between tenants | see below | **Fails** | AURORA cannot reach BOREALIS, even on the same leaf |

Run the matching tests for BOREALIS from hxb-gpu03:

```
ubuntu@hxb-gpu03:~$ ping -c 3 -I 172.17.10.103 172.17.10.104
ubuntu@hxb-gpu03:~$ ping -c 3 -I 172.17.10.103 172.17.11.104
```

**Prove the isolation.** A correctly built AURORA host has no route to BOREALIS at all, so a plain ping would leave through eth0 and prove nothing. Point hxb-gpu01 at its gateway for the BOREALIS range, as a misconfigured or hostile host might, and try:

```
ubuntu@hxb-gpu01:~$ sudo ip route add 172.17.0.0/16 via 172.16.10.1 dev eth1 table 101
ubuntu@hxb-gpu01:~$ ping -c 3 -I 172.16.10.101 172.17.10.103
ubuntu@hxb-gpu01:~$ sudo ip route del 172.17.0.0/16 via 172.16.10.1 dev eth1 table 101
```

The ping fails with `Destination Net Unreachable` or 100% loss. hxb-gpu03 is on the same leaf, but VRF AURORA on leaf-r1 has no route to 172.17.0.0/16. Confirm it on the leaf:

```
cumulus@hxb-leaf-r1:mgmt:~$ sudo vtysh -c "show ip route vrf AURORA"
cumulus@hxb-leaf-r1:mgmt:~$ sudo vtysh -c "show bgp l2vpn evpn route type prefix"
```

VRF AURORA contains only 172.16.x routes. The BOREALIS type-5 routes did reach leaf-r1, but they carry BOREALIS's route target (`…:104002`), so VRF AURORA never imported them.

**Final check**

- [ ] Same-rail pings in both tenants succeed with TTL 64.
- [ ] Cross-rail pings in both tenants succeed with TTL 62.
- [ ] The 9000-byte ping succeeds without fragmentation.
- [ ] AURORA cannot reach BOREALIS, and each tenant VRF contains only its own prefixes.
- [ ] `nv config diff` is empty on every switch, so nothing is left pending.

## Save the build

You now have a working AI fabric. Protect it before you do anything else.

1. On every switch, make sure startup matches applied:

    ```
    cumulus@hxb-leaf-r1:mgmt:~$ nv config diff applied startup
    cumulus@hxb-leaf-r1:mgmt:~$ nv config save
    ```

2. Keep a copy of each switch's configuration on the oob-mgmt-server. This is the start of configuration as code (Lab 11):

    ```
    ubuntu@oob-mgmt-server:~$ mkdir -p ~/helix-b-build
    ubuntu@oob-mgmt-server:~$ for h in hxb-spine01 hxb-spine02 hxb-leaf-r1 hxb-leaf-r2 hxb-leaf-r3 hxb-leaf-r4; do ssh cumulus@$h "nv config show -o commands" > ~/helix-b-build/$h.txt; done
    ```

    Each file holds the complete set of `nv set` commands for that switch, so you can rebuild it on a blank switch by pasting it back in. If your release does not accept `-o commands`, use `nv config show` to save the YAML instead.

3. In the Air console, click **Stop Simulation and Store Checkpoint**, and mark the checkpoint as a favourite named `fabric-built` (Lab 6 shows how). Stopped simulations do not use compute-hour credits, and you can return to this exact point at any time.

## If a stage fails

| Symptom | Most likely cause | First command |
|---|---|---|
| LLDP shows the wrong neighbour | Cabling differs from the plan, or the wrong JSON was imported | `nv show interface` on both ends |
| A BGP session stays `Active` or `Idle` | Port down, or a numeric `remote-as` that does not match the neighbour | `sudo vtysh -c "show bgp neighbors swp31"`, look for `Bad Peer AS` |
| A leaf has one path to another leaf instead of two | One uplink session is down | `nv show vrf default router bgp neighbor` |
| The 9000-byte ping fails with `message too long` | A port somewhere on the path is not at MTU 9216 | `nv show interface` on each switch in the path |
| An L2 VNI shows 0 remote VTEPs | VNI typed differently on the two leaves | `nv show bridge domain br_default vlan` on both leaves |
| Bridged traffic works, routed traffic fails for one leaf | The L3 VNI is missing on that leaf | `nv show vrf AURORA evpn` on that leaf |
| A server cannot ping its gateway | Wrong access VLAN, or the VRR MAC or address differs | `nv show interface vlan110` and `nv show interface swp1` |
| The server lost SSH after netplan | eth0's netplan file was changed or removed | Use the Air console for that server and restore `50-cloud-init.yaml` |

Labs 2, 5 and 7 cover each of these faults as a full break-and-fix exercise.

## Where to go next

The fabric on this page is the starting point for most of the remaining labs.

| Next step | Lab | Notes |
|---|---|---|
| Add lossless RoCE QoS | [Lab 3](lab03.md) | Lab 3 normally runs before EVPN. On this fabric, do Tasks 2–5 (the RoCE profile, Soft-RoCE and traffic-class marking). Skip Task 1, because the temporary VLAN 100 would take the server ports away from the tenants, and skip Task 6, because hxb-gpu01 and hxb-gpu03 are now in different tenants. Lab 9 runs perftest across the fabric instead |
| Add adaptive routing, ECMP tuning and telemetry | [Lab 4](lab04.md) | Works on top of this fabric as written |
| Checkpoints, cloning and the Air SDK | [Lab 6](lab06.md) | Protect the build you just made |
| Monitor and troubleshoot the fabric | [Lab 7](lab07.md) | Starts from this state |
| Test RDMA performance across the fabric | [Lab 9](lab09.md) | Runs over the AURORA tenant. It expects the RDMA tools from Lab 3, Task 4 |
| Kubernetes and the Network Operator | [Lab 10](lab10.md) | Runs on the GPU servers over this fabric |
| Generate this configuration from a template | [Lab 11](lab11.md) | Turns Stages 1 and 2 into one template and a variables file |
| Build tenants with Ansible | [Lab 12](lab12.md) | Turns Stage 4 into a playbook |
| Capstone troubleshooting challenge | [Lab 13](lab13.md) | Take the `fabric-built` checkpoint first, so you can always go back |

## Exam tie-in

- **2.1** — Every Spectrum-X switch is configured with the same NVUE workflow: `nv set`, `nv config diff`, `nv config apply`, `nv config save`.
- **1.2 / 2.1** — The underlay is eBGP unnumbered with a private ASN per leaf and a shared spine ASN. Only loopbacks are advertised, and each extra spine adds an equal-cost path.
- **2.3** — EVPN multi-tenancy needs a VTEP source, the `l2vpn-evpn` address family on leaves and spines, a VRF with an L3 VNI per tenant, VLAN-to-L2 VNI mappings, anycast gateways and type-5 export. Route targets provide the isolation.
- **2.3 / 5.3** — Know how to prove the result: TTL 64 for bridged traffic, TTL 62 for symmetric IRB, and an empty route lookup in the wrong VRF for isolation.
- **2.4** — NVIDIA Air runs the real NVUE and FRR on Cumulus VX, so the whole build and every verification command above are the same as on a Spectrum switch.

---

!!! abstract "Go deeper"
    The matching book chapters cover the exam objectives for this build in full, with a Q&A pack of about 40 exam-style questions per chapter.

    [Get the book on Leanpub](https://leanpub.com/nvidiancp-aincertificationguide){ .md-button .md-button--primary } [Report a problem with this lab](https://github.com/Cloudfoxy-Ltd/ncp-ain-guide/issues/new?template=erratum.yml){ .md-button }
