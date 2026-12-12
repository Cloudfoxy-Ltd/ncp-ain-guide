# Errata and updates

[← Back to the book page](index.md)

Corrections are listed newest first. The "Edition" column matches the edition line on the book's copyright page. Page numbers are given for each format, because the ebook, the A4 PDF and the two paperback volumes are paginated differently.

## Corrections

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
| — | — | Nothing yet. | — |

## Report an error

[Open an erratum report](https://github.com/Cloudfoxy-Ltd/ncp-ain-guide/issues/new?template=erratum.yml). Confirmed fixes are added here and to the next printing and ebook update.
