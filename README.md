# Wifi-kick

## ATTENTION!

Any actions and/or activities related to the use of Wifi-kick are solely your responsibility. Misuse of this toolkit may result in criminal charges being brought against the persons involved. The authors and contributors of this project are not responsible for any criminal charges brought against anyone who has illegally used this toolkit.

## Description

Wifi-kick is a tool for testing Wi-Fi network security. It allows you to perform client deauthentication, frequency range jamming, and identify device manufacturers by MAC addresses using a local OUI database.

**For testing your own networks only!**

## Features

- Deauthentication of all network clients
- Full range jamming (2.4 GHz, 5 GHz, or both simultaneously)
- Targeted attack on a specific device
- OSINT scanning with manufacturer identification (Apple, Samsung, Xiaomi, etc.)
- Local OUI database for instant identification without internet
- Automatic Wi-Fi adapter detection
- Safe return of the adapter to normal mode after attack

## Installation

```bash
git clone https://github.com/Punisher-ULTRA/wifi-kick-ru.git
cd wifi-kick-ru
chmod +x wifi-kick.sh
```

Dependencies

```bash
sudo apt install mdk4 aircrack-ng -y
```

Usage

```bash
sudo ./wifi-kick.sh
```

or

```bash
sudo bash wifi-kick.sh
```

Then follow the interactive menu.

Modes

Mode Description
1 Kick EVERYONE off the network
2 Full range jamming
3 Targeted attack on a specific device
4 Scan only with manufacturer identification (OSINT)

Frequency Ranges

Mode Channels
1 2.4 GHz only (1-14)
2 5 GHz only (36-165)
3 All at once (2.4 + 5 GHz)

Example Output

```
[*] Scanning network for 15 seconds...

Found devices:
[1] 9C:A2:F4:30:34:D0 — Manufacturer: Apple, Inc.
[2] 48:22:54:A4:06:B7 — Manufacturer: TP-Link Technologies Co., Ltd.
[3] B4:B0:24:B9:56:12 — Manufacturer: Apple, Inc.

Select device (1-3) or M for manual entry:
```

How It Works

1. The script puts the Wi-Fi adapter into monitor mode
2. Scans the air, collecting MAC addresses of devices
3. Identifies the manufacturer of each device through the OUI database
4. Sends deauthentication packets to the selected target
5. Returns the adapter to normal mode

OUI Database

For instant manufacturer identification (without internet), place the oui.csv file in the script folder. Format:

```
Registry,Assignment,Organization Name,Organization Address
MA-L,286FB9,Nokia Shanghai Bell Co., Ltd.,...
MA-L,F4EAB5,Extreme Networks Headquarters,...
```

Another Warning

This tool is intended exclusively for:

· Testing your own Wi-Fi networks

· Educational purposes

· Penetration testing with written permission from the network owner

Attacking other people's networks without permission is illegal and prosecuted by law.

