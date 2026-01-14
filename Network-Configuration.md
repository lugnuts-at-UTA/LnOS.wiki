# Network Configuration

This is a guide for connecting to the internet on LnOS Arch Edition.  
It covers both wired (Ethernet) and wireless (Wi-Fi) setups.

---

## 1. Activate a Wi-Fi Connection with NetworkManager

Run:

```bash
nmtui
```

## 2. Manual Method: Check Network Devices 

Run:

```bash
ip link
```

## 3. Enable Network Interface with DHCP

For wired:
```bash
sudo ip link set enp3s0 up
sudo dhclient enp3s0   # or: sudo dhcpcd enp3s0
```

For wireless:  
This guide assumes the example device of wlp2s0. Use the device that shows as a result in `ip link`.
```bash
sudo ip link set wlp2s0 up
```

## 4. Wi-Fi Login Settings/Configurations

Check available networks:
```bash
nmcli dev wifi list

# or

nmcli device wifi list
```

Connect:

```bash
nmcli dev wifi connect "SSID" password "PASSWORD"

# or

nmcli device wifi connect "eduroam" \
    --ask
```

## 5. Check Internet Connection

```bash
ping -c 3 ping.archlinux.org
```

## 6. Network Card and Recommendations

If your system does not detect a network card (NIC), the most common reasons are:

- Missing driver – The kernel may not include the correct driver for your hardware (e.g., Realtek `r8168`, Intel Wi-Fi `iwlwifi`).

- Missing firmware – Some devices require additional firmware files. The linux-firmware package covers most cases.

  - For custom builds, ensure `linux-firmware` is listed under `packages.x86_64` or `packages.aarch64`.


Recommendation:

- Verify that your NIC is listed with `ip link`.

- If no device appears, install or enable the appropriate driver and confirm `linux-firmware` is available.

- Manually adding WiFi connection (advanced).

## 7. LnOS @ UTA

If all else fails for UTA students we recommend contacting the club or contacting UTA OIT to connect to WiFi internet: https://oit.uta.edu/services/wireless-network/

Secure programming is important.

---
