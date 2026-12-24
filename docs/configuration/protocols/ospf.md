---
myst:
  html_meta:
    description: |
      OSPF is a link-state routing protocol that directs IP traffic along the
      shortest path within an autonomous system. This page covers OSPF areas,
      costs, and LSAs, and documents the configuration and operational commands
      for both OSPFv2 (IPv4) and OSPFv3 (IPv6) in VyOS.
    keywords: ospf, ospfv2, ospfv3, lsa, cost, redistribution, virtual link
---

(routing-ospf)=

# OSPF

{abbr}`OSPF (Open Shortest Path First)` is a routing protocol that directs
traffic in an {abbr}`IP (Internet Protocol)` network along the shortest path to
its destination.

Routers that run OSPF exchange information about their interfaces: the IP
networks that the interfaces connect to and the **OSPF cost** of each interface.
The OSPF cost is a number that the router assigns to an interface. By default,
the router calculates the cost from the interface bandwidth: the higher the
bandwidth, the lower the cost, until the cost reaches 1.

A router sends information about its interfaces and their costs to other
routers in an {abbr}`LSA (Link-State Advertisement)`. Each router stores the
received LSAs in its own database.

Traffic from a router to a destination IP network can follow several **paths**.
A path is the sequence of outgoing interfaces traffic traverses until it reaches
the destination network. The router adds up the costs of the interfaces on each
path and sends traffic along the path with the lowest total. This path is the
**shortest path**. When several paths have the same lowest total, the router
uses them simultaneously.

OSPF lets administrators group routers and their interfaces into **areas** to
reduce the size of the link-state databases and the amount of OSPF traffic. A
router sends LSAs that describe its interfaces in an area only to routers in
that area. A router maintains a separate LSA database for each of its areas.

All areas connect to the **backbone area**, directly or through a **virtual
link**. A virtual link is a configured connection through another area, called a
**transit area**. Traffic between two non-backbone areas passes through the
backbone area. A router with interfaces in several areas is an
{abbr}`ABR (Area Border Router)`. ABRs summarize an area's IP networks and pass
these summaries, each with the cost to reach the network, to all other areas
through the backbone area.

OSPF is designed to run within a single {abbr}`AS (Autonomous System)`. An AS is
a group of routers under a single administration, such as a company network. An
AS that runs OSPF contains one or more areas. Routers of different ASes exchange
routes with another protocol, such as {abbr}`BGP (Border Gateway Protocol)`.
Routes that the router receives from other routing protocols, such as BGP, or
has locally, such as static or connected routes, and redistributes into OSPF are
**external routes**.

{rfc}`2328` defines {abbr}`OSPFv2 (OSPF version 2)` for
{abbr}`IPv4 (IP version 4)`. {rfc}`5340` defines {abbr}`OSPFv3 (OSPF version 3)`
for {abbr}`IPv6 (IP version 6)`.

## OSPFv2 (IPv4)

### Configuration

#### General

The router runs OSPF when the configuration contains any `set protocols ospf`
command. The commands in this section configure the general OSPF settings of the
router.

To run OSPF in a {abbr}`VRF (Virtual Routing and Forwarding)` instance, use the
same commands under `set vrf name <name> protocols ospf`.

````{cfgcmd} set protocols ospf area \<number\> network \<A.B.C.D/M\>

**Enable OSPF on the interfaces with an address inside a network prefix and
assign these interfaces to the specified area.**

The router compares the first M bits of the interface address with the same bits
of the network prefix, where M is the prefix length. The prefix length of the
interface address does not affect the match.

The area number is a decimal number from 0 to 4294967295 or a dotted decimal
number like an IPv4 address. Area 0, or 0.0.0.0, is the backbone area.

Use non-overlapping prefixes for different areas. The commit fails if you
configure the same prefix in two areas or combine this command with
{cfgcmd}`set protocols ospf interface <interface> area <x.x.x.x | x>`.
````

Example:

````none
set protocols ospf area 0 network 192.0.2.128/25
````

The example enables OSPF on an interface with the address 192.0.2.129/24 and on
an interface with the address 192.0.2.193/26.

```{cfgcmd} set protocols ospf auto-cost reference-bandwidth \<1-4294967\>

**Configure the reference bandwidth that the router uses to calculate the cost
of interfaces.**

The router divides the reference bandwidth by an interface's bandwidth and
rounds the result to the nearest integer. The cost is at least 1 and at most
65535. A loopback interface has the cost 0.

The reference bandwidth is in Mbit/s. The default is 100.

The bandwidth of an interface is the value of
{cfgcmd}`set protocols ospf interface <interface> bandwidth <number>` or, when
this is not set, the speed that the router detects for the interface. When the
router detects no speed, it uses 10000 Mbit/s. A cost set with
{cfgcmd}`set protocols ospf interface <interface> cost <number>` replaces the
calculated cost.
```

Example:

```none
set protocols ospf auto-cost reference-bandwidth 1000
```

With this value, an interface with a bandwidth of 1000 Mbit/s or more has the
cost 1, and an interface with a bandwidth of 100 Mbit/s has the cost 10.

```{cfgcmd} set protocols ospf parameters router-id \<A.B.C.D\>

**Configure the router ID that identifies the router in OSPF.**

The router ID is a 32-bit number written as an IPv4 address. The router ID does
not need to be an address of the router. Each router in the AS must use a unique
router ID. Directly connected routers with the same router ID do not exchange
routing information with each other.

When no router ID is configured, the router selects one automatically. A new
router ID takes effect immediately only when the router has no neighbor in the
Full state. Otherwise, restart OSPF with `restart ospf`.

:::{warning}
Restarting OSPF resets all OSPF neighbors of the router, including the neighbors
in VRF instances.
:::
```

Example:

```none
set protocols ospf parameters router-id 192.0.2.1
```

#### Optional

The commands in this section are optional and adjust the behavior of OSPF on the
router.

```{cfgcmd} set protocols ospf compatible rfc1583

**Enable the {rfc}`1583` rules for choosing among paths to the routers that
advertise external routes.**

By default, the router uses the {rfc}`2328` rules. These rules first select the
paths inside a non-backbone area to an advertising router, and then compare the
costs of the selected paths. When there are no such paths, the router compares
the costs of all paths. The {rfc}`1583` rules skip the selection of paths inside
a non-backbone area and can cause routing loops that the {rfc}`2328` rules
prevent.

All routers in the AS should use the same rules. Use this command only for
compatibility with routers that use the {rfc}`1583` rules.
```

Example:

```none
set protocols ospf compatible rfc1583
```

```{cfgcmd} set protocols ospf compatible rfc7474

**Accept a received OSPFv2 packet that uses cryptographic authentication only if
its sequence number is greater than the sequence number of the last packet
accepted from the same neighbor.**

When this option is not set, the router also accepts a packet whose sequence
number equals the sequence number of the last accepted packet.

The option applies to packets that use MD5 authentication. Configure the
authentication with
{cfgcmd}`set protocols ospf interface <interface> authentication md5 key-id <id> md5-key <text>`.
```

Example:

```none
set protocols ospf compatible rfc7474
```

```{cfgcmd} set protocols ospf default-information originate [always] [metric \<0-16777214\>] [metric-type \<1|2\>] [route-map \<name\>]

**Advertise a default route into OSPF.**

The router advertises the default route, `0.0.0.0/0`, to other OSPF routers as
an external route. Routers can install this route and use it for destinations
without a more specific route. Without `always`, the router advertises the
default route only when its routing table contains a default route.

- `metric <0-16777214>`: The metric of the default route. When no metric is
  configured, the metric is 10, or 1 with `always`.
- `metric-type <1|2>`: The OSPF external metric type of the default route. The
  default is 2.

  When multiple routers advertise a default route, the metric type determines
  how OSPF routers use the metric and the shortest-path cost to the advertising
  router to select the default route. Default routes with the metric of type 1
  always take precedence over default routes with the metric of type 2. Default
  routes with the metric of the same type are compared as follows:

  - `1`: Routers compare the sum of the metric and the shortest-path cost.
  - `2`: Routers compare the metric first and use the shortest-path cost only to
    select between default routes with the same metric.

- `route-map <name>`: The router advertises the default route only when the
  route map permits at least one route that the router redistributes into OSPF.
  The route map must exist. Otherwise, the commit fails.
```

Example:

```none
set protocols ospf default-information originate always
set protocols ospf default-information originate metric 100
```

```{cfgcmd} set protocols ospf distance global \<1-255\>

**Configure the administrative distance of OSPF routes.**

If the routing table contains multiple routes to the same destination, the
router uses the route with the lowest administrative distance.

By default, the distance of OSPF routes is 110.

A distance configured for a specific route type with
{cfgcmd}`set protocols ospf distance ospf <external|inter-area|intra-area> <1-255>`
takes precedence over `distance global`.
```

Example:

```none
set protocols ospf distance global 100
```

````{cfgcmd} set protocols ospf distance ospf \<external|inter-area|intra-area\> \<1-255\>

**Configure the administrative distance of the specified OSPF route type.**

If the routing table contains multiple routes to the same destination, the
router uses the route with the lowest administrative distance.

The route type is one of the following:

- `intra-area`: Routes to the destinations in an area of the router.
- `inter-area`: Routes to the destinations in other areas.
- `external`: Routes to the destinations outside OSPF, which other routers
  redistribute into OSPF.

Repeat the command to configure the distance of multiple route types.

The route types without a configured distance use the distance that
{cfgcmd}`set protocols ospf distance global <1-255>` sets or, when not set, the
default distance 110.
````

Example:

````none
set protocols ospf distance ospf external 150
````

````{cfgcmd} set protocols ospf log-adjacency-changes [detail]

**Log state changes of the router's OSPF neighbors.**

Without `detail`, the router logs a state change of a neighbor when the neighbor
reaches the Full state or returns to an earlier state.

With `detail`, the router logs all state changes of a neighbor.
````

Example:

````none
set protocols ospf log-adjacency-changes detail
````

````{cfgcmd} set protocols ospf max-metric router-lsa \<administrative|on-shutdown \<seconds\>|on-startup \<seconds\>\>

**Advertise the router as a stub router.**

A stub router advertises the maximum cost, 65535, for the interfaces through
which it connects to other routers. Other routers then prefer the paths that
do not go through this router. Networks attached to the router keep their
normal cost.

The argument selects when the router advertises itself as a stub router:

- `administrative`: The router advertises itself as a stub router for as long as
  this option is configured.

- `on-startup <5-86400>`: The router advertises itself as a stub router for the
  specified number of seconds after OSPF starts, and then advertises the normal
  costs.

- `on-shutdown <5-100>`: When OSPF shuts down, the router first advertises
  itself as a stub router and stops OSPF after the specified number of seconds.
````

Example:

````none
set protocols ospf max-metric router-lsa on-startup 300
````

```{cfgcmd} set protocols ospf parameters abr-type \<cisco|ibm|shortcut|standard\>

**Select the router's ABR model.**

The model determines when the router acts as an ABR and from which areas the
router takes the information about networks in other areas. The default is
`cisco`. {rfc}`3509` describes the `cisco` and `ibm` models.

- `cisco`: The router acts as an ABR when it has interfaces in more than one
  area and an operational interface in the backbone area. The router takes the
  information from the backbone area and from the transit areas. When the
  backbone area has no fully adjacent neighbor, the router takes the information
  from all areas.

- `ibm`: The router acts as an ABR when it has operational interfaces in more
  than one area and an interface in the backbone area. The router takes the
  information in the same way as with `cisco`.
- `standard`: The router acts as an ABR when it has operational interfaces in
  more than one area. The router takes the information from the backbone area
  and from the transit areas.
- `shortcut`: The router acts as an ABR in the same cases as with `standard`.
  The router takes the information from the backbone area when the backbone area
  has a fully adjacent neighbor, from the transit areas, and from other
  areas depending on the shortcut mode that
  {cfgcmd}`set protocols ospf area <number> shortcut <default|disable|enable>`
  sets:

  - `default`: From the specified area only if the router has no backbone area.
  - `enable`: From the specified area if the router has no backbone area, or if
    all routers in the specified area advertise shortcut capability.
  - `disable`: Never.
```

Example:

```none
set protocols ospf parameters abr-type standard
```

````{cfgcmd} set protocols ospf passive-interface default

**Configure all interfaces as passive.**

A passive interface does not send OSPF Hello packets and ignores OSPF
packets that it receives. The router forms no adjacency with other routers
through a passive interface. The router still advertises the interface's network
in OSPF.
````

Example:

````none
set protocols ospf passive-interface default
````

````{cfgcmd} set protocols ospf interface \<interface\> passive [disable]

**Configure the specified interface as passive.**

With `disable`, the interface is active even when all interfaces are configured
as passive with {cfgcmd}`set protocols ospf passive-interface default`.
````

Example:

````none
set protocols ospf interface eth1 passive
````

```{cfgcmd} set protocols ospf maximum-paths \<1-64\>

**Configure the maximum number of equal-cost paths that the router installs for
a destination.**

When several paths to a destination have the same lowest cost, the router can
install up to this number of them in the routing table and distribute traffic
among them. This is called {abbr}`ECMP (Equal-Cost Multipath)`.
```

Example:

```none
set protocols ospf maximum-paths 8
```

````{cfgcmd} set protocols ospf refresh timers \<10-1800\>

**Configure how often the router runs the LSA refresh process.**

The router refreshes each LSA it originates at intervals of at most 30 minutes.
Each run of the process refreshes only LSAs that reach 30 minutes between
the previous run and this run.

For example, with 10 seconds, the router runs the process every 10 seconds. In
each run, the process refreshes LSAs that reach 30 minutes during the
previous 10 seconds.

The value is in seconds. The specified number of seconds is rounded down to a
multiple of 10.

The default is 10 seconds.
````

Example:

```none
set protocols ospf refresh timers 30
```

````{cfgcmd} set protocols ospf timers throttle spf \<delay|initial-holdtime|max-holdtime\> \<0-600000\>

**Configure the delay and the hold times of the SPF recalculation.**

The router recalculates the shortest paths when LSAs in its
{abbr}`LSDB (Link-State Database)` change, for example, after a link goes up or
down or an interface cost changes. The delay and the hold times limit how often
the router recalculates the shortest paths. Each value is in milliseconds.
Repeat the command to configure more than one value.

- `delay`: The time between a change of the LSDB and the start of the
  recalculation. Any additional changes arriving during this time are included
  in the same recalculation. The default is 200.
- `initial-holdtime`: The minimum time between two consecutive recalculations.
  When changes keep arriving, the minimum time increases by `initial-holdtime`
  for each change, up to `max-holdtime`. After a period without changes that is
  longer than the current minimum time, the minimum time returns to
  `initial-holdtime`. The default is 1000.
- `max-holdtime`: The maximum value up to which the minimum time between two
  consecutive recalculations increases. The default is 10000.
````

Example:

````none
set protocols ospf timers throttle spf delay 100
````

```{cfgcmd} set protocols ospf ldp-sync

**Enable the synchronization between OSPF and
{abbr}`LDP (Label Distribution Protocol)` on all interfaces that run OSPF.**

OSPF may start to send traffic through an interface before LDP has learned the
labels from the neighbor on that interface. This traffic may be lost. With
synchronization, the router sets the OSPF cost of the interface to the maximum,
65535, until LDP reports that it has learned all labels from the neighbor. Then
the router restores the configured cost. Until then, the router uses the
interface only when no other path has a lower total cost.

The router does not apply the synchronization to loopback interfaces.
```

Example:

```none
set protocols ospf ldp-sync
```

````{cfgcmd} set protocols ospf ldp-sync holddown \<0-10000\>

**Configure the maximum time that the router keeps the maximum cost, 65535, of
an interface while it waits for LDP to report that it has learned all labels.**

The value is in seconds. When the specified number of seconds has passed without
this report, the router restores the configured cost of the interface. Without
this command or with the value 0, the router keeps the maximum cost of the
interface until LDP reports that it has learned all labels.

A holddown configured on an interface with
{cfgcmd}`set protocols ospf interface <interface> ldp-sync holddown <seconds>`
overrides this value for that interface.
````

Example:

```none
set protocols ospf ldp-sync holddown 60
```

````{cfgcmd} set protocols ospf capability opaque

**Enable the router to exchange opaque LSAs with its neighbors.**

An opaque LSA carries information for OSPF extensions. The router advertises its
support of opaque LSAs to its neighbors and sends opaque LSAs only to the
neighbors that advertise their support too.

Changing this setting on a running router restarts the exchange of the link
state databases with all neighbors.

The command works only in the default VRF. In another VRF, the commit fails.
````

Example:

````none
set protocols ospf capability opaque
````

````{cfgcmd} set protocols ospf mpls-te enable

**Enable the {abbr}`TE (Traffic Engineering)` extension of OSPF.**

The router advertises the TE parameters of its interfaces in opaque LSAs. It
also builds a TE database from the opaque LSAs that it receives. Other
routers and applications use this database to calculate the paths for
{abbr}`MPLS-TE (Multiprotocol Label Switching Traffic Engineering)`.

To enable the router to exchange opaque LSAs, use
{cfgcmd}`set protocols ospf capability opaque`.

The command works only in the default VRF.
````

Example:

````none
set protocols ospf mpls-te enable
````

````{cfgcmd} set protocols ospf mpls-te router-address \<A.B.C.D\>

**Configure the router's stable IP address advertised in the
{abbr}`TE (Traffic Engineering)` extension of OSPF.**

The router advertises this address in its TE opaque LSAs only when the TE
extension is enabled with {cfgcmd}`set protocols ospf mpls-te enable`. The
default is `0.0.0.0`.

When you change the address, the router originates its TE opaque LSAs again.
````

Example:

````none
set protocols ospf mpls-te router-address 192.0.2.1
````

#### Area configuration

```{cfgcmd} set protocols ospf area \<number\> area-type normal

**Configure the specified area as a normal area.**

This is the default area type, so the command does not change the router's
behavior. Other area types are `stub` and `nssa`.

Configure only one area type for an area. The commit shows a warning when you
configure more than one area type for the same area.
````

Example:

````none
set protocols ospf area 1 area-type normal
````

```{cfgcmd} set protocols ospf area \<number\> area-type stub

**Configure the specified area as a stub area.**

Routers in a stub area do not receive external routes. Instead, ABRs advertise a
default route into the area, and the routers use it to reach external
destinations. ABRs still pass the summaries of the networks of other areas into
the area.

All routers in the area must be configured as stub. A router forms no adjacency
with a router that is configured with a different area type for the same area.

Do not configure the backbone area 0 as a stub area, and configure one area type
per area. Otherwise, the commit shows a warning.
```

Example:

```none
set protocols ospf area 1 area-type stub
```

````{cfgcmd} set protocols ospf area \<number\> area-type stub no-summary

**Configure the specified area as a stub area that does not receive the
summaries of the networks of other areas.**

Routers in the area receive neither external routes nor the summaries of the
networks of other areas. Instead, ABRs advertise only a default route into the
area, and the routers use it to reach all destinations outside the area.

Configure this option on the ABRs of the area. Other routers in the area
need only `area-type stub`.
````

Example:

````none
set protocols ospf area 1 area-type stub no-summary
````

````{cfgcmd} set protocols ospf area \<number\> area-type stub default-cost \<0-16777215\>

**Configure the cost of the default route that ABRs advertise into the specified
stub area.**

The default cost is 1.
````

Example:

````none
set protocols ospf area 1 area-type stub default-cost 10
````

````{cfgcmd} set protocols ospf area \<number\> area-type nssa

**Configure the specified area as a {abbr}`NSSA (Not-So-Stubby Area)`.**

Routers in an NSSA receive external routes only from ASBRs within the same NSSA.
A translator, an ABR of the NSSA, advertises these external routes to other
areas, except stub areas and other NSSAs. By default, NSSA ABRs elect
one translator. The command
{cfgcmd}`set protocols ospf area <number> area-type nssa translate <always|candidate|never>`
changes the role of an ABR.

NSSA ABRs also advertise into the NSSA the summaries of the networks
of other areas and a default route, which the routers use to reach all other
external destinations.

All routers in the area must be configured as NSSA.

Do not configure the backbone area 0 as an NSSA, and configure one area type per
area. Otherwise, the commit shows a warning.
````

Example:

````none
set protocols ospf area 1 area-type nssa
````

````{cfgcmd} set protocols ospf area \<number\> area-type nssa no-summary

**Configure the specified area as an NSSA that does not receive the summaries of
the networks of other areas.**

Routers in the area receive external routes only from ASBRs within the area. A
translator, an ABR of the area, advertises these external routes to other
areas, except stub areas and other NSSAs. By default, the ABRs of the area elect
one translator. The command
{cfgcmd}`set protocols ospf area <number> area-type nssa translate <always|candidate|never>`
changes the role of an ABR.

The ABRs of the area advertise into it only a default route, which the routers
use to reach all destinations outside the area.

Configure this option on the ABRs of the area. Other routers in the area
need only `area-type nssa`.

All routers in the area must be configured as NSSA.

Do not configure the backbone area 0 as an NSSA, and configure one area type per
area. Otherwise, the commit shows a warning.
````

Example:

````none
set protocols ospf area 1 area-type nssa no-summary
````

````{cfgcmd} set protocols ospf area \<number\> area-type nssa default-cost \<0-16777215\>

**Configure the cost of the default route that ABRs advertise into the specified
NSSA.**

The default cost is 1.
````

Example:

````none
set protocols ospf area 1 area-type nssa default-cost 10
````

````{cfgcmd} set protocols ospf area \<number\> area-type nssa translate \<always|candidate|never\>

**Configure whether the ABR is a translator of the specified NSSA.**

A translator, an ABR of the NSSA, advertises the external routes of the NSSA to
other areas, except stub areas and other NSSAs. Configure this option on the
ABRs of the area. The default is `candidate`.

- `always`: The ABR is a translator. The ABRs configured as `candidate` do not
  become translators. When multiple ABRs are configured as `always`, all of them
  are translators.
- `candidate`: The ABR takes part in the election of the translator, and only
  the elected ABR is a translator.
- `never`: The ABR is not a translator.
````

Example:

````none
set protocols ospf area 1 area-type nssa translate always
````

````{cfgcmd} set protocols ospf area \<number\> authentication plaintext-password

**Enable plain text password authentication on the interfaces in the specified
area.**

Each interface sends its password in OSPF packets without encryption, and
accepts only OSPF packets that carry this password. Configure the password
on each interface with
{cfgcmd}`set protocols ospf interface <interface> authentication plaintext-password <text>`.
````

Example:

````none
set protocols ospf area 0 authentication plaintext-password
````

````{cfgcmd} set protocols ospf area \<number\> authentication md5

**Enable MD5 authentication on the interfaces in the specified area.**

Each interface sends a digest calculated from its key in OSPF packets
instead of the key, and accepts only OSPF packets that carry a valid digest.
Configure the key on each interface with
{cfgcmd}`set protocols ospf interface <interface> authentication md5 key-id <id> md5-key <text>`.
````

Example:

````none
set protocols ospf area 0 authentication md5
````

````{cfgcmd} set protocols ospf area \<number\> range \<A.B.C.D/M\> [cost \<0-16777215\>]

**Advertise a single summary for networks that belong to the specified area
and are within the specified prefix.**

An ABR advertises this summary to other areas instead of the summaries of
the individual networks. The ABR advertises the summary only while the area has
at least one network within the prefix.

`cost`: The cost of the summary. Without it, the cost is the highest cost of the
networks within the prefix.

Use this command on the ABRs of the area.
````

Example:

````none
set protocols ospf area 1 range 192.0.2.0/24
````

````{cfgcmd} set protocols ospf area \<number\> range \<A.B.C.D/M\> not-advertise

**Do not advertise networks that belong to the specified area and are within
the specified prefix to other areas.**

The ABR advertises neither a summary nor the individual networks.

Use this command on ABRs of the area to hide networks from other
areas.
````

Example:

````none
set protocols ospf area 1 range 192.0.2.0/24 not-advertise
````

````{cfgcmd} set protocols ospf area \<number\> export-list \<acl_number\>

**Advertise networks from the specified area into other areas only if the access
list permits them.**

The access list must exist. Otherwise, the commit fails.

Use this command on the ABRs of the area.
````

Example:

````none
set protocols ospf area 1 export-list 10
````

````{cfgcmd} set protocols ospf area \<number\> import-list \<acl_number\>

**Advertise networks from other areas into the specified area only if the access
list permits them.**

The access list must exist. Otherwise, the commit fails.

Use this command on the ABRs of the area.
````

Example:

````none
set protocols ospf area 1 import-list 10
````

````{cfgcmd} set protocols ospf area \<number\> range \<A.B.C.D/M\> substitute \<E.F.G.H/M\>

**Advertise the summary for networks that belong to the specified area and
are within the specified prefix `A.B.C.D/M` under the substitute prefix
`E.F.G.H/M`.**

The ABR advertises the summary to other areas only while the area has at
least one network within the specified prefix `A.B.C.D/M`.

Use this command on the ABRs of the area.
````

Example:

````none
set protocols ospf area 1 range 192.0.2.0/24 substitute 198.51.100.0/24
````

````{cfgcmd} set protocols ospf area \<number\> shortcut \<default|disable|enable\>

**Configure whether the router takes the information about the networks of other
areas from the specified area.**

The command has an effect only when the ABR type of the router is `shortcut`,
which you configure with
{cfgcmd}`set protocols ospf parameters abr-type shortcut`.

- `default`: The router takes the information from the specified area only if no
  backbone area is configured on the router.

- `enable`: The router takes the information from the specified area if no
  backbone area is configured on the router, or if all routers in the area
  advertise shortcut capability.

- `disable`: The router does not take the information from the specified area.

The router always takes the information from the transit areas, regardless of
this option. Without this command, the area uses the mode `default`.
````

Example:

````none
set protocols ospf area 1 shortcut enable
````

```{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\>

**Configure a virtual link through the specified area between the router and the
ABR with the router ID `A.B.C.D`.**

The specified area cannot be the backbone area, a stub area, or an NSSA.

Use this command on both ends of the virtual link, each with the router ID of
the other end.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2
````

```{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> authentication plaintext-password \<text\>

**Authenticate OSPF packets exchanged over the virtual link with a plain
text password.**

The password must be 1 to 8 characters and cannot contain spaces.

The router sends the password to the ABR with the router ID `A.B.C.D` in the
OSPF packets without encryption, and accepts only OSPF packets from the ABR
that carry this password.

Configure the same password on the ABR.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 authentication plaintext-password secret
````

```{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> authentication md5 key-id \<id\> md5-key \<text\>

**Authenticate OSPF packets exchanged over the virtual link with MD5.**

The key ID must be a number from 1 to 255, and the key must be 1 to 16
characters without spaces.

The router sends a digest calculated from the key to the ABR with the router ID
`A.B.C.D` in OSPF packets instead of the key, and accepts only OSPF
packets from the ABR that carry a valid digest.

The key takes effect only when the backbone area uses MD5 authentication
(`set protocols ospf area 0 authentication md5`).

Configure the same key ID and key on the ABR.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 authentication md5 key-id 1 md5-key secret
````

````{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> authentication null

**Disable the authentication of OSPF packets exchanged over the virtual
link.**

The router sends OSPF packets to the ABR with the router ID `A.B.C.D` without
authentication and accepts only OSPF packets from the ABR that carry no
authentication.

Configure the same on the ABR.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 authentication null
````

````{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> hello-interval \<1-65535\>

**Configure the interval in seconds between Hello packets that the router
sends to the ABR with the router ID `A.B.C.D` over the virtual link.**

The default is 10. Configure the same interval on the ABR. The router drops the
Hello packets from the ABR with a different interval.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 hello-interval 5
````

````{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> dead-interval \<1-65535\>

**Configure the interval in seconds without Hello packets after which the router
declares the ABR with the router ID `A.B.C.D` dead.**

The default is 40. Configure the same interval on the ABR. The router drops the
Hello packets from the ABR with a different interval.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 dead-interval 20
````

````{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> retransmit-interval \<1-65535\>

**Configure the interval in seconds after which the router retransmits an LSA
that the ABR with the router ID `A.B.C.D` has not acknowledged.**

The default is 5.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 retransmit-interval 10
````

````{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> retransmit-window \<20-1000\>

**Configure the time window in milliseconds for grouping unacknowledged LSAs
into a single retransmission over the virtual link.**

If the ABR with the router ID `A.B.C.D` does not acknowledge an LSA within the
retransmit interval, the router retransmits it along with any other
unacknowledged LSAs whose retransmit times fall within this window.

The default is 50.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 retransmit-window 100
````

````{cfgcmd} set protocols ospf area \<number\> virtual-link \<A.B.C.D\> transmit-delay \<1-65535\>

**Configure the number of seconds that the router adds to the age of each LSA
that it sends to the ABR with the router ID `A.B.C.D` over the virtual link.**

The default is 1.
````

Example:

````none
set protocols ospf area 1 virtual-link 192.0.2.2 transmit-delay 2
````

#### Interface configuration

````{cfgcmd} set protocols ospf interface \<interface\> area \<x.x.x.x | x\>

**Enable OSPF on the specified interface and assign the interface to the
specified area.**

The area number is a decimal number from 0 to 4294967295 or a dotted decimal
number like an IPv4 address.

Do not combine this command with
{cfgcmd}`set protocols ospf area <number> network <A.B.C.D/M>`. Otherwise, the
commit fails.
````

Example:

````none
set protocols ospf interface eth0 area 0
````

````{cfgcmd} set protocols ospf interface \<interface\> authentication plaintext-password \<text\>

**Authenticate OSPF packets exchanged over the specified interface with a
plain text password.**

The password must be 1 to 8 characters and cannot contain spaces. The interface
sends the password in OSPF packets without encryption, and accepts only the
OSPF packets that carry this password. Configure the same password on the
routers connected to the interface.
````

Example:

````none
set protocols ospf interface eth0 authentication plaintext-password secret
````

````{cfgcmd} set protocols ospf interface \<interface\> authentication md5 key-id \<id\> md5-key \<text\>

**Authenticate OSPF packets exchanged over the specified interface with
MD5.**

The key ID must be a number from 1 to 255, and the key must be 1 to 16
characters without spaces. The interface sends a digest calculated from the key
in OSPF packets instead of the key, and accepts only OSPF packets that
carry a valid digest. Configure the same key ID and key on other OSPF
routers connected to the interface.
````

Example:

````none
set protocols ospf interface eth0 authentication md5 key-id 1 md5-key secret
````

````{cfgcmd} set protocols ospf interface \<interface\> authentication null

**Disable the authentication of OSPF packets exchanged over the specified
interface.**

The interface sends OSPF packets without authentication and accepts only
OSPF packets that carry no authentication. Configure the same on other OSPF
routers connected to the interface.
````

Example:

````none
set protocols ospf interface eth0 authentication null
````

````{cfgcmd} set protocols ospf interface \<interface\> bandwidth \<1-100000\>

**Configure the bandwidth in Mbit/s of the specified interface for calculating
its OSPF cost.**

The router divides the reference bandwidth by this value. Without this command,
the router uses the speed that it detects for the interface.
````

Example:

````none
set protocols ospf interface eth0 bandwidth 1000
````

````{cfgcmd} set protocols ospf interface \<interface\> cost \<1-65535\>

**Configure the OSPF cost of the specified interface.**

The router uses this cost instead of the cost calculated from the interface
bandwidth and the reference bandwidth.
````

Example:

````none
set protocols ospf interface eth0 cost 10
````

````{cfgcmd} set protocols ospf interface \<interface\> dead-interval \<1-65535\>

**Configure the interval in seconds without Hello packets after which the router
declares a neighbor on the specified interface dead.**

The default is 40. Configure the same interval on other OSPF routers
connected to the interface. The router drops Hello packets with a different
interval.

Do not combine this command with
{cfgcmd}`set protocols ospf interface <interface> hello-multiplier <number>`.
Otherwise, the commit fails.
````

Example:

````none
set protocols ospf interface eth0 dead-interval 20
````

````{cfgcmd} set protocols ospf interface \<interface\> hello-multiplier \<1-10\>

**Configure the number of Hello packets per second that the router sends on the
specified interface, and set the dead interval to 1 second.**

The router declares a neighbor on the interface dead after 1 second without
Hello packets. Configure this command on other OSPF routers connected to the
interface. The router drops Hello packets with a different dead interval.

Do not combine this command with
{cfgcmd}`set protocols ospf interface <interface> dead-interval <number>`.
Otherwise, the commit fails.
````

Example:

````none
set protocols ospf interface eth0 hello-multiplier 4
````

````{cfgcmd} set protocols ospf interface \<interface\> hello-interval \<1-65535\>

**Configure the interval in seconds between Hello packets that the router
sends on the specified interface.**

The default is 10. Configure the same interval on other OSPF routers
connected to the interface. The router drops Hello packets with a different
interval.
````

Example:

````none
set protocols ospf interface eth0 hello-interval 5
````

````{cfgcmd} set protocols ospf interface \<interface\> bfd

**Enable {abbr}`BFD (Bidirectional Forwarding Detection)` for the neighbors on
the specified interface.**

The router declares an OSPF neighbor dead as soon as BFD reports that the
neighbor is down, without waiting for the dead interval to expire.
````

Example:

````none
set protocols ospf interface eth0 bfd
````

````{cfgcmd} set protocols ospf interface \<interface\> bfd profile \<name\>

**Use the settings of the specified
{abbr}`BFD (Bidirectional Forwarding Detection)` profile for the BFD sessions on
the specified interface.**

Without this command, the sessions use the default parameters.
````

Example:

````none
set protocols ospf interface eth0 bfd profile fast
````

````{cfgcmd} set protocols ospf interface \<interface\> mtu-ignore

**Disable the MTU mismatch detection on the specified interface.**

Without this command, the router does not synchronize its LSA database with the
LSA database of a neighbor whose MTU is larger than the interface MTU.
````

Example:

````none
set protocols ospf interface eth0 mtu-ignore
````

````{cfgcmd} set protocols ospf interface \<interface\> network \<type\>

**Configure the type of the network that the specified interface connects to.**

The type determines how the router discovers OSPF neighbors on the specified
interface and whether the router and the discovered neighbors elect a designated
router.

- `broadcast`: The router discovers neighbors by sending Hello packets to
  all OSPF routers connected via the specified interface, and the router and the
  neighbors elect a designated router.
- `non-broadcast`: The router discovers neighbors by sending Hello packets
  to the neighbors configured with
  {cfgcmd}`set protocols ospf neighbor <A.B.C.D>`, and the router and the
  neighbors elect a designated router.
- `point-to-multipoint`: The interface connects to multiple routers. The router
  discovers neighbors by sending Hello packets to all OSPF routers connected
  via the specified interface, and the router and the neighbors do not elect a
  designated router.
- `point-to-point`: The interface connects to one other router. The router
  discovers the neighbor by sending Hello packets via the specified
  interface, and the router and the neighbor do not elect a designated router.
````

Example:

````none
set protocols ospf interface eth1 network point-to-point
````

````{cfgcmd} set protocols ospf interface \<interface\> priority \<0-255\>

**Configure the priority of the router in the election of the designated router
on the specified interface.**

When the designated router is elected, the router with the highest priority
becomes the designated router. When the priorities are equal, the router with
the highest router ID becomes the designated router. An existing designated
router retains its role even if a router with a higher priority joins later.
The router with the priority 0 does not take part in the election.

The default is `1`.
````

Example:

````none
set protocols ospf interface eth1 priority 100
````

````{cfgcmd} set protocols ospf interface \<interface\> retransmit-interval \<1-65535\>

**Configure the interval in seconds after which the router retransmits an LSA
that a neighbor on the specified interface has not acknowledged.**

The default is 5.
````

Example:

````none
set protocols ospf interface eth1 retransmit-interval 10
````

````{cfgcmd} set protocols ospf interface \<interface\> retransmit-window \<20-1000\>

**Configure the time window in milliseconds for grouping unacknowledged LSAs
into a single retransmission on the specified interface.**

If a neighbor on the specified interface does not acknowledge an LSA within the
retransmit interval, the router retransmits it along with any other
unacknowledged LSAs whose retransmit times fall within this window. The default
is 50.
````

Example:

````none
set protocols ospf interface eth1 retransmit-window 100
````

````{cfgcmd} set protocols ospf interface \<interface\> transmit-delay \<1-65535\>

**Configure the number of seconds that the router adds to the age of each LSA
that it sends over the specified interface.**

The default is 1.
````

Example:

````none
set protocols ospf interface eth1 transmit-delay 2
````

````{cfgcmd} set protocols ospf interface \<interface\> ldp-sync disable

**Disable the synchronization between OSPF and
{abbr}`LDP (Label Distribution Protocol)` on the specified interface.**

OSPF may start to send traffic through an interface before LDP has learned the
labels from the neighbors on that interface. This traffic may be lost. With
synchronization, the router sets the OSPF cost of the interface to the maximum,
65535, until LDP reports that it has learned all labels from the neighbors. Then
the router restores the configured cost. Until then, the router uses the
interface only when no other path has a lower total cost. Without
synchronization, the router always uses the configured interface cost.
````

Example:

````none
set protocols ospf interface eth1 ldp-sync disable
````

````{cfgcmd} set protocols ospf interface \<interface\> ldp-sync holddown \<0-10000\>

**Configure the maximum time that the router keeps the maximum cost of the
specified interface while it waits for LDP to report that it has learned all
labels.**

The value is in seconds. When the specified number of seconds has passed
without this report, the router restores the configured cost of the
interface. Without this command, the interface uses the value configured with
{cfgcmd}`set protocols ospf ldp-sync holddown <seconds>`. With the value 0 or
when no holddown is configured, the router keeps the maximum cost of the
interface until LDP reports that it has learned all labels.
````

Example:

````none
set protocols ospf interface eth1 ldp-sync holddown 60
````

#### External route summarization

**External route summarization** replaces the individual external routes within
a prefix with a single external route for that prefix. As long as at least one
external route within the prefix exists, the router that redistributes the
external routes into OSPF advertises a single route to other routers instead of
the individual routes.

````{cfgcmd} set protocols ospf aggregation timer \<5-1800\>

**Configure the delay in seconds before the router starts advertising a single
external route for a prefix.**

The default is 5.
````

Example:

````none
set protocols ospf aggregation timer 30
````

````{cfgcmd} set protocols ospf summary-address \<A.B.C.D/M\> [tag \<1-4294967295\>]

**Advertise a single external route for the external routes within the specified
prefix.**

`tag`: The tag that the router sets in the advertised route.

Do not combine this command with
{cfgcmd}`set protocols ospf summary-address <A.B.C.D/M> no-advertise`.
Otherwise, the commit fails.
````

Example:

````none
set protocols ospf summary-address 192.0.2.0/24 tag 100
````

````{cfgcmd} set protocols ospf summary-address \<A.B.C.D/M\> no-advertise

**Do not advertise the external routes within the specified prefix.**

The router advertises neither a single external route for the prefix nor the
individual external routes within it.

Do not combine this command with
{cfgcmd}`set protocols ospf summary-address <A.B.C.D/M> tag <1-4294967295>`.
Otherwise, the commit fails.
````

Example:

````none
set protocols ospf summary-address 192.0.2.0/24 no-advertise
````

#### Graceful restart

````{cfgcmd} set protocols ospf graceful-restart [grace-period \<5-1800\>]

**Enable the graceful restart of OSPF on the router.**

Graceful OSPF restart ({rfc}`3623`) lets a router restart its OSPF control
plane, within the time specified with `grace-period`, without interrupting data
traffic forwarding or dropping neighbor adjacencies.

- `grace-period <5-1800>`: The maximum time in seconds for the graceful restart.
  The default is 120.
````

Example:

````none
set protocols ospf graceful-restart grace-period 60
````

````{cfgcmd} set protocols ospf graceful-restart helper enable [router-id A.B.C.D]

**Enable the router to keep its adjacency with a neighbor that restarts OSPF
gracefully.**

Without `router-id`, the router does this for all neighbors. With `router-id`,
the router does this only for the neighbors with the specified router IDs.
Repeat the command to specify multiple router IDs.
````

Example:

````none
set protocols ospf graceful-restart helper enable router-id 192.0.2.2
````

````{cfgcmd} set protocols ospf graceful-restart helper no-strict-lsa-checking

**Enable the router to keep its adjacencies with neighbors that restart OSPF
gracefully even when LSAs change.**

Without this command, the router keeps its adjacency with a restarting neighbor
only until a new or changed LSA that describes the topology of the network or
external routes is added to the router's database.
````

Example:

````none
set protocols ospf graceful-restart helper no-strict-lsa-checking
````

````{cfgcmd} set protocols ospf graceful-restart helper supported-grace-time \<10-1800\>

**Configure the maximum time in seconds for which the router keeps its adjacency
with a neighbor that restarts OSPF gracefully.**

When the `grace-period` of the neighbor is longer than the specified time, the
router keeps its adjacency for the specified time only.

The default is 1800.
````

Example:

````none
set protocols ospf graceful-restart helper supported-grace-time 300
````

````{cfgcmd} set protocols ospf graceful-restart helper planned-only

**Enable the router to keep its adjacencies with neighbors that restart OSPF
gracefully only when the reason for the restart is a planned restart or
OSPF software upgrade.**

A restarting neighbor states the reason for the restart in the opaque LSA.
Without this command, the router keeps its adjacencies for any reason.
````

Example:

````none
set protocols ospf graceful-restart helper planned-only
````

#### Static neighbor configuration

OSPF routers normally discover their neighbors dynamically with multicast Hello
packets. A network that does not support broadcast or multicast, such as an NBMA
network, prevents the dynamic discovery. Configure the neighbors on such a
network statically.

##### Interface configuration

To configure the interface for static neighbors, set the type of the network
that the interface connects to as `non-broadcast` using
`set protocols ospf interface <interface> network non-broadcast`.

Configure other interface options with the commands described for the
dynamic neighbor discovery.

##### Neighbor configuration

```{cfgcmd} set protocols ospf neighbor \<A.B.C.D\>

**Configure a static neighbor with the specified IP address.**

The IP address of the neighbor must be within the subnet of the IP address of
the interface configured for static neighbors. Otherwise, the router cannot
establish a neighbor relationship with the neighbor over this interface.
```

Example:

```none
set protocols ospf neighbor 192.0.2.2
```

````{cfgcmd} set protocols ospf neighbor \<A.B.C.D\> poll-interval \<1-65535\>

**Configure the interval in seconds between Hello packets that the router
sends to the specified neighbor while the neighbor is down.**

The default is 60.
````

Example:

````none
set protocols ospf neighbor 192.0.2.2 poll-interval 30
````

````{cfgcmd} set protocols ospf neighbor \<A.B.C.D\> priority \<0-255\>

**Configure the priority of the specified neighbor in the election of the
designated router.**

The default is 0.
````

Example:

````none
set protocols ospf neighbor 192.0.2.2 priority 10
````

#### Route redistribution

````{cfgcmd} set protocols ospf redistribute \<bgp|connected|isis|kernel|nhrp|rip|babel|static\>

**Redistribute routes from the specified route source into OSPF.**

The router redistributes the routes of the specified route source from the main
routing table. To redistribute the routes of another routing table, use
{cfgcmd}`set protocols ospf redistribute table <1-200>`.

The router advertises redistributed routes to other routers as external
routes.
````

Example:

````none
set protocols ospf redistribute static
````

````{cfgcmd} set protocols ospf redistribute table \<1-200\>

**Redistribute routes from the specified routing table into OSPF.**

The router redistributes the routes of the routing table with the specified
number, and advertises them to other routers as external routes.
````

Example:

````none
set protocols ospf redistribute table 100
````

````{cfgcmd} set protocols ospf default-metric \<0-16777214\>

**Configure the default metric of redistributed routes.**

The router uses this metric for redistributed routes for which no metric is
configured with
{cfgcmd}`set protocols ospf redistribute <route source> metric <number>`. The
default is 20.
````

Example:

````none
set protocols ospf default-metric 100
````

````{cfgcmd} set protocols ospf redistribute \<route source\> metric \<0-16777214\>

**Configure the metric of routes redistributed from the specified route
source.**

This metric takes precedence over the metric configured with
{cfgcmd}`set protocols ospf default-metric <0-16777214>`.
````

Example:

````none
set protocols ospf redistribute static metric 50
````

````{cfgcmd} set protocols ospf redistribute \<route source\> metric-type \<1|2\>

**Configure the OSPF external metric type for routes redistributed from the
specified route source.**

When multiple routers advertise the same external network, the metric type
determines how OSPF routers use the metric and the shortest-path cost to the
advertising router to choose the best route. Routes with the metric of type 1
always take precedence over routes with the metric of type 2. Routes with the
metric of the same type are compared as follows:

- `1`: Routers compare the sum of the metric and the shortest-path cost.
- `2`: Routers compare the metric first and use the shortest-path cost only to
  select between routes with the same metric.

The default is `2`.
````

Example:

````none
set protocols ospf redistribute static metric-type 1
````

````{cfgcmd} set protocols ospf redistribute \<route source\> route-map \<name\>

**Apply a route map to routes redistributed from the specified route
source.**

The router redistributes only routes that the route map permits. The route
map can also set the metric, the metric type, and the tag of redistributed
routes. The route map must exist. Otherwise, the commit fails.
````

Example:

````none
set protocols ospf redistribute static route-map STATIC-TO-OSPF
````

````{cfgcmd} set protocols ospf access-list \<number\> export \<bgp|connected|isis|kernel|rip|static\>

**Apply an access list to routes redistributed from the specified route
source.**

The router redistributes only routes that the access list permits. Repeat
the command to specify more than one route source.
````

Example:

````none
set protocols ospf access-list 10 export static
````

#### Segment routing (experimental)

VyOS provides experimental support for OSPF Segment Routing
({abbr}`SR (Segment Routing)`) over {abbr}`MPLS (Multiprotocol Label Switching)`
as defined in {rfc}`8665`.

For concepts and configuration commands, see {ref}`segment-routing`.

### Operation

The following commands show the router's OSPF state. To show OSPF state in a
{abbr}`VRF (Virtual Routing and Forwarding)` instance, add `vrf <name>` after
`ospf`, for example, `show ip ospf vrf <name> neighbor`.

````{opcmd} show ip ospf

**Show general OSPF process information.**

The command shows OSPF process parameters and a summary of each configured area.
````

````{opcmd} show ip ospf neighbor

**Show summary information about all OSPF neighbors of the router.**
````

````{opcmd} show ip ospf neighbor detail

**Show detailed information about all OSPF neighbors of the router.**
````

````{opcmd} show ip ospf neighbor \<A.B.C.D\>

**Show detailed information about the OSPF neighbor with the specified IP
address.**
````

````{opcmd} show ip ospf interface

**Show the OSPF state and configuration of all interfaces that run OSPF.**
````

````{opcmd} show ip ospf interface \<interface\>

**Show the OSPF state and configuration of the specified interface.**
````

````{opcmd} show ip ospf route

**Show the OSPF routing table that the router built in the most recent SPF
calculation.**

The table contains routes to networks in the OSPF domain, to ABRs and
ASBRs, and to external networks.
````

````{opcmd} show ip ospf route detail

**Show the OSPF routing table that the router built in the most recent SPF
calculation, including the advertising router for each learned route.**

The table contains routes to networks in the OSPF domain, to ABRs and
ASBRs, and to external networks.
````

````{opcmd} show ip ospf border-routers

**Show the OSPF routes to ABRs and ASBRs.**
````

````{opcmd} show ip ospf database

**Show all OSPF database entries.**
````

````{opcmd} show ip ospf database \<asbr-summary|external|network|nssa-external|opaque-area|opaque-as|opaque-link|router|summary\>

**Show OSPF database entries of the specified LSA type.**
````

````{opcmd} show ip ospf database \<asbr-summary|external|network|nssa-external|opaque-area|opaque-as|opaque-link|router|summary\> \<A.B.C.D\>

**Show OSPF database entries of the specified LSA type with the specified link
state ID.**
````

````{opcmd} show ip ospf database \<asbr-summary|external|network|nssa-external|opaque-area|opaque-as|opaque-link|router|summary\> adv-router \<A.B.C.D\>

**Show OSPF database entries of the specified LSA type advertised by the
specified router.**
````

````{opcmd} show ip ospf database \<asbr-summary|external|network|nssa-external|opaque-area|opaque-as|opaque-link|router|summary\> \<A.B.C.D\> adv-router \<A.B.C.D\>

**Show OSPF database entries of the specified LSA type with the specified link
state ID advertised by the specified router.**
````

````{opcmd} show ip ospf database \<asbr-summary|external|network|nssa-external|opaque-area|opaque-as|opaque-link|router|summary\> \<A.B.C.D\> self-originate

**Show OSPF database entries of the specified LSA type with the specified link
state ID advertised by the router itself.**
````

````{opcmd} show ip ospf database self-originate

**Show all OSPF database entries advertised by the router itself.**
````

````{opcmd} show ip ospf database max-age

**Show all OSPF database entries that reached the maximum age.**
````

````{opcmd} show ip ospf graceful-restart helper

**Show OSPF graceful restart helper settings.**
````

````{opcmd} show ip ospf mpls ldp-sync

**Show the OSPF-LDP synchronization state of the router's interfaces.**
````

````{opcmd} show ip ospf mpls ldp-sync interface \<interface\>

**Show the OSPF-LDP synchronization state for the specified interface.**
````

````{opcmd} restart ospf

**Restart OSPF on the router.**

The restart resets all the router's OSPF neighbors, including the neighbors in
VRF instances.
````

## Examples

### Example 1: Basic OSPF configuration

The following example enables OSPF on two directly connected routers. The
routers connect through the `192.168.0.0/24` network on `eth0` and belong to the
backbone area 0. Each router advertises its loopback address in OSPF and uses it
as the router ID.

Once the routers become neighbors, they learn routes to each other's loopback
addresses and can reach each other at these addresses.

Node 1:

```none
set interfaces loopback lo address 10.1.1.1/32
set interfaces ethernet eth0 address 192.168.0.1/24
set protocols ospf area 0 network 192.168.0.0/24
set protocols ospf area 0 network 10.1.1.1/32
set protocols ospf parameters router-id 10.1.1.1
```

Node 2:

```none
set interfaces loopback lo address 10.1.1.2/32
set interfaces ethernet eth0 address 192.168.0.2/24
set protocols ospf area 0 network 192.168.0.0/24
set protocols ospf area 0 network 10.1.1.2/32
set protocols ospf parameters router-id 10.1.1.2
```

To check that the routers became neighbors, use:

```none
show ip ospf neighbor
```

To show the OSPF routes in the routing table, use:

```none
show ip route ospf
```

### Example 2: Loopback address redistribution and default route advertisement

The following example redistributes the loopback address of each router into
OSPF as an external route, and Node 1 also advertises a default route to Node 2.
Each router uses a route map to limit the redistribution to the loopback
address.

Node 1:

```none
set interfaces loopback lo address 10.1.1.1/32
set interfaces ethernet eth0 address 192.168.0.1/24
set protocols ospf area 0 network 192.168.0.0/24
set protocols ospf default-information originate always
set protocols ospf default-information originate metric 10
set protocols ospf default-information originate metric-type 2
set protocols ospf log-adjacency-changes
set protocols ospf parameters router-id 10.1.1.1
set protocols ospf redistribute connected metric-type 2
set protocols ospf redistribute connected route-map CONNECT

set policy route-map CONNECT rule 10 action permit
set policy route-map CONNECT rule 10 match interface lo
```

Node 2:

```none
set interfaces loopback lo address 10.2.2.2/32
set interfaces ethernet eth0 address 192.168.0.2/24
set protocols ospf area 0 network 192.168.0.0/24
set protocols ospf log-adjacency-changes
set protocols ospf parameters router-id 10.2.2.2
set protocols ospf redistribute connected metric-type 2
set protocols ospf redistribute connected route-map CONNECT

set policy route-map CONNECT rule 10 action permit
set policy route-map CONNECT rule 10 match interface lo
```

### Example 3: OSPF and IGP-LDP synchronization

The following example enables OSPF and LDP on a router and turns on the IGP-LDP
synchronization. With the synchronization, the router sets the OSPF cost of an
interface to the maximum, 65535, until LDP has learned the labels from the
neighbor on that interface. Until then, the router uses the interface only when
no other path has a lower total cost. The router applies the synchronization to
all interfaces that run OSPF, except the loopback interface.

Node 1:

```none
set interfaces loopback lo address 10.1.1.1/32
set interfaces ethernet eth0 address 192.168.0.1/24

set protocols ospf area 0 network 192.168.0.0/24
set protocols ospf area 0 network 10.1.1.1/32
set protocols ospf parameters router-id 10.1.1.1
set protocols ospf ldp-sync

set protocols mpls interface eth0
set protocols mpls ldp discovery transport-ipv4-address 10.1.1.1
set protocols mpls ldp interface lo
set protocols mpls ldp interface eth0
set protocols mpls ldp parameters transport-prefer-ipv4
set protocols mpls ldp router-id 10.1.1.1
```

(routing-ospfv3)=

## OSPFv3 (IPv6)

OSPFv3 uses the same concepts as OSPFv2: areas, interface costs, LSAs, and the
shortest path calculation. The differences that affect the configuration are:

- OSPFv3 is enabled per interface, not by network prefix. There is no `network`
  command.
- To run OSPFv3 on an interface, assign the interface to an area. The router
  advertises the IPv6 prefixes of the interface in this area.
- OSPFv3 routers exchange IPv6 prefixes, but the router ID and the area ID
  remain 32-bit numbers written like IPv4 addresses.

(ospf-v3-configuration)=

### Configuration

(ospf-v3-general)=

#### General

The router runs OSPFv3 when the configuration contains any
`set protocols ospfv3` command. The commands in this section configure the
general OSPFv3 settings of the router.

To run OSPFv3 in a {abbr}`VRF (Virtual Routing and Forwarding)` instance, use
the same commands under `set vrf name <name> protocols ospfv3`. An interface
that you configure in a VRF instance must be a member of this VRF. Otherwise,
the commit fails.

````{cfgcmd} set protocols ospfv3 interface \<interface\> area \<x.x.x.x | x\>

**Enable OSPFv3 on the specified interface and assign the interface to the
specified area.**

The router advertises the interface's IPv6 prefixes in this area.

The area number is a decimal number from 0 to 4294967295 or a dotted decimal
number like an IPv4 address. Area 0, or 0.0.0.0, is the backbone area.

The interface must exist. Otherwise, the commit fails.
````

Example:

```none
set protocols ospfv3 interface eth0 area 0
```

````{cfgcmd} set protocols ospfv3 auto-cost reference-bandwidth \<1-4294967\>

**Configure the reference bandwidth that the router uses to calculate the cost
of interfaces.**

The router divides the reference bandwidth by an interface's bandwidth and
rounds the result to the nearest integer. The cost is at least 1. A loopback
interface has the cost 0.

The reference bandwidth is in Mbit/s. The default is 100.

The bandwidth of an interface is the speed that the router detects for the
interface. When the router detects no speed, it uses 10000 Mbit/s. A cost set
with {cfgcmd}`set protocols ospfv3 interface <interface> cost <number>`
replaces the calculated cost.
````

Example:

```none
set protocols ospfv3 auto-cost reference-bandwidth 1000
```

With this value, an interface with a bandwidth of 1000 Mbit/s or more has the
cost 1, and an interface with a bandwidth of 100 Mbit/s has the cost 10.

````{cfgcmd} set protocols ospfv3 parameters router-id \<A.B.C.D\>

**Configure the router ID that identifies the router in OSPFv3.**

The router ID is a 32-bit number written as an IPv4 address. The router ID does
not need to be an address of the router. Each router in the AS must use a unique
router ID. A router drops the OSPFv3 packets that carry its own router ID, so
directly connected routers with the same router ID do not exchange routing
information with each other.

When no router ID is configured, the router selects one automatically. A new
router ID takes effect immediately only when the router has no neighbor in the
Full state. Otherwise, restart OSPFv3 with `restart ospfv3`.

:::{warning}
Restarting OSPFv3 resets all OSPFv3 neighbors of the router, including the
neighbors in VRF instances.
:::
````

Example:

```none
set protocols ospfv3 parameters router-id 192.0.2.1
```

(ospf-v3-optional)=

#### Optional

The commands in this section are optional and adjust the behavior of OSPFv3 on
the router.

````{cfgcmd} set protocols ospfv3 default-information originate [always] [metric \<0-16777214\>] [metric-type \<1|2\>] [route-map \<name\>]

**Advertise a default route into OSPFv3.**

The router advertises the default route, `::/0`, to other OSPFv3 routers as an
external route. Routers can install this route and use it for destinations
without a more specific route. Without `always`, the router advertises the
default route only when its routing table contains a default route.

- `metric <0-16777214>`: The metric of the default route. When no metric is
  configured, the metric is 10, or 1 with `always`.
- `metric-type <1|2>`: The OSPF external metric type of the default route. The
  default is 2.

  When multiple routers advertise a default route, the metric type determines
  how OSPFv3 routers use the metric and the shortest-path cost to the
  advertising router to select the default route. Default routes with the
  metric of type 1 always take precedence over default routes with the metric of
  type 2. Default routes with the metric of the same type are compared as
  follows:

  - `1`: Routers compare the sum of the metric and the shortest-path cost.
  - `2`: Routers compare the metric first and use the shortest-path cost only to
    select between default routes with the same metric.

- `route-map <name>`: The router applies the route map to the default route and
  advertises the default route only when the route map permits it. The route
  map can also set the metric and the metric type. The route map must exist.
  Otherwise, the commit fails.
````

Example:

```none
set protocols ospfv3 default-information originate always
set protocols ospfv3 default-information originate metric 100
```

````{cfgcmd} set protocols ospfv3 distance global \<1-255\>

**Configure the administrative distance of OSPFv3 routes.**

If the routing table contains multiple routes to the same destination, the
router uses the route with the lowest administrative distance.

By default, the distance of OSPFv3 routes is 110.

A distance configured for a specific route type with
`set protocols ospfv3 distance ospfv3 <external|inter-area|intra-area> <1-255>`
takes precedence over `distance global`.
````

Example:

```none
set protocols ospfv3 distance global 100
```

````{cfgcmd} set protocols ospfv3 distance ospfv3 \<external|inter-area|intra-area\> \<1-255\>

**Configure the administrative distance of the specified OSPFv3 route type.**

If the routing table contains multiple routes to the same destination, the
router uses the route with the lowest administrative distance.

The route type is one of the following:

- `intra-area`: Routes to the destinations in an area of the router.
- `inter-area`: Routes to the destinations in other areas.
- `external`: Routes to the destinations outside OSPFv3, which other routers
  redistribute into OSPFv3.

Repeat the command to configure the distance of multiple route types.

The route types without a configured distance use the distance that
{cfgcmd}`set protocols ospfv3 distance global <1-255>` sets or, when not set,
the default distance 110.
````

Example:

```none
set protocols ospfv3 distance ospfv3 external 150
```

````{cfgcmd} set protocols ospfv3 log-adjacency-changes [detail]

**Log state changes of the router's OSPFv3 neighbors.**

Without `detail`, the router logs a state change of a neighbor when the neighbor
reaches the Full state or returns to an earlier state.

With `detail`, the router logs all state changes of a neighbor.
````

Example:

```none
set protocols ospfv3 log-adjacency-changes detail
```

(ospf-v3-area-configuration)=

#### Area configuration

The commands in this section configure the options of an area. An area without
a configured area type is a normal area.

````{cfgcmd} set protocols ospfv3 area \<number\> area-type stub

**Configure the specified area as a stub area.**

Routers in a stub area do not receive external routes. Instead, ABRs advertise a
default route into the area, and the routers use it to reach external
destinations. ABRs still pass the summaries of the networks of other areas into
the area.

All routers in the area must be configured as stub. A router forms no adjacency
with a router configured with a different area type for the same area.

Configure only one area type for an area. Otherwise, the commit fails. Do not
configure the backbone area 0 as a stub area.
````

Example:

```none
set protocols ospfv3 area 1 area-type stub
```

````{cfgcmd} set protocols ospfv3 area \<number\> area-type stub no-summary

**Configure the specified area as a stub area that does not receive the
summaries of the networks of other areas.**

Routers in the area receive neither external routes nor the summaries of the
networks of other areas. Instead, ABRs advertise only a default route into the
area, and the routers use it to reach all destinations outside the area.

Configure this option on the area's ABRs. Other routers in the area
need only `area-type stub`.
````

Example:

```none
set protocols ospfv3 area 1 area-type stub no-summary
```

````{cfgcmd} set protocols ospfv3 area \<number\> area-type nssa

**Configure the specified area as a {abbr}`NSSA (Not-So-Stubby Area)`.**

Routers in an NSSA do not receive external routes from other areas. ASBRs
within the NSSA can still advertise external routes into it. An ABR of the NSSA
that is elected as the translator advertises these external routes to other
areas.

The ABRs of the NSSA advertise into the NSSA the summaries of the networks of
other areas. They advertise no default route into the NSSA, unless you configure
`no-summary` or `default-information-originate` for the area.

All routers in the area must be configured as NSSA. A router forms no adjacency
with a router configured with a different area type for the same area.

Configure only one area type for an area. Otherwise, the commit fails. Do not
configure the backbone area 0 as an NSSA.
````

Example:

```none
set protocols ospfv3 area 1 area-type nssa
```

````{cfgcmd} set protocols ospfv3 area \<number\> area-type nssa no-summary

**Configure the specified area as an NSSA that does not receive the summaries of
the networks of other areas.**

Routers in the area do not receive the summaries of the networks of other
areas. Instead, ABRs advertise only a default route into the area, and the
routers use it to reach all destinations outside the area.

Configure this option on the area's ABRs. Other routers in the area
need only `area-type nssa`.
````

Example:

```none
set protocols ospfv3 area 1 area-type nssa no-summary
```

````{cfgcmd} set protocols ospfv3 area \<number\> area-type nssa default-information-originate

**Originate a default route as a Type-7 LSA into the specified NSSA.**

Routers in the NSSA use the default route to reach destinations outside the
area.

Configure this option on an NSSA ABR or ASBR:

- NSSA ABR: Originates the default route regardless of whether the routing
  table contains a default route.
- NSSA ASBR: Originates the default route only if the routing table contains a
  default route that OSPFv3 did not learn.
````

Example:

```none
set protocols ospfv3 area 1 area-type nssa default-information-originate
```

````{cfgcmd} set protocols ospfv3 area \<number\> range \<prefix\> [advertise]

**Advertise a single summary for networks that belong to the specified area
and are within the specified IPv6 prefix.**

An ABR advertises this summary to other areas as an Inter-Area-Prefix LSA
instead of the summaries of the individual networks.

The `advertise` keyword is optional. The ABR advertises the summary with or
without it.

Use this command on the area's ABRs.
````

Example:

```none
set protocols ospfv3 area 1 range 2001:db8:1::/48
```

````{cfgcmd} set protocols ospfv3 area \<number\> range \<prefix\> not-advertise

**Do not advertise networks that belong to the specified area and are within
the specified IPv6 prefix to other areas.**

The ABR advertises neither a summary nor the individual networks.

Use this command on the ABRs of the area to hide networks from other
areas. Do not combine this command with
{cfgcmd}`set protocols ospfv3 area <number> range <prefix> advertise`.
Otherwise, the commit fails.
````

Example:

```none
set protocols ospfv3 area 1 range 2001:db8:1::/48 not-advertise
```

````{cfgcmd} set protocols ospfv3 area \<number\> export-list \<name\>

**Advertise networks from the specified area into other areas only if the IPv6
access list permits them.**

The name is the name of an IPv6 access list configured with
`set policy access-list6 <name>`.

Use this command on the area's ABRs.
````

Example:

```none
set protocols ospfv3 area 1 export-list ACL-OUT
```

````{cfgcmd} set protocols ospfv3 area \<number\> import-list \<name\>

**Advertise networks from other areas into the specified area only if the IPv6
access list permits them.**

The name is the name of an IPv6 access list configured with
`set policy access-list6 <name>`.

Use this command on the area's ABRs.
````

Example:

```none
set protocols ospfv3 area 1 import-list ACL-IN
```

(ospf-v3-interface-config)=

#### Interface configuration

The commands in this section configure the OSPFv3 parameters of an interface.
They take effect when OSPFv3 runs on the interface, which you enable with
{cfgcmd}`set protocols ospfv3 interface <interface> area <x.x.x.x | x>`.

````{cfgcmd} set protocols ospfv3 interface \<interface\> bfd

**Enable {abbr}`BFD (Bidirectional Forwarding Detection)` for the neighbors on
the specified interface.**

The router declares an OSPFv3 neighbor dead as soon as BFD reports that the
neighbor is down, without waiting for the dead interval to expire.
````

Example:

```none
set protocols ospfv3 interface eth0 bfd
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> bfd profile \<name\>

**Use the settings of the specified
{abbr}`BFD (Bidirectional Forwarding Detection)` profile for the BFD sessions on
the specified interface.**

Without this command, the sessions use the default parameters.
````

Example:

```none
set protocols ospfv3 interface eth0 bfd profile fast
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> cost \<1-65535\>

**Configure the OSPFv3 cost of the specified interface.**

The router uses this cost instead of the cost calculated from the interface
bandwidth and the reference bandwidth.
````

Example:

```none
set protocols ospfv3 interface eth0 cost 10
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> dead-interval \<1-65535\>

**Configure the interval in seconds without Hello packets after which the router
declares a neighbor on the specified interface dead.**

The default is 40. Configure the same interval on other OSPFv3 routers
connected to the interface. The router drops Hello packets with a different
interval.
````

Example:

```none
set protocols ospfv3 interface eth0 dead-interval 20
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> hello-interval \<1-65535\>

**Configure the interval in seconds between Hello packets that the router
sends on the specified interface.**

The default is 10. Configure the same interval on other OSPFv3 routers
connected to the interface. The router drops Hello packets with a different
interval.
````

Example:

```none
set protocols ospfv3 interface eth0 hello-interval 5
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> ifmtu \<1-65535\>

**Configure the MTU that OSPFv3 uses on the specified interface.**

Without this command, OSPFv3 uses the interface MTU. The value cannot
exceed the MTU of the interface. Otherwise, the commit fails.

The router sends its OSPFv3 MTU in Database Description packets. Unless
{cfgcmd}`set protocols ospfv3 interface <interface> mtu-ignore` is set, the
router ignores a Database Description packet from a neighbor with a different
MTU and forms no adjacency with this neighbor.

Changing this value resets the adjacencies on the interface.
````

Example:

```none
set protocols ospfv3 interface eth0 ifmtu 1400
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> mtu-ignore

**Disable the MTU mismatch detection on the specified interface.**

Without this command, the router ignores a Database Description packet from a
neighbor whose OSPFv3 MTU differs from the OSPFv3 MTU of the interface, and
forms no adjacency with this neighbor.
````

Example:

```none
set protocols ospfv3 interface eth0 mtu-ignore
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> instance-id \<0-255\>

**Configure the OSPFv3 instance ID of the specified interface.**

The router sends the instance ID in the OSPFv3 packets of the interface and
drops the received packets with a different instance ID. Configure the same
instance ID on other OSPFv3 routers connected to the interface.

The default is 0.
````

Example:

```none
set protocols ospfv3 interface eth0 instance-id 1
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> network \<broadcast|point-to-point\>

**Configure the type of the network that the specified interface connects to.**

The type determines whether the router and the neighbors on the specified
interface elect a designated router.

- `broadcast`: The interface connects to multiple routers. The router and the
  neighbors elect a designated router.
- `point-to-point`: The interface connects to one other router. The router and
  the neighbor do not elect a designated router.

Without this command, the type is `point-to-point` for a point-to-point
interface and `broadcast` for other interfaces, except loopback interfaces.
````

Example:

```none
set protocols ospfv3 interface eth1 network point-to-point
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> passive

**Configure the specified interface as passive.**

A passive interface does not send OSPFv3 Hello packets and ignores OSPFv3
packets that it receives. The router forms no adjacency with other routers
through a passive interface. The router still advertises the IPv6 prefixes of
the interface.
````

Example:

```none
set protocols ospfv3 interface eth1 passive
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> priority \<0-255\>

**Configure the priority for designated router and backup designated router
election on the specified interface.**

During an initial election, the eligible router with the highest priority
becomes the designated router, and the next highest becomes the backup
designated router. When priorities are equal, the router with the highest router
ID is selected. The router with the priority 0 is not eligible.

If the designated router fails, the existing backup designated router becomes
the designated router even if another eligible router has a higher priority, and
a new backup designated router is elected from the remaining eligible routers.
An existing designated router retains its role even if a router with a higher
priority joins later.

The default is `1`.
````

Example:

```none
set protocols ospfv3 interface eth1 priority 100
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> retransmit-interval \<1-65535\>

**Configure the interval in seconds after which the router retransmits an LSA
that a neighbor on the specified interface has not acknowledged.**

The default is 5.
````

Example:

```none
set protocols ospfv3 interface eth1 retransmit-interval 10
```

````{cfgcmd} set protocols ospfv3 interface \<interface\> transmit-delay \<1-65535\>

**Configure the number of seconds that the router adds to the age of each LSA
that it sends over the specified interface.**

The default is 1.
````

Example:

```none
set protocols ospfv3 interface eth1 transmit-delay 2
```

(ospf-v3-graceful-restart)=

#### Graceful restart

````{cfgcmd} set protocols ospfv3 graceful-restart [grace-period \<5-1800\>]

**Enable the graceful restart of OSPFv3 on the router.**

Graceful OSPFv3 restart ({rfc}`5187`) lets a router restart its OSPFv3 control
plane, within the time specified with `grace-period`, without interrupting data
traffic forwarding. A neighbor maintains its adjacency with the restarting
router only if it acts as a helper (the helper role is disabled by default),
accepts the restart, and meets its helper conditions throughout the restart.

- `grace-period <5-1800>`: The maximum time in seconds for the graceful restart.
  The default is 120.
````

Example:

```none
set protocols ospfv3 graceful-restart grace-period 60
```

````{cfgcmd} set protocols ospfv3 graceful-restart helper enable [router-id \<A.B.C.D\>]

**Enable the router to keep its adjacency with a neighbor that restarts OSPFv3
gracefully.**

By default, the router does not keep its adjacencies with neighbors that restart
gracefully. Without `router-id`, the router does this for all neighbors. With
`router-id`, the router does this only for the neighbors with the specified
router IDs.

Repeat the command to specify multiple router IDs.
````

Example:

```none
set protocols ospfv3 graceful-restart helper enable router-id 192.0.2.2
```

````{cfgcmd} set protocols ospfv3 graceful-restart helper lsa-check-disable

**Enable the router to keep its adjacencies with neighbors that restart OSPFv3
gracefully even when LSAs change.**

Without this command, the router keeps its adjacency with a restarting neighbor
only until a new or changed LSA that describes the topology of the network or
external routes is added to the router's database.
````

Example:

```none
set protocols ospfv3 graceful-restart helper lsa-check-disable
```

````{cfgcmd} set protocols ospfv3 graceful-restart helper supported-grace-time \<10-1800\>

**Configure the maximum time in seconds for which the router keeps its adjacency
with a neighbor that restarts OSPFv3 gracefully.**

When the `grace-period` of the neighbor is longer than the specified time, the
router keeps its adjacency for the specified time only.

The default is 1800.
````

Example:

```none
set protocols ospfv3 graceful-restart helper supported-grace-time 300
```

````{cfgcmd} set protocols ospfv3 graceful-restart helper planned-only

**Enable the router to keep its adjacencies with neighbors that restart OSPFv3
gracefully only when the reason for the restart is a planned restart or
OSPFv3 software upgrade.**

A restarting neighbor states the reason for the restart in the Grace-LSA.
Without this command, the router keeps its adjacencies for any reason.
````

Example:

```none
set protocols ospfv3 graceful-restart helper planned-only
```

(ospf-v3-redistribution-config)=

#### Route redistribution

````{cfgcmd} set protocols ospfv3 redistribute \<babel|bgp|connected|isis|kernel|ripng|static\>

**Redistribute routes from the specified route source into OSPFv3.**

The router advertises redistributed routes to other routers as external
routes. Without a metric, the router uses the metric 20.
````

Example:

```none
set protocols ospfv3 redistribute static
```

````{cfgcmd} set protocols ospfv3 redistribute \<route source\> metric \<0-16777214\>

**Configure the metric of routes redistributed from the specified route
source.**

The default is 20.
````

Example:

```none
set protocols ospfv3 redistribute static metric 50
```

````{cfgcmd} set protocols ospfv3 redistribute \<route source\> metric-type \<1|2\>

**Configure the OSPF external metric type for routes redistributed from the
specified route source.**

When multiple routers advertise the same external prefix, the metric type
determines how OSPFv3 routers use the metric and the shortest-path cost to the
advertising router to choose the best route. Routes with the metric of type 1
always take precedence over routes with the metric of type 2. Routes with the
metric of the same type are compared as follows:

- `1`: Routers compare the sum of the metric and the shortest-path cost.
- `2`: Routers compare the metric first and use the shortest-path cost only to
  select between routes with the same metric.

The default is `2`.
````

Example:

```none
set protocols ospfv3 redistribute static metric-type 1
```

````{cfgcmd} set protocols ospfv3 redistribute \<route source\> route-map \<name\>

**Apply a route map to routes redistributed from the specified route
source.**

The router redistributes only routes that the route map permits. The route
map can also set the metric, the metric type, and the tag of redistributed
routes. The route map must exist. Otherwise, the commit fails.
````

Example:

```none
set protocols ospfv3 redistribute static route-map STATIC-TO-OSPFV3
```

(ospf-v3-op-cmd)=

### Operation

The following commands show the router's OSPFv3 state.

To show OSPFv3 state in a {abbr}`VRF (Virtual Routing and Forwarding)`
instance, add `vrf <name>` after `ospfv3`, for example,
`show ipv6 ospfv3 vrf <name> neighbor`.

For installed routes, use `show ipv6 route vrf <name> ospfv3`.

The `graceful-restart helper` and `database as-external any` commands don't
support `vrf <name>`.

```{opcmd} show ipv6 ospfv3

**Show general OSPFv3 process information.**
```

```{opcmd} show ipv6 ospfv3 vrfs

**Show VRF instances that run OSPFv3.**
```

```{opcmd} show ipv6 ospfv3 neighbor

**Show summary information about all OSPFv3 neighbors of the router.**
```

```{opcmd} show ipv6 ospfv3 neighbor detail

**Show detailed information about all OSPFv3 neighbors of the router.**
```

```{opcmd} show ipv6 ospfv3 neighbor drchoice

**Show the designated router and the backup designated router selected by
OSPFv3 neighbors.**
```

```{opcmd} show ipv6 ospfv3 interface

**Show the OSPFv3 state and configuration of all interfaces that run OSPFv3.**
```

```{opcmd} show ipv6 ospfv3 interface \<interface\>

**Show the OSPFv3 state and configuration of the specified interface.**
```

```{opcmd} show ipv6 ospfv3 interface prefix

**Show IPv6 prefixes that the router advertises on OSPFv3-enabled
interfaces.**
```

```{opcmd} show ipv6 ospfv3 interface \<interface\> prefix

**Show IPv6 prefixes that the router advertises on the specified
interface.**
```

```{opcmd} show ipv6 ospfv3 interface prefix detail

**Show IPv6 prefixes that the router advertises on OSPFv3-enabled interfaces and
the details of each prefix.**
```

```{opcmd} show ipv6 ospfv3 interface \<interface\> prefix detail

**Show IPv6 prefixes that the router advertises on the specified interface and
the details of each prefix.**
```

```{opcmd} show ipv6 ospfv3 interface [\<interface\>] prefix \<prefix\> [match|detail]

**Show the specified IPv6 prefix the router advertises on OSPFv3-enabled
interfaces.**

Use the optional arguments to control the output:

- `<interface>`: Limit the output to the specified interface.
- `match`: Include more specific prefixes covered by the specified prefix.
- `detail`: Doesn't change the output.
```

```{opcmd} show ipv6 ospfv3 route

**Show the OSPFv3 routing table that the router built in the most recent SPF
calculation.**
```

```{opcmd} show ipv6 ospfv3 route detail

**Show the OSPFv3 routing table that the router built in the most recent SPF
calculation, including detailed information about each route.**
```

```{opcmd} show ipv6 ospfv3 route \<intra-area|inter-area|external-1|external-2\> [detail]

**Show the OSPFv3 routes of the specified route type.**

With `detail`, the command shows detailed information about each route, such as
the advertising router ID, the area ID, and the metric.
```

```{opcmd} show ipv6 ospfv3 route summary

**Show the total number of OSPFv3 routes and the number of routes of each
type.**
```

```{opcmd} show ipv6 ospfv3 route \<prefix\>

**Show OSPFv3 routes to the specified IPv6 prefix.**

The output contains detailed information about each route.
```

```{opcmd} show ipv6 ospfv3 route \<prefix\> match [detail]

**Show OSPFv3 routes to destinations within the specified IPv6 prefix.**

The output includes routes to the specified prefix and to all more
specific prefixes.

Use the optional `detail` argument to show detailed information about each
route.
```

```{opcmd} show ipv6 route ospfv3

**Show OSPFv3 routes installed in the router's IPv6 routing table.**
```

```{opcmd} show ipv6 ospfv3 border-routers

**Show OSPFv3 routes to ABRs and ASBRs.**
```

```{opcmd} show ipv6 ospfv3 border-routers detail

**Show OSPFv3 routes to ABRs and ASBRs, including detailed information about
each route.**
```

```{opcmd} show ipv6 ospfv3 border-routers \<A.B.C.D\>

**Show OSPFv3 routes to the ABR or ASBR with the specified router ID.**
```

```{opcmd} show ipv6 ospfv3 linkstate detail

**Show OSPFv3 routes to routers and networks in each area.**

The output contains detailed information about each route.
```

```{opcmd} show ipv6 ospfv3 linkstate router \<A.B.C.D\>

**Show OSPFv3 routes to the router with the specified router ID in each area.**

The output contains detailed information about each route.
```

```{opcmd} show ipv6 ospfv3 linkstate network \<A.B.C.D\> \<A.B.C.D\>

**Show OSPFv3 routes to the network advertised by the specified router with the
specified link state ID.**

The first argument is the router ID of the advertising router, and the second
argument is the link state ID with which the router advertises the network.

The output lists routes in each area and contains detailed information
about each route.
```

```{opcmd} show ipv6 ospfv3 area

**Show routers and networks in all OSPFv3 areas that can be reached from the
router.**
```

```{opcmd} show ipv6 ospfv3 area \<A.B.C.D\>

**Show routers and networks in the specified OSPFv3 area that can be reached
from the router.**
```

```{opcmd} show ipv6 ospfv3 area \<A.B.C.D\> router \<A.B.C.D\>

**Show routers and networks in the specified OSPFv3 area that can be reached
from the router with the specified router ID.**
```

```{opcmd} show ipv6 ospfv3 database

**Show all OSPFv3 database entries.**
```

```{opcmd} show ipv6 ospfv3 database self-originated

**Show OSPFv3 database entries advertised by the router itself.**
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\>

**Show OSPFv3 database entries of the specified LSA type.**
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> self-originated

**Show OSPFv3 database entries of the specified LSA type advertised by the
router itself.**
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> self-originated \<detail|dump|internal\>

**Show OSPFv3 database entries of the specified LSA type advertised by the
router itself in the specified output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> \<detail|dump|internal\>

**Show OSPFv3 database entries of the specified LSA type in the specified
output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> linkstate-id \<A.B.C.D\> \<detail|dump|internal\>

**Show OSPFv3 database entries of the specified LSA type with the specified link
state ID in the specified output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database \<group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> \<A.B.C.D\>

**Show OSPFv3 database entries of the specified LSA type with the specified link
state ID.**
```

```{opcmd} show ipv6 ospfv3 database \<group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> \<A.B.C.D\> \<detail|dump|internal\>

**Show OSPFv3 database entries of the specified LSA type with the specified link
state ID in the specified output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> adv-router \<A.B.C.D\> \<detail|dump|internal\>

**Show OSPFv3 database entries of the specified LSA type advertised by the
router with the specified router ID in the specified output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> adv-router \<A.B.C.D\> linkstate-id \<A.B.C.D\> \<dump|internal\>

**Show OSPFv3 database entries of the specified LSA type with the specified
link state ID, advertised by the router with the specified router ID, in the
specified output format.**

The output format can be one of the following:

- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database adv-router \<A.B.C.D\> linkstate-id \<A.B.C.D\> \<detail|dump|internal\>

**Show OSPFv3 database entries of any LSA type with the specified link state ID,
advertised by the router with the specified router ID, in the specified output
format.**

The first argument is the router ID of the advertising router, and the second
argument is the link state ID.

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> \<A.B.C.D\> self-originated

**Show detailed OSPFv3 database entries of the specified LSA type with the
specified link state ID, advertised by the router itself.**
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> \<A.B.C.D\> self-originated \<detail|dump|internal\>

**Show OSPFv3 database entries of the specified LSA type with the specified link
state ID, advertised by the router itself, in the specified output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database as-external \<A.B.C.D\> \<A.B.C.D\>

**Show OSPFv3 AS-external database entries with the specified link state ID,
advertised by the router with the specified router ID.**

The first argument is the link state ID, and the second argument is the router
ID of the advertising router.
```

```{opcmd} show ipv6 ospfv3 database as-external \<A.B.C.D\> \<A.B.C.D\> \<dump|internal\>

**Show OSPFv3 AS-external database entries with the specified link state ID,
advertised by the router with the specified router ID, in the specified output
format.**

The first argument is the link state ID, and the second argument is the router
ID of the advertising router.
```

```{opcmd} show ipv6 ospfv3 database as-external any \<A.B.C.D\>

**Show OSPFv3 AS-external database entries advertised by the router with the
specified router ID.**
```

```{opcmd} show ipv6 ospfv3 redistribute

**Show external routes that the router redistributes into OSPFv3.**
```

```{opcmd} show ipv6 ospfv3 graceful-restart helper

**Show the OSPFv3 graceful restart helper configuration and status.**
```

```{opcmd} restart ospfv3

**Restart OSPFv3 on the router.**

The restart resets all the router's OSPFv3 neighbors, including the neighbors in
VRF instances.
```

```{opcmd} show ipv6 ospfv3 database \<detail|dump|internal\>

**Show all OSPFv3 database entries in the specified output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database self-originated \<detail|dump|internal\>

**Show OSPFv3 database entries advertised by the router itself in the specified
output format.**

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

```{opcmd} show ipv6 ospfv3 database linkstate-id \<A.B.C.D\> \<detail|dump|internal\>

**Show OSPFv3 database entries of any LSA type with the specified link state ID
in the specified output format.**

With `vrf <name>`, the command ignores the specified link state ID and output
format, and shows summary information about entries with link state ID
`0.0.0.0`.

The output format can be one of the following:

- `detail`: Shows detailed information about each entry.
- `dump`: Shows each entry as raw data in hexadecimal format.
- `internal`: Shows internal information about each entry, such as flags, lock
  count, and retransmission count.
```

<!--
Intentionally not documented: these commands are defined in the XML but fail
on a live system.

```{opcmd} show ipv6 ospfv3 database any \<A.B.C.D\> \<A.B.C.D\> [\<detail|dump|internal\>]
```

```{opcmd} show ipv6 ospfv3 database as-external any \<A.B.C.D\> \<detail|dump|internal\>
```

```{opcmd} show ipv6 ospfv3 database as-external \<A.B.C.D\> \<detail|dump|internal\>
```

```{opcmd} show ipv6 ospfv3 database as-external \<A.B.C.D\> \<A.B.C.D\> detail
```

```{opcmd} show ipv6 ospfv3 database \<as-external|group-membership|inter-prefix|inter-router|intra-prefix|link|network|router|type-7\> adv-router \<A.B.C.D\> linkstate-id \<A.B.C.D\> detail
```

```{opcmd} show ipv6 ospfv3 route \<prefix\> longer
```

```{opcmd} show ipv6 ospfv3 vrf \<name\> graceful-restart helper
```
-->


(ospf-v3-config-example)=

### Examples

#### Example 1: OSPFv3 with connected route redistribution

The following example configures OSPFv3 between two routers connected via
`eth1`. The `eth1` interface of each router belongs to the backbone area
`0.0.0.0`. Each router redistributes directly connected IPv6 prefixes (such as
the subnet on `eth2`) into OSPFv3 as AS-external routes.

Node 1:

```none
set interfaces ethernet eth2 address 2001:db8:1::1/64
set protocols ospfv3 interface eth1 area 0.0.0.0
set protocols ospfv3 parameters router-id 192.0.2.1
set protocols ospfv3 redistribute connected
```

Node 2:

```none
set interfaces ethernet eth2 address 2001:db8:2::1/64
set protocols ospfv3 interface eth1 area 0.0.0.0
set protocols ospfv3 parameters router-id 192.0.2.2
set protocols ospfv3 redistribute connected
```

To verify redistributed AS-external LSAs in the OSPFv3 database, use:

```none
show ipv6 ospfv3 database as-external
```

To verify learned OSPFv3 routes on either router, use:

```none
show ipv6 ospfv3 route
```

#### Example 2: OSPFv3 over WireGuard

The following example configures OSPFv3 between two routers over a WireGuard
tunnel. The `allowed-ips ::/0` setting permits all IPv6 traffic over the
tunnel, including OSPFv3 packets.

By default, OSPFv3 calculates interface cost based on interface speed. Because
WireGuard interfaces do not report a speed, OSPFv3 assumes an interface
bandwidth of 10000 Mbit/s. The example sets a fixed cost to keep the metric
predictable and independent of this assumed bandwidth.

Node 1:

```none
set interfaces wireguard wg01 private-key '<node1-private-key>'
set interfaces wireguard wg01 peer ospf02 allowed-ips ::/0
set interfaces wireguard wg01 peer ospf02 address 10.1.1.101
set interfaces wireguard wg01 peer ospf02 port 12345
set interfaces wireguard wg01 peer ospf02 public-key ie3...=
set interfaces wireguard wg01 port 12345
set protocols ospfv3 parameters router-id 192.0.2.1
set protocols ospfv3 interface wg01 area 0.0.0.0
set protocols ospfv3 interface wg01 cost 10
set protocols ospfv3 interface lo area 0.0.0.0
```

Node 2:

```none
set interfaces wireguard wg01 private-key '<node2-private-key>'
set interfaces wireguard wg01 peer ospf01 allowed-ips ::/0
set interfaces wireguard wg01 peer ospf01 address 10.1.1.100
set interfaces wireguard wg01 peer ospf01 port 12345
set interfaces wireguard wg01 peer ospf01 public-key NHI...=
set interfaces wireguard wg01 port 12345
set protocols ospfv3 parameters router-id 192.0.2.2
set protocols ospfv3 interface wg01 area 0.0.0.0
set protocols ospfv3 interface wg01 cost 10
set protocols ospfv3 interface lo area 0.0.0.0
```

To check that the routers became neighbors, use:

```none
show ipv6 ospfv3 neighbor
```
