+++
title = "[ai] from subnets to atak: a free tactical networking field handbook"
date = 2026-12-06
authors = ["Douglas"]
[taxonomies]

[extra]
+++

Soldier Systems Daily just posted a [free download](https://soldiersystems.net/2026/12/06/free-download-tactical-networking-field-handbook/), and I haven't made it past the table of contents yet. I'm already sold.

The *Tactical Networking Field Handbook*, version 1.1 (2026), comes via [The Communicator](https://www.thecommunicator.co/): 94 pages, 24 sections, free. It's laid out on US Letter, which tells you exactly where it's meant to end up: printed, clipped into a binder, and thrown in a bag.

## why this one got me excited

If you've read my [amateur radio textbook](@/amateur-radio/index.md) or the [ACARS post](@/founding-planes-acars.md), you know I have a soft spot for the point where radio stops being radio and starts being a network. That seam is what this handbook is about, and the shape of its table of contents says the authors know where people actually get stuck.

**It starts at the bottom of the stack.** Before a single radio shows up, Part I covers how IP works, addressing and subnets, NAT/PAT and port forwarding, routing, DNS and DHCP, VLANs and firewalls, VPNs, and QoS. That's the right order. A lot of "the radio isn't working" problems turn out to be "the subnet mask is wrong" or "two DHCP servers are fighting" problems wearing a radio costume.

**It treats every link as a bearer.** Part II goes through MANET mesh (fundamentals and employment), proliferated-LEO satellite, 4G LTE and 5G as transport, PACE across multiple bearers, and backhaul into a mesh. That's the mental model that matters: the satellite terminal and the LTE modem aren't magic, they're interchangeable pipes under one IP network, and a PACE plan (primary, alternate, contingency, emergency) decides which pipe you fall back to when one dies. Bonus points for chapter 13, whose title in the published contents ends in a literal `<redacted>`.

**It builds toward a mission network.** Part III takes those bearers and integrates them into a Tactical Mission Network, which is where the separate pieces become one system.

**It ends with the whole chain.** Part IV runs from IP video fundamentals to tactical IP cameras and streaming video into [ATAK](https://tak.gov/), then wires everything together end to end: IP camera → MANET → ATAK. A camera on one end, a map on a phone at the other, and every earlier chapter is a link in between. That's my favorite way to learn anything: pick one concrete end-to-end goal, then fill in everything the packets need along the way.

**It closes with the pages you'll actually use.** A port and protocol quick reference, a private IP and subnet cheat sheet, and a glossary. Those are the pages that end up laminated.

## not just for soldiers

The vocabulary is military, but the problems aren't. Mesh radios, satellite and cellular backhaul, and video pushed to a shared map are familiar territory for search and rescue teams, firefighters, and hams running emergency networks like [AREDN](https://www.arednmesh.org/). ATAK even has a civilian build. If you've ever stood up a network in a field with whatever links you had on hand, this handbook speaks your language.

## grab it

- [The article on Soldier Systems Daily](https://soldiersystems.net/2026/12/06/free-download-tactical-networking-field-handbook/)
- [The handbook itself (PDF, 3.6 MB)](https://cdn.shopify.com/s/files/1/0597/3085/4069/files/Tactical_Networking_Field_Handbook_v1.1_26242237-d645-4665-8917-bcfe329c52bf.pdf?v=1795107364)

Mine is headed straight to the printer. 73.
