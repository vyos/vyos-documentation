---
myst:
  html_meta:
    description: |
      IPsec secures IP traffic by authenticating, encrypting, and
      integrity-checking packets with cryptographic keys. The keys and
      security parameters are negotiated and renewed through the IKE
      protocol, which establishes security associations between peers.
    keywords: ipsec, ike, ikev1, ikev2, esp, vpn, dpd, post-quantum, mobike
---

# IPsec

(ipsec_general)=

## General information

{abbr}`IPsec (Internet Protocol Security)` secures IP traffic by authenticating,
encrypting, and integrity-checking packets with cryptographic keys negotiated
and renewed via the {abbr}`IKE (Internet Key Exchange)` protocol. Which of these
protections apply depends on the IPsec security protocol used:

- {abbr}`AH (Authentication Header)`, defined in {rfc}`4302`, authenticates
  packets and verifies their integrity, without encrypting them.

- {abbr}`ESP (Encapsulating Security Payload)`, defined in {rfc}`4303`, encrypts
  packet data and optionally authenticates packets and verifies their integrity.
  The outer IP header is not protected.

VyOS currently supports only ESP.

Regardless of the security protocol, IPsec operates in one of two encapsulation
modes, depending on which parts of an IP packet need protection:

- **Transport mode**: Both protocols protect the IP packet payload: the header
  and data of the upper-layer protocol, such as TCP or UDP. The original IP
  header is kept to route the packet, and the security protocol header is
  inserted after it. ESP encrypts the payload, optionally authenticates it, and
  leaves the IP header unprotected. AH authenticates the payload and unchanging
  IP header fields, without encryption.

- **Tunnel mode**: Both protocols protect the whole original IP packet. It is
  encapsulated in a new IP packet, whose header is used for routing. The
  security protocol header is placed between the new header and the original
  packet. ESP encrypts the original packet, optionally authenticates it, and
  leaves the new header unprotected. AH authenticates the original packet and
  unchanging fields of the new header, without encryption.

```{figure} /_static/images/ESP_AH.webp
:alt: Packet layout for AH and ESP in transport and tunnel modes
:scale: 80 %
```

## IKE

The {abbr}`IKE (Internet Key Exchange)` protocol establishes, renews, and closes
secure connections between IPsec peers. During connection setup, IKE
authenticates the peers and negotiates {abbr}`SAs (Security Associations)`
consisting of cryptographic keys and security parameters, such as cryptographic
algorithms and encapsulation mode. IKE also replaces these keys before they
expire.

IKE uses two types of SAs:

- **IKE SA:** Protects IKE's own negotiation messages between the peers.
- **IPsec SA:** Negotiated over the IKE SA to protect data traffic between the
  peers. In IKEv2, it is also called a Child SA.

IKE has two versions: IKEv1 and IKEv2.

### IKEv1

The {abbr}`IETF (Internet Engineering Task Force)` has deprecated IKEv1. Use it
only for compatibility with legacy devices.

IKEv1 establishes a connection through two negotiations, called phases:

- **Phase 1:** Negotiates the IKE SA and authenticates the peers. This phase
  supports two modes, which differ in how peer identities are protected:
  - **Main (recommended):** Encrypts peer identities.
  - **Aggressive:** Sends peer identities unencrypted for faster setup.
- **Phase 2:** Negotiates IPsec SAs over the IKE SA to protect data traffic.

For IKEv1 connections, Phase 1 settings are configured in an IKE group and Phase
2 settings in an ESP group.

IKEv1 is described in {rfc}`2409` (IKE) and {rfc}`2407` (IPsec DOI). Its support
for NAT traversal is described in {rfc}`3947` and {rfc}`3948`, and Dead Peer
Detection in {rfc}`3706`.

### IKEv2

IKEv2, specified in {rfc}`7296`, is the recommended version.

IKEv2 has no separate phases and always encrypts peer identities. It establishes
the IKE SA and the first Child SA in a single negotiation, and creates
additional Child SAs over the IKE SA for extra tunnels or key renewal.

For IKEv2 connections, IKE SA settings are configured in an IKE group and Child
SA settings in an ESP group.

Other key differences from IKEv1 are:

- IKEv2 supports remote-access connections and post-quantum pre-shared keys,
  which IKEv1 does not.

- IKEv2 supports MOBIKE ({rfc}`4555`), which lets a peer change its IP address
  without re-establishing the connection. VyOS enables MOBIKE by default.

- IKEv2 does not use the {abbr}`DPD (Dead Peer Detection)` timeout and detects
  dead peers through message retransmissions configured under
  `options retransmission`.

### IKE authentication

In site-to-site connections, IKE authenticates peers using one of the following
methods:

- **Pre-shared key:** The same key is configured on both peers in advance.
- **{abbr}`RSA (Rivest-Shamir-Adleman)` keys:** Each peer has its own key pair
  and the other peer's public key.
- **X.509 certificates:** Each peer proves its identity with a certificate
  issued by a trusted {abbr}`CA (Certificate Authority)`.

In remote-access connections, IKE authenticates clients using X.509 certificates
or {abbr}`EAP (Extensible Authentication Protocol)`.

## DPD

With DPD, IKE checks whether an IPsec peer is still reachable.

When the peer is considered dead depends on the IKE version:

- **IKEv1:** The peer does not respond within the DPD timeout.
- **IKEv2:** The peer does not respond even after the check is retransmitted
  multiple times.

The router deletes the SAs of a dead peer. In site-to-site connections, the
configured action defines what happens next:

- **Clear (default):** No new connection is attempted.
- **Trap:** A new connection is established when the router receives traffic
  destined for the peer.
- **Restart:** A new connection is initiated immediately.

Remote-access connections always use Clear.

## Post-quantum pre-shared keys

An attacker could record encrypted IPsec traffic today and decrypt it later with
a quantum computer.

A {abbr}`PPK (Post-Quantum Pre-shared Key)` keeps data traffic confidential even
if a quantum computer breaks the Diffie-Hellman key exchange. It is an
additional key, configured on both peers in advance and never sent over the
network. It supplements peer authentication rather than replacing it. The PPK
does not protect the first IKE SA. PPKs require IKEv2 and are described in
{rfc}`8784`.

## Configuration

### IKE group

An IKE group defines the IKE SA settings and is assigned to a site-to-site peer
or a remote-access connection. The `key-exchange` option selects the IKE
version. Options that apply to only one version are marked in their
descriptions.

````{cfgcmd} set vpn ipsec ike-group \<name\> key-exchange \<ikev1 | ikev2\>

**Configure the IKE version of the specified IKE group.**

If not set, VyOS initiates connections with IKEv2 and accepts both versions from
peers.

If an IKE group is set to IKEv1, or if the version is unset and the group is in
use, VyOS displays a warning at commit.

Remote-access connections and post-quantum pre-shared keys require `ikev2` to be
set explicitly. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP key-exchange ikev2
```

````{cfgcmd} set vpn ipsec ike-group \<name\> proposal \<1-65535\> encryption \<algorithm\>

**Configure the encryption algorithm of the specified IKE proposal.**

An IKE group includes one or more numbered IKE proposals. Each proposal defines
an encryption algorithm, an integrity algorithm, and a Diffie-Hellman group
offered during IKE SA negotiation.

To configure multiple proposals, use a different proposal number for each set of
commands. Define multiple proposals when peers support different algorithms.

Available values are:

- AES-CBC: `aes128`, `aes192`, `aes256`
- AES-CTR: `aes128ctr`, `aes192ctr`, `aes256ctr`
- AES-CCM: `aes128ccm64`, `aes192ccm64`, `aes256ccm64`, `aes128ccm96`,
  `aes192ccm96`, `aes256ccm96`, `aes128ccm128`, `aes192ccm128`, `aes256ccm128`
- AES-GCM: `aes128gcm64`, `aes192gcm64`, `aes256gcm64`, `aes128gcm96`,
  `aes192gcm96`, `aes256gcm96`, `aes128gcm128`, `aes192gcm128`, `aes256gcm128`
- AES-GMAC: `aes128gmac`, `aes192gmac`, `aes256gmac`
- Camellia-CBC: `camellia128`, `camellia192`, `camellia256`
- Camellia-CTR: `camellia128ctr`, `camellia192ctr`, `camellia256ctr`
- Camellia-CCM: `camellia128ccm64`, `camellia192ccm64`, `camellia256ccm64`,
  `camellia128ccm96`, `camellia192ccm96`, `camellia256ccm96`,
  `camellia128ccm128`, `camellia192ccm128`, `camellia256ccm128`
- Other: `3des`, `blowfish128`, `blowfish192`, `blowfish256`, `serpent128`,
  `serpent192`, `serpent256`, `twofish128`, `twofish192`, `twofish256`,
  `cast128`, `chacha20poly1305`
- `null`: no encryption. It differs from leaving the option unset, which
  defaults to `aes128`.

The default is `aes128`.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP proposal 1 encryption aes256
```

````{cfgcmd} set vpn ipsec ike-group \<name\> proposal \<1-65535\> hash \<algorithm\>

**Configure the integrity algorithm of the specified IKE proposal.**

Available values are:

- MD5: `md5`, `md5_128`
- SHA-1: `sha1`, `sha1_160`
- SHA-2: `sha256`, `sha256_96`, `sha384`, `sha512`
- AES: `aesxcbc`, `aescmac`

The default is `sha1`.

With `sha256_96`, the `prf` option must be configured in the same proposal.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP proposal 1 hash sha256
```

````{cfgcmd} set vpn ipsec ike-group \<name\> proposal \<1-65535\> dh-group \<number\>

**Configure the {abbr}`DH (Diffie-Hellman)` group of the specified IKE
proposal.**

Diffie-Hellman key exchange enables two peers to derive a shared secret over an
untrusted network without transmitting it. The DH group defines the mathematical
parameters and key size, determining cryptographic strength. Both peers must
propose the same DH group to establish an IKE SA.

Available values are:

- MODP: `1` (modp768), `2` (modp1024), `5` (modp1536), `14` (modp2048), `15`
  (modp3072), `16` (modp4096), `17` (modp6144), `18` (modp8192)
- MODP with a prime-order subgroup: `22` (modp1024s160), `23` (modp2048s224),
  `24` (modp2048s256)
- Elliptic curve: `19` (ecp256), `20` (ecp384), `21` (ecp521), `25` (ecp192),
  `26` (ecp224), `27` (ecp224bp), `28` (ecp256bp), `29` (ecp384bp), `30`
  (ecp512bp), `31` (curve25519), `32` (curve448)
- ML-KEM: `33` (mlkem512), `34` (mlkem768), `35` (mlkem1024)

The default is `2`.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP proposal 1 dh-group 14
```

````{cfgcmd} set vpn ipsec ike-group \<name\> proposal \<1-65535\> prf \<function\>

**Configure the {abbr}`PRF (Pseudo-Random Function)` of the specified IKE
proposal.**

A PRF derives the IKE SA keys from the Diffie-Hellman shared secret. If not set,
the PRF that matches the integrity algorithm of the proposal is used.

Available values are:

- `prfmd5`
- `prfsha1`
- `prfaesxcbc`
- `prfaescmac`
- `prfsha256`
- `prfsha384`
- `prfsha512`

Configure a PRF in any proposal that uses `sha256_96` for integrity.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP proposal 1 prf prfsha256
```

````{cfgcmd} set vpn ipsec ike-group \<name\> lifetime \<0-86400\>

**Configure the IKE SA lifetime of the specified IKE group, in seconds.**

When the lifetime expires, the peers renew the IKE SA.

The default is 28800 (8 hours).
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP lifetime 14400
```

````{cfgcmd} set vpn ipsec ike-group \<name\> close-action \<none | trap | start\>

**Configure the close action of the specified IKE group.**

When the peer explicitly closes a connection that uses this IKE group, the
router performs the configured action.

Applies only to site-to-site connections.

Available values are:

- `none`: The router takes no action.
- `trap`: The router negotiates a new IPsec SA when it receives traffic destined
  for the peer.
- `start`: The router negotiates a new IPsec SA immediately.

The default is `none`.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP close-action start
```

````{cfgcmd} set vpn ipsec ike-group \<name\> ikev2-reauth

**Enable IKEv2 site-to-site peer reauthentication for the specified IKE group.**

Applies only to IKEv2 site-to-site connections. When the IKE SA lifetime
expires, the peer is authenticated again.

For reauthentication to work, a peer that uses this IKE group must be configured
with `ikev2-reauth inherit` and `connection-type initiate`.

If the peer is configured with `ikev2-reauth inherit` and assigned this IKE
group, set `key-exchange ikev2` on the group. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP ikev2-reauth
```

````{cfgcmd} set vpn ipsec ike-group \<name\> mode \<main | aggressive\>

**Configure the IKEv1 phase 1 mode of the specified IKE group.**

Applies only to IKEv1 site-to-site connections.

The default is `main`.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP mode aggressive
```

````{cfgcmd} set vpn ipsec ike-group \<name\> disable-mobike

**Disable MOBIKE for the specified IKE group.**

Applies only to IKEv2 site-to-site connections.

MOBIKE is enabled by default.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP disable-mobike
```

### Dead Peer Detection

DPD is configured in an IKE group. DPD is active in an IKE group when at least
one `dead-peer-detection` option is set. Other `dead-peer-detection` options use
their default values.

````{cfgcmd} set vpn ipsec ike-group \<name\> dead-peer-detection interval \<2-86400\>

**Configure the DPD interval of the specified IKE group, in seconds.**

If the router receives no IKE or ESP packets from the peer during the DPD
interval, it checks whether the peer is still reachable.

The default is 30.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP dead-peer-detection interval 60
```

````{cfgcmd} set vpn ipsec ike-group \<name\> dead-peer-detection timeout \<2-86400\>

**Configure the IKEv1 DPD timeout of the specified IKE group, in seconds.**

The peer is considered dead if it does not respond within the DPD timeout. In
IKEv2, the retransmission settings determine when the peer is considered dead.

The default is 120.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP dead-peer-detection timeout 90
```

````{cfgcmd} set vpn ipsec ike-group \<name\> dead-peer-detection action \<clear | trap | restart\>

**Configure the DPD action of the specified IKE group.**

If the peer does not respond to DPD checks, the router considers the peer
unreachable and performs the configured action.

Applies only to site-to-site connections.

Available values are:

- `clear`: The router deletes the IKE SA and the IPsec SAs and takes no further
  action.
- `trap`: The router deletes the IKE SA and the IPsec SAs, then negotiates new
  ones when it receives traffic destined for the peer.
- `restart`: The router deletes the IKE SA and the IPsec SAs, then negotiates
  new ones immediately.

The default is `clear`.
````

Example:

```none
set vpn ipsec ike-group IKE-GROUP dead-peer-detection action restart
```

### ESP group

An ESP group defines the IPsec SA settings and is assigned to a site-to-site
peer or a remote-access connection.

````{cfgcmd} set vpn ipsec esp-group \<name\> mode \<tunnel | transport\>

**Configure the encapsulation mode of the specified ESP group.**

Does not apply to remote-access connections.

In `transport` mode, do not set `tunnel <number> local prefix` or
`tunnel <number> remote prefix` on any peer assigned this ESP group. When
`tunnel <number> protocol` is set on such a peer, set `local-address` to a fixed
IP address on the router. Otherwise, the commit fails.

The default is `tunnel`.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP mode transport
```

````{cfgcmd} set vpn ipsec esp-group \<name\> proposal \<1-65535\> encryption \<algorithm\>

**Configure the encryption algorithm of the specified ESP proposal.**

An ESP group includes one or more numbered ESP proposals. Each proposal defines
an encryption algorithm and an integrity algorithm offered during IPsec SA
negotiation.

To configure multiple proposals, use a different proposal number for each set of
commands. Define multiple proposals when peers support different algorithms.

Available values are:

- AES-CBC: `aes128`, `aes192`, `aes256`
- AES-CTR: `aes128ctr`, `aes192ctr`, `aes256ctr`
- AES-CCM: `aes128ccm64`, `aes192ccm64`, `aes256ccm64`, `aes128ccm96`,
  `aes192ccm96`, `aes256ccm96`, `aes128ccm128`, `aes192ccm128`, `aes256ccm128`
- AES-GCM: `aes128gcm64`, `aes192gcm64`, `aes256gcm64`, `aes128gcm96`,
  `aes192gcm96`, `aes256gcm96`, `aes128gcm128`, `aes192gcm128`, `aes256gcm128`
- AES-GMAC (null encryption, integrity only): `aes128gmac`, `aes192gmac`,
  `aes256gmac`
- Camellia-CBC: `camellia128`, `camellia192`, `camellia256`
- Camellia-CTR: `camellia128ctr`, `camellia192ctr`, `camellia256ctr`
- Camellia-CCM: `camellia128ccm64`, `camellia192ccm64`, `camellia256ccm64`,
  `camellia128ccm96`, `camellia192ccm96`, `camellia256ccm96`,
  `camellia128ccm128`, `camellia192ccm128`, `camellia256ccm128`
- Other: `3des`, `blowfish128`, `blowfish192`, `blowfish256`, `serpent128`,
  `serpent192`, `serpent256`, `twofish128`, `twofish192`, `twofish256`,
  `cast128`, `chacha20poly1305`
- `null`: no encryption. It differs from leaving the option unset, which
  defaults to `aes128`.

The default is `aes128`.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP proposal 1 encryption aes256
```

````{cfgcmd} set vpn ipsec esp-group \<name\> proposal \<1-65535\> hash \<algorithm\>

**Configure the integrity algorithm of the specified ESP proposal.**

Available values are:

- MD5: `md5`, `md5_128`
- SHA-1: `sha1`, `sha1_160`
- SHA-2: `sha256`, `sha256_96`, `sha384`, `sha512`
- AES: `aesxcbc`, `aescmac`

The default is `sha1`.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP proposal 1 hash sha256
```

````{cfgcmd} set vpn ipsec esp-group \<name\> proposal \<1-65535\> esn \<disabled | optional | required\>

**Configure {abbr}`ESN (Extended Sequence Number)` mode for the specified ESP
proposal.**

ESP assigns a sequence number to each packet sent using an IPsec SA so the
receiving peer can detect replays. Without ESN, the sequence number is 32 bits.
ESN extends the sequence number to 64 bits. When all sequence numbers of an
IPsec SA are used, ESP cannot send more packets using that SA. The peers renew
the IPsec SA shortly before `lifetime` or `life-packets` is reached.

Available values are:

- `disabled`: The peers use a 32-bit sequence number.

- `optional`: The peers use a 64-bit sequence number (ESN) if both support it.
  Otherwise, they use a 32-bit sequence number.

- `required`: The peers use a 64-bit sequence number (ESN).

The default is `disabled`.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP proposal 1 esn optional
```

````{cfgcmd} set vpn ipsec esp-group \<name\> pfs \<enable | disable | dh-group\<number\>\>

**Configure {abbr}`PFS (Perfect Forward Secrecy)` mode for the specified ESP
group.**

Without PFS, the peers derive IPsec SA keys from the IKE SA keys. With PFS, the
peers perform a DH key exchange during IPsec SA renewal and derive new keys from
both the IKE SA keys and the DH shared secret. The DH group defines the
mathematical parameters of this key exchange.

Available values are:

- `enable`: The peers use PFS with the DH group from the first proposal in the
  IKE group.

- `disable`: The peers do not use PFS.

- `dh-group<number>`: The peers use PFS with the specified DH group.

The default is `enable`.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP pfs dh-group14
```

````{cfgcmd} set vpn ipsec esp-group \<name\> lifetime \<30-86400\>

**Configure the IPsec SA lifetime of the specified ESP group, in seconds.**

The peers renew the IPsec SA shortly before the lifetime expires. If the renewal
fails, the IPsec SA is deleted when the lifetime expires.

This limit works together with `life-bytes` and `life-packets`: whichever is
reached first triggers the renewal.

The default is 3600 (1 hour).
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP lifetime 1800
```

````{cfgcmd} set vpn ipsec esp-group \<name\> life-bytes \<1024-26843545600000\>

**Configure the IPsec SA lifetime of the specified ESP group, in bytes.**

The peers renew the IPsec SA shortly before it has processed the specified
number of bytes. If the renewal fails, the IPsec SA is deleted when that number
is reached. This limit works together with `lifetime` and `life-packets`:
whichever is reached first triggers the renewal.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP life-bytes 1073741824
```

````{cfgcmd} set vpn ipsec esp-group \<name\> life-packets \<1000-26843545600000\>

**Configure the IPsec SA lifetime of the specified ESP group, in packets.**

The peers renew the IPsec SA shortly before it has processed the specified
number of packets. If the renewal fails, the IPsec SA is deleted when that
number is reached. This limit works together with `lifetime` and `life-bytes`:
whichever is reached first triggers the renewal.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP life-packets 1000000
```

````{cfgcmd} set vpn ipsec esp-group \<name\> disable-rekey

**Disable IPsec SA renewal by the router for the specified ESP group.**

By default, the router initiates IPsec SA renewal shortly before `lifetime`,
`life-bytes`, or `life-packets` is reached. With `disable-rekey`, only the peer
initiates renewal, and the router responds to its requests. If the peer does not
renew the IPsec SA, the router deletes it when the first of these limits is
reached.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP disable-rekey
```

````{cfgcmd} set vpn ipsec esp-group \<name\> compression

**Enable packet data compression for the specified ESP group.**

Applies only to site-to-site connections.

The peers compress packet data before ESP encrypts it if both support
{abbr}`IPComp (IP Payload Compression Protocol)`, which IKE negotiates when it
establishes the IPsec SA. Compression is disabled by default.
````

Example:

```none
set vpn ipsec esp-group ESP-GROUP compression
```

### Pre-shared keys

The router uses pre-shared keys to authenticate site-to-site peers configured
with `authentication mode pre-shared-secret`. It selects the matching key for a
peer based on the IDs configured for each key.

````{cfgcmd} set vpn ipsec authentication psk \<name\> id \<id\>

**Configure an ID of the specified pre-shared key.**

The router uses this key during IKE authentication if either peer presents one
of this key's IDs.

Repeat this command to add multiple IDs to the key.

A pre-shared key requires at least one ID and a `secret`. Otherwise, the commit
fails.
````

Example:

```none
set vpn ipsec authentication psk PSK-1 id 192.0.2.1
```

````{cfgcmd} set vpn ipsec authentication psk \<name\> dhcp-interface \<interface\>

**Configure the DHCP interfaces whose IP addresses are used as IDs of the
specified pre-shared key.**

At commit, the router adds the IP addresses of the specified interfaces to the
key as IDs.

Repeat this command to add multiple interfaces.

A pre-shared key requires a `secret` and at least one explicit ID configured
via `set vpn ipsec authentication psk <name> id <id>`. Otherwise, the commit
fails.
````

Example:

```none
set vpn ipsec authentication psk PSK-1 dhcp-interface eth1
```

````{cfgcmd} set vpn ipsec authentication psk \<name\> secret \<secret\>

**Configure the secret of the specified pre-shared key.**

Configure the same secret on both peers so that they can authenticate each
other.

A pre-shared key requires a `secret` and at least one `id`. Otherwise, the
commit fails.
````

Example:

```none
set vpn ipsec authentication psk PSK-1 secret MySecretKey
```

````{cfgcmd} set vpn ipsec authentication psk \<name\> secret-type \<plaintext | base64 | hex\>

**Configure the secret format of the specified pre-shared key.**

The router decodes the secret according to this format before using it for IKE
authentication. The peers can use different formats as long as the decoded
secrets are identical.

Available values are:

- `plaintext`: The secret is an ASCII string.
- `base64`: The secret is Base64-encoded.
- `hex`: The secret is hexadecimal-encoded.

The default is `plaintext`.
````

Example:

```none
set vpn ipsec authentication psk PSK-1 secret-type base64
```

### Post-quantum pre-shared keys

With a {abbr}`PPK (Post-Quantum Pre-shared Key)`, the peers derive IPsec SA keys
from both the Diffie-Hellman shared secret and the PPK. As a result, the IPsec
SA keys remain secret even if a quantum computer breaks the Diffie-Hellman key
exchange. PPKs require IKEv2.

````{cfgcmd} set vpn ipsec authentication ppk \<name\> id \<id\>

**Configure an ID of the specified PPK.**

Configure the same ID on both peers so that they identify the same PPK during
IKEv2 negotiation. Repeat this command to add multiple IDs.

Each ID must be unique among the PPKs configured on the router. A PPK requires
at least one ID and a `secret`. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec authentication ppk PPK-1 id PPK-ID-1
```

````{cfgcmd} set vpn ipsec authentication ppk \<name\> secret \<secret\>

**Configure the secret of the specified PPK.**

Configure the same secret on both peers so that they derive the same IPsec SA
keys. Use a randomly generated secret with at least 256 bits of entropy
({rfc}`8784`).

A PPK requires a `secret` and at least one `id`. Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec authentication ppk PPK-1 secret REPLACE-WITH-RANDOM-SECRET
```

````{cfgcmd} set vpn ipsec authentication ppk \<name\> secret-type \<plaintext | base64 | hex\>

**Configure the secret format of the specified PPK.**

The router decodes the secret according to this format before using it to derive
IPsec SA keys. The peers can use different formats as long as the decoded
secrets are identical.

Available values are:

- `plaintext`: The secret is an ASCII string.
- `base64`: The secret is Base64-encoded.
- `hex`: The secret is hexadecimal-encoded.

The default is `plaintext`.
````

Example:

```none
set vpn ipsec authentication ppk PPK-1 secret-type hex
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication ppk id \<id\>

**Configure the PPK ID of the specified site-to-site peer.**

Configure the same ID on the peer so that the router and the peer identify the
same PPK during IKEv2 negotiation.

The ID must be one of the IDs of a PPK configured on the router. If no PPK has
this ID, the router establishes the connection without a PPK. If the peer is
configured with `authentication ppk required`, the router does not establish
the connection.

If the peer initiates the connection with a different PPK ID, the router
rejects the connection.

The IKE group assigned to the peer must have `key-exchange ikev2`. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication ppk id PPK-ID-1
```

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> authentication ppk required

**Require a PPK for the specified site-to-site peer.**

By default, if the peer does not use a PPK, the router establishes the
connection without it. With this option, the router establishes the connection
only if the peer also uses a PPK.

When the router initiates the connection, `authentication ppk id` must also be
set. If it is not set, the router does not establish the connection.

The IKE group assigned to the peer must have `key-exchange ikev2`. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 authentication ppk required
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication ppk id \<id\>

**Configure the PPK ID of the specified remote-access connection.**

Configure the same ID on the clients so that the router and the clients
identify the same PPK during IKEv2 negotiation.

The ID must be one of the IDs of a PPK configured on the router. If no PPK has
this ID, the router establishes the connection without a PPK. If the connection
is configured with `authentication ppk required`, the router does not establish
the connection.

If a client sends a different PPK ID, the router rejects the connection.

The IKE group assigned to the connection must have `key-exchange ikev2`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection RA-1 authentication ppk id PPK-ID-1
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> authentication ppk required

**Require a PPK for the specified remote-access connection.**

By default, if the client does not use a PPK, the router establishes the
connection without it. With this option, the router establishes the connection
only if the client also uses a PPK.

The IKE group assigned to the connection must have `key-exchange ikev2`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection RA-1 authentication ppk required
```

### Childless IKE SA

````{cfgcmd} set vpn ipsec site-to-site peer \<name\> childless \<allow | prefer | force | never\>

**Configure childless IKE SA support for the specified site-to-site peer.**

Available values are:

- `allow`: Accepts regular and childless IKE SAs when the peer initiates the
  connection, but establishes a regular IKE SA when connecting to the peer.
- `prefer`: Accepts regular and childless IKE SAs when the peer initiates the
  connection and, when connecting to the peer, establishes a childless IKE SA if
  the peer supports childless IKE SAs, or a regular IKE SA if it does not.
- `force`: Accepts only childless IKE SAs when the peer initiates the
  connection and establishes a childless IKE SA when connecting to the peer. If
  the peer does not support childless IKE SAs, the router does not establish
  the connection.
- `never`: Accepts only regular IKE SAs when the peer initiates the connection
  and establishes a regular IKE SA when connecting to the peer. 

If not set, the router behaves as with `allow`.

The IKE group assigned to the peer must have `key-exchange ikev2`. Otherwise,
the commit fails.
````

Example:

```none
set vpn ipsec site-to-site peer PEER-1 childless prefer
```

````{cfgcmd} set vpn ipsec remote-access connection \<name\> childless \<allow | prefer | force | never\>

**Configure childless IKE SA support for the specified remote-access
connection.**

Available values are:

- `allow`, `prefer`: Accepts regular and childless IKE SAs from clients.
- `force`: Accepts only childless IKE SAs from clients.
- `never`: Accepts only regular IKE SAs from clients.

The IKE group assigned to the connection must have `key-exchange ikev2`.
Otherwise, the commit fails.
````

Example:

```none
set vpn ipsec remote-access connection RA-1 childless prefer
```

### Optional settings

````{cfgcmd} set vpn ipsec interface \<interface\>

**Configure an interface for IPsec.**

The router uses only the specified interfaces for IPsec. If the option is not
set, the router uses all interfaces.

Repeat this command to add multiple interfaces.

An interface must exist. Otherwise, the commit fails. For dynamic interfaces,
such as `pppoe0`, a missing interface causes only a warning.
````

Example:

```none
set vpn ipsec interface eth1
```

````{cfgcmd} set vpn ipsec disable-uniqreqids

**Preserve previous IKE SAs when a peer establishes a new IKE SA.**

Does not apply to remote-access connections.

By default, when a peer establishes a new IKE SA and indicates that it has lost
its previous IKE SAs with the router, for example after a reboot, the router
deletes previous IKE SAs of that peer.

With this option, the router preserves previous IKE SAs so that multiple peers
that present the same ID during IKE authentication, such as an IP address or a
domain name, can stay connected at the same time.

The `unique` option of a site-to-site peer overrides this option.
````

Example:

```none
set vpn ipsec disable-uniqreqids
```

````{cfgcmd} set vpn ipsec log level \<0-2\>

**Configure the IPsec logging level.**

- `0`: The router logs IKE and IPsec SA lifecycle events, such as establishment,
  renewal, and deletion.
- `1`: In addition to level `0` events, the router logs errors, sent and
  received IKE messages, and events such as DPD requests.
- `2`: In addition to level `0` and `1` events, the router logs diagnostic
  information, such as SA state changes.

The default is `1`.
````

Example:

```none
set vpn ipsec log level 2
```

````{cfgcmd} set vpn ipsec options disable-route-autoinstall

**Disable the automatic installation of routes for IPsec tunnels.**

By default, the router installs routes for established IPsec tunnels. With this
option, the router does not install them.
````

Example:

```none
set vpn ipsec options disable-route-autoinstall
```

````{cfgcmd} set vpn ipsec options flexvpn

**Enable Cisco FlexVPN compatibility.**

Applies only to IKEv2 connections.

By default, if the router requests a virtual IP address (`virtual-address`) from
a Cisco FlexVPN peer, the peer accepts tunnel traffic only from that assigned
address. With this option, the router identifies itself as FlexVPN-compatible
during IKEv2 negotiation, so the peer also accepts traffic from other source
addresses.
````

Example:

```none
set vpn ipsec options flexvpn
```

````{cfgcmd} set vpn ipsec options interface \<interface\>

**Configure the interface for virtual IP addresses.**

The router assigns the virtual IP addresses that it receives from peers to the
specified interface. If not set, the router assigns them to the interface that
it uses to send traffic to the peer.
````

Example:

```none
set vpn ipsec options interface dum0
```

(ikev2-retransmission)=

#### Retransmission

If a peer does not respond to an IKE message, the router retransmits it up to
`attempts` times. It waits `timeout` seconds before the first retransmission
and multiplies the delay by `base` after each retransmission. If the peer does
not respond within the delay after the last retransmission, the router
considers the peer dead.

With the default settings (`attempts` = `5`, `timeout` = `4`, `base` = `1.8`),
retransmission proceeds as follows:

| Event                | Delay (seconds) | Total delay (seconds) |
|----------------------|-----------------|-----------------------|
| Retransmission 1     | 4               | 4                     |
| Retransmission 2     | 7.2             | 11.2                  |
| Retransmission 3     | 13.0            | 24.2                  |
| Retransmission 4     | 23.3            | 47.5                  |
| Retransmission 5     | 42.0            | 89.5                  |
| Peer considered dead | 75.6            | 165.1                 |

````{cfgcmd} set vpn ipsec options retransmission attempts \<1-65535\>

**Configure the maximum number of IKE message retransmissions.**

The default is 5.
````

Example:

```none
set vpn ipsec options retransmission attempts 3
```

````{cfgcmd} set vpn ipsec options retransmission base \<1.0-5.0\>

**Configure the delay multiplier for IKE message retransmissions.**

The default is `1.8`.
````

Example:

```none
set vpn ipsec options retransmission base 2.0
```

````{cfgcmd} set vpn ipsec options retransmission timeout \<1-1000\>

**Configure the initial delay, in seconds, for IKE message retransmissions.**

The default is `4`.
````

Example:

```none
set vpn ipsec options retransmission timeout 2
```

## Operation

````{opcmd} show vpn ipsec connections

**Show the state of IKE and IPsec connections.**

For each IKE connection, the output also lists its IPsec connections.
````
