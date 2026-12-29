---
myst:
  html_meta:
    description: |
      VyOS can act as an OWAMP and TWAMP server for one-way and two-way
      active network measurements, and can run measurements as a client with
      the owping and twping operational commands.
    keywords: sla, owamp, twamp, owping, twping, one-way delay, rfc 4656,
      rfc 5357, latency measurement
---

(sla)=

# SLA

VyOS support for active network measurements:

- {abbr}`OWAMP (One-Way Active Measurement Protocol)`, described in
  [RFC 4656](https://datatracker.ietf.org/doc/html/rfc4656), measures
  one-way delay between two hosts.
- {abbr}`TWAMP (Two-Way Active Measurement Protocol)`, described in
  [RFC 5357](https://datatracker.ietf.org/doc/html/rfc5357), measures
  round-trip delay. It is derived from OWAMP and requires less clock
  synchronization between the endpoints.

VyOS can act as an OWAMP or TWAMP server that accepts measurement sessions,
and it can also run a measurement itself as a client.

## Server configuration

A server is enabled by creating its node, for example
`set service sla twamp-server`. If no port is set, the IANA default port is
used. Both servers are disabled by default.

```{cfgcmd} set service sla owamp-server port \<1-65535\>

**Run an OWAMP server on the specified port.**

The default port is 861, as assigned by IANA for OWAMP.
```

Example:

```none
set service sla owamp-server port 861
```

```{cfgcmd} set service sla twamp-server port \<1-65535\>

**Run a TWAMP server on the specified port.**

The default port is 862, as assigned by IANA for TWAMP.
```

Example:

```none
set service sla twamp-server port 862
```

The servers are implemented by the `owampd` and `twampd` daemons, which are
started as the `owamp-server.service` and `twamp-server.service` systemd
units. Their generated configuration is stored in
`/etc/owamp-server/owamp-server.conf` and
`/etc/twamp-server/twamp-server.conf`.

```{note}
In addition to the control port, the servers use a fixed range of ports for
the test sessions themselves:

- OWAMP: `8760-9960`
- TWAMP: `18760-19960`

If a firewall policy is applied to the input direction, these port ranges
must be permitted as well, otherwise the control connection is established
but the measurements fail.
```

## Client commands

```{opcmd} execute owping \<address\>

**Run an OWAMP measurement against a remote OWAMP server.**

The address is the IP address of the remote server, in IPv4 or IPv6 form.
```

Example:

```none
execute owping 203.0.113.1
```

```{opcmd} execute twping \<address\>

**Run a TWAMP measurement against a remote TWAMP server.**
```

Example:

```none
execute twping 2001:db8::1
```

## Example

A router that accepts TWAMP sessions from a monitoring system on port 862:

```none
set service sla twamp-server port 862
```

On the monitoring side, a VyOS router can be used as the client. The
following command measures the round-trip delay towards the server above:

```none
execute twping 203.0.113.1
```

## Known limitations

- Only the listening port is configurable. Server options that the upstream
  `owampd` and `twampd` daemons provide, such as authentication modes, are
  not exposed in the CLI.
- The test port ranges are fixed in the generated configuration and cannot be
  changed from the CLI.
