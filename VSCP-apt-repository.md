# VSCP apt repository

All released VSCP Debian packages can be installed with `apt` from

**https://apt.vscp.org**

The repository is signed and has these distributions, each with the component `main` and the architectures `amd64`, `arm64`, `armhf` and `i386`:

| Distribution | For |
|---|---|
| `bullseye` | Debian 11 / Raspberry Pi OS 11 (older VSCP 14.x packages) |
| `bookworm` | Debian 12 / Raspberry Pi OS 12 |
| `trixie` | Debian 13 / Raspberry Pi OS 13 |
| `jammy` | Ubuntu 22.04 |
| `noble` | Ubuntu 24.04 |

Among the packages are the VSCP tcp/ip daemon, the VSCP MQTT daemon, the VSCP daemon (`vscpd`), the helper library, `vscp-cli`, VSCP Works and the level I and level II drivers.

## Set it up

```bash
curl -fsSL https://apt.vscp.org/vscp-archive-keyring.gpg \
  | sudo tee /usr/share/keyrings/vscp-archive-keyring.gpg >/dev/null

. /etc/os-release
sudo tee /etc/apt/sources.list.d/vscp.sources <<EOT
Types: deb
URIs: https://apt.vscp.org/
Suites: $VERSION_CODENAME
Components: main
Signed-By: /usr/share/keyrings/vscp-archive-keyring.gpg
EOT

sudo apt update
```

## Install

```bash
apt search vscp
sudo apt install vscp-tcpip-daemon vscpl2drv-mqtt
```

New releases then come with `sudo apt upgrade`.

## More

- Manual: https://grodansparadis.github.io/vscp-apt-repo/
- How the repository is built (aptly): https://github.com/grodansparadis/vscp-apt-repo
- All releases: [[VSCP-releases]]
