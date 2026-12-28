---
myst:
  html_meta:
    description: |
      VyOS exports metrics to external monitoring systems through the
      Telegraf collector agent and through standalone Prometheus
      exporters. Telegraf writes the collected data to Azure Data
      Explorer, a Prometheus client endpoint, Splunk, or InfluxDB, and
      forwards the VyOS system log to Loki. The Zabbix agent 2 can also be
      run to report host metrics to a Zabbix server.
    keywords: monitoring, telegraf, prometheus, node exporter, frr exporter,
      zabbix, zabbix agent
---

(monitoring)=

# Monitoring

VyOS supports exporting metrics to external monitoring systems through
the [Telegraf][telegraf] collector agent, through standalone
Prometheus exporters, and through the Zabbix agent 2. Telegraf can also
forward system logs to Loki,
Grafana Labs' log aggregation system.

## Telegraf

Telegraf collects host and system metrics every 15 seconds through a
predefined set of input plugins, covering CPU, memory, disk and disk
I/O, network and network statistics, processes, kernel and interrupt
counters, systemd unit state, conntrack, per-interface link statistics,
and time synchronization. It also receives the VyOS system log through
its syslog input plugin.

The following plugins are also available as metric inputs:

- [Prometheus][prometheus]: Reads metrics from a Prometheus endpoint.

The collected data is written to output plugins. Each plugin delivers it
to a different backend in that backend's format and protocol:

- [Azure Data Explorer][azure-data-explorer]: Writes metrics to an
  Azure Data Explorer cluster.
- [Prometheus client][prometheus-client]: Exposes metrics on a
  `/metrics` HTTP endpoint that a Prometheus server periodically
  pulls.
- [Splunk][splunk]: Sends metrics to the Splunk HTTP Event Collector.
- [InfluxDB][influxdb]: Writes metrics to a bucket on an InfluxDB v2 server.
- [Loki][loki]: Sends the VyOS system log to a Grafana Loki server.

## Configuration

### General options

<!--
NOTE: `source` is intentionally left commented out. It appears in the
CLI with tab-completion but its value is never consumed. Verified on a
live system.

```{cfgcmd} set service monitoring telegraf source \<source\>

**Select which categories of metrics the service collects.**

Repeat the command to select multiple categories. Available categories
are `all`, `hardware-utilization` (CPU, disk, memory), `logs`,
`network` (net, netstat, nftables), `system` (system, processes,
interrupts), and `telegraf` (the collector's own internal statistics).

The default is `all`.
```

Example:

```none
set service monitoring telegraf source hardware-utilization
set service monitoring telegraf source network
```
-->

```{cfgcmd} set service monitoring telegraf vrf \<name\>

**Run the Telegraf service in the specified
{abbr}`VRF (Virtual Routing and Forwarding)` instance.**

The VRF must already be configured under `set vrf name <name>`.
```

Example:

```none
set service monitoring telegraf vrf mgmt
```

### Agent Configuration

This section covers configuration commands which affect the overall
agent behavior.

```{cfgcmd} set service monitoring telegraf agent collection-jitter \<interval\>

   Set the collection jitter to jitter the collection by a random interval.
   Each plugin will sleep for a random time within jitter before collecting.
   This can be used to avoid many plugins querying things like sysfs at the same time,
   which can have a measurable effect on the system.
   
   By default vyos sets it to 5s.
```

```{cfgcmd} set service monitoring telegraf agent debug

   Enable logging at debug level.
   
   Delete this node to disable logging at debug level.
```

```{cfgcmd} set service monitoring telegraf agent flush-interval \<interval\>

   Set the default flushing interval for all outputs. Maximum flush-interval will
   be flush-interval + flush-jitter.
   
   By default vyos sets it to 15s.
```

```{cfgcmd} set service monitoring telegraf agent flush-jitter \<interval\>

   Set the default flush jitter for all outputs. This jitters the flush interval by
   a random amount. This is primarily to avoid large write spikes for users running
   a large number of telegraf instances. ie, a jitter of 5s and interval 10s means
   flushes will happen every 10-15s.
   
   By default vyos sets it to 0s.
```

```{cfgcmd} set service monitoring telegraf agent interval \<interval\>

   Set the default data collection interval for all inputs.
   
   By default vyos sets it to 15s.
```

### Azure Data Explorer

A configuration for this plugin is committable only when
`authentication client-id`, `authentication client-secret`,
`authentication tenant-id`, `database`, and `url` are all configured.

`client-id`, `client-secret`, and `tenant-id` are credentials
associated with a single application registration in Microsoft Entra ID
(Azure AD), Microsoft's cloud identity service. Telegraf presents these
credentials to Entra ID to obtain an access token, then uses that token
to authorize its writes to the Azure Data Explorer cluster, Microsoft's
cloud analytics database. Create the application registration and
obtain these values from the Azure portal.

```{cfgcmd} set service monitoring telegraf azure-data-explorer authentication client-id \<client-id\>

**Configure the client ID of the Telegraf application registration.**
```

Example:

```none
set service monitoring telegraf azure-data-explorer authentication client-id a0b1c2d3-e4f5-0123-4567-89abcdef0123
```

```{cfgcmd} set service monitoring telegraf azure-data-explorer authentication client-secret \<client-secret\>

**Configure the client secret of the Telegraf application
registration.**
```

Example:

```none
set service monitoring telegraf azure-data-explorer authentication client-secret MY-CLIENT-SECRET
```

```{cfgcmd} set service monitoring telegraf azure-data-explorer authentication tenant-id \<tenant-id\>

**Configure the tenant ID of the Telegraf application registration.**
```

Example:

```none
set service monitoring telegraf azure-data-explorer authentication tenant-id b1c2d3e4-f5a6-7890-1234-56789abcdef0
```

```{cfgcmd} set service monitoring telegraf azure-data-explorer database \<name\>

**Configure the cloud-hosted database into which Telegraf writes
metrics.**

The database must already exist. Telegraf does not create it.
```

Example:

```none
set service monitoring telegraf azure-data-explorer database vyos-metrics
```

```{cfgcmd} set service monitoring telegraf azure-data-explorer group-metrics \<single-table | table-per-metric\>

**Configure how Telegraf groups metrics into tables in the configured
database:**

- `single-table`: All metrics are written to the single table
  configured with `table`. If `single-table` is chosen, `table` becomes
  required.
- `table-per-metric`: Metrics are grouped by metric name, and each
  group is written to its own table.

The default is `table-per-metric`.
```

Example:

```none
set service monitoring telegraf azure-data-explorer group-metrics single-table
```

```{cfgcmd} set service monitoring telegraf azure-data-explorer table \<name\>

**Configure the destination table for Telegraf metrics when
`group-metrics` is set to `single-table`.**

When `group-metrics` is set to `table-per-metric`, this setting has no
effect.
```

Example:

```none
set service monitoring telegraf azure-data-explorer table vyos
```

```{cfgcmd} set service monitoring telegraf azure-data-explorer url \<url\>

**Configure the endpoint URL of the Azure Data Explorer cluster.**
```

Example:

```none
set service monitoring telegraf azure-data-explorer url https://vyos-cluster.westeurope.kusto.windows.net
```

### Prometheus

The Prometheus plugin is the Telegraf input plugin that gathers Prometheus metric data from an endpoint.

```{cfgcmd} set service monitoring telegraf prometheus input \<name\> url \<url\>

**Create a new prometheus input with a name identifier and a url.**
```

```{cfgcmd} set service monitoring telegraf prometheus input \<name\> insecure-skip-verify

**Allows the Prometheus metric endpoint to be insecure.**
```

### Prometheus client

The Prometheus client plugin is the Telegraf output plugin for exposing
metrics to Prometheus. For standalone Prometheus exporters, see the
{ref}`Prometheus <prometheus-exporters>` section.

```{cfgcmd} set service monitoring telegraf prometheus-client

**Enable the Prometheus client output plugin.**
```

Example:

```none
set service monitoring telegraf prometheus-client
```

```{cfgcmd} set service monitoring telegraf prometheus-client allow-from \<prefix\>

**Restrict access to the metrics endpoint to clients whose source
address is within the specified IPv4 or IPv6 prefix.**

Repeat the command to allow multiple prefixes.

When unset, the endpoint accepts queries from any IP address.
```

Example:

```none
set service monitoring telegraf prometheus-client allow-from 192.0.2.0/24
set service monitoring telegraf prometheus-client allow-from 2001:db8::/32
```

```{cfgcmd} set service monitoring telegraf prometheus-client authentication username \<username\>

**Configure the username for HTTP Basic authentication on the metrics
endpoint.**
```

Example:

```none
set service monitoring telegraf prometheus-client authentication username prometheus
```

```{cfgcmd} set service monitoring telegraf prometheus-client authentication password \<password\>

**Configure the password for HTTP Basic authentication on the metrics
endpoint.**

HTTP Basic authentication is enabled only when both `username` and
`password` are configured.
```

Example:

```none
set service monitoring telegraf prometheus-client authentication password mysecurepassword
```

```{cfgcmd} set service monitoring telegraf prometheus-client listen-address \<address\>

**Configure a local IP address on which the Prometheus client plugin
accepts incoming connections.**

When unset, the plugin accepts incoming connections on all local IP
addresses.
```

Example:

```none
set service monitoring telegraf prometheus-client listen-address 192.0.2.1
```

```{cfgcmd} set service monitoring telegraf prometheus-client metric-version \<1-2\>

**Configure the metric mapping version used to translate Telegraf
metrics to the Prometheus format.**

The default is 2.
```

Example:

```none
set service monitoring telegraf prometheus-client metric-version 1
```

```{cfgcmd} set service monitoring telegraf prometheus-client port \<1-65535\>

**Configure the TCP port on which the Prometheus client plugin accepts
incoming connections.**

The default is 9273.
```

Example:

```none
set service monitoring telegraf prometheus-client port 9274
```

After enabling the plugin, the metrics endpoint can be queried with
`curl`:

```none
vyos@r14:~$ curl --silent localhost:9273/metrics | egrep -v "#" | grep cpu_usage_system
cpu_usage_system{cpu="cpu-total",host="r14"} 0.20040080160320556
cpu_usage_system{cpu="cpu0",host="r14"} 0.17182130584191915
cpu_usage_system{cpu="cpu1",host="r14"} 0.22896393817971655
```

### Splunk

A configuration for this plugin is committable only when
`authentication token` and `url` are configured.

```{cfgcmd} set service monitoring telegraf splunk authentication insecure

**Disable TLS certificate chain and host name verification for
connections to the Splunk HTTP Event Collector.**
```

Example:

```none
set service monitoring telegraf splunk authentication insecure
```

```{cfgcmd} set service monitoring telegraf splunk authentication token \<token\>

**Configure the token used to authorize requests to the Splunk HTTP
Event Collector.**
```

Example:

```none
set service monitoring telegraf splunk authentication token xxxxf5b8-xxxx-452a-xxxx-43828911xxxx
```

```{cfgcmd} set service monitoring telegraf splunk url \<url\>

**Configure the URL of the Splunk HTTP Event Collector endpoint.**
```

Example:

```none
set service monitoring telegraf splunk url 'https://192.0.2.10:8088/services/collector'
```

### InfluxDB

A configuration for this plugin is committable only when
`authentication organization`, `authentication token`, and `url` are
configured.

```{cfgcmd} set service monitoring telegraf influxdb authentication organization \<organization\>

**Configure the name of the organization that owns the bucket on the
remote InfluxDB v2 server.**
```

Example:

```none
set service monitoring telegraf influxdb authentication organization vyos
```

```{cfgcmd} set service monitoring telegraf influxdb authentication token \<token\>

**Configure the API token used to authenticate to the remote InfluxDB
v2 server.**

The token must be in the standard InfluxDB v2 Base64-encoded format.
```

Example:

```none
set service monitoring telegraf influxdb authentication token 'ZAml9Uy5wrhA...=='
```

```{cfgcmd} set service monitoring telegraf influxdb bucket \<bucket\>

**Configure the name of the InfluxDB v2 bucket that receives metrics.**

The default is `main`.
```

Example:

```none
set service monitoring telegraf influxdb bucket bucket_vyos
```

```{cfgcmd} set service monitoring telegraf influxdb port \<1-65535\>

**Configure the TCP port of the remote InfluxDB v2 server.**

The default is 8086.
```

Example:

```none
set service monitoring telegraf influxdb port 8087
```

```{cfgcmd} set service monitoring telegraf influxdb url \<url\>

**Configure the URL of the remote InfluxDB v2 server.**

VyOS appends the configured port to this URL, so specify the URL
without a port number.
```

Example:

```none
set service monitoring telegraf influxdb url 'http://r1.influxdb2.local'
```

#### InfluxDB and TLS

The following options define how the router verifies the certificate of the
InfluxDB server and which client certificate the router presents to the server.
They apply only when the `url` starts with `https://`. If any `tls` option is
configured and the `url` does not start with `https://`, the commit fails.

For an `https://` url with no `tls` option configured, the router verifies the
certificate presented by the InfluxDB server against the router's trusted
{abbr}`CA (Certificate Authority)` certificates and does not present a client
certificate.

```{cfgcmd} set service monitoring telegraf influxdb tls ca-certificate \<name\>

**Configure the {abbr}`PKI (Public Key Infrastructure)` CA certificate that
the router uses to verify the certificate presented by the InfluxDB server.**

The router writes the specified CA certificate to
`/run/telegraf/certs/influxdb-ca.pem`.

The specified CA certificate must already be configured under `pki ca`, and
`tls insecure` must not be set. Otherwise, the commit fails.
```

Example:

```none
set service monitoring telegraf influxdb tls ca-certificate 'influx-ca'
```

```{cfgcmd} set service monitoring telegraf influxdb tls certificate \<name\>

**Configure the PKI certificate that the router presents to the InfluxDB server
as its client certificate.**

The specified certificate must already be configured under `pki certificate`
and include a private key that is not password protected. Otherwise, the commit
fails.

The router sends the client certificate together with the intermediate CA
certificates of the issuing chain that are configured under `pki ca`, including
the root CA certificate. To verify the client certificate, the server only
needs the root CA certificate among its trusted CA certificates.

The client certificate can be an
{abbr}`ACME (Automatic Certificate Management Environment)` certificate
configured under `pki certificate <name> acme`. When the router renews the ACME
certificate, the renewed certificate replaces the previous client certificate.
```

Example:

```none
set service monitoring telegraf influxdb tls certificate 'telegraf-client'
```

```{note}
The server can reject a client certificate whose Extended Key Usage extension
does not include `clientAuth` (TLS client authentication). Many public CAs,
including ACME CAs, no longer issue certificates with `clientAuth`. To avoid
this rejection, use a certificate that includes `clientAuth`, such as one
issued by a private CA.
```

```{cfgcmd} set service monitoring telegraf influxdb tls insecure

**Disable verification of the certificate presented by the InfluxDB server.**

The router still encrypts the connection, but accepts any certificate presented
by the InfluxDB server and any host name in that certificate. The router
therefore cannot detect a server that impersonates the InfluxDB server. Use
this option only for testing.

The `tls ca-certificate` option must not be set. Otherwise, the commit fails.
```

Example:

```none
set service monitoring telegraf influxdb tls insecure
```

```{cfgcmd} set service monitoring telegraf influxdb tls server-name \<fqdn\>

**Configure the InfluxDB server name that the router sends to the server and
verifies against the certificate presented by the server.**

When opening a connection to the InfluxDB server, the router sends the
InfluxDB server name so that a server hosting several names can present the
matching certificate.

If this option is not configured, the router uses the host name or IP address
in the `url` as the InfluxDB server name. The router does not send an IP
address to the server and verifies it against the IP addresses listed in the
certificate.

Use this option if the host name or IP address in the `url` does not match the
certificate presented by the InfluxDB server.
```

Example:

```none
set service monitoring telegraf influxdb tls server-name 'r1.influxdb2.local'
```

#### Examples

The following example configures Telegraf to write metrics to an
InfluxDB v2 server at `r1.influxdb2.local` on port 8087, storing them
in the `bucket_vyos` bucket of the `vyos` organization, authenticating
to the InfluxDB v2 server with the configured API token.

```none
set service monitoring telegraf influxdb authentication organization 'vyos'
set service monitoring telegraf influxdb authentication token 'ZAml9Uy5wrhA...=='
set service monitoring telegraf influxdb bucket 'bucket_vyos'
set service monitoring telegraf influxdb port '8087'
set service monitoring telegraf influxdb url 'http://r1.influxdb2.local'
```

##### TLS with server verification and client certificate

The following example configures the router to write metrics to an InfluxDB v2
server over HTTPS, verify the certificate presented by the server against the
CA certificate `influx-ca`, and present the client certificate
`telegraf-client` to the server.

For details on creating the CA certificate and the client certificate, see
{doc}`PKI </configuration/pki/index>`.

```none
set pki ca influx-ca certificate 'MIIDnTCCAoWgAwIBAgIU...'
set pki certificate telegraf-client certificate 'MIIDqDCCApCgAwIBAgIU...'
set pki certificate telegraf-client private key 'MIIEvQIBADANBgkqhkiG...'

set service monitoring telegraf influxdb authentication organization 'vyos'
set service monitoring telegraf influxdb authentication token 'ZAml9Uy5wrhA...=='
set service monitoring telegraf influxdb bucket 'bucket_vyos'
set service monitoring telegraf influxdb port '8443'
set service monitoring telegraf influxdb url 'https://r1.influxdb2.local'
set service monitoring telegraf influxdb tls ca-certificate 'influx-ca'
set service monitoring telegraf influxdb tls certificate 'telegraf-client'
```

### Loki

A configuration for this plugin is committable only when `url` is
configured.

```{cfgcmd} set service monitoring telegraf loki port \<1-65535\>

**Configure the TCP port of the remote Loki server.**

The default is 3100.
```

Example:

```none
set service monitoring telegraf loki port 3101
```

```{cfgcmd} set service monitoring telegraf loki url \<url\>

**Configure the URL of the remote Loki server.**

VyOS appends the configured port to the host part of this URL. If the
URL contains a path, the path is used as the endpoint of the Loki write
API.
```

Example:

```none
set service monitoring telegraf loki url 'http://192.0.2.20'
```

```{cfgcmd} set service monitoring telegraf loki authentication username \<username\>

**Configure the username for HTTP Basic authentication to the Loki
server.**
```

Example:

```none
set service monitoring telegraf loki authentication username loki
```

```{cfgcmd} set service monitoring telegraf loki authentication password \<password\>

**Configure the password for HTTP Basic authentication to the Loki
server.**

If either `username` or `password` is configured, both are required.
Otherwise, the commit fails.
```

Example:

```none
set service monitoring telegraf loki authentication password mysecurepassword
```

```{cfgcmd} set service monitoring telegraf loki metric-name-label \<label\>

**Configure the label used to identify log streams from the VyOS system
log in Loki.**

The default is `__name`.
```

Example:

```none
set service monitoring telegraf loki metric-name-label syslog
```

## Zabbix agent

VyOS can run the Zabbix agent 2 (`zabbix-agent2`) to report host metrics to a
Zabbix server. At least one `server` must be configured; without one the
commit fails with `Server is required!`.

```{cfgcmd} set service monitoring zabbix-agent server \<ipv4|ipv6|hostname\>

**Add a Zabbix server or proxy that performs passive checks.**

This option is mandatory and can be repeated. The addresses listed here are
also the only peers allowed to query the agent, so a missing entry makes the
agent refuse the connection.

IPv4 and IPv6 addresses as well as hostnames are accepted.
```

Example:

```none
set service monitoring zabbix-agent server 192.0.2.10
```

```{cfgcmd} set service monitoring zabbix-agent server-active \<ipv4|ipv6|hostname\>

**Add a Zabbix server or proxy for active checks.**

In active mode the agent connects to the server itself and requests the list
of items to monitor, which is required when the agent is not reachable from
the server. The command can be repeated.
```

Example:

```none
set service monitoring zabbix-agent server-active zabbix.example.com
```

```{cfgcmd} set service monitoring zabbix-agent server-active \<ipv4|ipv6|hostname\> port \<1-65535\>

**Configure the port of the active check server.**

If it is not set, the Zabbix default port 10051 is used.
```

```{cfgcmd} set service monitoring zabbix-agent listen-address \<ipv4|ipv6\>

**Bind the agent listening socket to the specified address.**

The command can be repeated to listen on several addresses. The default
value is `0.0.0.0`.
```

```{cfgcmd} set service monitoring zabbix-agent port \<1-65535\>

**Configure the agent listening port.**

The default value is 10050.
```

```{cfgcmd} set service monitoring zabbix-agent vrf \<name\>

**Run the agent inside the specified VRF.**

In a VRF, the agent reaches the Zabbix server through that routing table,
which is required when the management network is not in the default VRF.
```

```{cfgcmd} set service monitoring zabbix-agent host-name \<hostname\>

**Configure the hostname the agent reports to the server.**

The value must match the host name configured in Zabbix. If it is not
configured, the agent falls back to the system host name.
```

```{cfgcmd} set service monitoring zabbix-agent timeout \<1-30\>

**Configure the item processing timeout, in seconds.**

The default value is 3 seconds.
```

### Buffers

```{cfgcmd} set service monitoring zabbix-agent limits buffer-flush-interval \<1-3600\>

**Configure how long values may stay in the memory buffer, in seconds.**

The default value is 5 seconds.
```

```{cfgcmd} set service monitoring zabbix-agent limits buffer-size \<2-65535\>

**Configure the maximum number of values kept in the memory buffer.**

The default value is 100.
```

### Logging

```{cfgcmd} set service monitoring zabbix-agent log debug-level \<basic|critical|error|warning|debug|extended-debug\>

**Configure the log verbosity.**

The default value is `warning`.
```

```{cfgcmd} set service monitoring zabbix-agent log size \<0-1024\>

**Configure the maximum log file size in megabytes.**

The agent logs to `/var/log/zabbix/zabbix_agent2.log`. When the file reaches
this size, it is rotated. The default value is 0, which disables automatic
log rotation.
```

```{cfgcmd} set service monitoring zabbix-agent log remote-commands

**Log executed shell commands as warnings.**
```

### Pre-shared key authentication

```{cfgcmd} set service monitoring zabbix-agent authentication mode pre-shared-secret

**Enable pre-shared key authentication for the agent.**
```

```{cfgcmd} set service monitoring zabbix-agent authentication psk id \<text\>

**Configure the PSK identity.**

The identity is mandatory when `authentication mode pre-shared-secret` is
set.
```

```{cfgcmd} set service monitoring zabbix-agent authentication psk secret \<key\>

**Configure the pre-shared key.**

The key must be at least 16 bytes long, that is, at least 32 hexadecimal
characters, and is mandatory in `pre-shared-secret` mode.

The secret is written to `/run/zabbix/zabbix-agent2.psk` and is referenced
from the agent configuration file, not stored in it. Generate the key from a
random source, for example `openssl rand -hex 32`, and use the same key on
the server.

In this mode the generated configuration sets `TLSConnect=psk` and
`TLSAccept=psk`, so the agent only accepts connections protected with the
pre-shared key and rejects unencrypted ones.
```

### Additional configuration files

```{cfgcmd} set service monitoring zabbix-agent directory \<path\>

**Include the configuration files from the specified directory.**

Every file in the directory whose name ends in `.conf` is included in the
generated agent configuration, which allows using agent options that VyOS
does not expose in the CLI. A trailing slash is ignored.
```

### Generated files

The agent configuration is generated in `/run/zabbix/zabbix-agent2.conf`
and the service is started as `zabbix-agent2.service`.

### Example

Report metrics to a Zabbix server at `192.0.2.10`, connect to
`zabbix.example.com` for active checks, and authenticate the connection with
a pre-shared key:

```none
set service monitoring zabbix-agent server 192.0.2.10
set service monitoring zabbix-agent server-active zabbix.example.com
set service monitoring zabbix-agent host-name ROUTER-01
set service monitoring zabbix-agent authentication mode pre-shared-secret
set service monitoring zabbix-agent authentication psk id ROUTER-01
set service monitoring zabbix-agent authentication psk secret 0123456789abcdef0123456789abcdef
set service monitoring zabbix-agent log debug-level error
```

(prometheus-exporters)=

## Prometheus

In addition to the Telegraf `prometheus-client` output plugin, VyOS can
run the following standalone Prometheus exporters:

- Node Exporter
- FRR Exporter
- VPP Exporter
- Blackbox Exporter

### Node Exporter

Prometheus [node_exporter] exposes hardware and operating system
metrics such as CPU, memory, disk I/O, filesystem usage, and network
interface statistics.

```{cfgcmd} set service monitoring prometheus node-exporter listen-address \<address\>

**Configure a local IP address on which Node Exporter accepts incoming
connections.**

Repeat the command to configure multiple addresses.

When unset, Node Exporter accepts incoming connections on all local IP
addresses.
```

Example:

```none
set service monitoring prometheus node-exporter listen-address 192.0.2.1
```

```{cfgcmd} set service monitoring prometheus node-exporter port \<1-65535\>

**Configure the TCP port on which Node Exporter accepts incoming
connections.**

The default is 9100.
```

Example:

```none
set service monitoring prometheus node-exporter port 9101
```

```{cfgcmd} set service monitoring prometheus node-exporter vrf \<name\>

**Run Node Exporter in the specified VRF instance.**

The VRF must already be configured under `set vrf name <name>`.
```

Example:

```none
set service monitoring prometheus node-exporter vrf mgmt
```

```{cfgcmd} set service monitoring prometheus node-exporter collectors textfile

**Enable the Node Exporter textfile collector, which exports custom
metrics from files placed in `/run/node_exporter/collector`.**
```

Example:

```none
set service monitoring prometheus node-exporter collectors textfile
```

### FRR Exporter

The Prometheus [frr_exporter] exposes routing protocol metrics from
FRRouting (FRR). By default, the exporter collects metrics for BGP
(IPv4 and IPv6), OSPF, BFD, and the routing table. Use the options
below to enable additional metric collection or add extra labels to the
exported data.

```{cfgcmd} set service monitoring prometheus frr-exporter listen-address \<address\>

**Configure a local IP address on which FRR Exporter accepts incoming
connections.**

Repeat the command to configure multiple addresses.

When unset, FRR Exporter accepts incoming connections on all local IP
addresses.
```

Example:

```none
set service monitoring prometheus frr-exporter listen-address 192.0.2.1
```

```{cfgcmd} set service monitoring prometheus frr-exporter port \<1-65535\>

**Configure the TCP port on which FRR Exporter accepts incoming
connections.**

The default is 9342.
```

Example:

```none
set service monitoring prometheus frr-exporter port 9343
```

```{cfgcmd} set service monitoring prometheus frr-exporter vrf \<name\>

**Run FRR Exporter in the specified VRF instance.**

The VRF must already be configured under `set vrf name <name>`.
```

Example:

```none
set service monitoring prometheus frr-exporter vrf mgmt
```

#### BGP collector options

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp accept-filtered-prefixes

**Export the counts of accepted and filtered prefixes per BGP peer.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp accept-filtered-prefixes
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp advertised-prefixes

**Export the count of prefixes advertised to each BGP peer.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp advertised-prefixes
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp peer-description \<json | plain-text\>

**Add the BGP peer description as a label on that peer's metrics:**

- `json`: Parses the peer description as a JSON object and extracts the
  value of the `desc` key to use as the label.
- `plain-text`: Uses the unparsed peer description string as the label.

When unset, the peer description is not added as a label.
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp peer-description plain-text
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp peer-group

**Add the peer group name of a BGP peer as a label on that peer's
metrics.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp peer-group
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp peer-hostname

**Add the hostname of a BGP peer as a label on that peer's metrics.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp peer-hostname
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp peer-type

**Export the number of established BGP peers per type.**

The type is read from the `type` key of the JSON-formatted peer
description.
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp peer-type
```

#### Other collector options

```{cfgcmd} set service monitoring prometheus frr-exporter collector bgp-l2-vpn

**Export BGP L2VPN EVPN metrics.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector bgp-l2-vpn
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector pim

**Export {abbr}`PIM (Protocol Independent Multicast)` metrics.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector pim
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector ospf-instance \<1-65535\>

**Export metrics for the OSPF instance with the given ID.**

Repeat the command to export metrics for multiple OSPF instances.
```

Example:

```none
set service monitoring prometheus frr-exporter collector ospf-instance 100
set service monitoring prometheus frr-exporter collector ospf-instance 200
```

```{cfgcmd} set service monitoring prometheus frr-exporter collector detailed-routes

**Export a route count for each route type.**
```

Example:

```none
set service monitoring prometheus frr-exporter collector detailed-routes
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

Prometheus [blackbox_exporter] probes network endpoints and exposes the
probe results as metrics. VyOS supports the DNS and ICMP probes.

```{cfgcmd} set service monitoring prometheus blackbox-exporter listen-address \<address\>

**Configure a local IP address on which Blackbox Exporter accepts
incoming connections.**

Repeat the command to configure multiple addresses.

When unset, Blackbox Exporter accepts incoming connections on all local
IP addresses.
```

Example:

```none
set service monitoring prometheus blackbox-exporter listen-address 192.0.2.1
```

```{cfgcmd} set service monitoring prometheus blackbox-exporter port \<1-65535\>

**Configure the TCP port on which Blackbox Exporter accepts incoming
connections.**

The default is 9115.
```

Example:

```none
set service monitoring prometheus blackbox-exporter port 9116
```

```{cfgcmd} set service monitoring prometheus blackbox-exporter vrf \<name\>

**Run Blackbox Exporter in the specified VRF instance.**

The VRF must already be configured under `set vrf name <name>`.
```

Example:

```none
set service monitoring prometheus blackbox-exporter vrf mgmt
```

#### Blackbox Exporter modules

Blackbox Exporter probes are organized into named modules. A module
defines a probe type and its settings. Configure a DNS or ICMP module
with the commands below.

```{cfgcmd} set service monitoring prometheus blackbox-exporter modules dns name \<name\> query-name \<fqdn\>

**Configure the domain name that the specified DNS module queries.**

This setting is mandatory for every DNS module. Otherwise, the commit
fails.
```

Example:

```none
set service monitoring prometheus blackbox-exporter modules dns name my-dns-module query-name example.com
```

```{cfgcmd} set service monitoring prometheus blackbox-exporter modules dns name \<name\> query-type \<type\>

**Configure the DNS record type that the specified DNS module queries,
for example `A` or `AAAA`.**

The default is `ANY`.
```

Example:

```none
set service monitoring prometheus blackbox-exporter modules dns name my-dns-module query-type AAAA
```

The following options apply to both DNS and ICMP modules.

```{cfgcmd} set service monitoring prometheus blackbox-exporter modules \<dns | icmp\> name \<name\> preferred-ip-protocol \<ipv4 | ipv6\>

**Configure which IP protocol the module prefers when probing the
target.**

When unset, IPv6 is preferred.
```

Example:

```none
set service monitoring prometheus blackbox-exporter modules dns name my-dns-module preferred-ip-protocol ipv4
```

```{cfgcmd} set service monitoring prometheus blackbox-exporter modules \<dns | icmp\> name \<name\> ip-protocol-fallback

**Allow the module to fall back to the other IP protocol if the
preferred one is not usable.**

When unset, fallback is disabled.
```

Example:

```none
set service monitoring prometheus blackbox-exporter modules icmp name my-icmp-module ip-protocol-fallback
```

```{cfgcmd} set service monitoring prometheus blackbox-exporter modules \<dns | icmp\> name \<name\> timeout \<1-60\>

**Configure how long a single probe may run before it times out, in
seconds.**

The default is 5.
```

Example:

```none
set service monitoring prometheus blackbox-exporter modules dns name my-dns-module timeout 10
```

## Examples

### DNS module

The following example defines a DNS module named `dns4` that looks up
the `A` record for `vyos.io`, using IPv4 to reach the DNS server.

```none
set service monitoring prometheus blackbox-exporter modules dns name dns4 preferred-ip-protocol ipv4
set service monitoring prometheus blackbox-exporter modules dns name dns4 query-name vyos.io
set service monitoring prometheus blackbox-exporter modules dns name dns4 query-type A
```

### ICMP module

The following example defines an ICMP module named `ping6` that pings a
target over IPv6, falls back to IPv4 if IPv6 is not usable, and times
out after 3 seconds.

```none
set service monitoring prometheus blackbox-exporter modules icmp name ping6 preferred-ip-protocol ipv6
set service monitoring prometheus blackbox-exporter modules icmp name ping6 ip-protocol-fallback
set service monitoring prometheus blackbox-exporter modules icmp name ping6 timeout 3
```

% stop_vyoslinter

[azure-data-explorer]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/azure_data_explorer>
[blackbox_exporter]: <https://github.com/prometheus/blackbox_exporter>
[frr_exporter]: <https://github.com/tynany/frr_exporter>
[influxdb]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/influxdb_v2>
[loki]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/loki>
[node_exporter]: <https://github.com/prometheus/node_exporter>
[prometheus]: <https://github.com/influxdata/telegraf/tree/master/plugins/inputs/prometheus>
[prometheus-client]: <https://github.com/influxdata/telegraf/tree/master/plugins/outputs/prometheus_client>
[splunk]: <https://www.splunk.com/en_us/blog/it/splunk-metrics-via-telegraf.html>
[telegraf]: <https://github.com/influxdata/telegraf>
[vpp_exporter]: <https://github.com/FDio/vpp/blob/master/src/vpp/app/vpp_prometheus_export.c>

% start_vyoslinter
