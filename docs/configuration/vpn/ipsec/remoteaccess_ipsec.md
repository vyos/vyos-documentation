---
myst:
  html_meta:
    description: |
      Configure an IPsec IKEv2 remote-access VPN on VyOS. Covers certificates,
      client authentication, address pools, RADIUS, operation commands, and
      Windows client setup.
    keywords: ipsec, ikev2, remote-access, vpn, road-warrior, eap, radius
---

(remoteaccess-ipsec)=

# IPsec remote-access VPN

A remote-access VPN, also known as a road-warrior VPN, connects individual
client devices, such as laptops and phones, to a private network over an
untrusted network, such as the Internet. In VyOS, the router acts as the VPN
server: it accepts incoming client connections, authenticates clients, and
assigns them virtual IP addresses.

Remote-access connections use {abbr}`IKE (Internet Key Exchange)` version 2
(IKEv2). IKEv2 supports MOBIKE, which lets a client change its IP address, for
example, when it moves from Wi-Fi to a mobile network, without re-establishing
the connection.

For the IPsec concepts used on this page, see
{ref}`IPsec general information <ipsec_general>`.

## Configuration

### Authentication

During IKEv2 setup, the router and connecting clients authenticate each other.
Configure how the router authenticates to clients with `server-mode`, and how
clients authenticate to the router with `client-mode`. The selected modes
determine which certificates are needed for authentication.

#### CA certificates

CA certificates are needed for both server authentication (`server-mode x509`)
and client authentication (`client-mode eap-tls` or `client-mode x509`).
Configure the CA certificate that signed the router's X.509 certificate and the
CA certificates that signed the clients' X.509 certificates.

When `server-mode` is set to `x509`, install the CA certificate that signed
the router's X.509 certificate on each client.

Let's assume you want to name your certificate authority `ca_root`
(the name is arbitrary and you are free to use any name in your setup).

To generate a CA certificate, run the following command in configuration mode:

```none
run generate pki ca install ca_root
```

The command prompts for the certificate details. Press Enter to accept the
default value. The router adds the CA certificate to the `pki` configuration as
`ca_root`.

One CA certificate can sign both the router's certificate and the clients'
certificates. To use a separate CA certificate for the clients' certificates,
generate it with the same command under another name, or import an existing
one with `import pki ca <name> file <path>`.

Configure the CA certificates with `authentication x509 ca-certificate`.

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication x509 ca-certificate \<name\>

**Configure the X.509 CA certificate of the specified remote-access
connection.**

Repeat the command to configure multiple CA certificates.

With `server-mode x509`, at least one X.509 CA certificate is required. Each
X.509 CA certificate must be configured with `pki ca <name> certificate`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication x509 ca-certificate ca_root
```

#### Server authentication

The router authenticates to clients using either an X.509 certificate or a
pre-shared secret.

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication server-mode \<x509 | pre-shared-secret\>

**Configure the server authentication method of the specified remote-access
connection.**

Available values are:

- `x509`: The router authenticates with an X.509 certificate.
- `pre-shared-secret`: The router authenticates with a pre-shared secret.

The default is `x509`.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication server-mode x509
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication local-id \<id\>

**Configure the local ID of the specified remote-access connection.**

The router sends this ID to clients during IKE authentication to identify
itself.

If not set, the ID depends on `server-mode`:

- `x509`: The ID is taken from the router's X.509 certificate.
- `pre-shared-secret`: The ID is the `local-address` of the connection.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication local-id vpn.example.com
```

##### X.509 certificate

To generate the router's X.509 certificate signed by the CA certificate
`ca_root`, run the following command in configuration mode:

```none
run generate pki certificate sign ca_root install server_cert
```

The command prompts for the certificate details. Press Enter to accept the
default value. Enter the DNS name of the VPN server as the common name, for
example `vpn.example.com`. The router adds the certificate and its private key
to the `pki` configuration as `server_cert`. Configure this name with
`authentication x509 certificate`.

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication x509 certificate \<name\>

**Configure the X.509 certificate that the router uses to authenticate to
clients of the specified remote-access connection.**

The private key of this certificate must not be password-protected, because
IPsec remote-access connections cannot use such keys.

With `server-mode x509`, a certificate is required. The certificate and its
private key must be configured with `pki certificate <name> certificate` and
`pki certificate <name> private key`. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication x509 certificate server_cert
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication always-send-cert

**Always send the router's X.509 certificate to clients of the specified
remote-access connection.**

Applies only to connections with `server-mode x509`.

By default, the router sends its X.509 certificate during IKE authentication
only if the client requests it. With this option, the router sends its X.509
certificate regardless of whether the client requests it.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication always-send-cert
```

##### Pre-shared secret

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication pre-shared-secret \<secret\>

**Configure the pre-shared secret that the router uses to authenticate to
clients of the specified remote-access connection.**

With `server-mode pre-shared-secret`, a pre-shared secret is required.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication pre-shared-secret MySecretKey
```

#### Client authentication

Clients can authenticate to the router with a username and password, through a
RADIUS server, or with X.509 certificates verified with or without
{abbr}`EAP (Extensible Authentication Protocol)`.

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication client-mode \<eap-mschapv2 | eap-tls | eap-radius | x509\>

**Configure the client authentication method of the specified remote-access
connection.**

Available values are:

- `eap-mschapv2`: Clients authenticate with a username and password configured
  with `authentication local-users`.
- `eap-tls`: Clients authenticate with an X.509 certificate, using EAP.
- `eap-radius`: A RADIUS server authenticates clients.
- `x509`: Clients authenticate with an X.509 certificate, without EAP.

The default is `eap-mschapv2`.

With `eap-radius`, at least one `vpn ipsec remote-access radius server` is
required. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication client-mode eap-mschapv2
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication eap-id \<id\>

**Configure the client EAP ID of the specified remote-access connection.**

Applies only to connections with `client-mode eap-mschapv2`, `eap-tls`, or
`eap-radius`.

During EAP authentication, the router requests an EAP ID from each client and
accepts the client only if the ID matches this value. With `any`, each client
can present a different EAP ID. A fixed ID applies to all clients of the
connection. The ID can be 1 to 64 characters long and can contain any ASCII
character.

The default is `any`.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication eap-id client1
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication local-users username \<username\> password \<password\>

**Configure a client username and password for the specified remote-access
connection.**

Applies only to connections with `client-mode eap-mschapv2`.

The username is the EAP ID that the client presents.

Repeat the command to configure credentials for multiple clients.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication local-users username user1 password UserPassword
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication local-users username \<username\> disable

**Disable the specified client username for the specified remote-access
connection.**

Applies only to connections with `client-mode eap-mschapv2`.

The router ignores this username and its password during client
authentication.
````

Example:

```none
set vpn ipsec remote-access connection rw authentication local-users username user1 disable
```

### Connection settings

The connection name must start with a letter, be at least two characters long,
and can contain letters, digits, hyphens, and underscores.

````{cfgcmd} set vpn ipsec remote-access connection \<name\> description \<description\>

**Configure the description of the specified remote-access connection.**
````

Example:

```none
set vpn ipsec remote-access connection rw description 'Employee VPN'
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> disable

**Disable the specified remote-access connection without deleting its
configuration.**
````

Example:

```none
set vpn ipsec remote-access connection rw disable
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> esp-group \<name\>

**Assign an ESP group to the specified remote-access connection.**

The ESP group must exist. A remote-access connection requires an ESP group.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw esp-group ESP-GROUP
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> ike-group \<name\>

**Assign an IKE group to the specified remote-access connection.**

This option is required for every remote-access connection.

The specified IKE group must exist and use `key-exchange ikev2`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw ike-group IKE-GROUP
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> local-address \<address | any\>

**Configure the router's IP address for the specified remote-access
connection.**

The router accepts connections from clients on this address. With `any`, the
router accepts connections on any local address.

If the router is behind NAT, set this option the local address of the router's interface, not
the public NAT address.

A remote-access connection requires `local-address` or `dhcp-interface`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw local-address 192.0.2.1
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> dhcp-interface \<interface\>

**Configure the router's DHCP interface for the specified remote-access
connection.**

The router accepts connections from clients on the address that this interface
receives through DHCP. If the interface has not received an address, the
router skips the connection.

The interface must be configured to obtain its address through DHCP. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw dhcp-interface eth0
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> local prefix \<prefix\>

**Configure the local prefix of the specified remote-access connection.**

The router secures traffic only between this prefix and the clients, in both
directions.

Repeat the command to configure multiple prefixes.

If not set, the prefixes are `0.0.0.0/0` and `::/0`, allowing all IPv4 and IPv6
traffic through the tunnel.
````

Example:

```none
set vpn ipsec remote-access connection rw local prefix 192.0.2.0/24
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> local port \<1-65535\>

**Configure the local port of the specified remote-access connection.**

The router secures traffic only on this local port. If not set, the router
secures traffic on any local port.
````

Example:

```none
set vpn ipsec remote-access connection rw local port 443
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> timeout \<0-86400\>

**Configure the inactivity timeout of the specified remote-access connection,
in seconds.**

If no data is transmitted over a client's connection during this time, the
router closes it. The value 0 disables the inactivity check.

The default is 28800.
````

Example:

```none
set vpn ipsec remote-access connection rw timeout 3600
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> pool \<name | dhcp | radius\>

**Assign an address pool to the specified remote-access connection.**

The router assigns a virtual IP address to each client from this pool.
Available values are:

- A pool name: The router assigns addresses from the predefined pool with this
  name.
- `dhcp`: The router forwards requests for virtual IP addresses to the DHCP
  server configured with `vpn ipsec remote-access dhcp server`.
- `radius`: The router forwards requests for virtual IP addresses to a RADIUS
  server.

Repeat the command to configure multiple predefined pools.

A predefined pool must exist. With `dhcp`, a DHCP server is required. With
`radius`, `client-mode eap-radius` and at least one
`vpn ipsec remote-access radius server` are required. Do not combine `dhcp` or
`radius` with another pool. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw pool POOL-1
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> bind \<interface\>

**Assign a {abbr}`VTI (Virtual Tunnel Interface)` to the specified
remote-access connection.**

The VTI stays up regardless of whether clients are connected.

The VTI must exist. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection rw bind vti1
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> replay-window \<0-2040\>

**Configure the replay window size of the specified remote-access connection,
in packets.**

The window is the number of packets that can arrive out of order and still be
accepted.

For example, with a window of `32`, if packet `100` is the highest sequence
number received, packets `69` through `99` are still accepted if they arrive
late, while packets `68` and lower are dropped. Duplicate packets are also
dropped. The value 0 disables replay protection.

The default is 32.
````

Example:

```none
set vpn ipsec remote-access connection rw replay-window 64
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> unique \<never | keep | replace\>

**Configure how the router handles multiple IKE SAs from the same client of
the specified remote-access connection.**

Available values are:

- `never`: The router allows multiple IKE SAs from the client.
- `keep`: The router rejects a new IKE SA if the client already has an active
  one.
- `replace`: The router deletes the active IKE SA when the client establishes a
  new one.

If not set, the router deletes the previous IKE SAs only when the client
indicates that it has lost them, for example after a reboot.
````

Example:

```none
set vpn ipsec remote-access connection rw unique replace
```

(remoteaccess-ipsec-pools)=

### Address pools

An address pool defines an IP prefix or range from which the router assigns
virtual IP addresses to clients. Assign a pool to a connection with `pool`.

````{cfgcmd} set vpn ipsec remote-access pool \<name\> prefix \<prefix\>

**Configure the IPv4 or IPv6 prefix of the specified address pool.**

The router assigns virtual IP addresses to clients from this prefix.

The prefix must not overlap the prefix or range of another pool.

A pool requires either `prefix` or `range`. Do not set both. Otherwise, the
commit fails.
````

Example:

```none
set vpn ipsec remote-access pool POOL-1 prefix 203.0.113.0/24
```

````{cfgcmd} set vpn ipsec remote-access pool \<name\> range start \<address\>

**Configure the first IPv4 or IPv6 address of the range of the specified
address pool.**

The router assigns virtual IP addresses to clients from the range that starts
at this address and ends at `range stop`.

The range must not overlap the prefix or range of another pool.

A range requires both `range start` and `range stop`. Do not set both `prefix`
and `range` in the same pool. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access pool POOL-2 range start 203.0.113.10
```

````{cfgcmd} set vpn ipsec remote-access pool \<name\> range stop \<address\>

**Configure the last IPv4 or IPv6 address of the range of the specified address
pool.**

The router assigns virtual IP addresses to clients from the range that starts
at `range start` and ends at this address.

The range must not overlap the prefix or range of another pool.

A range requires both `range start` and `range stop`. The address must be of
the same address family as `range start` and not lower than it. Otherwise, the
commit fails.
````

Example:

```none
set vpn ipsec remote-access pool POOL-2 range stop 203.0.113.100
```

````{cfgcmd} set vpn ipsec remote-access pool \<name\> name-server \<address\>

**Configure the name server address of the specified address pool.**

The router sends this address to clients, together with a virtual IP address
from this pool, as the address of a DNS server.

Repeat the command to configure a second name server.

A pool can have up to two name servers. Their addresses must be of the same
address family as the prefix or range of the pool. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access pool POOL-1 name-server 192.0.2.53
```

````{cfgcmd} set vpn ipsec remote-access pool \<name\> exclude \<prefix\>

**Configure an IPv4 or IPv6 prefix to exclude from the VPN for the
specified address pool.**

The router sends this prefix to clients, together with a virtual IP address
from this pool, so that clients can exclude traffic to this prefix from the VPN.

Repeat the command to configure multiple prefixes.

The prefix must be of the same address family as the prefix or range of the
pool. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access pool POOL-1 exclude 192.168.10.0/24
```

### RADIUS

A RADIUS server authenticates clients with `client-mode eap-radius` and can
assign virtual IP addresses to them with `pool radius`.

````{cfgcmd} set vpn ipsec remote-access radius server \<address\> key \<key\>

**Configure the shared secret key of the specified RADIUS server.**

Configure the same key on the RADIUS server.

The key can be 1 to 128 characters long and can contain any ASCII character.

A RADIUS server requires a key. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access radius server 192.0.2.10 key MyRadiusKey
```

````{cfgcmd} set vpn ipsec remote-access radius server \<address\> port \<1-65535\>

**Configure the port of the specified RADIUS server.**

The router sends RADIUS authentication requests to this port.

The default is 1812.
````

Example:

```none
set vpn ipsec remote-access radius server 192.0.2.10 port 1645
```

````{cfgcmd} set vpn ipsec remote-access radius server \<address\> disable

**Disable the specified RADIUS server without deleting its configuration.**
````

Example:

```none
set vpn ipsec remote-access radius server 192.0.2.10 disable
```

````{cfgcmd} set vpn ipsec remote-access radius nas-identifier \<identifier\>

**Configure the NAS-Identifier attribute that the router sends to RADIUS
servers.**

The router includes this attribute in RADIUS messages to all RADIUS servers.

The default is `strongSwan`.
````

Example:

```none
set vpn ipsec remote-access radius nas-identifier VYOS-VPN
```

````{cfgcmd} set vpn ipsec remote-access radius timeout \<1-240\>

**Configure the timeout of RADIUS requests, in seconds.**

If a RADIUS server does not respond within this time, the router retransmits
the request.

The default is 2.
````

Example:

```none
set vpn ipsec remote-access radius timeout 5
```

### DHCP address allocation

````{cfgcmd} set vpn ipsec remote-access dhcp server \<address\>

**Configure the IPv4 address of the DHCP server that provides virtual IP
addresses to clients.**

Applies only to connections with `pool dhcp`.

With `pool dhcp`, a DHCP server is required. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access dhcp server 192.0.2.67
```

````{cfgcmd} set vpn ipsec remote-access dhcp interface \<interface\>

**Configure the interface that the router uses to communicate with the DHCP
server.**

Applies only to connections with `pool dhcp`.

If not set, the router sends DHCP requests through the interface that its
routing table selects for the DHCP server address.
````

Example:

```none
set vpn ipsec remote-access dhcp interface eth1
```

## Operation

````{opcmd} show vpn ipsec remote-access summary

Show all currently connected clients.

Applies only to clients that authenticate with EAP.
````

````{opcmd} show vpn ipsec remote-access detail

Show the IKE and IPsec parameters of each currently connected client.

Applies only to clients that authenticate with EAP.
````

````{opcmd} show vpn ipsec remote-access connection-id \<id\>

Show the IKE and IPsec parameters of the client with the specified connection
ID.

Applies only to clients that authenticate with EAP.
````

````{opcmd} show vpn ipsec remote-access username \<username\>

Show the IKE and IPsec parameters of the client with the specified username.

Applies only to clients that authenticate with EAP.
````

````{opcmd} reset vpn ipsec remote-access all

Disconnect the currently connected clients.

Applies only to clients that authenticate with EAP.
````

````{opcmd} reset vpn ipsec remote-access user \<username\>

Disconnect the client with the specified username.

Applies only to clients that authenticate with EAP.
````

````{opcmd} generate ipsec profile ios-remote-access \<connection\> remote \<address\> [name \<name\>] [profile \<profile\>]

Generate a VPN configuration profile for iOS and iPadOS clients.

Applies only to connections with `server-mode x509`.

The profile configures the VPN connection and installs the CA certificates that
the device uses to authenticate the router.

The command prompts for the IKE and ESP proposals that the device supports and
prints the profile. Save the profile as `vyos.mobileconfig` and send it to the
device.

Arguments:

- `<connection>`: The remote-access connection that the profile configures.
- `remote <address>`: The IP address or fully qualified domain name of the
  router that the device connects to.
- `name <name>`: The name of the VPN connection on the device. The default is
  `VyOS IKEv2 VPN`.
- `profile <profile>`: The name of the profile on the device. The default is
  `VyOS IKEv2 Profile`.
````

````{opcmd} generate ipsec profile windows-remote-access \<connection\> remote \<address\> [name \<name\>]

Generate a PowerShell script that configures the VPN connection on Windows
clients.

The command prompts for the IKE and ESP proposals that the device supports and
prints the script. Run the script in PowerShell on the device. The script
replaces an existing VPN connection with the same name.

Arguments:

- `<connection>`: The remote-access connection that the script configures.
- `remote <address>`: The IP address or fully qualified domain name of the
  router that the device connects to.
- `name <name>`: The name of the VPN connection on the device. The default is
  `VyOS IKEv2 VPN`.
````

## Example

### Remote-access connection for Windows clients

The following example configures the remote-access connection `rw` for clients
that authenticate with a username and password. The CA certificate `ca_root`
and the router's X.509 certificate `server_cert` must exist in the `pki`
configuration. Clients must support the ciphers and integrity algorithms in the
ESP and IKE groups. The supported algorithms vary by operating system.

#### Router configuration

```none
set vpn ipsec esp-group ESP-RW lifetime '3600'
set vpn ipsec esp-group ESP-RW pfs 'disable'
set vpn ipsec esp-group ESP-RW proposal 10 encryption 'aes128gcm128'
set vpn ipsec esp-group ESP-RW proposal 10 hash 'sha256'
set vpn ipsec ike-group IKE-RW key-exchange 'ikev2'
set vpn ipsec ike-group IKE-RW lifetime '7200'
set vpn ipsec ike-group IKE-RW proposal 10 dh-group '14'
set vpn ipsec ike-group IKE-RW proposal 10 encryption 'aes128gcm128'
set vpn ipsec ike-group IKE-RW proposal 10 hash 'sha256'
set vpn ipsec remote-access pool ra-rw-ipv4 name-server '192.0.2.1'
set vpn ipsec remote-access pool ra-rw-ipv4 prefix '192.0.2.128/25'
set vpn ipsec remote-access pool ra-rw-ipv6 name-server '2001:db8:1000::1'
set vpn ipsec remote-access pool ra-rw-ipv6 prefix '2001:db8:2000::/64'
set vpn ipsec remote-access connection rw authentication server-mode 'x509'
set vpn ipsec remote-access connection rw authentication x509 ca-certificate 'ca_root'
set vpn ipsec remote-access connection rw authentication x509 certificate 'server_cert'
set vpn ipsec remote-access connection rw esp-group 'ESP-RW'
set vpn ipsec remote-access connection rw ike-group 'IKE-RW'
set vpn ipsec remote-access connection rw local-address '192.0.2.1'
set vpn ipsec remote-access connection rw pool 'ra-rw-ipv4'
set vpn ipsec remote-access connection rw pool 'ra-rw-ipv6'
set vpn ipsec remote-access connection rw authentication client-mode 'eap-mschapv2'
set vpn ipsec remote-access connection rw authentication local-users username vyos password 'vyos'
set vpn ipsec remote-access connection rw authentication always-send-cert
```

Commit the configuration. The commands in the next section are operational
commands. In configuration mode, run them with the `run` prefix.

#### Client configuration

Most operating systems include a client for IPsec IKEv2 VPN connections. Others
may require a client app or add-on package. This section shows how to configure
the built-in IPsec IKEv2 client on Windows for the `rw` remote-access
connection.

Before configuring the client, install the CA certificate that signed the
router's X.509 certificate into the trusted root certification authorities
store on the Windows device. To display the CA certificate on the router, run
`show pki ca <name> pem`.

Generate a PowerShell script that configures the client for the `rw`
remote-access connection with the following command on the router:

```none
generate ipsec profile windows-remote-access rw remote vpn.example.com
```

The `remote` argument is the server name that the Windows client connects to and
that Windows verifies against the router's X.509 certificate. The name must be
the common name or a subject alternative name of the certificate, and a DNS
record must map it to the address of the router.

To configure the client, run the script in PowerShell on the Windows device. To
connect to the router, start the VPN connection that the script creates and
enter the username and password configured with `authentication local-users`.

#### Verification

To check that the client is connected, run on the router:

```none
show vpn ipsec remote-access summary
```

The output lists the client with its username and the virtual IP address
assigned from the address pool.
