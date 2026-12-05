---
myst:
  html_meta:
    description: |
      VyOS can run the AWS Gateway Load Balancer tunnel handler (gwlbtun),
      which terminates the GENEVE tunnels that AWS Gateway Load Balancer
      uses to forward traffic to a VyOS appliance.
    keywords: aws, gateway load balancer, gwlb, glb, gwlbtun, geneve,
      tunnel, aws cloud
---

(aws-glb)=

# AWS Gateway Load Balancer

AWS Gateway Load Balancer ({abbr}`GWLB`) forwards traffic to a fleet of
appliances through {abbr}`GENEVE` tunnels. The appliance side must run a
tunnel handler that decapsulates the received GENEVE packets, hands the
inner packets to the kernel, and encapsulates the return traffic.

VyOS provides this tunnel handler: the `aws-gwlbtun` service, which runs
`/usr/sbin/gwlbtun` as the `aws-gwlbtun.service` systemd unit.

```{note}
The tunnel handler is shipped in the separate `vyos-1x-aws` package. On an
image built without that package the `set service aws glb` node does not
exist.
```

The configuration in this section controls the tunnel handler itself. The
interfaces that `gwlbtun` creates can be referenced from the normal VyOS
configuration (for example, in firewall or routing rules) once they exist.

## Configuration

```{cfgcmd} set service aws glb script on-create \<path\>

**Run a script when a tunnel interface is created.**

The path must point to an existing executable file, otherwise the commit
fails. VyOS passes the path to `gwlbtun` with `-c`, and `gwlbtun` invokes
the script when a tunnel interface is created; the arguments it receives are
defined by `gwlbtun`, not by VyOS.
```

```{cfgcmd} set service aws glb script on-destroy \<path\>

**Run a script when a tunnel interface is destroyed.**
```

```{cfgcmd} set service aws glb status port \<1-65535\>

**Configure the port on which the tunnel handler serves its status
output.**
```

```{cfgcmd} set service aws glb status format \<simple|full\>

**Select the format of the status output.**

The option is accepted by the CLI, but the current systemd override does
not pass it to `gwlbtun`, so it has no effect yet.
```

```{cfgcmd} set service aws glb threads tunnel \<1-256\>

**Configure the number of worker threads for each tunnel processor.**
```

```{cfgcmd} set service aws glb threads tunnel-affinity \<idN-idM\>

**Pin the tunnel worker threads to a range of CPU cores.**

The value is a core ID or a core ID range, for example `3` or `2-5`, using
`-` as the delimiter. The allowed core IDs are `0-255`.
```

```{cfgcmd} set service aws glb threads udp \<1-256\>

**Configure the number of worker threads for the UDP receiver.**
```

```{cfgcmd} set service aws glb threads udp-affinity \<idN-idM\>

**Pin the UDP receiver threads to a core ID or a range of CPU cores.**

The value follows the same rules as `threads tunnel-affinity`: a single ID
such as `3`, or a range such as `2-5`.
```

## Configuration mapping

The options above are translated into command line arguments of
`gwlbtun` in the systemd override:

| CLI option | `gwlbtun` argument |
|---|---|
| `script on-create` | `-c <path>` |
| `script on-destroy` | `-r <path>` |
| `status port` | `-p <port>` |
| `threads tunnel` | `--tunthreads <n>` |
| `threads tunnel-affinity` | `--tunaffinity <range>` |
| `threads udp` | `--udpthreads <n>` |
| `threads udp-affinity` | `--udpaffinity <range>` |

## Example

A VyOS appliance behind an AWS Gateway Load Balancer endpoint, with the
tunnel handler tuned for a 4-core instance:

```none
set service aws glb threads tunnel 2
set service aws glb threads tunnel-affinity 1-2
set service aws glb threads udp 1
set service aws glb threads udp-affinity 3
set service aws glb status port 9999
```

## Debugging

The tunnel handler runs as the `aws-gwlbtun.service` systemd unit, so its
state and log can be inspected from the shell:

```none
systemctl status aws-gwlbtun.service
journalctl -u aws-gwlbtun.service
```

When `status port` is configured, `gwlbtun` also serves its own statistics on
that port.

## Known limitations

- The tunnel handler does not configure the inner interfaces by itself:
  routing and firewall rules for the GENEVE interfaces must be configured
  separately, or applied from the
  `script on-create` / `script on-destroy` hooks.
- `status format` is accepted by the CLI but not passed to the service by
  the current systemd override.
