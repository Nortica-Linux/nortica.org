# Custom Tools

## System updates

Run `nortica --version` to see your release and `nortica --check` to preview fixes. Run `nortica --update` to install them. You decide which suggested configuration changes to make. Keep installing Debian updates through APT.

See the [v1.5.0 migration guide](../releases/v1.5.0.md) to move from DebianZFS.

## Windows dual boot

Run `nortica --enable-windows-time` with internet access if Windows uses local hardware time. Check synchronization with `timedatectl status`. UTC avoids daylight-saving issues. To switch back after synchronization run `sudo timedatectl set-local-rtc 0`.

## zfs-autosnap
Automatically creates snapshots for you to browse and use.
For documentation on how to use it, see [ZFS snapshots](zfs.md#snapshots).

## This Wiki!
Just search your applications for "help" and you should see an entry callen "Nortica Help".
This will open this very wikipage :)

## Tickets!
Just search your applications for "ticket" and you should see an entry called "Nortica Ticket".
This way you can easily add issues or helptickets for me to help you with on GitHub.
Answers might even make it into this wiki :)
