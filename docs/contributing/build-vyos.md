---
lastproofread: '2026-11-07'
---

(build)=

# Build VyOS

There are different ways you can build VyOS. Building using a
{ref}`build_docker`
container is the easiest way because all dependencies are managed for you.
Alternatively, you can set up your own build machine and run a
{ref}`build_native` build.

This will guide you through the process of building a VyOS ISO using [Docker].
This process has been tested on clean installs of Debian Bookworm.

:::{note}
Starting with VyOS 1.4, only source code and Debian package
repositories of the rolling release (the `rolling` branch) are publicly
available.

The source code and pre-built Debian package repositories of LTS releases
are only available to subscription holders (customers and active community
members with contributors subscriptions).

The following includes the build process for VyOS rolling release.
:::

## Prerequisites

### Get the Source Code

Both the Docker and the native build use the `vyos-build` [repository].
Fetch the latest source code from GitHub:

```none
$ git clone -b rolling --single-branch https://github.com/vyos/vyos-build
```

On macOS, clone the sources inside the build container instead, see the
note in {ref}`build_docker`.

(build_docker)=

### Docker

Install Docker Engine on your build host by following the official
[Docker installation guide for Debian][docker]. It is kept up to date
with the current Docker packages and repository setup.

To use Docker without `sudo`, add your current non-root user to the `docker`
group: `sudo usermod -aG docker yourusername`.

:::{hint}
Adding a user to the `docker` group grants privileges equivalent to
`root`. It is recommended to remove the non-root user from the `docker`
group after building the VyOS ISO. See also [Docker as non-root].
:::

:::{note}
The build process must run on a local file system. Building on SMB or
NFS shares will cause the container to fail. VirtualBox shared folders are
also not supported because block device operations are not implemented.

On macOS, do not bind mount a directory from your home folder into the
container. Use a Docker volume instead and clone the sources inside the
container directly into the volume:

```none
$ docker volume create vyos-build
$ docker run --rm -it --privileged -v vyos-build:/vyos -w /vyos vyos/vyos-build:rolling bash
vyos_bld@8153428c7e1f:/vyos$ git clone -b rolling --single-branch https://github.com/vyos/vyos-build .
```

This gives the same `/vyos` layout as a bind mount. Skip the host-side
`cd vyos-build` and `docker run` steps in {ref}`build-iso` and run the
build commands in this container.

macOS file systems (APFS, HFS+) are case-insensitive by default. The Linux
kernel source tree contains files whose names differ only in case (e.g.
`xt_CONNMARK.h` and `xt_connmark.h`). On such a file system one file
overwrites the other and the kernel build fails or produces broken
binaries. A Docker volume lives on the Linux file system of the Docker VM
and is case-sensitive. If you must use a host directory, put it on a
case-sensitive APFS volume.
:::

#### Build Container

The container can be built by hand or by fetching the pre-built one from
DockerHub. It is recommended to use the pre-built containers from the
[VyOS DockerHub organisation](https://hub.docker.com/u/vyos). The container
is built from Docker packages automatically after every commit to the
`vyos-build` repository (this process may take 2-3 hours).

:::{note}
If you use the pre-built container, it will be automatically
downloaded from DockerHub if it is not found on your local machine when
you build the ISO.
:::

##### Dockerhub

To manually download the container from DockerHub, run:

```none
$ docker pull vyos/vyos-build:rolling  # For VyOS rolling release
```

##### Build from source

The container can also be built directly from source. Run the following
inside your `vyos-build` checkout:

```none
$ docker build -t vyos/vyos-build:rolling docker
```

:::{note}
VyOS switched to Debian Bookworm (12) in the `rolling` branch.
Due to software version updates, it is recommended to use the official
Docker Hub image to build VyOS ISO.
:::

#### Tips and Tricks

You can create Bash aliases to easily launch the latest container per release
train (`rolling`). Add the following to your `.bash_aliases` file:

```none
alias vybld='docker pull vyos/vyos-build:rolling && docker run --rm -it \
    -v "$(pwd)":/vyos \
    -v "$HOME/.gitconfig":/etc/gitconfig \
    -v "$HOME/.bash_aliases":/home/vyos_bld/.bash_aliases \
    -v "$HOME/.bashrc":/home/vyos_bld/.bashrc \
    -w /vyos --privileged --sysctl net.ipv6.conf.lo.disable_ipv6=0 \
    -e GOSU_UID=$(id -u) -e GOSU_GID=$(id -g) \
    vyos/vyos-build:rolling bash'
```

Now you have a new alias `vybld` that launches development containers in
your current working directory.

:::{note}
Some VyOS packages (namely vyos-1x) come with build-time tests which
verify some of the internal library calls that they work as expected. Those
tests are carried out through the Python Unittest module. If you want to
build the `vyos-1x` package (which is our main development package) you
need to start your Docker container using the following argument:
`--sysctl net.ipv6.conf.lo.disable_ipv6=0`, otherwise those tests will
fail.
:::

(build_native)=

### Native Build

To build VyOS natively, you need a properly configured build host with
Debian Bookworm installed.

For required packages, refer to the `docker/Dockerfile` file in the
[repository]. The `./build-vyos-image` script will also warn you if any
dependencies are missing.

Once the build host is prepared, run the build commands from {ref}`build-iso`
directly on the host instead of inside the container.

(build-iso)=

## Build ISO

Now that you understand the prerequisites, you can build a VyOS ISO from source.
Change to the `vyos-build` directory you cloned earlier and launch the build
container:

```none
$ cd vyos-build
$ docker run --rm -it --privileged -v $(pwd):/vyos -w /vyos vyos/vyos-build:rolling bash
```

Start the build:

```none
vyos_bld@8153428c7e1f:/vyos$ sudo make clean
vyos_bld@8153428c7e1f:/vyos$ sudo ./build-vyos-image --architecture amd64 --build-by "j.randomhacker@vyos.io" generic
```

For a {ref}`build_native` build, run the same two commands directly on your
build host.

When the build is successful, find the resulting ISO in the `build` directory
as `live-image-[architecture].hybrid.iso`.

(build-source)=

(customize)=

### Customize

You can customize the ISO with the following configure options. Generate the
full and current list with `./build-vyos-image --help`:

```none
$ vyos_bld@8153428c7e1f:/vyos$ sudo ./build-vyos-image --help
  I: Checking if packages required for VyOS image build are installed
  usage: build-vyos-image [-h] [--architecture ARCHITECTURE]
  [--build-by BUILD_BY] [--debian-mirror DEBIAN_MIRROR]
  [--debian-security-mirror DEBIAN_SECURITY_MIRROR]
  [--pbuilder-debian-mirror PBUILDER_DEBIAN_MIRROR]
  [--vyos-mirror VYOS_MIRROR] [--build-type BUILD_TYPE]
  [--version VERSION] [--build-comment BUILD_COMMENT] [--debug] [--dry-run]
  [--custom-apt-entry CUSTOM_APT_ENTRY] [--custom-apt-key CUSTOM_APT_KEY]
  [--custom-package CUSTOM_PACKAGE]
      [build_flavor]

  positional arguments:
  build_flavor          Build flavor

  optional arguments:
  -h, --help            show this help message and exit
  --architecture ARCHITECTURE
                          Image target architecture (amd64 or arm64)
  --build-by BUILD_BY   Builder identifier (e.g. jrandomhacker@example.net)
  --debian-mirror DEBIAN_MIRROR
                          Debian repository mirror
  --debian-security-mirror DEBIAN_SECURITY_MIRROR
                          Debian security updates mirror
  --pbuilder-debian-mirror PBUILDER_DEBIAN_MIRROR
                          Debian repository mirror for pbuilder env bootstrap
  --vyos-mirror VYOS_MIRROR
                          VyOS package mirror
  --build-type BUILD_TYPE
                          Build type, release or development
  --version VERSION     Version number (release builds only)
  --build-comment BUILD_COMMENT
                          Optional build comment
  --debug               Enable debug output
  --dry-run             Check build configuration and exit
  --custom-apt-entry CUSTOM_APT_ENTRY
                          Custom APT entry
  --custom-apt-key CUSTOM_APT_KEY
                          Custom APT key file
  --custom-package CUSTOM_PACKAGE
                          Custom package to install from repositories
```

(build_smoketests)=

### Smoketests

The `vyos-build` repository ships a set of test targets that verify a freshly
built ISO image. Each test installs the ISO into a new QEMU virtual machine,
boots the installed system and runs the testcases on it. The testcases
themselves come from the `vyos-1x-smoketest` package, which is only included
in `development` builds (the default build type).

The tests are run from the root of your `vyos-build` checkout inside the
build container, after a successful ISO build. They require root privileges
and use the ISO from the `build` directory:

```none
vyos_bld@8153428c7e1f:/vyos$ sudo make test-suite
```

:::{note}
The tests need KVM. The container started with `--privileged` has access to
`/dev/kvm` of the host. Without KVM, the tests fall back to software
emulation, which is much slower.

Each VM gets up to 4 vCPUs, and 8 GB of memory if the host has at least 10 GB
of RAM (4 GB otherwise). The full suite takes several hours.
:::

`sudo make test-suite` runs the following targets one after another and
stops at the first failure:

`test-interfaces`
: Runs only the interface CLI smoketests (`test_interfaces_*`).

`test-no-interfaces-no-vpp`
: Runs all CLI smoketests except the interface and VPP tests.

`testc`
: Runs the configuration load tests (`vyos-configtest`) for all reference
  configurations except the VPP ones. Each configuration is loaded and
  committed, which also verifies the configuration migration scripts.

`testcvpp`
: Runs the configuration load tests for the VPP reference configurations.

`test-vpp`
: Runs the VPP CLI smoketests. The VM reserves 1800 huge pages of 2 MB and
  isolates vCPUs 2-3 for VPP.

`testraid`
: Installs VyOS onto two disks as a RAID-1 array. It then replaces one disk
  with an empty one, boots from the remaining disk and re-adds the new disk
  until the array is fully re-synced.

`test-interface-naming`
: Boots the VM with eight network adapters (virtio, e1000e and vmxnet3) and
  verifies that interface names persist through the interface mapping store
  (`/config/interface-mapping.json`). Deleting an interface configuration
  must not free its name, editing the store must rename interfaces, and a
  lost store must reproduce the same names from the hardware.
  `rename interfaces ethernet` must rename and swap interfaces together with
  their configuration on the next boot, and renaming back must cancel a
  pending rename.

`test-interface-naming-vmware`
: Same as `test-interface-naming`, but the VM presents itself as VMware
  hardware, so the adapter order comes from the firmware port labels instead
  of the PCI addresses.

`testtpm`
: Uses an emulated TPM (`swtpm`) to encrypt the configuration with
  `encryption enable`. It verifies the encrypted config volume and its
  contents after a reboot, then clears the TPM and loads the configuration
  with the recovery key.

The following targets are not part of `test-suite` and can be run on their
own:

`test`
: Runs all CLI smoketests. Limit the run to selected tests with `MATCH`,
  e.g. `sudo make test MATCH="protocols_bgp|vrf"`. Multiple names are
  separated by `|`.

`test-no-interfaces`
: Runs all CLI smoketests including VPP, but without the interface tests.

`test-secure-boot`
: Boots the VM with UEFI Secure Boot enabled and verifies that the kernel
  is signed by the VyOS Secure Boot CA, or by your own signing certificate
  if one is present in `data/certificates`.

`test-image-update`
: Adds a new system image with `add system image` over HTTP, both in the
  default VRF and in a custom VRF.

`test-ci-qcow2`
: Runs the cloud-init tests against the newest QCOW2 image in the `build`
  directory.

`test-oci`
: Tests the OCI container image created by `make oci`.

`qemu-live`
: Does not run a test. It only prints the QEMU command used to boot the ISO.

Additional options are passed to the test script after `--`. For example,
`--keep` keeps the VM disk image after the test and `--logfile` writes the
output to a file:

```none
vyos_bld@8153428c7e1f:/vyos$ sudo make testraid -- --keep --logfile testraid.log
```

Leftover disk images and test data are removed with `sudo make purge`.

(build_custom_packages)=

### Custom Packages

If you are brave enough to build your own ISO image with any modified package
from VyOS's GitHub organisation, this is the place for you.

Any modified package may be an altered version (e.g., `vyos-1x`) that you
want to test before filing a pull request on GitHub.

Building an ISO with a customized package is the same as building a regular
ISO image. Place your modified `*.deb` package inside the `packages` folder
within `vyos-build`. The build process will automatically use your custom
package during the ISO build.

### Linux Kernel

The Linux kernel used by VyOS is heavily tied to the ISO build process. The
file `data/defaults.toml` defines the kernel version (`kernel_version`) and
the `kernel_flavor`, which represents the kernel's LOCALVERSION. Together they
form the kernel release string of the system:

```none
vyos@vyos:~$ uname -r
6.18.60-vyos
```

In addition to the kernel itself, VyOS ships firmware and out-of-tree kernel
modules that must be built against the exact same kernel:

- Linux firmware (`vyos-linux-firmware`)
- Accel-PPP
- Intel NIC drivers (igb, ixgbe, ixgbevf, i40e, ice, iavf)
- Intel QAT
- Mellanox OFED
- Realtek NIC drivers (r8126, r8152)
- Jool, ipt-netflow and the RTSP NAT helper

Each of those modules holds a dependency on the kernel version and if you are
lucky enough to receive an ISO build error which sounds like:

```none
I: Create initramfs if it does not exist.
Extra argument '6.18.60-vyos'
...
E: config/hooks/live/17-gen_initramfs.chroot failed (exit non-zero). You should check for errors.
```

The most obvious reasons could be:

- `vyos-build` repo is outdated, please `git pull` to update to the latest
  release kernel version from us.
- You have your own custom kernel `*.deb` packages in the `packages` folder but
  neglected to build all required out-of-tree modules listed above.

#### Building The Kernel

All kernel related build scripts live in
`vyos-build/scripts/package-build/linux-kernel`. The package list, the
pinned versions of all out-of-tree modules and the required build
dependencies are defined in `package.toml` in the same directory.

Use the `build.py` wrapper to build the kernel. It performs all required
steps in one go:

1. Installs the Debian build dependencies listed in `package.toml`.
2. Downloads the kernel source for `kernel_version` from kernel.org and
   verifies its signature, unless a `linux` source directory already exists.
3. Calls `build-kernel.sh`, which applies the patches from the `patches`
   folder, generates the kernel configuration and builds the Debian
   packages.
4. Builds the firmware package and all out-of-tree modules from
   `package.toml` against the freshly built kernel.

Run it from within the build container:

```none
$ cd /vyos/scripts/package-build/linux-kernel
$ ./build.py
```

:::{note}
Building the kernel will take some time depending on the speed and
quantity of your CPU/cores and disk speed. Expect 20 minutes
(or even longer) on lower end hardware.
:::

To build only selected packages, pass their names as listed in
`package.toml`. The kernel must be built first, as all other packages
depend on it:

```none
$ ./build.py --packages linux-kernel linux-firmware igb ixgbe
```

To only install the build dependencies, run `./build.py --install-dependencies`.

:::{note}
`build-kernel.sh` only builds the kernel itself. It does not install
dependencies or build firmware and out-of-tree modules, and it expects the
`KERNEL_FLAVOR` environment variable which `build.py` passes from
`data/defaults.toml`. Always prefer `build.py`.

`build-kernel.sh` runs `git reset --hard` and `git clean -fdx` in the
`linux` directory. Copy any local modifications out of that directory
before you start a build.
:::

When complete, you will find all generated `*.deb` files in the
`linux-kernel` directory.

:::{warning}
`build.py` does not abort if a single package fails to build. It prints
`Failed to build package <name>` and continues with the next one. Check the
output for such messages before you copy the packages.

`*.deb` files from earlier runs are not removed. When you rebuild the kernel,
delete the old packages first, so you do not mix modules built against
different kernel versions.
:::

Copy the packages to the `vyos-build/packages` folder, where the ISO build
will use them automatically:

```none
$ cp *.deb ../../../packages/
```

##### Firmware

If you upgrade your kernel or include new drivers you may need new firmware.
`build.py` builds the `vyos-linux-firmware` package from the
`linux-firmware` repository at the version pinned in `package.toml`:

```none
$ ./build.py --packages linux-firmware
```

The firmware blobs are selected automatically from the network drivers of
the kernel built in the previous step, so build the kernel first.

### Troubleshooting

(iso_build_issues)=

#### ISO Build Issues

There are (rare) situations where building an ISO image is not possible at all
due to a broken package feed in the background. APT is not very good at
reporting the root cause of the issue. Your ISO build will likely fail with a
more or less similar looking error message:

```none
The following packages have unmet dependencies:
 vyos-1x : Depends: accel-ppp but it is not installable
E: Unable to correct problems, you have held broken packages.
...
make: *** [Makefile:30: iso] Error 1
```

To debug the build process and gain additional information of what could be the
root cause, you need to use `chroot` to change into the build directory. This is
explained in the following step by step procedure:

```none
vyos_bld ece068908a5b:/vyos [rolling] # sudo chroot build/chroot /bin/bash
```

We now need to mount some required, volatile filesystems

```none
(live)root@ece068908a5b:/# mount -t proc none /proc
(live)root@ece068908a5b:/# mount -t sysfs none /sys
(live)root@ece068908a5b:/# mount -t devtmpfs none /dev
```

We now are free to run any command we would like to use for debugging, e.g.
re-installing the failed package after updating the repository.

```none
(live)root@ece068908a5b:/# apt-get update; apt-get install vyos-1x
...
The following packages have unmet dependencies:
 vyos-1x : Depends: accel-ppp but it is not installable
E: Unable to correct problems, you have held broken packages.
```

Now it's time to fix the package mirror and rerun the last step until the
package installation succeeds again!

#### APT Verbosity

Debian APT does not provide verbose error messages. If your ISO build fails and
you suspect an APT dependencies or installation issue, you can apply this patch
to increase APT verbosity during the ISO build.

```diff
diff --git i/scripts/live-build-config w/scripts/live-build-config
index 1b3b454..3696e4e 100755
--- i/scripts/live-build-config
+++ w/scripts/live-build-config
@@ -57,7 +57,8 @@ lb config noauto \
         --firmware-binary false \
         --updates true \
         --security true \
-        --apt-options "--yes -oAcquire::Check-Valid-Until=false" \
+        --apt-options "--yes -oAcquire::Check-Valid-Until=false -oDebug::BuildDeps=true -oDebug::pkgDepCache::AutoInstall=true \
+                             -oDebug::pkgDepCache::Marker=true -oDebug::pkgProblemResolver=true -oDebug::Acquire::gpgv=true" \
         --apt-indices false
         "${@}"
 """
```

## Secure-Boot development

VyOS uses `shim` from Debian 13 (trixie), which is properly signed by the
UEFI Secure Boot key from Microsoft.

:::{important}
Enrolling a {abbr}`MOK (Machine Owner Key)` is only required for development
purposes, when testing UEFI Secure Boot with a custom image that is not signed
by VyOS Networks. Official LTS images contain officially signed binaries and
run out of the box, without any key enrollment.
:::

For more information see [Microsoft UEFI Signing Requirements](
https://techcommunity.microsoft.com/blog/hardware-dev-center/updated-microsoft-uefi-signing-requirements/1062916).

To generate a custom ISO with your own secure boot keys, run the following
commands prior to your ISO image build:

```bash
cd vyos-build
CA_DIR="data/certificates"
CA_YEAR="$(date +%Y)"
SHIM_CERT_NAME="vyos-dev-${CA_YEAR}-shim"
VYOS_KERNEL_CERT_NAME="vyos-dev-${CA_YEAR}-linux"

openssl req -new -x509 -newkey rsa:4096 -keyout ${CA_DIR}/${SHIM_CERT_NAME}.key -out ${CA_DIR}/${SHIM_CERT_NAME}.der \
  -outform DER -days 36500 -subj "/CN=VyOS Networks - DEVELOPMENT - Secure Boot CA/" -nodes
openssl x509 -inform der -in ${CA_DIR}/${SHIM_CERT_NAME}.der -out ${CA_DIR}/${SHIM_CERT_NAME}.pem

openssl req -newkey rsa:4096 -sha256 -nodes -keyout ${CA_DIR}/${VYOS_KERNEL_CERT_NAME}.key \
  -out ${CA_DIR}/${VYOS_KERNEL_CERT_NAME}.csr -outform PEM -days 3650 \
  -subj "/CN=VyOS Networks - DEVELOPMENT - Secure Boot Signer - linux/"
openssl x509 -req -in ${CA_DIR}/${VYOS_KERNEL_CERT_NAME}.csr -CA ${CA_DIR}/${SHIM_CERT_NAME}.pem \
  -CAkey ${CA_DIR}/${SHIM_CERT_NAME}.key -CAcreateserial -out ${CA_DIR}/${VYOS_KERNEL_CERT_NAME}.pem -days 3650 -sha256
```

### MOK enrollment

As VyOS development builds have no access to the HSM stored signing key, you
need to enroll the previously generated {abbr}`MOK (Machine Owner Key)` to
the system. This is also the way which is used for our integrated secure-boot
smoketests - we use a ephemeral test CA instead of the real keys.

First, disable UEFI Secure Boot for the installation.

:::{figure} /_static/images/uefi_secureboot_01.webp
:alt: Disable UEFI secure boot
:::

Proceed with the standard VyOS {ref}`installation <permanent_installation>` on
your system. Instead of the final `reboot` command, enroll the
{abbr}`MOK (Machine Owner Key)` using `mokutil`. The shim certificate generated
above is part of the image and available as
`/var/lib/shim-signed/mok/vyos-dev-<year>-shim.der`, where `<year>` is the year
the certificate was generated.

```none
vyos@vyos:~$ sudo mokutil --ignore-keyring --import /var/lib/shim-signed/mok/vyos-dev-2026-shim.der
input password:
input password again:
```

You can set the `input password` to any value you choose. You'll need this
password after reboot when MOK Manager launches to permanently install the keys.

With the next reboot, MOK Manager will automatically launch

:::{figure} /_static/images/uefi_secureboot_02.webp
:alt: Disable UEFI secure boot
:::

Select `Enroll MOK`

:::{figure} /_static/images/uefi_secureboot_03.webp
:alt: Disable UEFI secure boot
:::

You can now view the key to be installed and continue with key installation.

:::{figure} /_static/images/uefi_secureboot_04.webp
:alt: Disable UEFI secure boot
:::

:::{figure} /_static/images/uefi_secureboot_05.webp
:alt: Disable UEFI secure boot
:::

Now you need to enter the password you defined previously.

:::{figure} /_static/images/uefi_secureboot_06.webp
:alt: Disable UEFI secure boot
:::

Now reboot and re-enable UEFI Secure Boot.

:::{figure} /_static/images/uefi_secureboot_07.webp
:alt: Disable UEFI secure boot
:::

VyOS will now launch in UEFI Secure Boot mode. You can verify this with
{opcmd}`show secure-boot` (see [Operation](#secure-boot-operation)) or by
running one of the following commands:

```none
vyos@vyos:~$ show log kernel | match Secure
Oct 08 19:15:41 kernel: Secure boot enabled
```

```none
vyos@vyos:~$ show version
Version:          VyOS 2026.12.16-rolling
Release train:    rolling
Release flavor:   generic

Built by:         root@b17bc0728532
Built on:         Wed 16 Dec 2026 14:54 UTC
Build UUID:       6d633868-f4ae-4359-ba3f-9afe8f429714
Build commit ID:  bf73ac884cee60

Architecture:     x86_64
Boot via:         installed image
System type:      KVM guest
Secure Boot:      enabled

Hardware vendor:  QEMU
Hardware model:   Standard PC (Q35 + ICH9, 2009)
Hardware S/N:
Hardware UUID:    2144b7a8-4c8e-444c-a6be-bd760e05f2df

Copyright:        VyOS maintainers and contributors
```

(build-packages)=

## Packages

VyOS comes with specific packages that cannot be found in any
Debian mirror. These packages are located in the [VyOS GitHub project] in
source format and can easily be compiled into custom
Debian (`*.deb`) packages.

The easiest way to compile your package is with the {ref}`build_docker`
container mentioned earlier, as it includes all required dependencies for all
VyOS related packages.

Assuming you want to build the `vyos-1x` package and modify it for your needs,
first clone the repository from GitHub:

```none
$ git clone --recurse-submodules https://github.com/vyos/vyos-1x
```


### Build

Launch the Docker container and build the package:

```none
# For VyOS rolling
$ docker run --rm -it --privileged -v $(pwd):/vyos -w /vyos vyos/vyos-build:rolling bash

# Change to source directory
$ cd vyos-1x

# Build DEB
$ dpkg-buildpackage -uc -us -tc -b
```

After a minute or two, the generated DEB packages are located next to the
`vyos-1x` source directory:

```none
# ls -al ../vyos-1x*.deb
-rw-r--r-- 1 vyos_bld vyos_bld 567420 Aug  3 12:01 ../vyos-1x_1.3dev0-1847-gb6dcb0a8_all.deb
-rw-r--r-- 1 vyos_bld vyos_bld   3808 Aug  3 12:01 ../vyos-1x-vmware_1.3dev0-1847-gb6dcb0a8_amd64.deb
```


### Install

To test your newly created package, you can SCP it to a running VyOS instance
and install the new `*.deb` package to replace the current one.

Install the package using the following commands:

```none
vyos@vyos:~$ dpkg --install /tmp/vyos-1x_<version>_all.deb
```

You can also place the generated `*.deb` in your ISO build environment to
include it in a custom ISO. See {ref}`build_custom_packages` for more
information.

:::{warning}
Any packages in the `packages` directory will be added to the
ISO during the build, replacing upstream packages. Delete both the source
directories and built DEB packages if you want to build an ISO from purely
upstream packages.
:::

[docker]: https://docs.docker.com/engine/install/debian/
[docker as non-root]: https://docs.docker.com/engine/install/linux-postinstall
[repository]: https://github.com/vyos/vyos-build
[vyos dockerhub organisation]: https://hub.docker.com/u/vyos
[vyos github project]: https://github.com/vyos
