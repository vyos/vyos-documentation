---
lastproofread: '2026-01-26'
---

(secure-boot)=

# Secure Boot

Starting with VyOS 1.5.2, published VyOS LTS images support UEFI Secure Boot.
They install and boot on systems with Secure Boot enabled and active. You do
not need to disable Secure Boot or enroll any keys.

The VyOS boot loader is signed with the Microsoft UEFI CA, which is trusted by
default on most UEFI platforms. The Linux Kernel and all Kernel modules
shipped with the image, including the drivers used by the accelerated
dataplane, are signed by VyOS Networks.

(secure-boot-support)=

## Supported releases and platforms

### Release types

Only LTS release images are signed for Secure Boot.

| Image type | Signed | Boots with Secure Boot enabled |
|---|---|---|
| LTS 1.5.2 and later | Yes | Yes |
| LTS 1.5.1 and earlier | No | No |
| Stream | No | No |
| Rolling | No | No |

A signature states that VyOS Networks stands behind the contents of an image.
Signing is therefore applied only to LTS release images that have passed
release validation.

:::{note}
Stream and rolling images cannot be deployed on platforms where Secure Boot is
mandatory and cannot be disabled, for example some public cloud instance
types. Use an LTS image on these platforms.
:::

### Architectures

Secure Boot is supported on x86-64 (`amd64`) only. ARM64 images do not
support Secure Boot in VyOS 1.5.2.

### Validated platforms

Secure Boot, including the accelerated dataplane, is validated on the
following platforms:

- Dell PowerEdge R650
- Dell PowerEdge R6615
- Supermicro AS-1116CS-TN
- AWS `c6in.2xlarge` with ENA
- GCP `c4n-highcpu-8` with gVNIC
- Azure `Standard_D8ls_v5` with Accelerated Networking

Other UEFI platforms that meet the [requirements](#secure-boot-requirements)
are expected to work, but are not part of release validation.

(secure-boot-requirements)=

### Platform requirements

- The system must boot in UEFI mode. Legacy BIOS and
  {abbr}`CSM (Compatibility Support Module)` boot do not support Secure Boot.
- The firmware must trust the Microsoft UEFI CA used for third-party
  boot loaders (often called the "Microsoft 3rd Party UEFI CA" or
  "Microsoft Corporation UEFI CA"). Most platforms trust it by default, but
  some firmware lets you remove it or ships a Windows-only key set. If it is
  not trusted, the firmware refuses to start VyOS.
- Virtual machines must use UEFI firmware with Secure Boot support and the
  Microsoft keys enrolled. See [Local hypervisors](#secure-boot-hypervisors).
- Cloud instances must be launched with the provider's Secure Boot feature
  enabled. See [Cloud](#secure-boot-cloud).

(secure-boot-compat)=

## Compatibility between signed and unsigned images

The table shows which images boot depending on the Secure Boot state of the
platform.

| Image | Secure Boot disabled | Secure Boot enabled |
|---|---|---|
| Signed LTS image (1.5.2 and later) | Boots | Boots |
| Unsigned image (older LTS, stream, rolling) | Boots | Does not boot |

Signed images keep working on platforms without Secure Boot, or with Secure
Boot disabled. You can use the same image everywhere.

VyOS can keep several images installed side by side (see
{ref}`update_vyos`). Enabling Secure Boot does not remove older images, but
only signed images in the boot menu will boot. If you select an unsigned
image while Secure Boot is enabled, the boot fails with:

```none
error: bad shim signature
error: you need to load the kernel first
```

To boot an older unsigned image, for example to roll back, disable Secure Boot
on the platform first.

When the running system has Secure Boot enabled, {opcmd}`add system image`
verifies that the new image is signed. If it is not, the installation is
aborted before any files are copied:

% stop_vyoslinter

```none
vyos@vyos:~$ add system image /tmp/vyos-unsigned-amd64.iso
Validating image compatibility
Validating image checksums
Validating Secure Boot signature
Secure Boot is enabled, but the Linux Kernel of the new image is not signed by an enrolled key. The new image would not boot.
Exiting from VyOS installation
```

% start_vyoslinter

On systems with Secure Boot disabled, or booted in legacy BIOS mode, the check
is skipped.

## New installation

Install a signed LTS image as described in {ref}`permanent_installation`, with
Secure Boot enabled. No additional steps are needed. After the first boot,
[verify the Secure Boot status](#secure-boot-operation).

(secure-boot-migration)=

## Upgrading to a release with Secure Boot support

This section covers systems that run an image without Secure Boot support
(an older LTS, stream, or rolling image) and must move to a signed LTS image.

Upgrading does not change how the system boots. After the upgrade, the system
continues to boot with its current firmware settings. You can enable Secure
Boot afterward, as a separate step, if the platform supports it.

1. Save a backup of your configuration.
2. Add the signed LTS image with {opcmd}`add system image` and set it as the
   default boot image. See {ref}`update_vyos`.
3. Reboot and confirm that the system works on the new image, still with
   Secure Boot disabled.
4. Enable Secure Boot on the platform, as described below for your
   deployment type.
5. Boot the system and [verify the Secure Boot status](#secure-boot-operation).

Older images remain installed but will not boot while Secure Boot is enabled.
See [Compatibility](#secure-boot-compat).

:::{note}
If the system was installed in legacy BIOS mode, it may need to be
reinstalled in UEFI mode before Secure Boot can be enabled. Save your
configuration first and restore it after the reinstallation.
:::

### Bare metal

1. Enter the firmware setup (UEFI setup utility) of the system.
2. Make sure the boot mode is UEFI and CSM/legacy boot is disabled.
3. Make sure the Secure Boot key database includes the Microsoft UEFI CA for
   third-party boot loaders. On many servers this is part of the default or
   "standard" Secure Boot policy.
4. Enable Secure Boot, save, and reboot.

Refer to the documentation of your hardware vendor for the exact menu names.

(secure-boot-hypervisors)=

### Local hypervisors

The virtual machine must use UEFI firmware with Secure Boot support and the
Microsoft keys enrolled.

- **KVM/libvirt**: use the Secure Boot-capable OVMF firmware and a variable
  store with the Microsoft keys pre-enrolled.
- **Proxmox VE**: set the BIOS of the VM to `OVMF (UEFI)` and use an EFI disk
  with "Pre-Enroll keys" enabled.
- **VMware ESXi**: set the firmware of the VM to EFI and enable
  "Secure Boot" in the boot options of the VM.
- **Microsoft Hyper-V**: use a Generation 2 VM and select the
  "Microsoft UEFI Certificate Authority" Secure Boot template. The default
  "Microsoft Windows" template does not trust the VyOS boot loader.

A VM that uses legacy BIOS firmware, or a Generation 1 VM on Hyper-V, cannot
be switched to Secure Boot in place. Deploy a new VM with UEFI firmware and
restore the configuration.

(secure-boot-cloud)=

### Cloud

Whether Secure Boot can be enabled on an existing instance depends on the
cloud provider. If it cannot, deploy a new instance from the signed LTS image
with Secure Boot enabled and restore the configuration.

- **AWS**: launch the instance from the signed VyOS LTS AMI, which uses UEFI
  boot mode with UEFI Secure Boot enabled. See {doc}`cloud/aws`.
- **GCP**: use a Shielded VM with Secure Boot enabled. See {doc}`cloud/gcp`.
- **Azure**: use a Generation 2 VM with Trusted Launch and Secure Boot
  enabled. See {doc}`cloud/azure`.

Refer to the documentation of your cloud provider for how to enable Secure
Boot on new and existing instances.

## Moving from Secure Boot LTS to stream or rolling

Stream and rolling images are not signed, so they do not boot while Secure
Boot is enabled, and {opcmd}`add system image` refuses to install them.

1. Disable Secure Boot on the platform, using the reverse of the steps for
   your deployment type in
   [Upgrading to a release with Secure Boot support](#secure-boot-migration).
   On cloud platforms where Secure Boot cannot be disabled, stream and rolling
   images cannot be used.
2. Boot the system and confirm that {opcmd}`show secure-boot` reports Secure
   Boot as disabled.
3. Add the stream or rolling image with {opcmd}`add system image` and reboot.

To return to Secure Boot later, install a signed LTS image first, then
re-enable Secure Boot.

(secure-boot-operation)=

## Verifying Secure Boot status

```{opcmd} show secure-boot

Show whether the system was booted with UEFI Secure Boot enabled.

:::{code-block} none
vyos@vyos:~$ show secure-boot
Secure Boot            State
---------------------  -------
Supported by firmware  Yes
Enabled in firmware    Yes
Linux Kernel signed    Yes
Active                 Yes
:::

On a system booted in legacy BIOS mode, the command also prints
`System run in legacy BIOS mode!` and reports Secure Boot as disabled.
```

```{opcmd} show secure-boot detail

Show the issuer and subject of the certificate used to sign the running
Linux Kernel.

:::{code-block} none
vyos@vyos:~$ show secure-boot detail
Component     Path                        Signed by
------------  --------------------------  -----------------------------------------------------
shim          sda2:/EFI/VyOS/shimx64.efi  Microsoft Windows UEFI Driver Publisher
                                          -> Microsoft Corporation UEFI CA 2011
                                          -> Microsoft Corporation Third Party Marketplace Root
                                          Microsoft UEFI CA 2023 signer
                                          -> Microsoft UEFI CA 2023
                                          -> Microsoft RSA Devices Root CA 2021
GRUB          sda2:/EFI/VyOS/grubx64.efi  Debian Secure Boot Signer 2022 - grub2
                                          -> Debian Secure Boot CA
Linux Kernel  /boot/vmlinuz               VyOS Networks Secure Boot Signer 2025 - linux
                                          -> VyOS Networks Secure Boot CA
:::

If Secure Boot is disabled, the command fails with `SecureBoot disabled`.
```

```{opcmd} show secure-boot keys

Show the certificates enrolled for Secure Boot on the system.
```

The Secure Boot state is also included in the output of {opcmd}`show version`.
The value is `enabled`, `disabled`, or `n/a (BIOS)` on systems booted in legacy
BIOS mode:

```none
vyos@vyos:~$ show version | match Secure
Secure Boot:      enabled
```

(secure-boot-limitations)=

## Limitations

- Only LTS release images are signed. Stream and rolling images do not boot
  with Secure Boot enabled.
- Secure Boot is supported on x86-64 only. ARM64 is not supported.
- The platform must boot in UEFI mode and trust the Microsoft UEFI CA for
  third-party boot loaders.
- Older unsigned images that remain installed do not boot while Secure Boot is
  enabled.
- Kernel modules that are not shipped with the image, such as third-party or
  out-of-tree drivers, cannot be loaded.

## Troubleshooting

If the boot fails with this message:

```none
error: bad shim signature
error: you need to load the kernel first
```

an unsigned image (older LTS, stream, or rolling) was selected in the boot
menu while Secure Boot is enabled. Select a signed LTS image, or disable
Secure Boot to boot the older image.

If the firmware refuses to start VyOS at all, check that the platform boots in
UEFI mode and trusts the Microsoft UEFI CA for third-party boot loaders. See
[Platform requirements](#secure-boot-requirements).
