This page describes known issues on Aeon and their solutions.

---

## Rollback

NOTE: <ins>**Do not use snapper for rollbacks!**</ins>

Aeon strongly focuses on stability, but if something goes wrong or a new update causes problems, you can easily rollback to an older snapshot using Aeon's built-in rollback feature.

If a new update causes problems, we strongly recommend that you simply rollback the system and wait a few days for the problem to be fixed.

You can easily rollback using the [systemd-boot menu](https://github.com/AeonDesktop/Project/wiki/Troubleshooting#rollback-using-the-systemd-boot-menu) or from the [terminal](https://github.com/AeonDesktop/Project/wiki/Troubleshooting#rollback-using-the-terminal) using `transactional-update`.

### Rollback using the systemd-boot menu

To rollback using systemd-boot, hold the Space key during boot. This opens a menu with all available snapshots. Use the arrow keys to select the desired one, then press the Enter key to rollback.

Perform this command inside the desired snapshot if you want it to be pinned as the "newest" snapshot:

```console
Aeon@localhost:~> sudo transactional-update rollback
```

### Rollback using the Terminal

If you wish to rollback using the terminal, you can use `sdbootutil list-snapshots` to list all available snapshots:

```console
Aeon@localhost:~> sudo sdbootutil list-snapshots
```

You can now rollback to a snapshot like so:

```console
Aeon@localhost:~> sudo transactional-update rollback $NUM
```

---

## Set hostname

NOTE: changing the hostname might have unintended consequences see [here](https://github.com/ZingyTomato/NetPeek/issues/14). 

Set your hostname with the following command, as currently it doesn't work from GNOME settings yet:

```console
Aeon@localhost:~> sudo hostnamectl set-hostname <new name>
```

Reboot for the change to take effect.

---

## Accessing TTY

If you need access to TTY you can access it with `CTRL + ALT + F6` or depending on your device `CTRL + ALT + FN + F6`

---

## Add extra keyboard layouts

*Editors Note: I can't tell if some of these commands modify the underlying OS see [here](https://github.com/AeonDesktop/Project/wiki/Software-Installation#transactional-update), if they do please leave a note that doing so is unsupported! Otherwise delete this note.*

To add special keyboard layouts for languages different from the one selected during the install, you need to add the language locale to the system, and then reboot. This will install the required packages as well.

```console
Aeon@localhost:~> sudo transactional-update -n run zypper -n aloc <locale>
```

NOTE: Japanese requires a lot of heavy packages. In particular, the "ibus-mozc" package might fail to be added with the locale. It should be installed manually.

```console
Aeon@localhost:~> sudo transactional-update pkg install ibus-mozc
```

---

## Steam flatpak opens, but can't start games

In case you run into this issue, where Steam opens, but games are not launching - that otherwise would - make sure that the Steam flatpak is allowed to run in the background:

```console
Aeon@localhost:~> flatpak permission-set background background com.valvesoftware.Steam yes
```

---

## Changing the kernel cmdline (boot)

Edit the file `/etc/kernel/cmdline`:

```console
Aeon@localhost:~> sudo vim /etc/kernel/cmdline
```

```console
Aeon@localhost:~> sudo sdbootutil update-all-entries
```

---

## Android USB tethering isn't working

NOTE: By default the "rndis_host" module is blacklisted.

```console
Aeon@localhost:~> cat /usr/lib/modprobe.d/50-blacklist-rndis.conf
# RNDIS is considered insecure (bsc#1205767, jsc#PED-5731)
blacklist rndis_wlan
blacklist usb_f_rndis
blacklist rndis_host
```

If you need to enable tethering temporarily you can run:

```console
Aeon@localhost:~> sudo modprobe rndis_host
Aeon@localhost:~> lsmod | grep rndis_host
```
If you get an output the module is enabled.

To enable the module on every boot we cannot add it to "/etc/modules-load.d/" since it's blacklisted by default, we can workaround this with a systemd service.

```console
Aeon@localhost:~> sudo vim /etc/systemd/system/rndis_host.service
```

You can paste this in:

```
[Unit]
Description=Load rndis_host module

# We load rndis_host after systemd-modules-load.service to prevent any race conditions.
After=systemd-modules-load.service

[Service]
Type=oneshot
ExecStart=/sbin/modprobe rndis_host

[Install]
WantedBy=multi-user.target
```

After you pasted in the service configuration run:

```console
Aeon@localhost:~> sudo systemctl daemon-reload
Aeon@localhost:~> sudo systemctl enable rndis_host.service
```

Reboot your device.

---

## transactional-update.service is failing

If you have a battery powered device this happens because it wasn't plugged into AC power when the service ran. (For more information see: https://github.com/AeonDesktop/Project/discussions/4)

To fix this you need to have your device plugged in when the service is run.

NOTE: Some of you will prefer manually updating instead of timing when you need to plug your device into AC power, it's recommended to do this like so:

```console
Aeon@localhost:~> sudo transactional-update dup cleanup
...
transactional-update finished
Aeon@localhost:~> sudo transactional-update --continue --non-interactive pkg in --force --recommends patterns-glibc-hwcaps-x86_64_v3
```
This is to prevent v3 libraries drift as Aeon doesn't enable recommends.

---

## Slow boot / Stuck on boot

If you get stuck on a boot screen or randomly experience slow boot times it's almost always because SELinux relabeling.

This happens when an update includes something with SELinux related, **this isn't an error!** Give your device as much time as it needs to finish the relabeling which is usually a few minutes at most.