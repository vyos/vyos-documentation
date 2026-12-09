---
lastproofread: '2026-12-09'
---

(firewall-zone)=

# Zone-Based Firewall

## Overview

:::{note}
All VyOS versions built after 2023-10-22 (VyOS 1.4 and 1.5) support
this feature.
:::

This section provides information on firewall configuration for the
zone-based firewall. This section covers the following configuration
commands:

```{cfgcmd} set firewall zone ...
```

To learn about the general traffic flow in VyOS firewalls,
see {doc}`Firewall </configuration/firewall/index>`.

```none
- set firewall
    * zone
         - custom_zone_name
            + default-action
            + default-firewall
            + default-log
            + description
            + from
            + intra-zone-filtering
            + local-zone
            + member
```

In zone-based policy, you assign interfaces (or VRFs) to zones and apply
inspection policy to traffic moving between zones. A zone is a group of
interfaces that have similar functions or features. It establishes the
security borders of a network: the system subjects traffic to policy
restrictions as it crosses from one zone to another.

Key Points:
- A zone must be configured before you assign an interface to it, and you
  can assign an interface (or VRF) to only a single zone.
- Traffic between interfaces in the same zone is allowed by default. You can
  change this with `intra-zone-filtering`.
- Traffic between zones is filtered by the rule-sets applied to each
  source-destination zone pair. Traffic that does not match any applied
  rule-set is handled by the destination zone's `default-action`.
- Traffic that enters a zone from an interface that is not a member of any
  zone is handled by the destination zone's `default-firewall`, if one is
  configured. Otherwise, it is handled by the destination zone's
  `default-action` (drop by default).
- Policies are unidirectional. You must define two separate rule-sets to
  control traffic between a pair of zones: one for each direction.

:::{note}
In {vytask}`T2199` the syntax of the zone configuration was changed.
The zone configuration moved from ``zone-policy zone <name>`` to
``firewall zone <name>``.
:::

## Configuration

As an alternative to applying policy to an interface directly, you can
create a zone-based firewall to simplify configuration when multiple
interfaces belong to the same security zone. Instead of applying rule-sets
to interfaces, you apply them to source-destination zone pairs.

You can find a basic introduction to zone-based firewalls in the
[VyOS Knowledge Base](https://support.vyos.io/en/kb/articles/a-primer-to-zone-based-firewall),
and an example at {ref}`examples-zone-policy`.

The following steps are required to create a zone-based firewall:
1. Define the zones and their members.
2. Define the rule-sets.
3. Apply the rule-sets to the zone pairs.

### Define a Zone

A zone is either a regular zone, with interfaces or VRFs as members, or the
local zone, which represents the router itself.

```{cfgcmd} set firewall zone \<name\> member interface \<interface\>

Assign an interface as a member of a zone. Repeat the command to add
multiple interfaces to the same zone.

:::{note}
* An interface can only be a member of one zone.
* Traffic between interfaces in the same zone follows the
  `intra-zone-filtering` policy (allowed by default).
:::
```

```{cfgcmd} set firewall zone \<name\> member vrf \<vrf_name\>

Assign a VRF as a member of a zone.

:::{note}
* A VRF can only be a member of one zone.
* The VRF must contain at least one interface, otherwise the commit fails.
:::
```

#### Zones and non-default VRFs

When an interface belongs to a non-default VRF, configure **both** the
interface and its VRF as members of the zone:

```none
set firewall zone MGMT member interface eth3
set firewall zone MGMT member vrf MGMT
```

During commit, VyOS shows a warning similar to:

```none
WARNING: Interface eth3 assigned to zone MGMT is in VRF MGMT. This might not
work as expected.
```

You can safely ignore this warning in this case, because both entries are
required: the physical interface and the VRF.

```{cfgcmd} set firewall zone \<name\> local-zone

Define the zone as the local zone, for traffic that originates from or is
destined to the router itself.

:::{note}
* A local zone cannot have any member interfaces or VRFs.
* You cannot have multiple local zones.
* A local zone cannot use `intra-zone-filtering`.
:::
```

```{cfgcmd} set firewall zone \<name\> default-action [drop | reject]

Set the action for traffic destined to this zone that does not match any
of the applied rule-sets. The default is `drop`.

* `drop`: Drop the traffic silently.
* `reject`: Drop the traffic and notify the source.
```

```{cfgcmd} set firewall zone \<name\> default-log

Enable logging of packets that match this zone's default-action (disabled
by default).
```

```{cfgcmd} set firewall zone \<name\> description \<text\>

Add a meaningful description.
```

### Intra-Zone Filtering

By default, all traffic between interfaces that belong to the same zone is
allowed. Use `intra-zone-filtering` to change this behavior. Configure only
one of the following options per zone.

```{cfgcmd} set firewall zone \<name\> intra-zone-filtering action [accept | drop]

Set a single action for all traffic between members of the same zone.

* `accept`: Allow all intra-zone traffic (same as the default behavior).
* `drop`: Silently drop all intra-zone traffic.
```

```{cfgcmd} set firewall zone \<name\> intra-zone-filtering firewall name \<ipv4-rule-set-name\>

Filter IPv4 traffic between members of the same zone using an IPv4
rule-set.
```

```{cfgcmd} set firewall zone \<name\> intra-zone-filtering firewall ipv6-name \<ipv6-rule-set-name\>

Filter IPv6 traffic between members of the same zone using an IPv6
rule-set.
```

:::{note}
You can configure `intra-zone-filtering action` or
`intra-zone-filtering firewall`, but not both. When you use
`firewall`, specify at least one rule-set (`name` or `ipv6-name`). The
rule-sets must already exist.
:::

Example: Only allow ICMP between interfaces in the LAN zone:

```none
set firewall ipv4 name LAN-LAN-v4 default-action drop
set firewall ipv4 name LAN-LAN-v4 rule 10 action accept
set firewall ipv4 name LAN-LAN-v4 rule 10 protocol icmp
set firewall zone LAN intra-zone-filtering firewall name LAN-LAN-v4
```

### Defining a Rule-Set

Zone-based firewall rule-sets define traffic from a *Source Zone* to a
*Destination Zone*.

You create rule-sets as a custom firewall chain using the commands below
(refer to the firewall IPv4/IPv6 sections for the full syntax):
- For {ref}`IPv4<configuration/firewall/ipv4:Firewall - IPv4 Rules>`:
  `set firewall ipv4 name <name> ...`
- For {ref}`IPv6<configuration/firewall/ipv6:Firewall - IPv6 Rules>`:
  `set firewall ipv6 name <name> ...`

It is helpful to name the rule-sets in the format
`<Source Zone>-<Destination Zone>-<v4 | v6>` to make them easily
identifiable.

### Applying a Rule-Set to a Zone

After you define a rule-set, apply it to the source and destination zones.
The configuration syntax anchors to the **destination** zone, with each of
the source zone rule-sets listed against the destination.

```{cfgcmd} set firewall zone \<Destination Zone\> from \<Source Zone\> firewall name \<ipv4-rule-set-name\>

Apply an IPv4 rule-set to traffic from the source zone to the destination
zone.
```

```{cfgcmd} set firewall zone \<Destination Zone\> from \<Source Zone\> firewall ipv6-name \<ipv6-rule-set-name\>

Apply an IPv6 rule-set to traffic from the source zone to the destination
zone.
```

You should create two rule-sets for each source-destination zone pair, one
for each direction:

```none
set firewall zone DMZ from LAN firewall name LAN-DMZ-v4
set firewall zone LAN from DMZ firewall name DMZ-LAN-v4
```

### Applying a Default Rule-Set to a Zone

:::{note}
This option is available in VyOS rolling releases. It is not available in
VyOS 1.5 and earlier.
:::

A default rule-set applies to traffic entering the destination zone from any
source zone that does **not** have its own `from <Source Zone>` rule-set
configured. This is useful when a destination zone uses the same policy for
several source zones.

```{cfgcmd} set firewall zone \<Destination Zone\> default-firewall name \<ipv4-rule-set-name\>

Apply an IPv4 rule-set to traffic from all source zones without an explicit
`from` rule-set.
```

```{cfgcmd} set firewall zone \<Destination Zone\> default-firewall ipv6-name \<ipv6-rule-set-name\>

Apply an IPv6 rule-set to traffic from all source zones without an explicit
`from` rule-set.
```

Traffic is evaluated in this order:
1. The `from <Source Zone>` rule-set, if one is configured for the source
   zone.
2. Otherwise, the `default-firewall` rule-set, if configured.
3. Otherwise, the zone's `default-action`.

Example: The WAN zone has its own policy towards LAN, while DMZ and GUEST
share a common policy:

```none
set firewall zone LAN from WAN firewall name WAN-LAN-v4
set firewall zone LAN default-firewall name ANY-LAN-v4
```

:::{note}
A rule-set used as `default-firewall` cannot contain rules with the
`offload` action.
:::

## Operation-mode

```{opcmd} show firewall zone-policy

Display a basic summary of the zone configuration.

:::{code-block} none
vyos@vyos:~$ show firewall zone-policy
Zone    Interfaces    From Zone    Firewall IPv4    Firewall IPv6
------  ------------  -----------  ---------------  ---------------
LAN     eth1          WAN          WAN-LAN-v4
        eth2
LOCAL   LOCAL         LAN          LAN-LOCAL-v4
                      WAN          WAN-LOCAL-v4     WAN-LOCAL-v6
WAN     eth3          LAN          LAN-WAN-v4
        eth0          LOCAL        LOCAL-WAN-v4
:::
```

```{opcmd} show firewall zone-policy zone \<zone\>

Display a basic summary of a particular zone.

:::{code-block} none
vyos@vyos:~$ show firewall zone-policy zone WAN
Zone    Interfaces    From Zone    Firewall IPv4    Firewall IPv6
------  ------------  -----------  ---------------  ---------------
WAN     eth3          LAN          LAN-WAN-v4
        eth0          LOCAL        LOCAL-WAN-v4
vyos@vyos:~$ show firewall zone-policy zone LOCAL
Zone    Interfaces    From Zone    Firewall IPv4    Firewall IPv6
------  ------------  -----------  ---------------  ---------------
LOCAL   LOCAL         LAN          LAN-LOCAL-v4
                      WAN          WAN-LOCAL-v4     WAN-LOCAL-v6
:::
```
