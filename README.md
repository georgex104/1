cat << 'EOF' > /home/kalix/intel_5300_kali_csi_guide.txt
================================================================================
STEP-BY-STEP GUIDE: INTEL WIFI LINK 5300 CSI CAPTURE ON BARE-METAL KALI LINUX
================================================================================

OVERVIEW
--------
Modern Kali Linux ships with 6.x/7.x kernels whose mac80211/iwlwifi APIs are
incompatible with legacy Intel 5300 Channel State Information (CSI) drivers,
while the classic 4.15 CSI kernel is too old for modern Kali's systemd.

By compiling Linux kernel 5.15.69 alongside Kali's default 7.2.15 kernel,
installing the IAX CSI Tool's backported iwldvm driver + SIGCOMM 2010
microcode, and streaming Netlink Connector frames over TCP to Python, you can
capture 30-subcarrier 802.11n CSI and detect breathing/movement in real time
while keeping your Kali installation intact.

--------------------------------------------------------------------------------
PART 1: INSTALL BUILD TOOLS & DOWNLOAD SOURCES (ON KALI 7.2.15)
--------------------------------------------------------------------------------
1. Install gcc-13 and kernel/userspace build dependencies:
   apt update
   apt install -y gcc-13 g++-13 git build-essential libncurses-dev bison flex \
     libssl-dev libelf-dev bc dwarves zstd wget curl alsa-utils \
     python3-tk python3-matplotlib python3-scipy

2. Clone the IAX CSI repository and download Linux 5.15.69 into /usr/src:
   cd /usr/src
   git clone https://github.com
   wget https://kernel.org
   tar -xf linux-5.15.69.tar.xz

--------------------------------------------------------------------------------
PART 2: CONFIGURE & COMPILE KERNEL 5.15.69 (STORAGE + USB + AUDIO)
--------------------------------------------------------------------------------
Using x86_64_defconfig with SATA/ext4, USB tethering, and Intel HD Audio
baked in avoids boot hangs at (initramfs) and compiles in a few minutes.

1. Configure the kernel with gcc-13:
   cd /usr/src/linux-5.15.69
   make mrproper
   make CC=gcc-13 HOSTCC=gcc-13 x86_64_defconfig

   # Root storage & initramfs support
   scripts/config --enable DEVTMPFS
   scripts/config --enable DEVTMPFS_MOUNT
   scripts/config --enable SATA_AHCI
   scripts/config --enable BLK_DEV_SD
   scripts/config --enable EXT4_FS
   scripts/config --enable RD_ZSTD
   scripts/config --enable RD_GZIP

   # Netlink Connector & Wi-Fi base modules
   scripts/config --enable CONNECTOR
   scripts/config --module CFG80211
   scripts/config --module MAC80211
   scripts/config --module IWLWIFI
   scripts/config --module IWLDVM

   # USB Tethering (Android RNDIS & iPhone/CDC)
   scripts/config --module USB_NET_DRIVERS
   scripts/config --module USB_USBNET
   scripts/config --module USB_NET_CDCETHER
   scripts/config --module USB_NET_CDC_NCM
   scripts/config --module USB_NET_RNDIS_HOST
   scripts/config --module USB_IPHETH

   # Laptop Audio (Intel HDA + Realtek/HDMI/Generic codecs)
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

   # Disable Kali signing keys & debug bloat
   scripts/config --disable SYSTEM_TRUSTED_KEYS
   scripts/config --disable SYSTEM_REVOCATION_KEYS
   scripts/config --disable DEBUG_INFO

   make CC=gcc-13 HOSTCC=gcc-13 olddefconfig

2. Build and install kernel 5.15.69:
   make -j$(nproc) CC=gcc-13 HOSTCC=gcc-13 KCFLAGS="-std=gnu11 -Wno-error" bzImage modules
   make modules_install
   make install
   update-grub

--------------------------------------------------------------------------------
PART 3: ENSURE KALI'S GRUB MENU CONTROLS BOOT
--------------------------------------------------------------------------------
If another OS partition owns the active UEFI boot entry, install Kali's GRUB
to the primary EFI partition (/dev/sda1) with --removable:

   umount /boot/efi 2>/dev/null
   mount /dev/sda1 /boot/efi
   grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=kali --removable
   update-grub
   umount /boot/efi
   mount /dev/sda6 /boot/efi

Reboot, open "Advanced options for Kali GNU/Linux", and boot into
"Kali GNU/Linux, with Linux 5.15.69". Verify with:
   uname -r   # Must output: 5.15.69

--------------------------------------------------------------------------------
PART 4: BUILD IAX DRIVER, FIRMWARE & INCSI COLLECTOR (ON KERNEL 5.15.69)
--------------------------------------------------------------------------------
1. Patch IAX's driver Makefile wrapper to compile with gcc-13:
   sed -i 's/make -j4 -C \$codes_dir;/make -j$(nproc) CC=gcc-13 HOSTCC=gcc-13 -C $codes_dir;/g' \
     /usr/src/iax/iwlwifi/remake-csi-iwlwifi.sh

2. Install modified SIGCOMM 2010 firmware and compile the patched iwlwifi/iwldvm
   modules (automatically backs up stock firmware to /lib/firmware/bak-iwlwifi):
   cd /usr/src/iax/iwlwifi
   ./setup.sh

3. Verify the C++ Netlink CSI collector binary exists (or compile via make):
   cd /usr/src/iax/csi/incsi/cpp
   make
   ls -lh /usr/src/iax/csi/incsi/cpp/incsi

--------------------------------------------------------------------------------
PART 5: CAPTURE LIVE CSI IN MANAGED (STA) MODE WITH PHONE HOTSPOT
--------------------------------------------------------------------------------
How it works:
- Unlike Intel AX200/AX210 (which use iaxcsi on a monitor interface), the
  Intel 5300 uses the Netlink Connector socket (connector_log=0x1).
- Connecting wlan0 in managed (STA) mode to an 802.11n hotspot and pinging
  the gateway causes the hotspot to send 802.11n HT replies directly to your
  Intel 5300's MAC address.
- Each incoming HT frame triggers the modified microcode to push a 153-byte
  0xBB (BFEE_NOTIF) payload over PCIe DMA to incsi without interrupting normal
  IP connectivity.

1. Reload iwlwifi with CSI Netlink forwarding enabled:
   modprobe -r iwldvm iwlwifi
   modprobe iwlwifi connector_log=0x1 debug=0x40000 amsdu_size=3
   sleep 2

2. Connect wlan0 to your 802.11n hotspot (must use HT/MCS rates, not 54M legacy):
   systemctl stop NetworkManager
   killall wpa_supplicant 2>/dev/null
   ip link set wlan0 down
   iw dev wlan0 set type managed
   ip link set wlan0 up
   iw dev wlan0 connect "Test1" 2437 e8:7e:ef:6d:a7:3c
   sleep 3

3. Activate Intel 5300 HT20 CSI reporting:
   /usr/src/iax/tools/incsi-activate.sh

4. Find your gateway IP and record CSI at 50 Hz:
   GATEWAY=$(ip route show dev wlan0 | awk '/via/ {print $3; exit}')
   ping -i 0.02 "$GATEWAY" > /dev/null &
   PING_PID=$!
   timeout 30 /usr/src/iax/csi/incsi/cpp/incsi /tmp/breath_30s.dat
   kill $PING_PID

--------------------------------------------------------------------------------
PART 6: REAL-TIME BREATHING & MOVEMENT VISUALIZATION
--------------------------------------------------------------------------------
1. Launch the 3-panel Matplotlib visualizer as your desktop user (kalix):
   su - kalix -c "DISPLAY=:0 XAUTHORITY=/home/kalix/.Xauthority python3 /home/kalix/live_breathing.py" &
   sleep 2

2. Stream live CSI packets over TCP (127.0.0.1:7121) into the plotter:
   GATEWAY=$(ip route show dev wlan0 | awk '/via/ {print $3; exit}')
   ping -i 0.02 "$GATEWAY" > /dev/null &
   PING_PID=$!
   /usr/src/iax/csi/incsi/cpp/incsi /tmp/live.dat 127.0.0.1:7121
   kill $PING_PID

Signal Processing Summary:
- Unpacks 20-byte struct iwl_bfee_notif + bit-packed 30-subcarrier [Re, Im]
  int8 pairs per packet.
- Breathing Panel: 3rd-order Butterworth bandpass filter (0.15 - 0.55 Hz,
  9 - 33 BPM) on the highest-variance subcarrier + FFT spectral peak.
- Movement Panel: 3rd-order Butterworth bandpass filter (1.0 - 10.0 Hz)
  computing sliding RMS motion energy across all 30 subcarriers against a
  stationary baseline.

--------------------------------------------------------------------------------
PART 7: SWITCHING BACK TO DEFAULT KALI KERNEL (7.2.15)
--------------------------------------------------------------------------------
1. Your default 7.2.15+kali-amd64 kernel remains the primary GRUB entry.
2. When booting back into 7.2.15, restore stock Intel 5000 firmware if needed:
   cp /lib/firmware/bak-iwlwifi/iwlwifi-5000-5.ucode /lib/firmware/
   modprobe -r iwldvm iwlwifi && modprobe iwlwifi
3. When booting back into 5.15.69 for CSI experiments, re-link the SIGCOMM
   2010 firmware:
   ln -sf /lib/firmware/iwlwifi-5000-2.ucode.sigcomm2010 /lib/firmware/iwlwifi-5000-2.ucode
   ln -sf /lib/firmware/iwlwifi-5000-2.ucode.sigcomm2010 /lib/firmware/iwlwifi-5000-5.ucode
================================================================================
EOF
chown kalix:kalix /home/kalix/intel_5300_kali_csi_guide.txt
ls -lh /home/kalix/intel_5300_kali_csi_guide.txt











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
