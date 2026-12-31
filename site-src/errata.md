# Errata and updates

[← Back to the book page](index.md)

!!! warning "Read this first"

    - NVIDIA has changed the exam format and price. See [Exam format update](#exam-format-update).
    - One practice answer is wrong as worded: Chapter 22, question B24 should be **B**. Question B13 and some mock exam questions also need care. See [Chapter 22](#chapter-22-automation-with-ansible) and [Mock exams and appendices](#mock-exams-and-appendices).
    - Do not use Ansible `--check` as a preview with the `nvidia.nvue.api` module on a live switch. See [Chapter 22](#chapter-22-automation-with-ansible).

Corrections are listed newest first. In the table, the "Edition" column matches the edition line on the book's copyright page. Page numbers are given for each format, because the ebook, the A4 PDF and the two paperback volumes are paginated differently.

## Exam format update

| | In the book | NVIDIA’s page, 30 December 2026 |
|---|---|---|
| Questions | 70–75 | 20 |
| Hands-on lab | Not mentioned | Yes |
| Price | USD 400 | USD 500 |
| Length | 120 minutes | 2 hours |

The advice of about 1.6 minutes per question no longer applies. Practise the hands-on labs as well as the questions. NVIDIA’s page also offers practice questions now. Check the page again before you book.

Source: [NVIDIA AI Networking Professional certification](https://www.nvidia.com/en-us/learn/certification/ai-networking-professional/)

## Corrections, 30 December 2026

These apply to the first edition, 2026. The whole book was reviewed again in December 2026. Each point was checked against NVIDIA's public documentation, or against published source code where the documentation is silent. Points read in source code were not run on a live system.

### Chapter 1: AI data centre networking

#### NIC numbering on real DGX systems (common mistakes)

**The book says:** mlx5 device numbers usually match the GPU order in reference systems.

**Correct:** they do not on a DGX B200. Its compute ports for GPUs 0 to 7 are mlx5_4, 7, 8, 9, 10, 13, 14 and 15. The simple 0 to 7 numbering in the Helix examples is illustrative. The book’s advice to check with `nvidia-smi topo -m` is right.

Source: [DGX B200 user guide](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html)

### Chapter 2: GPU communication and rails

#### Listing NICs for NCCL (practice questions, section G)

**The book says:** `NCCL_IB_HCA=mlx5_0..7`

**Correct:** NCCL has no range form. Use a comma-separated list:

```text
NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7
```

The second `=` asks for exact names, so that mlx5_1 does not also match mlx5_10.

Source: [NCCL environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)

#### Spine groups in public designs (section 2.6, field note)

**The book says:** the public DGX SuperPOD designs do not describe spine grouping.

**Correct:** the DGX GB200 design does. Each scalable unit has four spine-leaf groups, one per rail.

Source: [DGX SuperPOD GB200 network fabrics](https://docs.nvidia.com/dgx-superpod/reference-architecture-scalable-infrastructure-gb200/latest/network-fabrics.html)

### Chapter 3: RDMA and RoCE

#### RoCEv2 has no GRH (sections 3.6 and 3.8)

**The book says:** the Global Route Header (GRH) is always present in RoCE.

**Correct:** that is true of RoCEv1 only. RoCEv2 replaces the GRH with an IP header. Figure 3.6 shows this correctly.

Source: [RoCEv2, NVIDIA WinOF documentation](https://networking-docs.nvidia.com/winofdocumentation/55053000/rocev2)

#### What perftest does without -x (chapter scenario, and Chapter 19)

**The book says:** without `-x`, perftest uses a default GID index, which can be the wrong one.

**Correct:** on Ethernet, perftest searches the GID table on each host and picks the best match, preferring an IPv4 RoCEv2 address. The failure in the scenario happens when the same fixed index, such as `-x 3`, is forced on hosts whose tables differ. In lab 19, use `-x 0` to see the failure, rather than leaving `-x` out.

Source: [perftest source code](https://github.com/linux-rdma/perftest/blob/master/src/perftest_communication.c)

### Chapter 4: Cumulus Linux and NVUE

#### When auto-save became the default (section 4.3, version note)

**The book says:** auto-save has been the default since Cumulus Linux 5.0.

**Correct:** auto-save is on by default from Cumulus Linux 5.9. On 5.8 and earlier, turn it on yourself or run `nv config save` to keep a change after a reboot.

Source: [What’s New in Cumulus Linux 5.9](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-59/Whats-New/), [NVUE CLI for 5.8](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-58/System-Configuration/NVIDIA-User-Experience-NVUE/NVUE-CLI/)

#### When NCLU went away (section 4.6 and chapter summary)

**The book says:** NCLU was removed in Cumulus Linux 5.0.

**More precise:** NVUE replaced NCLU as the default command line in 5.0. The 5.9 release notes say NCLU is no longer supported and all `net show` commands have been removed. For the practice question on this, 5.0 is still the best answer offered.

Source: [What’s New in Cumulus Linux 5.0](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-50/Whats-New/), [What’s New in Cumulus Linux 5.9](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-59/Whats-New/)

#### Finding where a setting is configured (section 4.2, question B14)

**The book says:** `nv config lookup "<path>"` finds where something is configured.

**Correct:** the search command is `nv config find <string>`. The `lookup` command shows the configuration under a path you already know, and exists only from 5.18. In question B14, read option A as `nv config find <string>`.

Source: [NVUE config commands](https://docs.nvidia.com/networking-ethernet-software/nvue-reference/Config-Commands/)

### Chapter 5: Lossless Ethernet for RoCE

#### Where the CNP and ECN counters are (section 5.5 and lab 5)

**The book says:** `ethtool -S` shows `np_ecn_marked_roce_packets`, `np_cnp_sent` and `rp_cnp_handled`.

**Correct:** `ethtool -S` shows the pause counters. These three are RDMA counters, so read them here:

```text
cat /sys/class/infiniband/<device>/ports/1/hw_counters/np_cnp_sent
```

The counter names and meanings in the book are right. The same applies to Chapter 10 and Mock Exam 1, question 13.

Source: [mlx5 RDMA driver source](https://github.com/torvalds/linux/blob/master/drivers/infiniband/hw/mlx5/counters.c)

#### Which side shows the pause (lab 5, question B35)

**The book says:** `tx_prio3_pause` rising on the receiving host is the normal result of incast.

**Correct:** that counter means the receiving adapter itself cannot keep up. When incast fills the switch queue, look for `rx_prio3_pause` rising on the senders.

Source: [mlx5 ethtool counters](https://docs.kernel.org/networking/device_drivers/ethernet/mellanox/mlx5/counters.html)

### Chapter 6: Adaptive routing and telemetry

#### Link-utilisation threshold (section 6.2, settings table)

The 70% default is right, but three details around it need correcting:

**Off by default.** Adaptive routing ignores the threshold until you enable link utilisation globally.

**A custom profile is still needed.** The book says only earlier releases required the `profile-custom` adaptive routing profile. NVIDIA’s 5.18 documentation still requires it, both to enable link utilisation and to change the percentage.

**The keyword is the other way round.** Use `enabled` on 5.15 and later, and `on` on 5.14 and earlier:

```text
nv set router adaptive-routing link-utilization-threshold enabled   # 5.15 and later
nv set router adaptive-routing link-utilization-threshold on        # 5.14 and earlier
```

Source: [Equal Cost Multipath Load Sharing, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Layer-3/Routing/Equal-Cost-Multipath-Load-Sharing/), [same page, 5.14](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-514/Layer-3/Routing/Equal-Cost-Multipath-Load-Sharing/)

#### Changing the ECMP hash seed (section 6.6)

**Missing from the book:** setting the hash seed restarts the `switchd` service. That resets every network port and interrupts traffic, so do it in a maintenance window.

Source: [Equal Cost Multipath Load Sharing, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Layer-3/Routing/Equal-Cost-Multipath-Load-Sharing/)

### Chapter 7: Multi-tenancy with BGP-EVPN

#### Gateway commands for 5.15 and later (section 7.4, step 4)

**In the book:** the listing mixes two releases. The EVPN lines use the 5.15 form (`state enabled`), while the gateway lines use the older `ip` form. The version note mentions the change, but the listing does not work as printed on a single release.

**On 5.15 and later,** use these gateway lines in step 4:

```text
nv set interface vlan110 vrf AURORA
nv set interface vlan110 ipv4 address 172.16.10.2/24
nv set interface vlan110 ipv4 vrr address 172.16.10.1/24
nv set interface vlan110 ipv4 vrr mac-address 00:00:5e:00:01:01
nv set interface vlan110 ipv4 vrr state enabled
```

**On 5.14 and earlier,** keep the gateway lines as printed, but enable EVPN with `nv set evpn enable on`.

Source: [Inter-subnet Routing, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Network-Virtualization/Ethernet-Virtual-Private-Network-EVPN/Inter-subnet-Routing/), [same page, 5.14](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-514/Network-Virtualization/Ethernet-Virtual-Private-Network-EVPN/Inter-subnet-Routing/)

#### Troubleshooting leaf-r4 (chapter scenario)

**The book says:** the new host can’t reach any AURORA host on other leaves.

**Correct:** it can’t reach AURORA subnets that exist only on other leaves. The L2 VNIs are still present, so hosts in the same subnet on other leaves can still be reached. The cause (missing L3 VNI 104001) and the fix are unchanged.

#### Shared services between tenants (challenge lab solution, question C10)

**The book says:** import the SHARED route target into the tenant VRFs, and the tenants’ into SHARED.

**Correct:** this works only when the imported VNI does not already exist on the same leaf. In the lab, leaf-r2 holds all three VRFs, so NVIDIA does not allow it there. Put SHARED on a separate service leaf, or use VRF route leaking instead.

Source: [Inter-subnet Routing, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Network-Virtualization/Ethernet-Virtual-Private-Network-EVPN/Inter-subnet-Routing/)

#### L3 VNIs use their own VXLAN device (sample output)

**The book says:** one device, `vxlan48`, carries all VNIs.

**Correct:** on a leaf without MLAG, L3 VNIs use a second device, `vxlan99`. L2 VNIs stay on `vxlan48`.

Source: [Inter-subnet Routing, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Network-Virtualization/Ethernet-Virtual-Private-Network-EVPN/Inter-subnet-Routing/)

### Chapter 8: BlueField, SuperNICs and DOCA

#### Which DOCA host profile to install (sections 8.3 and 8.4, lab 8)

**The book says:** `doca-networking` is recommended for all SuperNIC hosts, and installing `doca-all` on every compute host is a mistake.

**Correct:** NVIDIA’s recommendation depends on the device. Helix-B uses BlueField-3 SuperNICs, so the general recommendation there is `doca-all`.

| Devices in the host | NVIDIA recommends |
|---|---|
| ConnectX | `doca-networking` |
| BlueField | `doca-all` |
| BlueField and ConnectX together | `doca-all` |
| BlueField, smallest networking-only install | `doca-networking` |

The practice and mock exam questions ask about ConnectX or networking-only hosts, so `doca-networking` is still the right answer to them.

Source: [NVIDIA DOCA Profiles](https://docs.nvidia.com/doca/sdk/doca-profiles/)

#### Selecting only the SuperNICs (section 8.5, NIC profile example)

**In the book:** the example selects cards with `nicType: "a2dc"` alone. That ID covers BlueField-3 in general, so on a node that also holds a BlueField-3 DPU it can match the DPU too.

**Safer:** add the part number of your SuperNICs, so that the profile reaches only those cards:

```text
nicSelector:
  nicType: "a2dc"
  partNumbers: ["<your SuperNIC part number>"]
```

The example follows NVIDIA Network Operator 26.7. Check the format for your release, because later versions change some of these fields.

Source: [Spectrum-X configuration, Network Operator 26.7](https://docs.nvidia.com/networking/display/kubernetes2671/spectrum-x/spectrum-x-configuration.html), [NIC Configuration Operator 26.7 source](https://github.com/Mellanox/nic-configuration-operator/blob/network-operator-v26.7.1/api/v1alpha1/nicconfigurationtemplate_types.go)

#### Where representors appear in DPU mode (opening problem, lab 8, scenario)

**The book says:** extra representor interfaces on the host are a sign of a card in DPU mode.

**Correct:** representors appear on the card’s Arm side, not on the host. To check the mode, query `INTERNAL_CPU_OFFLOAD_ENGINE` with `mlxconfig`. The cause and the fix in the scenario are right.

Source: [Kernel Representors Model](https://networking-docs.nvidia.com/bsp/480/kernel-representors-model)

### Chapter 10: NetQ and What Just Happened

#### Filtering drops in NetQ (sections 10.2 and 10.3, question B30)

**The book says:** `netq show wjh-drop details` can filter by port, address and traffic class.

**Correct:** `details` shows only the drop count and reason for each drop type. To filter, name the drop type instead:

```text
netq hxb-leaf-r3 show wjh-drop buffer traffic-class 0 between now and 30m
```

Chapter 18 shows the right form. In question B30, read option A as `netq show wjh-drop <drop-type> [filters]`; the answer letter is unchanged.

Source: [NetQ 5.3 command reference](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq-53/More-Documents/NetQ-CLI-Reference-Manual/show/)

#### Two smaller NetQ command points (sections 10.1 and 10.2)

`netq show roce-counters` needs a direction: add `tx` or `rx`, for example `netq show roce-counters rx roce`.

`netq config add agent wjh` runs on each switch. The example shows the prompt of the NetQ server, although its comment is right.

Source: [NetQ 5.3 command reference](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq-53/More-Documents/NetQ-CLI-Reference-Manual/show/)

### Chapter 11: InfiniBand and the Subnet Manager

#### The Subnet Manager on the two UFM servers (section 11.4, figures 0.7, 11.1 and 11.4, questions C8 and D4)

**The book says:** both UFM servers run a Subnet Manager. ufm-a1 has priority 14 and is the master. ufm-a2 has priority 12 and waits as the standby.

**Correct:** in a normal UFM high-availability pair, UFM and its Subnet Manager run only on the active server, as Chapter 12 describes. If that server fails, the cluster software starts UFM on the other one. The two servers do not have separate priorities: UFM lists `sm_priority` as 15 and read-only.

The election rules themselves are right: the highest priority wins, then the lowest GUID, and a standby polls the master. They apply when you run separate Subnet Managers, for example OpenSM on two hosts.

For question C8, answer: run UFM as an HA pair, leave its priority alone, and disable the Subnet Manager on every switch. Where a sample `sminfo` output or a question gives UFM priority 14 (Chapters 11 and 12, mock exam 2 question 2), read it as 15. No answer letters change.

NVIDIA’s manual does not say in so many words that the standby server runs no Subnet Manager. This follows from its setup steps, which start UFM through the cluster on the master server, and from the manual’s warning that any other active Subnet Manager prevents UFM from running.

Source: [Running the UFM server software](https://networking-docs.nvidia.com/ufmenterpriseum/6251/running-ufm-server-software), [UFM Subnet Manager default properties](https://networking-docs.nvidia.com/ufmenterpriseum/6251/ufm-subnet-manager-default-properties)

### Chapter 12: InfiniBand bring-up and UFM

#### Subnet Manager priority in UFM (section 12.4)

**The book says:** set `sm_priority` to 14 on the first UFM server.

**Correct:** UFM lists `sm_priority` as 15 and read-only. A forgotten switch-based Subnet Manager at 15 would therefore tie with UFM, and the lower GUID would win. Turn off every other Subnet Manager before you start UFM.

Source: [UFM Subnet Manager default properties](https://networking-docs.nvidia.com/ufmenterpriseum/6242/ufm-subnet-manager-default-properties)

#### Adaptive routing and the switch’s own Subnet Manager (chapter scenario, question B38)

**The book says:** adaptive routing is lost because the embedded Subnet Manager uses a different routing engine.

**More precise:** the MLNX-OS Subnet Manager does not support adaptive routing at all, so changing its engine would not help.

Source: [MLNX-OS Subnet Manager](https://networking-docs.nvidia.com/mlnxosum/3126200lts/subnet-manager)

### Chapter 13: InfiniBand partitions

#### Order matters in partitions.conf (section 13.3, questions B29 and C8)

**The book says:** list the storage ports as `full`, then end the line with `ALL_CAS=limited`.

**Correct:** OpenSM reads members from left to right, and a later entry overwrites an earlier one. As printed, storage ends up limited and compute nodes cannot reach it. Put the general rule first:

```text
SHARED=0x0100, ipoib : ALL_CAS=limited, 0x<storage01>=full, 0x<storage02>=full ;
Default=0x7fff, ipoib : ALL_CAS=limited, ALL_SWITCHES=full, SELF=full, 0x<ufm-a2>=full ;
```

This comes from the open-source OpenSM code. NVIDIA does not publish the code of the version inside UFM, but this order is safe there too.

Source: [OpenSM source code](https://github.com/linux-rdma/opensm/blob/master/opensm/osm_prtn.c)

#### Partitions when you use UFM (sections 13.1 and 13.3)

The chapter mostly describes a stand-alone OpenSM. With UFM, two things differ:

**Do not edit `partitions.conf` by hand.** UFM generates it. Put your own entries in `/opt/ufm/files/conf/partitions.conf.user_ext`.

**All host ports start as full members of the default partition.** Tenants can reach each other through it until you change that.

Source: [UFM partitioning](https://networking-docs.nvidia.com/ufmenterpriseum/6251/partitioning)

#### A syntax error can remove every partition (section 13.3, warning)

**The book says:** OpenSM discards lines with an invalid format, so a typo can silently drop a partition or its members.

**Correct:** the effect is wider. In the open-source OpenSM, a syntax error makes it reject the whole file and start again with its default settings, where every port is a full member of the default partition. Tenants can then reach each other. OpenSM writes an error to its log, so check the log after every change, as the book advises.

This comes from reading the open-source code, not from a live test. NVIDIA does not publish the code of the version inside UFM.

Source: [OpenSM source code](https://github.com/linux-rdma/opensm/blob/master/opensm/osm_prtn.c)

#### Default membership in UFM (troubleshooting scenario)

**The book says:** UFM shows the new storage ports as limited, “the default when no membership is given”.

**Correct:** limited is the default in `partitions.conf`. In the UFM REST API, the default membership is full. The scenario fits ports that were added through the partitions file with no membership type. The cause and the fix are right. State the membership every time, whichever method you use.

Source: [UFM REST API, PKey GUIDs](https://networking-docs.nvidia.com/ufmenterpriserestapi/6251/pkey-guids-rest-api)

### Chapter 14: InfiniBand QoS and SHARP

#### QoS default in UFM (section 14.1, question C2)

**The book says:** QoS is off unless you enable it.

**Correct:** that is true of stand-alone OpenSM and of UFM manuals up to 6.19. The current UFM manual lists QoS as on by default.

Source: [UFM 6.25 defaults](https://networking-docs.nvidia.com/ufmenterpriseum/6251/ufm-subnet-manager-default-properties), [UFM 6.19 defaults](https://networking-docs.nvidia.com/ufmenterprisearum/6194/appendix-ufm-subnet-manager-default-properties)

#### When streaming aggregation arrived (section 14.4, question B42)

**The book says:** streaming aggregation came with SHARPv3 on Quantum-2.

**Correct:** it was already supported on Quantum HDR switches with ConnectX-6 adapters, the SHARPv2 generation. The answer to B42 is unchanged.

Source: [SHARP release history](https://docs.nvidia.com/networking/display/sharpv320/release+notes+change+history)

#### Sample QoS settings (section 14.1)

**The book says:** the sample `opensm.conf` uses `qos_high_limit 255` with eight virtual lanes.

**Correct:** 255 means no limit, so lanes that are only in the low-priority table can be starved. Use a finite value. UFM also limits the number of working lanes with `max_op_vls`, which defaults to 2 in the current manual, so an eight-lane map needs that raised too. Changing it makes every link in the fabric go down and come back, so plan a maintenance window.

Source: [OpenSM QoS guide](https://raw.githubusercontent.com/linux-rdma/opensm/master/doc/QoS_management_in_OpenSM.txt), [UFM 6.25 defaults](https://networking-docs.nvidia.com/ufmenterpriseum/6251/ufm-subnet-manager-default-properties)

#### SHARP default in UFM (section 14.4 and the troubleshooting scenario)

**The book says:** SHARP aggregation management was left off at installation.

**Correct:** this depends on the release. `sharp_enabled` is false by default in the UFM 6.22 manual, and true by default in the 6.23 and 6.25 manuals. On a recent release, the scenario fits only if somebody turned it off. The check and the fix are unchanged.

Source: [UFM 6.25 SHARP integration](https://networking-docs.nvidia.com/ufmenterpriseum/6251/nvidia-sharp-integration), [UFM 6.22 SHARP integration](https://networking-docs.nvidia.com/ufmenterpriseum/6221/appendix-nvidia-sharp-integration)

### Chapter 15: Monitoring with UFM

#### Do not multiply UFM telemetry by four (section 15.3, lab 15)

**The book says:** use the “times four” formula for raw counters and for the UFM telemetry file.

**Correct:** the raw `PortXmitData` counter is in 4-byte words, so multiply it by four. UFM documents its own field, `PortXmitDataExtended`, in bytes, so do not multiply that one.

Source: [UFM telemetry fields](https://networking-docs.nvidia.com/ufmenterpriseum/6251/low-frequency-secondary-telemetry-fields)

#### Symbol errors are the uncorrected ones (section 15.4 table, FAQ 8, question B34)

**The book says:** symbol errors are physical-layer errors that were corrected.

**Correct:** UFM documents its symbol error counter, `SymbolErrorCounterExtended`, as errors that the physical-layer correction mechanisms did not correct. Errors that FEC did fix show up in the raw bit error rate instead. So treat a rising symbol error count as a reason to look at the link. The advice to alert on the rate, not on single errors, still stands, and the answer to B34 is unchanged.

Source: [UFM telemetry fields](https://networking-docs.nvidia.com/ufmenterpriseum/6251/high-frequency-primary-telemetry-fields), [ibdiagnet, bit error rate](https://networking-docs.nvidia.com/ibdiagnetutilityum/2.26.0/bit-error-rate-ber)

### Chapter 16: Kubernetes networking

#### Writing the PKey for ib-kubernetes (section 16.3, question B28)

**The book says:** ask UFM to add the pod to PKey 0x8001.

**Correct:** give the 15-bit number, `0x1`. Full membership is sent separately, and ib-kubernetes rejects 0x8001. The host’s own PKey table still shows 0x8001.

Source: [ib-kubernetes source code](https://github.com/Mellanox/ib-kubernetes/blob/master/pkg/ib-utils/utils.go)

### Chapter 17: InfiniBand diagnostics

#### Three tool details (sections 17.3, 17.5 and 17.7)

| Task | In the book | Correct |
|---|---|---|
| Name a Quantum-2 port in `mlxlink` | `-p <port>` | `-p <cage>/<port>` |
| Read cable data on newer (CMIS) modules | `ibdiagnet --get_cable_info` | `ibdiagnet --get_phy_info` |
| Save a topology to compare later | `ibnetdiscover > file` | `ibnetdiscover --cache <file>` for `iblinkinfo --diff`, or `ibdiagnet -w <file>` for `ibdiagnet -t` |

Source: [mlxlink](https://networking-docs.nvidia.com/mftswum/4.37.0/mlxlink-utility), [cable diagnostics](https://networking-docs.nvidia.com/ibdiagnetutilityum/2.27.0/cable-diagnostic), [topology comparison](https://networking-docs.nvidia.com/ibdiagnetutilityum/2.27.0/topology-comparison)

### Chapter 18: Spectrum-X troubleshooting

#### The storage gateway's aggregate route (troubleshooting scenario, step 4)

**The book says:** the new gateway advertises about 60,000 host routes instead of its /20 aggregate.

**Correct:** read /20 as /16. A /20 holds only 4,096 addresses, so it can't cover 60,000 host routes. A /16 holds 65,536. The cause and the fix are unchanged: the gateway should advertise its aggregate, and an import filter should reject the /32 routes.

### Chapter 19: Performance testing

#### -T is not short for --tclass (section 19.3)

**The book says:** `-T 106` and `--tclass=106` are the same option.

**Correct:** they are different. Use `--tclass=106`, as the book’s examples do. `-T` sets the type of service and needs `-R`.

Source: [perftest manual page](https://github.com/linux-rdma/perftest/blob/master/man/perftest.1)

### Chapter 20: Fabric health

#### Trap number in the log sample (section 20.7)

**The book says:** `num:130 (Link state change)`

**Correct:** link state change is trap 128. Trap 130 reports buffer overruns.

Source: [OpenSM source code](https://github.com/linux-rdma/opensm/blob/master/libopensm/osm_helper.c)

#### Losing one uplink (section 20.6)

**The book says:** isolating one port moves traffic to the other seven spines, with about 1/8 less capacity.

**Correct:** each Helix-A leaf has 32 uplinks, four to each spine. Losing one port removes about 3% of the capacity, and all eight spines stay in use.

#### BER test name in the REST API (sections 20.4 and 20.9)

**The book says:** run `CheckEffectiveBER` through the API.

**Correct:** the current REST guide lists only `CheckSymbolBER`. List the tests on your own system first, with `GET /fabricValidation/tests`.

Source: [UFM 6.25 fabric validation API](https://networking-docs.nvidia.com/ufmenterpriserestapi/6251/fabric-validation-tests-rest-api)

### Chapter 21: Configuration templates

#### The hostname in the ZTP script (section 21.8)

**The book says:** the script reads the hostname that DHCP gave the switch.

**Correct:** by default, Cumulus Linux ignores the DHCP hostname, so a new switch would ask for `cumulus.yaml`. Identify the switch by its serial number or eth0 MAC address instead.

Source: [NVUE CLI, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/System-Configuration/NVIDIA-User-Experience-NVUE/NVUE-CLI/)

#### Keep user accounts in the full file (FAQ 7)

**The book says:** you can manage users outside the template and still use `nv config replace`.

**Correct:** replacing the configuration with a file that leaves out the `cumulus` user deletes that account. Include the users in the file, or load it with `nv config patch`.

Source: [NVUE CLI, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/System-Configuration/NVIDIA-User-Experience-NVUE/NVUE-CLI/)

#### Snippets (section 21.4)

For `/etc/network/interfaces`, the snippet key is `ifupdown2_eni`, not `interfaces`.

Cumulus Linux does **not** stop a flexible snippet from changing sensitive files such as `/etc/fstab`. Take care with them.

Source: [NVUE snippets, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/System-Configuration/NVIDIA-User-Experience-NVUE/NVUE-Snippets/)

#### An API dry run does not find drift (sections 21.6 and 21.7)

**The book says:** a dry-run apply is one way to detect drift.

**Correct:** a dry run only checks that the configuration is valid. To see differences, compare two revisions with the `diff` parameter.

Source: [NVUE API, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/System-Configuration/NVIDIA-User-Experience-NVUE/NVUE-API/)

### Chapter 22: Automation with Ansible

#### Warning: --check can change your switches (section 22.8, lab 22)

**The book says:** run the playbook with `--check --diff` to preview the change.

**Correct:** in version 1.2.9 of the collection, the `nvidia.nvue.api` module accepts check mode but does not act on it. The source code still sends and applies the change. Do not use `--check` as a preview with this module on a live switch. Use `nvidia.nvue.command`, or stage the change and run `nv config diff`.

Source: [nvidia.nvue 1.2.9 source code](https://gitlab.com/nvidia-networking/systems-engineering/nvue/-/blob/1.2.9/plugins/modules/api.py)

#### “changed” on every run (section 22.2, lab 22, question B13)

**The book says:** the modules compare the current and desired state, so a second run shows `changed=0`.

**Correct:** in version 1.2.9, the `api` and `bridge` modules report `changed` after every successful set. To make the playbook idempotent, read the current state and compare it first. For question B13, options A, B and D are therefore all true.

Source: [nvidia.nvue 1.2.9 source code](https://gitlab.com/nvidia-networking/systems-engineering/nvue/-/blob/1.2.9/plugins/modules/bridge.py)

#### The assert does not catch a typo in the plan (section 22.4, question B24)

**The book says:** the assert fails on the first batch. The answer key gives A.

**Correct:** as worded, the answer is **B**. The playbook pushes and checks the same variable, so a typo in that variable passes the check on all eight leaves. To catch it, test an independent rule. For the Helix plan, that is VNI = VLAN + 10000.

#### Folder layout (section 22.1)

**The book says:** keep `group_vars`, `host_vars` and `roles` at the top of the repository, with playbooks in `playbooks/`.

**Correct:** Ansible looks for the variable folders beside the inventory or beside the playbook. Move them into `inventory/`, and set `roles_path` in `ansible.cfg`.

Source: [Ansible inventory guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)

### Mock exams and appendices

#### Questions to read with care

| Question | Note |
|---|---|
| Mock 1, Q72 | The answer D assumes a playbook that compares state first. The book’s own playbook would give B. |
| Mock 2, Q12 and Mock 3, Q12 | Read the counter as the raw `PortXmitData` counter, in 4-byte words. The answers then stand. |
| Mock 2, Q70 | Read “IPoIB-based network with PKey 0x8001” as “SR-IOV InfiniBand network with PKey 0x1”. The answer is still C. |
| Mock 3, Q16 | The default MTU is 9216, so the port was set to 1500 by mistake. The answer is still C. |

#### Appendix fixes

`ztp -r` runs ZTP now. To reset it, use `ztp -R`.

`ibdiagnet -P all=1` misses a counter that is exactly 1. Use `ibdiagnet -P all` to see every counter above zero.

In the glossary, `hwplb` means hardware **plane** load balancing.

Source: [Zero Touch Provisioning, 5.18](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-518/Installation-Management/Zero-Touch-Provisioning-ZTP/), [ibdiagnet port counters](https://networking-docs.nvidia.com/ibdiagnetutilityum/2.28.0/port-counters)

## Corrections, 12 December 2026

| Date | Edition | Chapter / section | A4 PDF page | Paperback (vol:page) | Correction |
|---|---|---|---|---|---|
| 12 Dec 2026 | First edition, 2026 | Ch. 6, adaptive routing configuration and troubleshooting scenario; "High-frequency telemetry (HFT)" example | — | — | The AR commands (`nv set interface swp49-52 router adaptive-routing state enabled` and the matching `nv show`) and the HFT command `nv set interface swp1s0-1,swp49-52 telemetry hft state enabled` apply AR and HFT to unbroken 800G uplinks. That contradicts the chapter's own rules: AR is supported at 400G and 200G only, and HFT doesn't support 8-lane ports. Use the 400G broken-out uplinks from the Ch. 4 correction, for example `swp49s0,swp50s0,swp51s0,swp52s0` (one 400G uplink per spine). Ch. 9's troubleshooting scenario, where AR and HFT fail on unbroken uplinks, is correct as printed. |
| 12 Dec 2026 | First edition, 2026 | Ch. 4, Helix-B port configuration (`swp49-64 … # 800G uplinks to spines`) and the field note on "16 × 800G uplinks" | — | — | Helix-B's uplinks must be broken out like the node ports, because Spectrum-X adaptive routing (Ch. 6) runs on 400G and 200G links only, and HFT doesn't support unbroken 8-lane ports. Add `nv set interface swp49-64 link breakout 2x   # 16 × 800G → 32 × 400G uplinks to spines`. In the field note, "16 × 800G uplinks" should read "16 × 800G uplink ports, broken out to 32 × 400G links". Non-blocking capacity is unchanged (32 × 400G down, 32 × 400G up). After breakout, the uplinks are named `swp49s0`, `swp49s1` and so on, so the book's one-uplink-per-spine examples on `swp49`–`swp52` stand for `swp49s0`, `swp50s0`, `swp51s0` and `swp52s0`. |
| 12 Dec 2026 | First edition, 2026 | Ch. 22, section 22.4, field note after the VLAN playbook | — | — | "…would stop the rollout before it reached the other seven" should read "…would stop the rollout after the first batch of two leaves, before it reached the remaining six". The playbook uses `serial: 2` across eight rail leaves, so the first batch is two leaves, not one. |
| 12 Dec 2026 | First edition, 2026 | Ch. 22, heading "Opening problem: sixteen switches, four VLANs, one typo" | — | — | The heading should read "twelve switches". Helix-B has eight rail leaves (`hxb-leaf-r1`…`r8`) and four spines (`hxb-spine01`…`04`), as the opening paragraph and the inventory say. |
| 12 Dec 2026 | First edition, 2026 | Ch. 18, section 18.2, Figure 18.2 (caption and chart title) | — | — | The incident leaf is `hxb-leaf-r5`, not `hxb-leaf-r3`. Figure 18.2 should be titled "hxb-leaf-r5 resource utilisation during the incident", to match the troubleshooting scenario that cites it. The healthy-baseline output on `hxb-leaf-r3` earlier in section 18.2 is correct. |

## Software updates

Changes in NVIDIA software after publication that affect commands in the book.

| Date | Product and release | What changed | Chapters affected |
|---|---|---|---|
| 30 Dec 2026 | DOCA 3.6 | `doca-installer -b <image> -r rshim0` replaces `bfb-install --bfb <image> --rshim rshim0` for installing a BFB image. See the [BF-Bundle installation guide](https://networking-docs.nvidia.com/doca/sdk/bf-bundle-installation-and-upgrade). | 8 |
| 30 Dec 2026 | DOCA-Host 3.6 | `ofed_info` is removed. Check the driver package with `apt info doca-networking` instead of `ofed_info -s`. See [DOCA customer-affecting changes](https://networking-docs.nvidia.com/doca/sdk/customer-affecting-changes). | 8 |

## Report an error

[Open an erratum report](https://github.com/Cloudfoxy-Ltd/ncp-ain-guide/issues/new?template=erratum.yml). Confirmed fixes are added here and to the next printing and ebook update.
