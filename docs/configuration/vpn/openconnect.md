---
myst:
  html_meta:
    description: |
      Configure an OpenConnect VPN server on VyOS. Covers certificates, client
      authentication with passwords, OTP, certificates, and RADIUS, network
      settings, per-user settings, server settings, accounting, and
      operation commands.
    keywords: openconnect, anyconnect, remote-access, otp, 2fa, radius
---

(vpn-openconnect)=

# OpenConnect

An OpenConnect VPN connects individual client devices, such as laptops and
phones, to a private network over an untrusted network, such as the internet.
The router acts as the VPN server and accepts connections from OpenConnect
clients, such as OpenConnect and Cisco Secure Client (formerly Cisco
AnyConnect).

An OpenConnect client establishes a {abbr}`TLS (Transport Layer Security)`
connection to the router over TCP. TLS encrypts all data the router and client
exchange over this connection and verifies its integrity.

Over this connection, the router and the client first authenticate each other.
The router then creates a virtual interface (`sslvpn<N>`) to exchange traffic
with the client and sends the client a virtual IP address and other network
settings, such as DNS servers and the prefixes reachable through the VPN. Once
the client applies these settings to its network configuration, the router and
the client exchange traffic through the TLS connection.

If the client can reach the router over UDP, they establish a
{abbr}`DTLS (Datagram Transport Layer Security)` connection and exchange traffic
through it instead, for lower latency and higher throughput. DTLS protects
traffic the same way TLS does.

## Configuration

If you change the listen address, the listen ports, the authentication mode, the
accounting mode, or the RADIUS settings of a running server, run
`restart openconnect-server` after the commit to apply the change.

### Server authentication

During TLS connection setup, the router authenticates to clients with its X.509
certificate, the CA certificates that signed it, and its private key.

The client accepts the certificate only if both conditions are met:

- **Trusted CA:** The certificate is signed by a CA that the client trusts.
  Either install the signing CA certificate on each client, or use a
  certificate from a public CA, such as Let's Encrypt, whose CA certificate is
  included in the client operating system's certificate store.
- **Matching server name:** The certificate's common name or a subject
  alternative name matches the server name that the client connects to. This
  condition applies to certificates from any CA. Include the router's DNS name,
  such as `vpn.example.com`, in one of these fields.

The router also proves that it holds the certificate's private key, which stays
on the router. It signs data with that key and sends the signature to the
client, which verifies the signature with the public key in the router's
certificate.

#### Generate the CA and router's certificates

Run the following commands in configuration mode.

```none
run generate pki ca install ca_root
```

Generate a CA certificate and its private key, and install them into the
configuration as `ca_root`. The command prompts for the certificate details.
Enter a value or press Enter to accept the default.

```none
run generate pki certificate sign ca_root install server_cert
```

Generate the router's certificate signed by `ca_root` and its private key,
and install them into the configuration as `server_cert`. The command prompts
for the certificate details. Enter a value or press Enter to accept the default.
Enter the router's DNS name, for example `vpn.example.com`, as the common name.

When prompted to encrypt the private key, answer `N`. The OpenConnect service
fails to start with an encrypted private key.

#### Configure the router's certificate

````{cfgcmd} set vpn openconnect ssl certificate \<name\>

**Configure the certificate that the router uses to authenticate to clients.**

Use a certificate with an unencrypted private key.

The router's certificate is required. The certificate must be configured with
`pki certificate <name> acme`, or with `pki certificate <name> certificate` and
`pki certificate <name> private key`. Otherwise, the commit fails.
````

Example:

```none
set vpn openconnect ssl certificate server_cert
```

### Client authentication

The router authenticates all clients in one of the following modes:

- **Local:** Clients authenticate with a username and a password, an
  {abbr}`OTP (One-Time Password)`, or both. The usernames and credentials are
  configured on the router.
- **Certificate:** Clients authenticate with an X.509 certificate.
- **RADIUS:** A RADIUS server authenticates clients.

The router requires exactly one authentication mode: `local`, `certificate`, or
`radius`. Otherwise, the commit fails.

#### Local

A client authenticates to the router by sending the username of a local user and
the credentials required by the selected mode: a password, an OTP, or both.

````{cfgcmd} set vpn openconnect authentication mode local \<password | otp | password-otp\>

**Authenticate clients with the credentials of local users.**

Available values are:

- `password`: Clients authenticate with a username and password.
- `otp`: Clients authenticate with a username and an OTP.
- `password-otp`: Clients authenticate with a username and password, and then
  with an OTP.

In `local` mode, the router requires at least one local user configured under
`local-users username <username>`, for example with a password or an OTP secret
key. With `password` or `password-otp`, each local user, including disabled
ones, requires a password. With `otp` or `password-otp`, each local user
requires an OTP secret key. Otherwise, the commit fails.
````

Example:

```none
set vpn openconnect authentication mode local password
```

````{cfgcmd} set vpn openconnect authentication local-users username \<username\> password \<password\>

**Configure the password of the specified local user.**

Applies only to connections with `authentication mode local password` or
`authentication mode local password-otp`.
````

Example:

```none
set vpn openconnect authentication local-users username user1 password UserPassword
```

````{cfgcmd} set vpn openconnect authentication local-users username \<username\> disable

**Disable the specified local user without deleting its configuration.**

The router rejects authentication attempts with this username.
````

Example:

```none
set vpn openconnect authentication local-users username user1 disable
```

##### One-time passwords

A client authenticates with the username of a local user and
an OTP generated from that user's secret key by an OTP app. The router then
generates its own OTP from the same secret key and verifies that the two match.
The router and the OTP app must use the same token type and OTP length and, for
time-based OTPs, the same interval after which the OTP changes.

The commands in this section apply only to connections with
`authentication mode local otp` or `authentication mode local password-otp`.

````{cfgcmd} set vpn openconnect authentication local-users username \<username\> otp key \<key\>

**Configure the OTP secret key of the specified local user.**

The key is a hexadecimal string of at least 20 characters.
````

Example:

```none
set vpn openconnect authentication local-users username user1 otp key ebc1c91b13848ce0bb67d9212934546e41803cfa
```

````{cfgcmd} set vpn openconnect authentication local-users username \<username\> otp token-type \<hotp-time | hotp-event\>

**Configure the token type of the specified local user's OTPs.**

Available values are:

- `hotp-time`: The OTP is derived from the secret key and the current time.
  Synchronize the clocks of the router and the user's device, for example with
  {ref}`NTP <ntp>`.
- `hotp-event`: The OTP is derived from the secret key and a counter that
  increases with each OTP. The router resets its counter to 0 after each commit
  that changes the OpenConnect configuration and after each router reboot.
  Reset the counter in the user's OTP app as well.

The default is `hotp-time`.
````

Example:

```none
set vpn openconnect authentication local-users username user1 otp token-type hotp-event
```

````{cfgcmd} set vpn openconnect authentication local-users username \<username\> otp interval \<5-86400\>

**Configure the interval of the specified local user's OTPs, in seconds.**

Applies only to local users with `otp token-type hotp-time`.

The OTP changes at the end of each interval.

The default is 30.
````

Example:

```none
set vpn openconnect authentication local-users username user1 otp interval 60
```

````{cfgcmd} set vpn openconnect authentication local-users username \<username\> otp otp-length \<6-8\>

**Configure the length of the specified local user's OTPs, in digits.**

The default is 6.
````

Example:

```none
set vpn openconnect authentication local-users username user1 otp otp-length 8
```

#### Certificate

A client authenticates with an X.509 certificate and its private key.

The router accepts the certificate only if both conditions are met:

- **Trusted CA:** The certificate is signed by a CA that the router trusts.
  Configure the signing CA certificate on the router with
  `ssl ca-certificate`.
- **Username field:** The certificate contains the field configured with
  `authentication mode certificate user-identifier-field`. The router takes the
  username from this field. Include the username in this field, for example in
  the common name.

The client also proves that it holds the certificate's private key, which stays
on the client. It signs data with that key and sends the signature to the
router, which verifies the signature with the public key in the certificate.

````{cfgcmd} set vpn openconnect authentication mode certificate user-identifier-field \<cn | uid | oid\>

**Authenticate clients with X.509 certificates and configure from which
certificate field the username is taken.**

Available values are:

- `cn`: The username is taken from the common name.
- `uid`: The username is taken from the user ID.
- {abbr}`OID (Object Identifier)` in dotted decimal format: The username is
  taken from the field with this OID.

In `certificate` mode, at least one CA certificate configured with
`ssl ca-certificate` is required. Otherwise, the commit fails.
````

Example:

```none
set vpn openconnect authentication mode certificate user-identifier-field cn
```

##### Generate a client's certificate

Run the following command in configuration mode.

```none
run generate pki certificate sign ca_root
```

Generate a client's X.509 certificate signed by `ca_root` and its private key.

The CA certificate can be the same one that signs the router's certificate, or a
separately generated one.

The command prompts for the certificate details. Enter a value or press Enter to
accept the default. Enter the username, for example `user1`, as the common name,
and `client` as the certificate type. The command prints the certificate and its
private key. Install both on the client.

##### Configure the trusted CA certificate

````{cfgcmd} set vpn openconnect ssl ca-certificate \<name\>

**Configure the CA certificate that the router uses to verify clients'
certificates.**

Repeat the command to configure multiple CA certificates.

In `certificate` mode, at least one CA certificate is required. Each CA
certificate must be configured with `pki ca <name> certificate`. Otherwise, the
commit fails.
````

Example:

```none
set vpn openconnect ssl ca-certificate ca_root
```

#### RADIUS

A client sends a user's username and password to the router. The router
forwards them to a RADIUS server, which authenticates the client.

````{cfgcmd} set vpn openconnect authentication mode radius

**Authenticate clients with a RADIUS server.**

In `radius` mode, the router requires at least one RADIUS server configured
under `authentication radius server <ipv4-address>`, for example with a key.
Otherwise, the commit fails.
````

Example:

```none
set vpn openconnect authentication mode radius
```

````{cfgcmd} set vpn openconnect authentication radius server \<ipv4-address\> key \<key\>

**Configure the shared secret key of the specified RADIUS server.**

Configure the same key on the RADIUS server. The key can be 1 to 128 characters
long and can contain any ASCII character.
````

Example:

```none
set vpn openconnect authentication radius server 192.0.2.10 key MyRadiusKey
```

````{cfgcmd} set vpn openconnect authentication radius server \<ipv4-address\> port \<1-65535\>

**Configure the port of the specified RADIUS server.**

The router sends RADIUS authentication requests to this port.

The default is 1812.
````

Example:

```none
set vpn openconnect authentication radius server 192.0.2.10 port 1645
```

````{cfgcmd} set vpn openconnect authentication radius server \<ipv4-address\> disable

**Disable the specified RADIUS server without deleting its configuration.**
````

Example:

```none
set vpn openconnect authentication radius server 192.0.2.10 disable
```

````{cfgcmd} set vpn openconnect authentication radius source-address \<ipv4-address\>

**Configure the source address of RADIUS requests.**

The router sends RADIUS authentication and accounting requests from this
address. If not set, the router selects the source address by its routing
table.
````

Example:

```none
set vpn openconnect authentication radius source-address 192.0.2.1
```

````{cfgcmd} set vpn openconnect authentication radius timeout \<1-240\>

**Configure the timeout of RADIUS requests, in seconds.**

If a RADIUS server does not respond within this time, the router retransmits
the request.

The default is 2.
````

Example:

```none
set vpn openconnect authentication radius timeout 5
```

````{cfgcmd} set vpn openconnect authentication radius groupconfig \<value\>

**Apply the client settings that the RADIUS server returns.**

The router applies the settings that the RADIUS server returns for a client in
RADIUS attributes, such as `Framed-IP-Address` for the virtual IP address and
`Framed-Route` for the prefixes reachable through the VPN.

The router accepts any value for this option. For example, `false` still applies
the settings returned by RADIUS.

Configure at most one of `identity-based-config` and
`authentication radius groupconfig`. Otherwise, the OpenConnect service fails
to start.
````

Example:

```none
set vpn openconnect authentication radius groupconfig true
```

````{cfgcmd} set vpn openconnect authentication group \<group\>

**Configure a group that the router offers to users when they connect, to
verify their membership and send them group-specific network settings.**

When a client connects, the router sends it a list of the groups configured with
this command. The user selects a group before entering their credentials.

The router accepts a client only if the RADIUS server returns the selected group
in the `Class` attribute. Configure the RADIUS server to return the groups of
each user in this attribute, as one group, such as `group1`, or as a list of
groups, such as `OU=group1;group2`.

Configure the network settings of each group with
`identity-based-config mode group`.

To show clients a different name for the group, add the name in brackets, for
example `group1[First Group]`.

Repeat the command to configure multiple groups.
````

Example:

```none
set vpn openconnect authentication group 'group1[First Group]'
```

### Network settings

After authentication, the router sends each client a virtual IP address and
other network settings. The client applies them to its network configuration.

Configure at least one prefix for virtual IP addresses, with
`client-ip-settings subnet` or `client-ipv6-pool prefix`. Otherwise, the
OpenConnect service fails to start.

````{cfgcmd} set vpn openconnect network-settings client-ip-settings subnet \<ipv4-prefix\>

**Configure the IPv4 prefix from which the router assigns virtual IP addresses
to clients.**

The router assigns one address from this prefix to each client.
````

Example:

```none
set vpn openconnect network-settings client-ip-settings subnet 172.20.20.0/24
```

````{cfgcmd} set vpn openconnect network-settings client-ipv6-pool prefix \<ipv6-prefix\>

**Configure the IPv6 prefix from which the router assigns virtual IPv6
addresses to clients.**

The router divides this prefix into prefixes of the length configured with
`client-ipv6-pool mask` and assigns one of them to each client.

The length of this prefix must be shorter than `client-ipv6-pool mask`.
Otherwise, the OpenConnect service fails to start.
````

Example:

```none
set vpn openconnect network-settings client-ipv6-pool prefix 2001:db8:1000::/56
```

````{cfgcmd} set vpn openconnect network-settings client-ipv6-pool mask \<48-128\>

**Configure the length of the IPv6 prefix that the router assigns to each
client.**

The default is 64.
````

Example:

```none
set vpn openconnect network-settings client-ipv6-pool mask 112
```

````{cfgcmd} set vpn openconnect network-settings push-route \<prefix\>

**Configure an IPv4 or IPv6 prefix that the router instructs clients to reach
through the VPN.**

If no prefixes are configured or one of the configured prefixes is `0.0.0.0/0`,
the router instructs clients to send all their traffic through the VPN.

Repeat the command to configure multiple prefixes.

```{note}
The router only instructs clients which prefixes to reach through the VPN. Each
client routes traffic through the VPN according to its local settings.
```
````

Example:

```none
set vpn openconnect network-settings push-route 192.168.0.0/24
```

````{cfgcmd} set vpn openconnect network-settings name-server \<address\>

**Configure the IPv4 or IPv6 address of a DNS server that the router sends to
clients.**

Clients use this DNS server for all domains or, with `split-dns`, only for the
configured domains.

Repeat the command to configure multiple DNS servers.
````

Example:

```none
set vpn openconnect network-settings name-server 192.0.2.53
```

````{cfgcmd} set vpn openconnect network-settings split-dns \<domain\>

**Configure a domain for which clients use the DNS servers configured with
`name-server`.**

For other domains, clients use their own DNS servers.

Repeat the command to configure multiple domains.
````

Example:

```none
set vpn openconnect network-settings split-dns example.com
```

````{cfgcmd} set vpn openconnect network-settings tunnel-all-dns \<no | yes\>

**Configure whether clients send all DNS queries through the VPN.**

Available values are:

- `no`: Clients can also send DNS queries to DNS servers outside the VPN.
- `yes`: Clients send all DNS queries through the VPN.

The default is `no`.
````

Example:

```none
set vpn openconnect network-settings tunnel-all-dns yes
```

### Per-user and per-group settings

The router can send custom network settings, such as DNS servers or prefixes
reachable through the VPN, to individual users or groups, using a separate
configuration file for each user or group. The files must be under
`/config/auth`, which VyOS preserves across image upgrades. The name of a file
is the username or the group name and is case-sensitive. If no file matches,
the router uses the default configuration file.

A file contains one option per line in the `<option> = <value>` format, for
example:

```none
route = 192.168.10.0/24
dns = 192.168.10.53
```

For the available options, see
[OpenConnect server manual](https://ocserv.gitlab.io/www/manual.html). Routes
and DNS servers in a file replace the ones configured in `network-settings`.

The router reads the file each time a client connects. At commit, VyOS displays
a warning, because incorrect options in the files can break the OpenConnect
service.

````{cfgcmd} set vpn openconnect authentication identity-based-config mode \<user | group\>

**Configure whether the router selects configuration files by username or by
group.**

Available values are:

- `user`: The router uses the file whose name matches the username.
- `group`: The router uses the file whose name matches the group that the
  RADIUS server returns in the `Class` attribute.

In `radius` mode, configure at most one of `identity-based-config` and
`authentication radius groupconfig`. Otherwise, the OpenConnect service fails
to start.

`identity-based-config` requires `mode`, `directory`, and `default-config`.
With `group`, `authentication mode radius` is required. Otherwise, the commit
fails.
````

Example:

```none
set vpn openconnect authentication identity-based-config mode user
```

````{cfgcmd} set vpn openconnect authentication identity-based-config directory \<path\>

**Configure the directory containing the per-user or per-group configuration
files.**

The directory must exist under `/config/auth` when you configure this option.
Otherwise, the command fails.

`identity-based-config` requires `mode`, `directory`, and `default-config`.
Otherwise, the commit fails.
````

Example:

```none
set vpn openconnect authentication identity-based-config directory /config/auth/ocserv/config-per-user
```

````{cfgcmd} set vpn openconnect authentication identity-based-config default-config \<path\>

**Configure the default per-user or per-group configuration file.**

The router uses this file for a client if the directory contains no file for
the client's username or group.

With `identity-based-config mode group`, the router uses this file only for
clients for which the RADIUS server returns a `Class` attribute. Other clients
receive only the settings configured under `network-settings`.

The path must point to an existing file under `/config/auth` when you configure
this option. Otherwise, the command fails.

`identity-based-config` requires `mode`, `directory`, and `default-config`.
Otherwise, the commit fails.
````

Example:

```none
set vpn openconnect authentication identity-based-config default-config /config/auth/ocserv/default-user.conf
```

### Server settings

````{cfgcmd} set vpn openconnect listen-address \<ipv4-address\>

**Configure the IPv4 address on which the router accepts client connections.**

The default is `0.0.0.0`: the router accepts connections on all its IPv4
addresses.
````

Example:

```none
set vpn openconnect listen-address 192.0.2.1
```

````{cfgcmd} set vpn openconnect listen-ports tcp \<1-65535\>

**Configure the TCP port on which the router accepts TLS connections.**

The default is 443.

The port must not be used by another service on the router. Otherwise, the
commit fails.
````

Example:

```none
set vpn openconnect listen-ports tcp 8443
```

````{cfgcmd} set vpn openconnect listen-ports udp \<1-65535\>

**Configure the UDP port on which the router accepts DTLS connections.**

The default is 443.

The port must not be used by another service on the router. Otherwise, the
commit fails.
````

Example:

```none
set vpn openconnect listen-ports udp 8443
```

````{cfgcmd} set vpn openconnect tls-version-min \<1.2 | 1.0 | 1.1 | 1.3\>

**Configure the minimum TLS version of client connections.**

The router accepts TLS connections with this or a later version.

The default is 1.2.
````

Example:

```none
set vpn openconnect tls-version-min 1.3
```

````{cfgcmd} set vpn openconnect http-security-headers

**Add security headers to the router's HTTP responses to clients.**

The headers, such as `Strict-Transport-Security` and `X-Frame-Options`, instruct
web browsers that open the router's address to apply security restrictions.
Enable this option, for example, if a security scanner reports these headers as
missing.
````

Example:

```none
set vpn openconnect http-security-headers
```

````{cfgcmd} set vpn openconnect script connect \<path\>

**Configure the script that the router runs when a client connects.**

After assigning a virtual IP address to the client, the router sets environment
variables that identify the client, such as `USERNAME` and `IP_REMOTE`, and
runs the script.

The router accepts the client only if the script exits with code 0.

Make the script executable.

The path must point to an existing file under `/config/scripts` when you
configure this option. Otherwise, the command fails.
````

Example:

```none
set vpn openconnect script connect /config/scripts/ocserv-connect.sh
```

````{cfgcmd} set vpn openconnect script disconnect \<path\>

**Configure the script that the router runs when a client disconnects.**

When a client disconnects, the router sets the same environment variables as for
the connect script, adds variables with the client's traffic and connection
time, such as `STATS_BYTES_IN` and `STATS_DURATION`, and runs the script.

Make the script executable.

The path must point to an existing file under `/config/scripts` when you
configure this option. Otherwise, the command fails.
````

Example:

```none
set vpn openconnect script disconnect /config/scripts/ocserv-disconnect.sh
```

### RADIUS accounting

With RADIUS accounting, the router sends records of client connections to
RADIUS servers, for example, for billing or auditing. When a client connects,
the router sends a record with the client's username and virtual IP address.
When the client disconnects, the router sends another record that also includes
the client's traffic and connection time.

````{cfgcmd} set vpn openconnect accounting mode radius

**Send records of client connections to RADIUS accounting servers.**

RADIUS accounting requires `authentication mode radius` and at least one
RADIUS accounting server configured under
`accounting radius server <ipv4-address>`, for example with a key. Otherwise,
the commit fails.
````

Example:

```none
set vpn openconnect accounting mode radius
```

````{cfgcmd} set vpn openconnect accounting radius server \<ipv4-address\> key \<key\>

**Configure the shared secret key of the specified RADIUS accounting server.**

Configure the same key on the RADIUS server. The key can be 1 to 128 characters
long and can contain any ASCII character.
````

Example:

```none
set vpn openconnect accounting radius server 192.0.2.10 key MyRadiusKey
```

````{cfgcmd} set vpn openconnect accounting radius server \<ipv4-address\> port \<1-65535\>

**Configure the port of the specified RADIUS accounting server.**

The router sends RADIUS accounting requests to this port.

The default is 1813.
````

Example:

```none
set vpn openconnect accounting radius server 192.0.2.10 port 1646
```

````{cfgcmd} set vpn openconnect accounting radius server \<ipv4-address\> disable

**Disable the specified RADIUS accounting server without deleting its
configuration.**
````

Example:

```none
set vpn openconnect accounting radius server 192.0.2.10 disable
```

## Operation

````{opcmd} show openconnect-server sessions

Show the clients that are currently connected.
````

````{opcmd} show openconnect-server user \<username\> otp \<full | key-hex | key-b32 | qrcode | uri\>

Show the OTP secret key and settings of the specified local user.

Applies only to local users with an OTP secret key.

Available values are:

- `full`: The command shows the secret key, a QR code for the user's OTP app,
  and the configuration commands that add the secret key to the router.
- `key-hex`: The command shows the secret key in hexadecimal format, as used in
  the router's configuration.
- `key-b32`: The command shows the secret key in Base32 format, as entered
  manually in OTP apps.
- `qrcode`: The command shows a QR code that adds the secret key and settings
  to the user's OTP app.
- `uri`: The command shows the `otpauth://` link that the QR code contains.
````

````{opcmd} generate openconnect username \<username\> otp-key hotp-time [interval \<5-86400\>] [digits \<6-8\>]

Generate an OTP secret key of the specified local user.

The command prints the secret key in Base32 format for manual entry in OTP
apps, a QR code to add the secret key to the user's OTP app, and the
configuration commands to add the secret key to the router. The QR code and the
commands configure time-based OTPs. To add the secret key to the router, run the
printed commands in configuration mode.

Arguments:

- `interval <5-86400>`: The interval after which the OTP changes, in seconds.
  The default is 30.
- `digits <6-8>`: The length of the OTPs, in digits. The default is 6.
````

````{opcmd} restart openconnect-server

Restart the OpenConnect service.

All client connections are interrupted until the service starts.
````

````{opcmd} show log openconnect

Show the OpenConnect service log.
````

````{opcmd} monitor log openconnect

Show the OpenConnect service log and new messages as they appear.
````

## Examples

### Example 1: Username and password authentication

The following example configures the router to accept clients that authenticate
with a username and password. The router's certificate `server_cert` must exist
in the `pki` configuration, and TCP and UDP port 443 must be free on the router.

```none
set vpn openconnect ssl certificate 'server_cert'
set vpn openconnect authentication mode local 'password'
set vpn openconnect authentication local-users username user1 password 'UserPassword'
set vpn openconnect network-settings client-ip-settings subnet '172.20.20.0/24'
set vpn openconnect network-settings push-route '192.168.0.0/24'
set vpn openconnect network-settings name-server '192.168.0.1'
```

To check which clients are connected, run on the router:

```none
show openconnect-server sessions
```

The output lists each connected client with its username and virtual IP
address.

### Example 2: Two-factor authentication with OTP

The following example configures the router to accept clients that authenticate
with a username and password, and then with an OTP. The router's certificate
`server_cert` must exist in the `pki` configuration, and TCP and UDP port 443
must be free on the router.

To generate the OTP secret key of `user1`, run on the router:

```none
generate openconnect username user1 otp-key hotp-time
```

In the following configuration, replace the secret key with the hexadecimal key
that the command above prints.

```none
set vpn openconnect ssl certificate 'server_cert'
set vpn openconnect authentication mode local 'password-otp'
set vpn openconnect authentication local-users username user1 password 'UserPassword'
set vpn openconnect authentication local-users username user1 otp key 'ebc1c91b13848ce0bb67d9212934546e41803cfa'
set vpn openconnect network-settings client-ip-settings subnet '172.20.20.0/24'
set vpn openconnect network-settings push-route '192.168.0.0/24'
set vpn openconnect network-settings name-server '192.168.0.1'
```

To check which clients are connected, run on the router:

```none
show openconnect-server sessions
```

The output lists each connected client with its username and virtual IP
address.

### Example 3: Per-user settings

The following example configures the router to send `user1` the prefix
`192.168.10.0/24` and other users the prefix `192.168.0.0/24`, both reachable
through the VPN. The router's certificate `server_cert` must exist in the `pki`
configuration, and TCP and UDP port 443 must be free on the router.

The following files must exist on the router:

- `/config/auth/ocserv/config-per-user/user1`, which contains
  `route = 192.168.10.0/24`.
- `/config/auth/ocserv/default-user.conf`, which contains
  `route = 192.168.0.0/24`.

```none
set vpn openconnect ssl certificate 'server_cert'
set vpn openconnect authentication mode local 'password'
set vpn openconnect authentication local-users username user1 password 'UserPassword'
set vpn openconnect authentication local-users username user2 password 'UserPassword2'
set vpn openconnect authentication identity-based-config mode 'user'
set vpn openconnect authentication identity-based-config directory '/config/auth/ocserv/config-per-user'
set vpn openconnect authentication identity-based-config default-config '/config/auth/ocserv/default-user.conf'
set vpn openconnect network-settings client-ip-settings subnet '172.20.20.0/24'
```

At commit, VyOS displays a warning about the per-user configuration files.

To check which clients are connected, run on the router:

```none
show openconnect-server sessions
```

The output lists each connected client with its username and virtual IP
address.
