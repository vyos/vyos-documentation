---
myst:
  html_meta:
    description: |
      Configure an IPsec site-to-site VPN on VyOS to secure traffic between
      two networks over an untrusted network. Covers policy-based and
      route-based tunnels, peer authentication, roles, and operation.
    keywords: ipsec, site-to-site, vpn, policy-based, route-based, vti, tunnel
---

(site2site-ipsec)=

# IPsec site-to-site VPN

A site-to-site VPN connects two networks over an untrusted network, such as the
Internet. IPsec secures traffic between the networks. The two routers act as
IPsec peers: they negotiate cryptographic keys and security parameters and apply
them to traffic. The secured connection between the peers is called a
**tunnel**. The peers can have multiple tunnels, each securing different
traffic.

For the IPsec concepts used on this page, see
{ref}`IPsec general information <ipsec_general>`.

VyOS supports two types of site-to-site VPN: **policy-based** and
**route-based**.

## Site-to-site VPN types

- **Policy-based VPN:** Each tunnel defines traffic matching criteria
  such as remote and local prefix, protocol, or port.
  When a packet matches tunnel criteria, the router encrypts, authenticates,
  and forwards the packet to the peer.
  Each tunnel has its own IPsec {abbr}`SA (Security Association)`, and
  the router resets or renews each SA without affecting the other tunnels
  between the peers.

- **Route-based VPN:** Sends traffic between the peers through a
  {abbr}`VTI (Virtual Tunnel Interface)`. When the routing table directs an
  outbound packet to the VTI, the router encrypts, authenticates, and
  forwards the packet to the peer. All traffic over the VTI shares a single
  IPsec SA, except with `split-by-family`, which uses one SA per address family.
  Adding or removing routes to the VTI changes which traffic is secured between
  the peers, without modifying the IPsec configuration.

:::{note}
If both `tunnel` and `vti` are configured on a peer, the router secures only
the packets that are routed to the VTI, have a source address that matches a
local prefix of a tunnel, and have a destination address that matches a
remote prefix of the same tunnel. The router uses the ESP group of that tunnel
for these packets.
:::

## Matching peer parameters

For both policy-based and route-based VPNs, the following parameters must
match on both peers so that they can establish a tunnel:

{abbr}`IKE (Internet Key Exchange)` SA:

- IKE version
- Authentication method
- Encryption algorithm
- Integrity algorithm
- {abbr}`DH (Diffie-Hellman)` group
- {abbr}`PRF (Pseudo-Random Function)`

IPsec SA:

- Encryption algorithm
- Integrity algorithm
- {abbr}`PFS (Perfect Forward Secrecy)`
- Encapsulation mode
- Local and remote prefixes: The local prefix of each peer must be the remote
  prefix of the other peer. In a route-based VPN, the prefixes are configured
  with `vti traffic-selector` and default to `0.0.0.0/0` and `::/0`.
  
## Initiator and responder

To establish a tunnel, one peer acts as the **initiator** and the other acts as
the **responder**:

- **Initiator:** Starts the IKE negotiation to establish the tunnel.
- **Responder:** Waits for and responds to IKE requests from the peer.

If both peers have static, globally-reachable IP addresses, either peer can be an initiator.
If one peer is behind NAT or uses a
dynamic IP address, configure that peer as the initiator and the peer with a
static IP address as the responder.

With the following options, the initiator establishes the tunnel on commit and
at boot, and re-establishes it if the responder closes the tunnel or stops
responding:

| Option                                   | Initiator  | Responder |
|------------------------------------------|------------|-----------|
| `connection-type`                        | `initiate` | `none`    |
| `ike-group` `close-action`               | `start`    | `none`    |
| `ike-group` `dead-peer-detection action` | `restart`  | `clear`   |

The following flow chart shows which `close-action` to configure on a peer,
depending on its `connection-type` and on the `connection-type` and
`close-action` of the other peer.

```{figure} /_static/images/IPSec_close_action_settings.webp
:alt: Recommended close-action combinations for initiator and responder
```

## Configuration

The IKE group, ESP group, pre-shared keys, and post-quantum pre-shared keys for
a site-to-site peer are configured as described in
{ref}`IPsec general information <ipsec_general>`.

### Authentication

During IKE authentication, the router and the peer authenticate each other.
Configure the authentication method with `authentication mode`. The selected
mode determines which keys or certificates are needed for authentication.

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication mode \<pre-shared-secret | rsa | x509\>

**Configure the authentication method of the specified site-to-site peer.**

Available values are:

- `pre-shared-secret`: The router authenticates the peer with a pre-shared key.
- `rsa`: The router authenticates the peer with RSA keys.
- `x509`: The router authenticates the peer with X.509 certificates.

A peer requires an authentication method. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication mode pre-shared-secret
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication local-id \<id\>

**Configure the local ID of the specified site-to-site peer.**

The router sends this ID during IKE authentication to identify itself to the
peer.

If not set, the ID depends on `authentication mode`:

- `pre-shared-secret`: the ID is the IP address the router uses to connect to
  the peer.
- `rsa`: the ID is taken from the router's RSA key.
- `x509`: the ID is taken from the router's X.509 certificate.

If `authentication remote-id` is configured on the peer, it must match this ID.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication local-id 192.0.2.1
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication remote-id \<id\>

**Configure the remote ID of the specified site-to-site peer.**

The router authenticates the peer only if the ID that the peer sends during IKE
authentication matches this ID. The default is `%any`, which matches any ID.

If `authentication local-id` is configured on the peer, this ID must match it.
If `authentication local-id` is not configured on the peer, this ID must match
the ID that the peer uses by default, which depends on the peer's
`authentication mode`.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication remote-id 192.0.2.2
```

#### Pre-shared secret

Configure the pre-shared secret with `vpn ipsec authentication psk`, as
described in {ref}`IPsec general information <ipsec_general>`.

#### RSA keys

For RSA authentication, each peer needs an RSA private key, an RSA public key,
and the RSA public key of the other peer.

During IKE authentication, the router signs data with its RSA private key, which
stays on the router, and sends the signature to the peer. The peer
authenticates the router by verifying the signature with the router's RSA
public key.

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication rsa local-key \<key\>

**Configure the private RSA key that the router uses to authenticate to
the specified site-to-site peer.**

The private key must be configured with `pki key-pair <key> private key`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication rsa local-key LOCAL-KEY
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication rsa passphrase \<passphrase\>

**Configure the passphrase of the private RSA key that the router uses to
authenticate to the specified site-to-site peer.**

The router uses the passphrase to decrypt the private key specified in
`authentication rsa local-key`. Set the passphrase only if the private key is
password-protected.

The passphrase must match the one used to protect the private key. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication rsa passphrase MyPassphrase
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication rsa remote-key \<key\>

**Configure the public RSA key that the router uses to authenticate the
specified site-to-site peer.**

This is the public key the peer provides. It matches the peer's private key.

The public key must be configured with `pki key-pair <key> public key`.

Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication rsa remote-key REMOTE-KEY
```

#### X.509 certificates

For X.509 authentication, each peer needs an X.509 certificate, the
certificate's private key, the X.509 certificate shared by the other peer, and
the CA certificate for verifying the shared X.509 certificate.

During IKE authentication, the router signs data with its X.509 certificate's
private key, which stays on the router, and sends the signature and its X.509
certificate to the peer. The peer authenticates the router by verifying the
router's X.509 certificate with the CA certificate and the signature with the
public key in the router's X.509 certificate.

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication x509 certificate \<name\>

**Configure the X.509 certificate that the router uses to authenticate to the
specified site-to-site peer.**

With `authentication mode x509`, a certificate is required. The certificate and
its private key must be configured with `pki certificate <name> certificate` and
`pki certificate <name> private key`. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication x509 certificate LOCAL-CERT
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication x509 passphrase \<passphrase\>

**Configure the passphrase of the private key of the X.509 certificate that the
router uses to authenticate to the specified site-to-site peer.**

Configure the passphrase only if the private key is password-protected.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication x509 passphrase MyPassphrase
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication x509 ca-certificate \<name\>

**Configure the CA certificate that the router uses to verify the X.509
certificate of the specified site-to-site peer.**

Repeat the command to trust the certificates of multiple CAs.

:::{note}
The router accepts certificates issued by any CA configured under `vpn ipsec`,
including CAs assigned to other peers or connections. To restrict which
certificate is accepted, set `authentication remote-id` to match an ID in the
peer's certificate.
:::

With `authentication mode x509`, at least one CA certificate is required, and
each CA certificate must be configured with `pki ca <name> certificate`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication x509 ca-certificate CA-1
```

### Peer settings

The peer name can contain letters, digits, hyphens, underscores, `@`, and `|`.
Other characters, including dots and colons, are not allowed. The router does
not initiate the connection to a peer whose name begins with `@`.

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> description \<description\>

**Configure the description of the specified site-to-site peer.**
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 description "Branch office"
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> disable

**Disable the specified site-to-site peer without deleting its configuration.**
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 disable
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> remote-address \<address\>

**Configure the IP address or the fully qualified domain name of the specified
site-to-site peer.**

The router uses this address to connect to the peer and to accept connections
from it. With `any`, the router accepts connections from any address.

Repeat the command to configure multiple addresses.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 remote-address 192.0.2.2
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> local-address \<address\>

**Configure the router's IP address for the specified site-to-site peer.**

The router connects to the peer from this address and accepts connections from
the peer on it. With `any`, the router uses any address present on the system.

A site-to-site peer requires `local-address` or `dhcp-interface`. Otherwise, the
commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 local-address 192.0.2.1
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> dhcp-interface \<interface\>

**Configure the router's DHCP interface for the specified site-to-site peer.**

The router uses the address that this interface receives through DHCP as its IP
address for the peer.

The interface must be configured to obtain its address through DHCP. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 dhcp-interface eth0
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> virtual-address \<address\>

**Configure a virtual IP address that the router requests from the specified
site-to-site peer.**

Applies only to peers with `connection-type initiate` or `trap`.

The peer assigns an address to the router in response to this request. The
peer can assign a different address than requested or none. If a tunnel has no
`local prefix`, the tunnel secures traffic from the assigned address.

With `0.0.0.0` or `::`, the router requests any IPv4 or IPv6 address. With any
other address, the router requests that address.

Repeat the command to configure multiple addresses.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 virtual-address 0.0.0.0
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> ike-group \<name\>

**Assign an IKE group to the specified site-to-site peer.**

The IKE group must exist. A site-to-site peer requires an IKE group. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 ike-group IKE-GROUP
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> connection-type \<initiate | trap | none\>

**Configure the connection type of the specified site-to-site peer.**

Available values are:

- `initiate`: The router initiates the connection to the peer after the commit
  and at boot.
- `trap`: The router initiates the connection when it receives traffic destined
  for the peer.
- `none`: The router does not initiate the connection and waits for the peer
  to initiate it.

The default is `initiate`.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 connection-type none
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> default-esp-group \<name\>

**Configure the default ESP group of the specified site-to-site peer.**

A tunnel or the VTI uses this ESP group to secure traffic to the peer if no
`esp-group` is configured for that tunnel or VTI.

Each tunnel requires an ESP group, either its own or the default one, and the
group must exist. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 default-esp-group ESP-GROUP
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> force-udp-encapsulation

**Force UDP encapsulation of the ESP traffic of the specified site-to-site
peer.**

By default, the router encapsulates ESP packets in UDP only if it detects a NAT
device between the router and the peer. With this setting, the router always
encapsulates them.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 force-udp-encapsulation
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> ikev2-reauth \<yes | no | inherit\>

**Configure whether the router reauthenticates the specified site-to-site peer
when the IKE SA lifetime expires.**

Applies only to IKEv2 connections. The router reauthenticates the peer only if
the peer has `connection-type initiate`.

Available values are:

- `yes`: The router reauthenticates the peer.
- `no`: The router does not reauthenticate the peer.
- `inherit`: The router uses the `ikev2-reauth` setting of the IKE group
  assigned to the peer.

If not set, the router does not reauthenticate the peer, even if the IKE group
has `ikev2-reauth` set.

The peer's IKE group must use `key-exchange ikev2` in either of these cases:

- This option is set to `yes`.
- This option is set to `inherit`, and the peer's IKE group has `ikev2-reauth`
  set.

Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 ikev2-reauth inherit
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> replay-window \<0-2040\>

**Configure the replay window size of the specified site-to-site peer, in
packets.**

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
set vpn ipsec site-to-site peer PEER-1 replay-window 64
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> unique \<never | keep | replace\>

**Configure how the router handles multiple IKE SAs with the specified
site-to-site peer.**

Available values are:

- `never`: The router allows multiple IKE SAs with the peer.
- `keep`: The router rejects a new IKE SA if the peer already has an active one.
- `replace`: The router deletes the active IKE SA when the peer establishes a
  new one.

If not set, the router deletes the previous IKE SAs only when the peer indicates
that it has lost them, for example after a reboot. If not set and
`vpn ipsec disable-uniqreqids` is configured, the router uses `never`.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 unique replace
```

### Policy-based VPN

A policy-based VPN requires at least one tunnel for a site-to-site peer. Each
tunnel defines traffic the router secures between a prefix on the router's side
(`local prefix`) and a prefix on the peer's side (`remote prefix`). Tunnel
numbers are unique for each peer.

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> local prefix \<prefix\>

**Configure the local prefix of the specified tunnel.**

The router secures traffic between this prefix and the remote prefix of the
tunnel, in both directions.

Repeat the command to configure multiple prefixes.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 local prefix 192.0.2.0/24
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> remote prefix \<prefix\>

**Configure the remote prefix of the specified tunnel.**

The router secures traffic between this prefix and the local prefix of the
tunnel, in both directions.

Repeat the command to configure multiple prefixes.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 remote prefix 198.51.100.0/24
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> protocol \<protocol\>

**Configure the IP protocol of the traffic secured by the specified tunnel.**

Available values are a protocol name, such as `tcp`, `udp`, or `icmp`, and a
protocol number in the range 0 to 255. With `all`, the tunnel secures traffic of
any protocol.

If not set, the tunnel secures traffic of any protocol.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 protocol tcp
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> local port \<1-65535\>

**Configure the local port of the specified tunnel.**

The tunnel secures only traffic that uses this port on the local side of the
tunnel. If not set, the tunnel secures traffic on any local port.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 local port 443
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> remote port \<1-65535\>

**Configure the remote port of the specified tunnel.**

The tunnel secures only traffic that uses this port on the remote side of the
tunnel. If not set, the tunnel secures traffic on any remote port.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 remote port 443
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> esp-group \<name\>

**Assign an ESP group to the specified tunnel.**

If not set, the tunnel uses the default ESP group of the peer.

Each tunnel requires an ESP group, configured either for that tunnel or as the
default, and the group must exist. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 esp-group ESP-GROUP
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> priority \<1-100\>

**Configure the priority of the specified tunnel.**

Applies only to tunnels whose ESP group uses `tunnel` mode.

If the traffic matches multiple tunnels, the router uses the tunnel with the
lowest priority value. A tunnel with a priority takes precedence over a tunnel
without one. If no matching tunnel has a priority, the router uses the tunnel
with the most specific prefixes, protocol, and ports.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 priority 10
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> tunnel \<number\> disable

**Disable the specified tunnel without deleting its configuration.**
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 tunnel 1 disable
```

### Route-based VPN

A route-based VPN requires a {abbr}`VTI (Virtual Tunnel Interface)` assigned to
a site-to-site peer. A peer can have only one VTI. The router secures the
traffic that the routing table directs to the VTI.

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> vti bind \<interface\>

**Assign a VTI to the specified site-to-site peer.**

The VTI must exist. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 vti bind vti1
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> vti esp-group \<name\>

**Assign an ESP group to the VTI of the specified site-to-site peer.**

If not set, the VTI uses the peer's default ESP group.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 vti esp-group ESP-GROUP
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> vti traffic-selector local prefix \<prefix\>

**Configure the local prefix for the VTI of the specified site-to-site peer.**

The router secures only traffic between this prefix and the VTI's remote prefix,
in both directions.

Repeat the command to configure multiple prefixes.

If not set, the router does not restrict the secured traffic by local prefix.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector local prefix 192.0.2.0/24
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> vti traffic-selector remote prefix \<prefix\>

**Configure the remote prefix for the VTI of the specified site-to-site peer.**

The router secures only traffic between this prefix and the VTI's local prefix,
in both directions.

Repeat the command to configure multiple prefixes.

If not set, the router does not restrict the secured traffic by remote prefix.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector remote prefix 198.51.100.0/24
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> vti traffic-selector split-by-family

**Negotiate IPv4 and IPv6 traffic selectors in separate child SAs.**

By default, all prefixes of both address families go into a single child SA
named `<name>-vti`. A responder can narrow the traffic selectors of a child SA
to one address family, as some firewalls do in dual-stack mode. The tunnel then
carries only that family, for example IPv4, and the traffic of the other family
fails, although both families are configured.

With `split-by-family`, the peer gets one child SA per address family:
`<name>-vti` for IPv4 and `<name>-vti6` for IPv6. Both use the same VTI and ESP
group.

If both the local and the remote side have prefixes, an address family needs a
prefix on both sides. Otherwise, the commit fails. A side without prefixes uses
the default with both address families. An address family without any prefix
gets no child SA.

The option cannot be used on a peer that has a `tunnel`. In that case, the
commit fails.
````

Set the option on both ends. If only one end has it and the other end starts the
tunnel, the other end proposes one child SA with both address families, and the
end with the option narrows it to one address family. With both families
configured, this is IPv4. The tunnel is up and IPv4 traffic passes, but IPv6
traffic does not. RFC 7296 allows this narrowing.

The other end starts the tunnel if its `connection-type` is `initiate`, which is
the default, the peer name does not begin with `@`, and its `remote-address` is
not `any`. It starts the tunnel again after `reset` on it under the same
conditions. If only one end has the option, set `connection-type` to `none` on
the other end and start the tunnel from the end with the option. That end starts
the tunnel itself with `connection-type initiate` if its peer name does not
begin with `@` and its `remote-address` is not `any`. With
`connection-type trap`, it starts the tunnel when matching traffic arrives, but
not if its peer name begins with `@`.

Example:

```none
set vpn ipsec site-to-site peer PEER-1 vti bind vti1
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector local prefix 0.0.0.0/0
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector local prefix ::/0
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector remote prefix 0.0.0.0/0
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector remote prefix ::/0
set vpn ipsec site-to-site peer PEER-1 vti traffic-selector split-by-family
```

`show vpn ipsec sa` lists both child SAs once they are established.

`reset vpn ipsec site-to-site peer <name> vti` ends both child SAs and starts
both again if the peer has `connection-type initiate`, a name that does not
begin with `@`, and a `remote-address` other than `any`.

## Operation

````{opcmd} show vpn ike sa

Show all active IKE SAs of the router.
````

````{opcmd} show vpn ike sa peer \<address\>

Show the active IKE SAs with the peer at the specified IP address.
````

````{opcmd} show vpn ike sa nat-traversal

Show the active IKE SAs for which the router is behind a NAT device.
````

````{opcmd} show vpn ipsec sa

Show all active IPsec SAs of the router.
````

````{opcmd} show vpn ipsec sa detail

Show all active IKE SAs of the router and their IPsec SAs, including the
negotiated parameters of each SA.
````

````{opcmd} show vpn ipsec connections

Show the state of the IKE and IPsec connections of the router.
````

````{opcmd} show vpn debug

Show IPsec debugging information.

The output includes IPsec connections and SAs, plus related kernel policies,
interfaces, and routes.

The output contains IPsec encryption keys. Remove them before you share the
output.
````

````{opcmd} show vpn debug peer \<name\> [tunnel \<number\>]

Show IPsec debugging information for the specified site-to-site peer.

To limit the output to one tunnel, specify the tunnel number.
````

````{opcmd} reset vpn ipsec site-to-site all

Reset all site-to-site IPsec connections.

The router terminates the IKE SAs and IPsec SAs, and then re-initiates the
connections of the peers that have `connection-type initiate` and a
`remote-address` other than `any`.
````

````{opcmd} reset vpn ipsec site-to-site peer \<name\>

Reset the IPsec connection of the specified site-to-site peer.

The router terminates the IKE SA and IPsec SAs, and then re-initiates the
connection only if the peer has `connection-type initiate` and a
`remote-address` other than `any`.
````

````{opcmd} reset vpn ipsec site-to-site peer \<name\> tunnel \<number\>

Reset the specified tunnel of the specified site-to-site peer.

The router terminates the IPsec SA of the tunnel, and then re-initiates it only
if the peer has `connection-type initiate` and a `remote-address` other than
`any`. The peer's IKE SA is not affected.
````

````{opcmd} reset vpn ipsec site-to-site peer \<name\> vti

Reset the VTI of the specified site-to-site peer.

The router terminates the IPsec SAs of the VTI, one for each address family with
`split-by-family`, and then re-initiates them only if the peer has
`connection-type initiate` and a `remote-address` other than `any`. The peer's
IKE SA is not affected.
````

````{opcmd} restart ipsec

Restart the IPsec service.

All IPsec connections of the router are interrupted until the service starts.
````

## Examples

### Example 1: Policy-based VPN

The following example connects two sites with a policy-based VPN. The routers
PEER1 and PEER2 secure the traffic between the LANs `192.168.0.0/24` and
`192.168.1.0/24`. The routers forward all other traffic without IPsec
protection. PEER1 is the initiator, and PEER2 is the responder.

PEER1:

```none
set interfaces ethernet eth0 address '192.0.2.2/30'
set interfaces ethernet eth1 address '192.168.0.1/24'
set protocols static route 0.0.0.0/0 next-hop '192.0.2.1'
set vpn ipsec interface 'eth0'
set vpn ipsec authentication psk PSK-1 id '192.0.2.2'
set vpn ipsec authentication psk PSK-1 id '198.51.100.2'
set vpn ipsec authentication psk PSK-1 secret 'MySecretKey'
set vpn ipsec ike-group IKE-GROUP key-exchange 'ikev2'
set vpn ipsec ike-group IKE-GROUP close-action 'start'
set vpn ipsec ike-group IKE-GROUP dead-peer-detection action 'restart'
set vpn ipsec ike-group IKE-GROUP proposal 10 dh-group '14'
set vpn ipsec ike-group IKE-GROUP proposal 10 encryption 'aes256'
set vpn ipsec ike-group IKE-GROUP proposal 10 hash 'sha256'
set vpn ipsec esp-group ESP-GROUP proposal 10 encryption 'aes256'
set vpn ipsec esp-group ESP-GROUP proposal 10 hash 'sha256'
set vpn ipsec site-to-site peer PEER2 authentication mode 'pre-shared-secret'
set vpn ipsec site-to-site peer PEER2 authentication local-id '192.0.2.2'
set vpn ipsec site-to-site peer PEER2 authentication remote-id '198.51.100.2'
set vpn ipsec site-to-site peer PEER2 connection-type 'initiate'
set vpn ipsec site-to-site peer PEER2 ike-group 'IKE-GROUP'
set vpn ipsec site-to-site peer PEER2 default-esp-group 'ESP-GROUP'
set vpn ipsec site-to-site peer PEER2 local-address '192.0.2.2'
set vpn ipsec site-to-site peer PEER2 remote-address '198.51.100.2'
set vpn ipsec site-to-site peer PEER2 tunnel 1 local prefix '192.168.0.0/24'
set vpn ipsec site-to-site peer PEER2 tunnel 1 remote prefix '192.168.1.0/24'
```

PEER2:

```none
set interfaces ethernet eth0 address '198.51.100.2/30'
set interfaces ethernet eth1 address '192.168.1.1/24'
set protocols static route 0.0.0.0/0 next-hop '198.51.100.1'
set vpn ipsec interface 'eth0'
set vpn ipsec authentication psk PSK-1 id '192.0.2.2'
set vpn ipsec authentication psk PSK-1 id '198.51.100.2'
set vpn ipsec authentication psk PSK-1 secret 'MySecretKey'
set vpn ipsec ike-group IKE-GROUP key-exchange 'ikev2'
set vpn ipsec ike-group IKE-GROUP proposal 10 dh-group '14'
set vpn ipsec ike-group IKE-GROUP proposal 10 encryption 'aes256'
set vpn ipsec ike-group IKE-GROUP proposal 10 hash 'sha256'
set vpn ipsec esp-group ESP-GROUP proposal 10 encryption 'aes256'
set vpn ipsec esp-group ESP-GROUP proposal 10 hash 'sha256'
set vpn ipsec site-to-site peer PEER1 authentication mode 'pre-shared-secret'
set vpn ipsec site-to-site peer PEER1 authentication local-id '198.51.100.2'
set vpn ipsec site-to-site peer PEER1 authentication remote-id '192.0.2.2'
set vpn ipsec site-to-site peer PEER1 connection-type 'none'
set vpn ipsec site-to-site peer PEER1 ike-group 'IKE-GROUP'
set vpn ipsec site-to-site peer PEER1 default-esp-group 'ESP-GROUP'
set vpn ipsec site-to-site peer PEER1 local-address '198.51.100.2'
set vpn ipsec site-to-site peer PEER1 remote-address '192.0.2.2'
set vpn ipsec site-to-site peer PEER1 tunnel 1 local prefix '192.168.1.0/24'
set vpn ipsec site-to-site peer PEER1 tunnel 1 remote prefix '192.168.0.0/24'
```

#### Verification

To check the IKE SA with the peer, run the following command on either router:

```none
show vpn ike sa
```

The output lists the IKE SA. Its state is `up`.

To check the IPsec SA of tunnel 1, run the following command on either router:

```none
show vpn ipsec sa
```

The output lists the IPsec SA. Its state is `up`.

To check the state of the IKE and IPsec connections, run the following command
on either router:

```none
show vpn ipsec connections
```

The output lists the IKE connection with the peer and its IPsec connection for
tunnel 1, with the tunnel prefixes. The state of a connection is `up` when it is
established.

#### Exclude VPN traffic from source NAT

On each router where source NAT is configured for `eth0`, exclude the traffic
between the LANs `192.168.0.0/24` and `192.168.1.0/24` from translation.
Otherwise, the router translates the source address of this traffic, and the
traffic no longer matches the tunnel prefixes. Give the exclusion rule a lower
number than the translation rule.

PEER1:

```none
set nat source rule 10 exclude
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '192.168.0.0/24'
set nat source rule 10 destination address '192.168.1.0/24'
```

PEER2:

```none
set nat source rule 10 exclude
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '192.168.1.0/24'
set nat source rule 10 destination address '192.168.0.0/24'
```

### Example 2: Route-based VPN

The following example connects two sites with a route-based VPN. The routers
PEER1 and PEER2 secure the traffic that the routing table directs to the VTI
`vti0`. Static routes direct the traffic between the LANs `192.168.0.0/24` and
`192.168.1.0/24` to the VTI. The routers forward all other traffic without IPsec
protection. PEER1 is the initiator, and PEER2 is the responder.

PEER1:

```none
set interfaces ethernet eth0 address '192.0.2.2/30'
set interfaces ethernet eth1 address '192.168.0.1/24'
set interfaces vti vti0 address '10.100.100.1/30'
set protocols static route 0.0.0.0/0 next-hop '192.0.2.1'
set protocols static route 192.168.1.0/24 next-hop '10.100.100.2'
set vpn ipsec interface 'eth0'
set vpn ipsec authentication psk PSK-1 id '192.0.2.2'
set vpn ipsec authentication psk PSK-1 id '198.51.100.2'
set vpn ipsec authentication psk PSK-1 secret 'MySecretKey'
set vpn ipsec ike-group IKE-GROUP key-exchange 'ikev2'
set vpn ipsec ike-group IKE-GROUP close-action 'start'
set vpn ipsec ike-group IKE-GROUP dead-peer-detection action 'restart'
set vpn ipsec ike-group IKE-GROUP proposal 10 dh-group '14'
set vpn ipsec ike-group IKE-GROUP proposal 10 encryption 'aes256'
set vpn ipsec ike-group IKE-GROUP proposal 10 hash 'sha256'
set vpn ipsec esp-group ESP-GROUP proposal 10 encryption 'aes256'
set vpn ipsec esp-group ESP-GROUP proposal 10 hash 'sha256'
set vpn ipsec site-to-site peer PEER2 authentication mode 'pre-shared-secret'
set vpn ipsec site-to-site peer PEER2 authentication local-id '192.0.2.2'
set vpn ipsec site-to-site peer PEER2 authentication remote-id '198.51.100.2'
set vpn ipsec site-to-site peer PEER2 connection-type 'initiate'
set vpn ipsec site-to-site peer PEER2 ike-group 'IKE-GROUP'
set vpn ipsec site-to-site peer PEER2 default-esp-group 'ESP-GROUP'
set vpn ipsec site-to-site peer PEER2 local-address '192.0.2.2'
set vpn ipsec site-to-site peer PEER2 remote-address '198.51.100.2'
set vpn ipsec site-to-site peer PEER2 vti bind 'vti0'
```

PEER2:

```none
set interfaces ethernet eth0 address '198.51.100.2/30'
set interfaces ethernet eth1 address '192.168.1.1/24'
set interfaces vti vti0 address '10.100.100.2/30'
set protocols static route 0.0.0.0/0 next-hop '198.51.100.1'
set protocols static route 192.168.0.0/24 next-hop '10.100.100.1'
set vpn ipsec interface 'eth0'
set vpn ipsec authentication psk PSK-1 id '192.0.2.2'
set vpn ipsec authentication psk PSK-1 id '198.51.100.2'
set vpn ipsec authentication psk PSK-1 secret 'MySecretKey'
set vpn ipsec ike-group IKE-GROUP key-exchange 'ikev2'
set vpn ipsec ike-group IKE-GROUP proposal 10 dh-group '14'
set vpn ipsec ike-group IKE-GROUP proposal 10 encryption 'aes256'
set vpn ipsec ike-group IKE-GROUP proposal 10 hash 'sha256'
set vpn ipsec esp-group ESP-GROUP proposal 10 encryption 'aes256'
set vpn ipsec esp-group ESP-GROUP proposal 10 hash 'sha256'
set vpn ipsec site-to-site peer PEER1 authentication mode 'pre-shared-secret'
set vpn ipsec site-to-site peer PEER1 authentication local-id '198.51.100.2'
set vpn ipsec site-to-site peer PEER1 authentication remote-id '192.0.2.2'
set vpn ipsec site-to-site peer PEER1 connection-type 'none'
set vpn ipsec site-to-site peer PEER1 ike-group 'IKE-GROUP'
set vpn ipsec site-to-site peer PEER1 default-esp-group 'ESP-GROUP'
set vpn ipsec site-to-site peer PEER1 local-address '198.51.100.2'
set vpn ipsec site-to-site peer PEER1 remote-address '192.0.2.2'
set vpn ipsec site-to-site peer PEER1 vti bind 'vti0'
```

#### Verification

To check the IKE SA with the peer, run the following command on either router:

```none
show vpn ike sa
```

The output lists the IKE SA. Its state is `up`.

To check the IPsec SA of the VTI, run the following command on either router:

```none
show vpn ipsec sa
```

The output lists the IPsec SA. Its state is `up`.

To check the state of the IKE and IPsec connections, run the following command
on either router:

```none
show vpn ipsec connections
```

The output lists the IKE connection with the peer and its IPsec connection for
the VTI. The state of a connection is `up` when it is established.
