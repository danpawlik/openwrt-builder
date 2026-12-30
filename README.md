# Openwrt
Build OpenWRT system image

## How to

Container image to build Openwrt image based on https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem
To build own container image:

```shell
sudo yum install -y git podman
git clone https://github.com/danpawlik/openwrt-builder
cd openwrt-builder
podman build -t openwrt-builder -f Dockerfile
```

## Example config

How to use:

```shell
mkdir -p openwrt-builder && chmod 0777 openwrt-builder
podman run --name openwrt -it -u user -v $(pwd)/openwrt-builder:/home/user/openwrt-builder:z,rw quay.io/dpawlik/openwrt:f44 bash
```

Then inside the container (from https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem):

```shell
git clone https://git.openwrt.org/openwrt/openwrt.git ~/openwrt-builder/openwrt && cd ~/openwrt-builder/openwrt
```

Update the feeds:

```shell
./scripts/feeds update -a && ./scripts/feeds install -a
```

Use device config:

```shell
# BPI-R4
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/mediatek/mt7988a/bpi-r4 > ~/openwrt-builder/openwrt/.config

# Quantum Fiber W1700k
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/airoha/an7581/gemtek_w1700k > ~/openwrt-builder/openwrt/.config

# AX3200
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/mediatek/mt7622/ax3200 > ~/openwrt-builder/openwrt/.config

# AX3600
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/qualcommax/ipq807x/ax3600 > ~/openwrt-builder/openwrt/.config

# Xiaomi 4A Giga Edition
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/ramips/mt7621/4a-giga > ~/openwrt-builder/openwrt/.config

# Ubiquiti U6 Lite
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/ramips/mt7621/u6-lite > ~/openwrt-builder/openwrt/.config

# Ubuquti UAP-AC-LR
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/ath79/generic/uap-ac-lr > ~/openwrt-builder/openwrt/.config

# Mikrotik hAP AC
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/ath79/mikrotik/962uigs-5hact2hnt > ~/openwrt-builder/openwrt/.config
```

NOTE: If device got additional hardware installed, for example: Banana Pi R4 got wireless card,
it is also included in the config file.

then add the required packages that I use for the router/AP function:

* Main router:

```shell
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/main-router >> ~/openwrt-builder/openwrt/.config
```

* Dumb AP:

```shell
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/dumb_ap >> ~/openwrt-builder/openwrt/.config
```

* Cryptolib (pick one; append after the profile):

```shell
# mbedtls (full wpad) — default choice
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/mbedtls >> ~/openwrt-builder/openwrt/.config

# openssl (+ optional with accel)
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/openssl >> ~/openwrt-builder/openwrt/.config
# curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/openssl-accel >> ~/openwrt-builder/openwrt/.config

# wolfssl (+ optional with CPU AES accel on aarch64/x86_64/riscv64)
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/wolfssl >> ~/openwrt-builder/openwrt/.config
# curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/wolfssl-accel >> ~/openwrt-builder/openwrt/.config
```

## Build

Configure the firmware image and the kernel:

```shell
make menuconfig

# or

./scripts/diffconfig.sh > diffconfig
cp diffconfig .config
make defconfig
```

Optional: comment modules:

```shell
# keep CONFIG_PACKAGE_libustream-mbedtls=m, comment out every other module
sed -i -E '/^CONFIG_PACKAGE_libustream-mbedtls=m$/! s/^(CONFIG_[^=]+)=m$/# \1 is not set/' .config
```

Then:

```shell
make -j$(nproc) kernel_menuconfig
```

Build the firmware image:

```shell
make -j $(nproc) defconfig download clean world
```

To get more verbosity:

```shell
make -j1 V=s defconfig download clean world
```

## GitHub Actions workflows

All images are built by `.github/workflows/_build-openwrt.yml`, a reusable
workflow. Each device has a small workflow (for example
`.github/workflows/ax3200.yaml`) that only passes inputs to it:

| Input | Description |
| --- | --- |
| `repository` / `branch` | Upstream OpenWrt repo and branch (default `openwrt/openwrt@main`). |
| `device_config` | Device config, relative to `configs/`. |
| `role_config` | Role config (`common/main-router`, `common/dumb_ap`, ...). |
| `extra_configs` | Extra fragments, one path per line, relative to `configs/`. |
| `target_path` | Output dir, e.g. `bin/targets/mediatek/filogic`. |
| `release_prefix` | Tag prefix, e.g. `Mediatek_mt7622_ax3200`. |
| `title` | Release title without branch and date. |
| `use_openssl` / `disable_lto` | Optional config tweaks. |
| `enable_ccache` | Enable the OpenWrt ccache and keep it between runs (used for the long BPi-R4/W1700k builds). |

To add a device, copy an existing workflow and adjust the inputs. Workflows are
started manually (`workflow_dispatch`) and publish a release tagged
`<release_prefix>-<branch>-<date>-<run>-<attempt>`.

## Example workflow

```shell
# Banana Pi R4 as main router - basic
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/mediatek/mt7988a/bpi-r4 > ~/openwrt-builder/openwrt/.config
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/main-router >> ~/openwrt-builder/openwrt/.config
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/mbedtls >> ~/openwrt-builder/openwrt/.config
./scripts/diffconfig.sh > diffconfig
cp diffconfig .config
make defconfig
make -j$(nproc) kernel_menuconfig
make -j $(nproc) defconfig download clean world

# Banana Pi R4 as main router - openssl
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/mediatek/mt7988a/bpi-r4 > ~/openwrt-builder/openwrt/.config
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/main-router >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/snapshot-short >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/mlo >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/optimize >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/sfp >> ~/openwrt-builder/openwrt/.config;
sed -i '/CONFIG_PACKAGE_wpad-mbedtls=y/d' ~/openwrt-builder/openwrt/.config;
echo 'CONFIG_PACKAGE_wpad-openssl=y' >> ~/openwrt-builder/openwrt/.config;
make defconfig;
sed -i -E '/^CONFIG_PACKAGE_libustream-mbedtls=m$/! s/^(CONFIG_[^=]+)=m$/# \1 is not set/' ~/openwrt-builder/openwrt/.config;
make -j $(nproc) defconfig clean download world;
mv bin/targets/mediatek/filogic/ bin/targets/mediatek/filogic-bpi-r4-$(date +%F-%R)-openssl;

# W1700K as dumb ap
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/airoha/an7581/gemtek_w1700k > ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/dumb_ap >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/snapshot-short >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/optimize >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/mlo >> ~/openwrt-builder/openwrt/.config;
curl -SL https://raw.githubusercontent.com/danpawlik/openwrt-builder/master/configs/common/mbedtls >> ~/openwrt-builder/openwrt/.config
make defconfig;
sed -i -E '/^CONFIG_PACKAGE_libustream-mbedtls=m$/! s/^(CONFIG_[^=]+)=m$/# \1 is not set/' ~/openwrt-builder/openwrt/.config;
make -j $(nproc) defconfig clean download world;
mv bin/targets/airoha/an7581/ bin/targets/airoha/an7581-w1700k-$(date +%F-%R)
```

## Example packages to install in firmware-selector

* main router

```shell
collectd collectd-mod-sensors collectd-mod-dns collectd-mod-wireless collectd-mod-ping luci-app-statistics luci htop curl owut luci-mod-dashboard ddns-scripts luci-app-ddns luci-proto-wireguard kmod-wireguard wireguard-tools qrencode tc-full pciutils kmod-phy-aquantia kmod-tun tailscale luci-app-tailscale-community luci-app-sqm dnscrypt-proxy2 librespeed-go bridger luci-i18n-firewall-pl luci-i18n-irqbalance-pl luci-i18n-statistics-pl luci-i18n-base-pl -wpad-basic-mbedtls wpad-mbedtls luci-ssl tcpdump iperf3 ethtool-full vim
```

* dumb ap

```
collectd collectd-mod-sensors collectd-mod-dns collectd-mod-wireless collectd-mod-ping luci-app-statistics luci htop curl owut luci-mod-dashboard bridger luci-i18n-firewall-pl luci-i18n-irqbalance-pl luci-i18n-statistics-pl luci-i18n-base-pl -wpad-basic-mbedtls wpad-mbedtls luci-ssl tcpdump iperf3 ethtool-full vim
```


## With Ansible - WIP (Work In Progress)

* Install Ansible:

```sh
sudo dnf install -y ansible-core git
```

* Clone builder project

```sh
git clone https://github.com/danpawlik/openwrt-builder && cd openwrt-builder
```

* Run Ansible playbook

```sh
ansible-playbook -i ansible/inventory.yaml ansible/openwrt-build.yaml
```
