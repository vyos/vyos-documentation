---
myst:
  html_meta:
    description: |
      NHRP (Next Hop Resolution Protocol) maps tunnel addresses to NBMA
      addresses for multipoint GRE (mGRE) tunnels, which is what Dynamic
      Multipoint VPN (DMVPN) uses to build spoke-to-spoke tunnels
      dynamically.
    keywords: nhrp, dmvpn, mgre, multipoint gre, nhs, next hop server,
      nbma, shortcut, tunnel
---

(nhrp)=

# NHRP

{abbr}`NHRP (Next Hop Resolution Protocol)`, described in
[RFC 2332](https://datatracker.ietf.org/doc/html/rfc2332), maps tunnel
addresses to {abbr}`NBMA (Non-Broadcast Multiple Access)` addresses for
multipoint GRE ({abbr}`mGRE`) tunnels.

NHRP is the control protocol of
{abbr}`DMVPN (Dynamic Multipoint VPN)`. A hub, called a
{abbr}`NHS (Next Hop Server)`, learns the tunnel-to-NBMA mappings of the
spokes, and spokes can use those mappings to build direct spoke-to-spoke
tunnels instead of sending all traffic through the hub.

In VyOS, NHRP is implemented by the FRR `nhrpd` daemon.

## Prerequisites

The tunnel that NHRP runs on must be configured first, and the following
conditions are checked at commit time:

- The tunnel interface must exist.
- Its encapsulation must be `gre`, and it must not have a `remote` address
  (a multipoint, not a point-to-point, tunnel).
- Its addresses must use a `/32` prefix length.
- `network-id` must be configured.

## General configuration

```{cfgcmd} set protocols nhrp tunnel \<tunN\> network-id \<1-4294967295\>

**Configure the NHRP network ID for the specified tunnel.**

The network ID is mandatory and must be identical on all routers of the
same NHRP network.
```

Example:

```none
set protocols nhrp tunnel tun0 network-id 1
```

```{cfgcmd} set protocols nhrp tunnel \<tunN\> authentication \<text\>

**Configure the NHRP authentication pass phrase.**

The pass phrase may contain up to eight non-whitespace characters and must
match on all NHRP peers.
```

Example:

```none
set protocols nhrp tunnel tun0 authentication RyZ9xQ2y
```

```{cfgcmd} set protocols nhrp tunnel \<tunN\> holdtime \<1-65000\>

**Configure the NHRP holding time, in seconds.**

The holding time is the interval during which a received NHRP
registration is considered valid.
```

Example:

```none
set protocols nhrp tunnel tun0 holdtime 600
```

```{cfgcmd} set protocols nhrp tunnel \<tunN\> mtu \<68-16000\>

**Configure the maximum transmission unit announced in NHRP messages.**
```

Example:

```none
set protocols nhrp tunnel tun0 mtu 1400
```

## Static mappings

```{cfgcmd} set protocols nhrp tunnel \<tunN\> map \<tunnel-ip\> nbma \<ipv4|local\>

**Map a tunnel address to its NBMA address.**

Use an explicit IPv4 address when the peer has a static public address, or
`local` to use the local address.
```

Example:

```none
set protocols nhrp tunnel tun0 map 10.255.255.10 nbma 198.51.100.10
set protocols nhrp tunnel tun0 map 10.255.255.10 nbma local
```

## Next Hop Server

```{cfgcmd} set protocols nhrp tunnel \<tunN\> nhs \<tunnel-ip|dynamic\> nbma \<ipv4\>

**Register with a Next Hop Server.**

On a spoke, `nhs` points to the hub: the tunnel address of the NHS and its
NBMA address. Use `dynamic` as the tunnel address when the hub itself has a
dynamic public address.

A static NHS entry can have only one NBMA address, and the same NBMA
address cannot be assigned to several NHS entries.
```

Example:

```none
set protocols nhrp tunnel tun0 nhs 10.255.255.1 nbma 203.0.113.1
```

## Multicast mappings

```{cfgcmd} set protocols nhrp tunnel \<tunN\> multicast \<ipv4|dynamic\>

**Map multicast traffic to an NBMA address.**

This is required when a multicast routing protocol runs over the DMVPN
tunnel: on the hub use `dynamic` to learn the mappings from the registered
spokes, on a spoke list the NBMA addresses of the peers that must receive
multicast traffic. The command can be repeated.
```

Example:

```none
set protocols nhrp tunnel tun0 multicast dynamic
set protocols nhrp tunnel tun0 multicast 203.0.113.1
```

## Traffic indication

```{cfgcmd} set protocols nhrp tunnel \<tunN\> redirect

**Send Cisco-style NHRP Traffic Indication packets.**

Typically enabled on the hub: when the hub forwards traffic between two
spokes, it sends a Traffic Indication message to the source spoke, which
can then build a direct tunnel.
```

```{cfgcmd} set protocols nhrp tunnel \<tunN\> shortcut

**Create shortcut routes.**

Typically enabled on spokes: a received NHRP Traffic Indication triggers
resolution of the target NBMA address and establishment of a direct
spoke-to-spoke tunnel.
```

```{note}
`redirect` and `shortcut` are used together to build spoke-to-spoke tunnels.
Without them, all traffic between spokes is forwarded through the hub.
```

```{cfgcmd} set protocols nhrp tunnel \<tunN\> registration-no-unique

**Do not set the unique flag in NHRP registration requests.**

By default the unique flag is set, which prevents two routers from
registering the same tunnel address. Some deployments with duplicated
tunnel addresses (for example, during migration) require this flag to be
cleared.
```

## Operational mode commands

```{opcmd} show ip nhrp cache

**Show the NHRP forwarding cache.**

The cache lists the tunnel-to-NBMA mappings that this router knows about,
including the ones learned dynamically from NHRP registrations.
```

```{opcmd} show ip nhrp nhs

**Show the configured Next Hop Servers.**
```

```{opcmd} show ip nhrp shortcut

**Show the shortcut routes created from NHRP Traffic Indications.**
```

```{opcmd} reset ip nhrp cache

**Clear the dynamic NHRP cache entries.**
```

```{opcmd} reset ip nhrp shortcut

**Clear the shortcut entries.**
```

## Debugging

```{opcmd} show log protocol nhrp

**Show the `nhrpd` log for the current boot.**
```

```{opcmd} monitor log protocol nhrp

**Follow the `nhrpd` log in real time.**
```

## Example

A hub and one spoke of a DMVPN network. The hub has the public address
`203.0.113.1` and the tunnel address `10.255.255.1`, the spoke has
`198.51.100.10` and `10.255.255.10`.

**Hub:**

```none
set interfaces tunnel tun0 encapsulation gre
set interfaces tunnel tun0 address 10.255.255.1/32
set interfaces tunnel tun0 source-address 203.0.113.1
set interfaces tunnel tun0 enable-multicast
set protocols nhrp tunnel tun0 network-id 1
set protocols nhrp tunnel tun0 authentication RyZ9xQ2y
set protocols nhrp tunnel tun0 map 10.255.255.10 nbma 198.51.100.10
set protocols nhrp tunnel tun0 multicast dynamic
set protocols nhrp tunnel tun0 redirect
```

**Spoke:**

```none
set interfaces tunnel tun0 encapsulation gre
set interfaces tunnel tun0 address 10.255.255.10/32
set interfaces tunnel tun0 source-address 198.51.100.10
set interfaces tunnel tun0 enable-multicast
set protocols nhrp tunnel tun0 network-id 1
set protocols nhrp tunnel tun0 authentication RyZ9xQ2y
set protocols nhrp tunnel tun0 nhs 10.255.255.1 nbma 203.0.113.1
set protocols nhrp tunnel tun0 map 10.255.255.1 nbma 203.0.113.1
set protocols nhrp tunnel tun0 multicast 203.0.113.1
set protocols nhrp tunnel tun0 shortcut
```
