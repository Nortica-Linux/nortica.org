# First Install

## 1. Download the Latest Release:

[https://github.com/Nortica-Linux/nortica/releases](https://github.com/Nortica-Linux/nortica/releases)

Download the ISO and matching `.iso.sha256`. For split images download all parts, the checksum and `REASSEMBLE.txt`.

## 2. Build and verify the ISO

For a split image, put the parts and checksum from one build in an empty directory and run

```bash
image=$(basename nortica-live-amd64-*.iso.sha256 .sha256)
cat "$image".part.* > "$image"
sha256sum -c "$image.sha256"
```

For a single ISO skip the `cat` command. Continue only if the checksum passes.

## 3. Flash the iso to your media:
```bash
sudo dd if=/path/to/*.iso of=/dev/<your-device> status=progress && sync 

# Example:
sudo dd if=~/Downloads/nortica-live-amd64.iso /dev/sdf status=progress && sync
```

## 4. Install your new system:
1. Boot your new system from the media you installed the iso to.
2. Connect to Wifi via the Menu from the Topbar if you are not connected via Ethernet.
3. Super + D to open the App-Menu -> Search for Nortica Install
4. Walk through the interactive installer. Every selected disk will be erased. If Windows on another disk uses a local hardware clock, choose Windows time after setting your timezone. NTP is enabled either way.
5. Once its finished, reboot and **enjoy your new System!**
