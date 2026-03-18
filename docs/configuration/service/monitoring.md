# Monitoring

VyOS supports monitoring through Telegraf as well as through Prometheus exporters.

## Telegraf

Telegraf is the open source server agent to help you collect metrics, events
and logs from your routers.

The following Telegraf plugins are configurable to export metrics and logs:
: - Azure Data Explorer
  - Prometheus Client
  - Splunk
  - InfluxDB
  - Loki

### Azure data explorer

Telegraf output plugin [azure-data-explorer].

```{cfgcmd} set service monitoring telegraf azure-data-explorer authentication client-id \<client-id\>

   Authentication application client-id.
```


```{cfgcmd} set service monitoring telegraf azure-data-explorer authentication client-secret \<client-secret\>

Authentication application client-secret.
```


```{cfgcmd} set service monitoring telegraf azure-data-explorer authentication tenant-id \<tenant-id\>

Authentication application tenant-id
```


```{cfgcmd} set service monitoring telegraf azure-data-explorer database \<name\>

Remote database name.
```


```{cfgcmd} set service monitoring telegraf azure-data-explorer group-metrics \<single-table | table-per-metric\>

Type of metrics grouping when push to Azure Data Explorer. The default is
``table-per-metric``.
```


```{cfgcmd} set service monitoring telegraf azure-data-explorer table \<name\>

Name of the single table Only if set group-metrics single-table.
```


```{cfgcmd} set service monitoring telegraf azure-data-explorer url \<url\>

Remote URL.
```

### Prometheus client

Telegraf output plugin [prometheus-client]
This plugin allows export of Telegraf metrics to Prometheus,
for Prometheus native metrics through exporters see section below.

```{cfgcmd} set service monitoring telegraf prometheus-client

   Output plugin Prometheus client
```


```{cfgcmd} set service monitoring telegraf prometheus-client allow-from \<prefix\>

Networks allowed to query this server
```


```{cfgcmd} set service monitoring telegraf prometheus-client authentication username \<username\>

HTTP basic authentication username
```


```{cfgcmd} set service monitoring telegraf prometheus-client authentication password \<password\>

HTTP basic authentication username
```


```{cfgcmd} set service monitoring telegraf prometheus-client listen-address \<address\>

Local IP addresses to listen on
```


```{cfgcmd} set service monitoring telegraf prometheus-client metric-version \<1 | 2\>

Metrics version, the default is ``2``
```


```{cfgcmd} set service monitoring telegraf prometheus-client port \<port\>

Port number used by connection, default is ``9273``
```

Example:

```none
set service monitoring telegraf prometheus-client
```


```none
vyos@r14:~$ curl --silent localhost:9273/metrics | egrep -v "#" |  grep cpu_usage_system
cpu_usage_system{cpu="cpu-total",host="r14"} 0.20040080160320556
cpu_usage_system{cpu="cpu0",host="r14"} 0.17182130584191915
cpu_usage_system{cpu="cpu1",host="r14"} 0.22896393817971655
```

### Splunk


Telegraf output plugin [splunk] HTTP Event Collector.

```{cfgcmd} set service monitoring telegraf splunk authentication insecure

Use TLS but skip host validation
```


```{cfgcmd} set service monitoring telegraf splunk authentication token \<token\>

Authorization token
```


```{cfgcmd} set service monitoring telegraf splunk authentication url \<url\>

Remote URL to Splunk collector
```

Example:

```none
set service monitoring telegraf splunk authentication insecure
set service monitoring telegraf splunk authentication token 'xxxxf5b8-xxxx-452a-xxxx-43828911xxxx'
set service monitoring telegraf splunk url 'https://192.0.2.10:8088/services/collector'
```

### InfluxDB


Telegraf output plugin [influxdb] to write metrics to `InfluxDB` via HTTP.

```{cfgcmd} set service monitoring telegraf influxdb authentication organization \<organization\>

Authentication organization name
```


```{cfgcmd} set service monitoring telegraf influxdb authentication token \<token\>

Authentication token
```


```{cfgcmd} set service monitoring telegraf bucket \<bucket\>

Remote ``InfluxDB`` bucket name
```


```{cfgcmd} set service monitoring telegraf influxdb port \<port\>

Remote port
```


```{cfgcmd} set service monitoring telegraf influxdb url \<url\>

Remote URL
```

Example:

```none
set service monitoring telegraf influxdb authentication organization 'vyos'
set service monitoring telegraf influxdb authentication token 'ZAml9Uy5wrhA...=='
set service monitoring telegraf influxdb bucket 'bucket_vyos'
set service monitoring telegraf influxdb port '8086'
set service monitoring telegraf influxdb url 'http://r1.influxdb2.local'
```

### Loki

Telegraf can be used to send logs to [loki] using tags as labels.

```{cfgcmd} set service monitoring telegraf loki port \<port\>

   Remote Loki port

   Default is 3100
```


```{cfgcmd} set service monitoring telegraf loki url \<url\>

Remote Loki url
```


```{cfgcmd} set service monitoring telegraf loki authentication username \<username\>
```

```{cfgcmd} set service monitoring telegraf loki authentication password \<password\>

HTTP basic authentication.

If either is set both must be set.
```

```{cfgcmd} set service monitoring telegraf loki metric-name-label \<label\>

Label to use for the metric name when sending metrics.

If set to an empty string, the label will not be added.
This is NOT recommended, as it makes it impossible to differentiate
between multiple metrics.
```

## Prometheus


<<<<<<< HEAD
The following Prometheus exporters are configurable to export metrics:
: - Node Exporter
  - FRR Exporter

=======
- Node Exporter
- FRR Exporter
- VPP Exporter
- Blackbox Exporter
>>>>>>> 503f314 (T8382: DOC: Add details for VPP Prometheus Exporter under Monitoring)

### Node Exporter


Prometheus [node_exporter] which provides a wide range of hardware and OS metrics.

```{cfgcmd} set service monitoring prometheus node-exporter listen-address \<address\>

Configure the address node_exporter is listening on.
```

```{cfgcmd} set service monitoring prometheus node-exporter port \<port\>

Configure the port number node_exporter is listening on.
```

```{cfgcmd} set service monitoring prometheus node-exporter vrf \<name\>

Configure name of the {abbr}`VRF (Virtual Routing and Forwarding)` instance.
```

```{cfgcmd} set service monitoring prometheus node-exporter collectors textfile

Configure textfile collector to export custom metrics read from
`/run/node_exporter/collector`
```

### FRR Exporter

Prometheus [frr_exporter] which provides free range routing metrics.

```{cfgcmd} set service monitoring prometheus frr-exporter listen-address \<address\>

Configure the address frr_exporter is listening on.

```

```{cfgcmd} set service monitoring prometheus frr-exporter port \<port\>

Configure the port number frr_exporter is listening on.
```

```{cfgcmd} set service monitoring prometheus frr-exporter vrf \<name\>

Configure name of the {abbr}`VRF (Virtual Routing and Forwarding)` instance.
```

### VPP Exporter

Prometheus [vpp_exporter] is the `vpp_prometheus_export` utility shipped with
upstream {abbr}`VPP (Vector Packet Processing)`. Unlike the other exporters
in this section it is not a standalone project — it is built from the FD.io
VPP source tree. It connects to VPP's shared-memory stats segment via the
socket at `/run/vpp/stats.sock` and re-exposes the selected counters as a
Prometheus `/metrics` HTTP endpoint, using the v2 metric format.

The exporter runs as a systemd service that is bound to the `vpp.service`
unit (`BindsTo` / `PartOf`): it cannot start until VPP is running, restarts
automatically when VPP restarts, and stops when VPP is stopped. It coexists
with `node-exporter`, which scrapes kernel/host metrics independently.

VyOS does not provide a `listen-address` option for the VPP exporter. The
listen address is determined by the upstream VPP exporter. VyOS configures
only the port and optional VRF.

VPP must already be configured under `set vpp ...` before the exporter can
be configured. Otherwise, the commit fails.

Likewise, VPP cannot be removed while the exporter remains configured.
Remove `vpp-exporter` first. Otherwise, the commit fails.

The set of exported counters is controlled by {cfgcmd}`stat-group`, which
selects one or more predefined top-level groups from the VPP stats
segment. If no group is selected, VyOS exports a default set covering
`interfaces`, `err`, `buffer-pools`, `system`, `workers` and `memory` (the
`nodes` group is excluded from the default — see the per-node-counters
note below). Explicitly selecting any group replaces this default set.

```{cfgcmd} set service monitoring prometheus vpp-exporter port \<port\>

Configure the TCP port that the VPP exporter listens on for Prometheus
scrape requests. The default is `9482`.

The selected port must be available in the configured VRF. A service
using the port in the target VRF prevents the configuration from being
committed.
```

```{cfgcmd} set service monitoring prometheus vpp-exporter stat-group \<interfaces | err | buffer-pools | system | workers | nodes | memory | nat44 | acl\>

Export one or more predefined VPP stat groups:

| Group          | Stats segment coverage                 |
| -------------- | --------------------------------------- |
| `interfaces`   | All interface counters (`^/interfaces`) |
| `err`          | All error counters (`^/err`)            |
| `buffer-pools` | All buffer pool counters (`^/buffer-pools`) |
| `system`       | A fixed set of system counters (see below) |
| `workers`      | All worker counters (`^/workers`)       |
| `nodes`        | All node counters (`^/nodes`)           |
| `memory`       | Memory counters (`^/mem`)                |
| `nat44`        | A fixed set of NAT44 counters (see below) |
| `acl`          | Per-ACL match counters (`^/acl/.*/matches`) |

`system` exports: heartbeat, last-stats-clear, boottime, vector-rate
(overall and per-worker), loops-per-worker, num-worker-threads,
last-update, and input-rate.

`nat44` exports: total-sessions (per NAT44 instance), max-cfg-sessions,
in2out/out2in fastpath, in2out/out2in slowpath, and hairpinning.

This command can be repeated to export several groups. An unrecognized
group value is rejected at set time.
```

```{cfgcmd} set service monitoring prometheus vpp-exporter vrf \<name\>

Run the exporter inside the named {abbr}`VRF (Virtual Routing and Forwarding)`
instance, so that scrape traffic is routed via the VRF's routing table.
The service is started under `ip vrf exec <name>`.
```

If `nodes` stats are selected via `stat-group nodes`, enable per-node
counters in VPP — without this, VPP does not maintain node-level
counters and the scrape returns empty values for that namespace.
Committing `stat-group nodes` without per-node counters enabled does not
fail the commit, but VyOS prints a one-time warning recommending that
the setting be enabled.

```{cfgcmd} set vpp settings resource-allocation memory stats per-node-counters
```

Removing the VPP exporter does not change the `per-node-counters`
setting — it is left as configured.

Example — export buffer-pool and system counters:

```none
set service monitoring prometheus vpp-exporter stat-group buffer-pools
set service monitoring prometheus vpp-exporter stat-group system
```

### Blackbox Exporter

Prometheus [blackbox_exporter] which allows probing of endpoints over
HTTP, HTTPS, DNS, TCP, ICMP and gRPC .

```{cfgcmd} set service monitoring prometheus blackbox-exporter listen-address \<address\>

Configure the address blackbox_exporter is listening on.
```
```{cfgcmd} set service monitoring prometheus blackbox-exporter port \<port\>

Configure the port number blackbox_exporter is listening on.
```
```{cfgcmd} set service monitoring prometheus blackbox-exporter vrf \<name\>

Configure name of the {abbr}`VRF (Virtual Routing and Forwarding)` instance.
```

#### Configuring modules

Blackbox exporter can be configured with different modules for probing DNS or ICMP.

DNS module example:

```none
set service monitoring prometheus blackbox-exporter modules dns name dns4 preferred-ip-protocol ipv4
set service monitoring prometheus blackbox-exporter modules dns name dns4 query-name vyos.io
set service monitoring prometheus blackbox-exporter modules dns name dns4 query-type A
```

ICMP module example:

```none
set service monitoring prometheus blackbox-exporter modules icmp name ping6 preferred-ip-protocol ipv6
set service monitoring prometheus blackbox-exporter modules icmp name ping6 ip-protocol-fallback
set service monitoring prometheus blackbox-exporter modules icmp name ping6 timeout 3
```

[azure-data-explorer]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/azure_data_explorer>
[blackbox_exporter]: <https://github.com/prometheus/blackbox_exporter>
[frr_exporter]: <https://github.com/tynany/frr_exporter>
[influxdb]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/influxdb_v2>
[loki]: https://github.com/influxdata/telegraf/tree/master/plugins/outputs/loki
[node_exporter]: <https://github.com/prometheus/node_exporter>
[prometheus-client]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/prometheus_client>
[splunk]: <https://www.splunk.com/en_us/blog/it/splunk-metrics-via-telegraf.html>
<<<<<<< HEAD
=======
[telegraf]: <https://github.com/influxdata/telegraf>
[vpp_exporter]: <https://github.com/FDio/vpp/blob/master/src/vpp/app/vpp_prometheus_export.c>
>>>>>>> 503f314 (T8382: DOC: Add details for VPP Prometheus Exporter under Monitoring)
