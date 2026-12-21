---
myst:
  html_meta:
    description: |
      Generate RSA key pairs on VyOS and exchange the public keys between IPsec
      site-to-site peers, including a peer with a dynamic IP address.
    keywords: rsa, key-pair, pki, ipsec, site-to-site, vpn, dynamic address
---

(rsa-keys)=

# RSA keys

{abbr}`RSA (Rivest-Shamir-Adleman)` keys are used for encryption and digital
signatures. They come in pairs: a private key, which the owner keeps secret,
and a matching public key, which the owner shares. A signature created with the
private key is verified with the public key.

In VyOS, RSA key pairs are used by IPsec peers to authenticate each other. A
key pair is generated on each router. Its private key stays on the router, and
its public key is configured on the peer. During
{abbr}`IKE (Internet Key Exchange)` authentication, the router signs data with
its private key, and the peer verifies the signature with the router's public
key. The peers identify each other by IDs, so a peer with a dynamic IP address
can authenticate to a peer with a static IP address.

## Configuration

To configure RSA keys for a site-to-site peer, see
{ref}`IPsec site-to-site VPN <site2site-ipsec>`.

## Operation

### Generate keys

````{opcmd} generate pki key-pair install \<name\>

Generate an RSA, {abbr}`DSA (Digital Signature Algorithm)`, or
{abbr}`EC (Elliptic Curve)` key pair with the specified name.

The command prompts for the key type, the key size, a passphrase for the
private key, and whether to install each key. Press Enter to accept the default
value, shown in parentheses or as an uppercase letter in brackets (for example,
`Y` in `[Y/n]`). This generates a 2048-bit RSA key pair with an unencrypted
private key.

When run from configuration mode with `run`, the command then adds the keys to
the configuration. The keys take effect after the commit. In operational mode,
the output instead lists the commands for adding the keys to the configuration
manually. Enter them in configuration mode.
````

### Exchange public keys

Each router needs the other router's public key. Follow these steps to exchange
the public keys of a router and its peer:

1. On the router, display its public key. Enter the following command in
   configuration mode, without `run`. Otherwise, the command fails.

   ```none
   show pki key-pair <local-name> public key
   ```

2. On the peer, add the public key to the configuration:

   ```none
   set pki key-pair <remote-name> public key '<key>'
   ```

   Use a name that differs from the name of the key pair generated on the peer.
   Otherwise, the router's public key replaces the peer's own public key.

3. Commit the configuration.

4. Copy the peer's public key to the router: display it on the peer as in
   step 1, add it on the router as in step 2, and commit the configuration.

## Example

### Peer with a dynamic IP address

The following example connects two sites with a policy-based VPN. The routers
PEER1 and PEER2 secure the traffic between the LANs `192.168.0.0/24` and
`192.168.1.0/24`. PEER1 obtains its IP address through DHCP and is the
initiator. PEER2 has a static IP address and is the responder. On each router,
`LOCAL-KEY` is the router's key pair, and `REMOTE-KEY` holds the peer's public
key.

#### Router configuration

PEER1:

```none
set interfaces ethernet eth0 address dhcp
set interfaces ethernet eth1 address 192.168.0.1/24
set vpn ipsec interface eth0
set vpn ipsec ike-group IKE-GROUP key-exchange ikev2
set vpn ipsec ike-group IKE-GROUP close-action start
set vpn ipsec ike-group IKE-GROUP dead-peer-detection action restart
set vpn ipsec ike-group IKE-GROUP proposal 10 dh-group 14
set vpn ipsec ike-group IKE-GROUP proposal 10 encryption aes256
set vpn ipsec ike-group IKE-GROUP proposal 10 hash sha256
set vpn ipsec esp-group ESP-GROUP proposal 10 encryption aes256
set vpn ipsec esp-group ESP-GROUP proposal 10 hash sha256
set vpn ipsec site-to-site peer PEER2 authentication mode rsa
set vpn ipsec site-to-site peer PEER2 authentication local-id peer1.example.com
set vpn ipsec site-to-site peer PEER2 authentication remote-id peer2.example.com
set vpn ipsec site-to-site peer PEER2 authentication rsa local-key LOCAL-KEY
set vpn ipsec site-to-site peer PEER2 authentication rsa remote-key REMOTE-KEY
set vpn ipsec site-to-site peer PEER2 connection-type initiate
set vpn ipsec site-to-site peer PEER2 ike-group IKE-GROUP
set vpn ipsec site-to-site peer PEER2 default-esp-group ESP-GROUP
set vpn ipsec site-to-site peer PEER2 local-address any
set vpn ipsec site-to-site peer PEER2 remote-address 198.51.100.2
set vpn ipsec site-to-site peer PEER2 tunnel 1 local prefix 192.168.0.0/24
set vpn ipsec site-to-site peer PEER2 tunnel 1 remote prefix 192.168.1.0/24
```

PEER2:

```none
set interfaces ethernet eth0 address 198.51.100.2/30
set interfaces ethernet eth1 address 192.168.1.1/24
set protocols static route 0.0.0.0/0 next-hop 198.51.100.1
set vpn ipsec interface eth0
set vpn ipsec ike-group IKE-GROUP key-exchange ikev2
set vpn ipsec ike-group IKE-GROUP proposal 10 dh-group 14
set vpn ipsec ike-group IKE-GROUP proposal 10 encryption aes256
set vpn ipsec ike-group IKE-GROUP proposal 10 hash sha256
set vpn ipsec esp-group ESP-GROUP proposal 10 encryption aes256
set vpn ipsec esp-group ESP-GROUP proposal 10 hash sha256
set vpn ipsec site-to-site peer PEER1 authentication mode rsa
set vpn ipsec site-to-site peer PEER1 authentication local-id peer2.example.com
set vpn ipsec site-to-site peer PEER1 authentication remote-id peer1.example.com
set vpn ipsec site-to-site peer PEER1 authentication rsa local-key LOCAL-KEY
set vpn ipsec site-to-site peer PEER1 authentication rsa remote-key REMOTE-KEY
set vpn ipsec site-to-site peer PEER1 connection-type none
set vpn ipsec site-to-site peer PEER1 ike-group IKE-GROUP
set vpn ipsec site-to-site peer PEER1 default-esp-group ESP-GROUP
set vpn ipsec site-to-site peer PEER1 local-address 198.51.100.2
set vpn ipsec site-to-site peer PEER1 remote-address any
set vpn ipsec site-to-site peer PEER1 tunnel 1 local prefix 192.168.1.0/24
set vpn ipsec site-to-site peer PEER1 tunnel 1 remote prefix 192.168.0.0/24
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
