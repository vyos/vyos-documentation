---
myst:
  html_meta:
    description: |
      RIPng is a distance-vector routing protocol for IPv6 based on the
      Bellman-Ford algorithm. VyOS supports network statements,
      interface-based enablement, route filtering with access-lists and
      prefix-lists, redistribution and timer tuning.
    keywords: ripng, rip, ipv6, distance-vector, bellman-ford, redistribute,
      route-map, prefix-list, access-list6
---

(ripng)=

# RIPng

RIPng (RIP next generation) is a distance-vector routing protocol for IPv6,
based on the Bellman-Ford algorithm, as described in
[RFC 2080](https://datatracker.ietf.org/doc/html/rfc2080).

Like its IPv4 counterpart, RIPng determines the best route by hop count
(the number of routers traversed) and periodically advertises its routing
table to neighbors. A path is limited to 15 hops; a metric of 16 is treated
as unreachable.

RIPng uses UDP port 521 and the link-local multicast address `ff02::9`.
In VyOS, RIPng is implemented by
{abbr}`FRR (FRRouting)`.

## General configuration

```{cfgcmd} set protocols ripng network \<ipv6net\>

**Enable RIPng on all interfaces whose IPv6 addresses fall within the
specified network.**
```

Example:

```none
set protocols ripng network 2001:db8:1::/64
```

```{cfgcmd} set protocols ripng interface \<interface\>

**Enable RIPng on the specified interface.**

The interface is added to the RIPng `network` statements, so it both sends
and receives RIPng updates.
```

Example:

```none
set protocols ripng interface eth0
```

```{cfgcmd} set protocols ripng passive-interface \<interface\>

**Enable passive mode for the specified interface.**

A passive interface does not send outgoing RIPng updates, but incoming
updates are still accepted and processed. The command can be repeated to
configure multiple interfaces.
```

Example:

```none
set protocols ripng passive-interface eth0
```

## Optional configuration

```{cfgcmd} set protocols ripng default-information originate

**Generate and advertise a default route (`::/0`) to all RIPng
neighbors.**
```

Example:

```none
set protocols ripng default-information originate
```

```{cfgcmd} set protocols ripng default-metric \<1-16\>

**Configure the default metric (hop count) applied to redistributed
routes.**

If this command is not configured, no metric is written for the
redistributed routes and the FRR default is used.
```

Example:

```none
set protocols ripng default-metric 5
```

```{cfgcmd} set protocols ripng aggregate-address \<ipv6net\>

**Configure an aggregate address to be announced by RIPng.**

The command can be repeated to advertise multiple aggregate prefixes.
```

Example:

```none
set protocols ripng aggregate-address 2001:db8:0::/32
```

```{cfgcmd} set protocols ripng route \<ipv6net\>

**Add a static route to the RIPng routing process.**

The route is created only inside RIPng.

This command is specific to FRR and VyOS and should only be used by
advanced users with a strong understanding of the RIPng protocol.

For most deployments, the recommended approach is to create a standard
static route and redistribute it into RIPng using
`set protocols ripng redistribute static`.
```

Example:

```none
set protocols ripng route 2001:db8:2::/64
```

```{cfgcmd} set protocols ripng route-map \<name\>

**Apply a route-map to RIPng routes before they are installed into the
kernel routing table.**

The route-map filters which RIPng-learned routes zebra installs. It does
not affect which routes RIPng advertises or receives (use
`distribute-list` for that). The route-map must already exist under
`set policy route-map`, otherwise the commit fails.
```

Example:

```none
set protocols ripng route-map RIPNG-FILTER
```

## Route filtering

```{cfgcmd} set protocols ripng distribute-list access-list \<in|out\> \<name\>

**Apply an IPv6 access-list to filter RIPng routes in the inbound or
outbound direction.**

- `in`: Filters routes received from RIPng neighbors.
- `out`: Filters routes advertised to RIPng neighbors.

The name refers to an access-list defined under
`set policy access-list6`.
```

Example:

```none
set protocols ripng distribute-list access-list in RIPNG-IN
```

```{cfgcmd} set protocols ripng distribute-list prefix-list \<in|out\> \<name\>

**Apply an IPv6 prefix-list to filter RIPng routes in the inbound or
outbound direction.**

The name refers to a prefix-list defined under
`set policy prefix-list6`.
```

Example:

```none
set protocols ripng distribute-list prefix-list out RIPNG-OUT
```

```{cfgcmd} set protocols ripng distribute-list interface \<interface\> access-list \<in|out\> \<name\>

**Apply an IPv6 access-list to filter RIPng routes on the specified
interface.**
```

Example:

```none
set protocols ripng distribute-list interface eth0 access-list in RIPNG-IN
```

```{cfgcmd} set protocols ripng distribute-list interface \<interface\> prefix-list \<in|out\> \<name\>

**Apply an IPv6 prefix-list to filter RIPng routes on the specified
interface.**
```

Example:

```none
set protocols ripng distribute-list interface eth0 prefix-list out RIPNG-OUT
```

## Timers

```{cfgcmd} set protocols ripng timers update \<5-2147483647\>

**Configure the RIPng update timer, in seconds.**

The update timer defines how often the router sends unsolicited response
messages to its RIPng neighbors.

The default value is 30 seconds.
```

Example:

```none
set protocols ripng timers update 60
```

```{cfgcmd} set protocols ripng timers timeout \<5-2147483647\>

**Configure the RIPng route timeout, in seconds.**

If a route is not refreshed by an incoming update within this interval, it
becomes invalid.

The default value is 180 seconds.
```

Example:

```none
set protocols ripng timers timeout 300
```

```{cfgcmd} set protocols ripng timers garbage-collection \<5-2147483647\>

**Configure the RIPng garbage-collection timer, in seconds.**

This timer starts when a route becomes invalid. When the timer expires, the
route is removed from the routing table.

The default value is 120 seconds.
```

Example:

```none
set protocols ripng timers garbage-collection 60
```

## Interfaces configuration

```{cfgcmd} set protocols ripng interface \<interface\> split-horizon disable

**Disable split-horizon on the specified interface.**

By default, VyOS does not advertise RIPng routes back through the interface
on which they were learned.
```

Example:

```none
set protocols ripng interface eth0 split-horizon disable
```

```{cfgcmd} set protocols ripng interface \<interface\> split-horizon poison-reverse

**Enable split horizon with poison reverse on the specified interface.**

If enabled, the router advertises the learned routes as unreachable on the
interface where they were learned.
```

Example:

```none
set protocols ripng interface eth0 split-horizon poison-reverse
```

```{note}
`split-horizon disable` and `split-horizon poison-reverse` are mutually
exclusive on the same interface: a commit fails if both are configured.
```

## Redistribution configuration

```{cfgcmd} set protocols ripng redistribute \<babel|bgp|connected|kernel|ospfv3|static\>

**Redistribute routes from the specified source into RIPng.**

Routes learned from the chosen source are imported into the RIPng routing
table and advertised to RIPng neighbors as if they had been learned through
RIPng itself.

The supported sources are:

- `babel`: Routes learned via Babel.
- `bgp`: Routes learned via BGP.
- `connected`: Directly connected routes.
- `kernel`: Routes installed in the kernel routing table.
- `ospfv3`: Routes learned via OSPFv3.
- `static`: Routes configured statically.
```

Example:

```none
set protocols ripng redistribute static
```

```{cfgcmd} set protocols ripng redistribute \<babel|bgp|connected|kernel|ospfv3|static\> metric \<1-16\>

**Configure the metric for routes redistributed from the specified
source.**
```

Example:

```none
set protocols ripng redistribute static metric 5
```

```{cfgcmd} set protocols ripng redistribute \<babel|bgp|connected|kernel|ospfv3|static\> route-map \<name\>

**Apply a route-map to filter routes redistributed from the specified
source.**
```

Example:

```none
set protocols ripng redistribute static route-map RIPNG-REDISTRIBUTE
```

## Operational mode commands

```{opcmd} show ipv6 ripng

**Show all RIPng routes.**
```

The command runs `show ipv6 ripng` in FRR via `vtysh` and prints the RIPng
routing table.

```{opcmd} show ipv6 ripng status

**Show the current RIPng status.**

The output includes the update, timeout and garbage-collection timers, the
configured distribute-lists and the neighbors that RIPng has learned from.
```

```{opcmd} show ipv6 route ripng

**Show only the IPv6 routes that RIPng installed in the routing table.**
```

## Debugging

```{opcmd} restart ripng

**Restart the RIPng routing daemon (`ripngd`).**
```

```{opcmd} show log protocol ripng

**Show the RIPng daemon log for the current boot.**
```

```{opcmd} monitor log protocol ripng

**Follow the RIPng daemon log in real time.**
```

```{opcmd} monitor protocol ripng

**Access the FRR debugging options for RIPng.**

The children of this command enable or disable individual debugging
categories. For example, `monitor protocol ripng disable all` turns all
RIPng debugging off.
```

## Known issues

- The access-list and prefix-list names used in the global
  `distribute-list access-list|prefix-list in|out` options are verified at
  commit time: the commit fails if the referenced object does not exist.
  Names used under `distribute-list interface <interface>` are not
  verified, so a typo there is accepted silently.

## Example

The following example demonstrates a basic RIPng configuration between two
routers, where the directly connected networks are redistributed into
RIPng.

**Node 1:**

```none
set interfaces ethernet eth0 address '2001:db8:1::1/64'
set interfaces loopback lo address '2001:db8:10::1/128'
set protocols ripng network 2001:db8:1::/64
set protocols ripng redistribute connected
```

**Node 2:**

```none
set interfaces ethernet eth0 address '2001:db8:1::2/64'
set interfaces loopback lo address '2001:db8:10::2/128'
set protocols ripng network 2001:db8:1::/64
set protocols ripng redistribute connected
```
