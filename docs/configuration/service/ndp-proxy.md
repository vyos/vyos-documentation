---
myst:
  html_meta:
    description: |
      The NDP proxy service lets a VyOS router answer IPv6 Neighbor
      Solicitation messages on behalf of hosts that are not on the receiving
      link, using the ndppd daemon. Per-interface listener options and
      per-prefix rules are supported.
    keywords: ndp proxy, ndp-proxy, ndppd, neighbor discovery, ipv6, rfc 4389,
      neighbor solicitation
---

(ndp-proxy)=

# NDP proxy

The {abbr}`NDP (Neighbor Discovery Protocol)` proxy service allows a router to
answer Neighbor Solicitation messages on behalf of IPv6 addresses that are not
reachable on the link where the solicitation arrives. The router replies with
its own link-layer address and then forwards the traffic, so that hosts on two
separate segments can communicate even though no IPv6 prefix is routed between
them.

A typical use case is a hypervisor that has to provide IPv6 connectivity to
virtual machines on a bridge, when the upstream router only delegates a prefix
but does not route it towards the bridge.

In VyOS, the NDP proxy is implemented by the `ndppd` daemon.

```{note}
The NDP proxy does not add routes and does not extend a Layer 2 domain by
itself. It only answers Neighbor Solicitation messages, so the traffic must
still be delivered to this router by some other means (a static route, a
connected subnet, or the hosts using the router as their default gateway).
```

## Global configuration

```{cfgcmd} set service ndp-proxy route-refresh \<10000-120000\>

**Configure how often the IPv6 route table is re-read, in milliseconds.**

The value controls how often `ndppd` reloads `/proc/net/ipv6_route`. It is
relevant for rules that run in `auto` mode.

The default value is 30000 milliseconds.
```

Example:

```none
set service ndp-proxy route-refresh 60000
```

## Listener configuration

```{cfgcmd} set service ndp-proxy interface \<interface\>

**Add an interface that listens for Neighbor Solicitation messages.**

Neighbor Solicitations that arrive on this interface are matched against the
rules configured under it. The command can be repeated to configure several
listener interfaces.
```

Example:

```none
set service ndp-proxy interface eth0
```

```{cfgcmd} set service ndp-proxy interface \<interface\> disable

**Disable the listener on the specified interface without removing its
configuration.**

A disabled listener, including all of its rules, is not written to the
`ndppd` configuration.
```

```{cfgcmd} set service ndp-proxy interface \<interface\> enable-router-bit

**Set the Router flag in the Neighbor Advertisement messages sent by this
listener.**

By default the Router flag is not set.
```

```{cfgcmd} set service ndp-proxy interface \<interface\> timeout \<500-120000\>

**Configure how long the listener waits for a Neighbor Advertisement reply
before it marks the cache entry as invalid, in milliseconds.**

The default value is 500 milliseconds.
```

```{cfgcmd} set service ndp-proxy interface \<interface\> ttl \<10000-120000\>

**Configure how long a cache entry, valid or invalid, is kept, in
milliseconds.**

The default value is 30000 milliseconds.
```

## Rule configuration

Rules decide whether a Neighbor Solicitation for a given target address is
answered.

```{cfgcmd} set service ndp-proxy interface \<interface\> prefix \<ipv6net|ipv6\>

**Add a rule that target addresses are matched against.**

A rule accepts either an IPv6 network or a single IPv6 address. If no prefix
length is specified, `/128` is assumed.

Several rules can be configured on the same interface; their prefixes may
overlap.
```

Example:

```none
set service ndp-proxy interface eth0 prefix 2001:db8:100::/64
set service ndp-proxy interface eth0 prefix 2001:db8:200::5/128
```

```{cfgcmd} set service ndp-proxy interface \<interface\> prefix \<prefix\> disable

**Disable the rule without removing it.**

A disabled rule is not written to the `ndppd` configuration.
```

```{cfgcmd} set service ndp-proxy interface \<interface\> prefix \<prefix\> mode \<static|auto|interface\>

**Configure the mode of the rule.**

The default value is `static`.

- `static`: Immediately answer any Neighbor Solicitation message that
  matches the prefix.
- `auto`: The rule is written as `auto`, which asks `ndppd` to check for a
  matching route in `/proc/net/ipv6_route` before it answers (the wording
  follows the CLI help text; see the `ndppd` documentation for the exact
  behaviour).
- `interface`: Forward the Neighbor Solicitation message through the
  specified interface instead of answering directly.
```

```{cfgcmd} set service ndp-proxy interface \<interface\> prefix \<prefix\> interface \<interface\>

**Specify the egress interface used in `interface` mode.**

The interface is mandatory in `interface` mode and must exist. In `static`
and `auto` mode it is not allowed: a commit fails if it is configured for
such a rule.
```

Example:

```none
set service ndp-proxy interface eth0 prefix 2001:db8:100::/64 mode interface
set service ndp-proxy interface eth0 prefix 2001:db8:100::/64 interface eth1
```

## Example

In the following example the router answers Neighbor Solicitations arriving
on `eth0` for the `2001:db8:100::/64` prefix, but only for addresses that
have a matching route, and it answers for the single address
`2001:db8:200::5` unconditionally:

```none
set service ndp-proxy interface eth0 prefix 2001:db8:100::/64 mode auto
set service ndp-proxy interface eth0 prefix 2001:db8:200::5/128
set service ndp-proxy interface eth0 ttl 60000
```

## Debugging

```{opcmd} show log ndp-proxy

**Show the `ndppd` log for the current boot.**
```

```{opcmd} monitor log ndp-proxy

**Follow the `ndppd` log in real time.**
```

The generated daemon configuration is stored in `/run/ndppd/ndppd.conf` and
can be inspected to check how the VyOS configuration was translated.
