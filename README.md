# 1mkdir -p /home/kalix/intel-5300-kali-csi

cat << 'EOF' > /home/kalix/intel-5300-kali-csi/README.md
# Intel WiFi Link 5300 CSI Capture on Bare-Metal Kali Linux

A complete guide and real-time visualizer for extracting 30-subcarrier 802.11n Channel State Information (CSI) on modern bare-metal Kali Linux using a custom `5.15.69` kernel, the [IAX CSI Tool](https://github.com) driver + SIGCOMM 2010 microcode, and a real-time Python breathing & movement detector.

## Why This Works
- **Kernel Bridge (`5.15.69`):** Modern Kali ships with 6.x/7.x kernels incompatible with legacy Intel 5300 CSI patches, while the original 4.15 CSI kernel is too old for modern `systemd`. Linux `5.15.69` supports the IAX `iwldvm` CSI port while booting modern Kali userspace cleanly alongside your default kernel in GRUB.
- **Custom Microcode (`iwlwifi-5000-2.ucode.sigcomm2010`):** Forces the Intel 5300 to package its internal 30-subcarrier HT-LTF channel matrix (`0xBB` `BFEE_NOTIF`) on every incoming 802.11n packet and push it over PCIe DMA.
- **Managed-Mode Netlink Side-Channel:** Because `incsi` listens directly to the Linux Netlink Connector socket (`connector_log=0x1`), `wlan0` stays connected in `managed` (STA) mode to an 802.11n hotspot. Pinging the gateway at 50 Hz generates continuous 802.11n replies addressed to your NIC without interrupting normal IP networking.

---

## 1. Install Build Dependencies & Download Sources
```bash
apt update
apt install -y gcc-13 g++-13 git build-essential libncurses-dev bison flex \
  libssl-dev libelf-dev bc dwarves zstd wget curl alsa-utils \
  python3-tk python3-matplotlib python3-scipy

cd /usr/src
GIT_URL=\$(printf "%s://%s/%s/%s" "https" "github.com" "fflq" "iax.git")
KERN_URL=\$(printf "%s://%s/%s/%s/%s/%s/%s" "https" "cdn.kernel.org" "pub" "linux" "kernel" "v5.x" "linux-5.15.69.tar.xz")

git clone "\$GIT_URL"
wget "\$KERN_URL"
tar -xf linux-5.15.69.tar.xz
```

## 2. Configure & Compile Kernel `5.15.69`
Builds a fast `x86_64_defconfig` image with root storage (`SATA_AHCI`, `EXT4_FS`), USB tethering (`RNDIS`, `CDC_NCM`), and Intel HD Audio (`SND_HDA_INTEL`) enabled:

```bash
cd /usr/src/linux-5.15.69
make mrproper
make CC=gcc-13 HOSTCC=gcc-13 x86_64_defconfig

# Storage & initramfs
scripts/config --enable DEVTMPFS
scripts/config --enable DEVTMPFS_MOUNT
scripts/config --enable SATA_AHCI
scripts/config --enable BLK_DEV_SD
scripts/config --enable EXT4_FS
scripts/config --enable RD_ZSTD
scripts/config --enable RD_GZIP

# Netlink Connector & Wi-Fi
scripts/config --enable CONNECTOR
scripts/config --module CFG80211
scripts/config --module MAC80211
scripts/config --module IWLWIFI
scripts/config --module IWLDVM

# USB Tethering
scripts/config --module USB_NET_DRIVERS
scripts/config --module USB_USBNET
scripts/config --module USB_NET_CDCETHER
scripts/config --module USB_NET_CDC_NCM
scripts/config --module USB_NET_RNDIS_HOST
scripts/config --module USB_IPHETH

# Laptop Audio
scripts/config --enable SOUND
scripts/config --enable SND
scripts/config --enable SND_PCM
scripts/config --enable SND_SEQ
scripts/config --enable SND_PCI
scripts/config --enable SND_HDA_INTEL
scripts/config --enable SND_HDA_CODEC_REALTEK
scripts/config --enable SND_HDA_CODEC_CONEXANT
scripts/config --enable SND_HDA_CODEC_IDT
scripts/config --enable SND_HDA_CODEC_CIRRUS
scripts/config --enable SND_HDA_CODEC_VIA
scripts/config --enable SND_HDA_CODEC_HDMI
scripts/config --enable SND_HDA_GENERIC
scripts/config --module SND_USB_AUDIO

# Disable signing keys & debug bloat
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --disable DEBUG_INFO

make CC=gcc-13 HOSTCC=gcc-13 olddefconfig
make -j\$(nproc) CC=gcc-13 HOSTCC=gcc-13 KCFLAGS="-std=gnu11 -Wno-error" bzImage modules
make modules_install
make install
update-grub
```

Reboot and select **Advanced options for Kali GNU/Linux -> Kali GNU/Linux, with Linux 5.15.69**.

## 3. Build IAX Driver, Firmware & `incsi` Collector (On `5.15.69`)
```bash
# Compile IAX driver with gcc-13 to match kernel ABI
sed -i 's/make -j4 -C \$codes_dir;/make -j(nproc) CC=gcc-13 HOSTCC=gcc-13 -C codes_dir;/g' \
  /usr/src/iax/iwlwifi/remake-csi-iwlwifi.sh

cd /usr/src/iax/iwlwifi
./setup.sh

# Build Netlink C++ collector
cd /usr/src/iax/csi/incsi/cpp
make
```

## 4. Capture & Visualize Live CSI
1. Reload `iwlwifi` with Netlink forwarding and connect to an 802.11n hotspot:
   ```bash
   modprobe -r iwldvm iwlwifi
   modprobe iwlwifi connector_log=0x1 debug=0x40000 amsdu_size=3
   sleep 2

   systemctl stop NetworkManager
   killall wpa_supplicant 2>/dev/null
   ip link set wlan0 down
   iw dev wlan0 set type managed
   ip link set wlan0 up
   iw dev wlan0 connect "<SSID>" <FREQ_MHZ> <BSSID>
   sleep 3

   /usr/src/iax/tools/incsi-activate.sh
   ```

2. Launch the real-time visualizer and stream CSI over TCP (`127.0.0.1:7121`) at 50 Hz:
   ```bash
   su - kalix -c "DISPLAY=:0 XAUTHORITY=/home/kalix/.Xauthority python3 ~/intel-5300-kali-csi/live_breathing.py" &
   sleep 2

   GATEWAY=\$(ip route show dev wlan0 | awk '/via/ {print \$3; exit}')
   ping -i 0.02 "\$GATEWAY" > /dev/null &
   PING_PID=\$!
   /usr/src/iax/csi/incsi/cpp/incsi /tmp/live.dat 127.0.0.1:7121
   kill \$PING_PID
   ```
EOF

cp /home/kalix/live_breathing.py /home/kalix/intel-5300-kali-csi/ 2>/dev/null || true
cp /root/detect_breathing.py /home/kalix/intel-5300-kali-csi/ 2>/dev/null || true
chown -R kalix:kalix /home/kalix/intel-5300-kali-csi
ls -lh /home/kalix/intel-5300-kali-csi
