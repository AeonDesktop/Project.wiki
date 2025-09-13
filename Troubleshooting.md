This page describes known issues on Aeon and their solutions.

---

## Always prompted for Recovery Key on boot

This is likely because your system state is mismatched from the measurements stored in the TPM. See the [encryption guide](https://github.com/AeonDesktop/Project/wiki/Encryption#default-mode) for more details.

Once the reason for the measurements being mismatched is understood, you may [remeasure boot integrity](https://github.com/AeonDesktop/Project/wiki/Encryption#remeasuring-boot-integrity).

### Remeasuring Boot Integrity

Manually remeasuring boot integrity should only be done if you can explain why your system requested the recovery key.

Usually its as simple as running:

```
user $ sudo sdbootutil update-predictions
```

Sometimes your recovery key is needed:

```
user $ sudo sdbootutil --ask-pin update-predictions
```

NOTE: When entering the recovery key, it will not be visible. Entering the wrong key will result in an error. If you enter the wrong key too many times, your TPM may lock you out for an unknown amount of time, as the timeout duration is determined by your hardware.

### Debugging issues with [default mode](https://github.com/AeonDesktop/Project/wiki/Encryption#default-mode) encryption

If `sdbootutil update-predictions` or `sdbootutil --ask-pin update-predictions` commands don't work, more information can be gathered by adding `-v` or `-vv` to the commands.

```
user $ sudo sdbootutil -v update-predictions

user $ sudo sdbootutil -v --ask-pin update-predictions

user $ sudo sdbootutil -vv update-predictions

user $ sudo sdbootutil -vv --ask-pin update-predictions
```

This information will be required if you [file a bug report](https://github.com/AeonDesktop/Project/issues).

### "Provided PIN Incorrect or TPM2 locked after too many retries"

It's possible to lock the TPM by supplying the incorrect recovery key when remeasuring boot integrity. The exact behavior and duration of this lock depends on your hardware and cannot be bypassed by Aeon.

In this case you will need to either wait or reset the TPM in your systems UEFI/BIOS.

If you choose to wait, after the TPM lock timer is finished you will need to remeasure boot integrity.

```
user $ sudo sdbootutil --ask-pin update-predictions
```

If you choose to reset the TPM you will need to re-enroll it. See [here](https://github.com/AeonDesktop/Project/wiki/Advanced-Encryption#complete-re-enrollment-of-tpm2).

---

## Rollback

NOTE: <u>**Do not use snapper for rollbacks!**</u>

Aeon strongly focuses on stability, but if something goes wrong or a new update causes problems, you can easily rollback to an older snapshot using Aeon's built-in rollback feature.

If a new update causes problems, we strongly recommend that you simply rollback the system and wait a few days for the problem to be fixed.

You can easily rollback using the [systemd-boot menu](https://github.com/AeonDesktop/Project/wiki/Troubleshooting#rollback-using-the-systemd-boot-menu) or from the [terminal](https://github.com/AeonDesktop/Project/wiki/Troubleshooting#rollback-using-the-terminal) using `transactional-update`.

### Rollback using the systemd-boot menu

To rollback using systemd-boot, hold the Space key during boot. This opens a menu with all available snapshots. Use the arrow keys to select the desired one, then press the Enter key to rollback.

Perform this command inside the desired snapshot if you want it to be pinned as the "newest" snapshot:

```
user $ sudo transactional-update rollback
```

### Rollback using the Terminal

If you wish to rollback to the last working snapshot use:

```
sudo transactional-update rollback last
```

If you wish to rollback to a specific snapshot, you can use `sdbootutil list-snapshots` to list all available snapshots:

```
user $ sudo sdbootutil list-snapshots
```

You can now rollback to a specific snapshot like so:

```
user $ sudo transactional-update rollback $NUM
```

---

## Set hostname

Set your hostname with the following command, as currently it doesn't work from GNOME settings yet:

```
user $ sudo hostnamectl set-hostname <new name>
```

Reboot for the change to take effect.

---

## Accessing TTY

If you need access to TTY you can access it with `CTRL + ALT + F6` or depending on your device `CTRL + ALT + FN + F6`

---

## Add extra keyboard layouts

*Editors Note: I can't tell if some of these commands modify the underlying OS see [here](https://github.com/AeonDesktop/Project/wiki/Software-Installation#transactional-update), if they do please leave a note that doing so is unsupported! Otherwise delete this note.*

To add special keyboard layouts for languages different from the one selected during the install, you need to add the language locale to the system, and then reboot. This will install the required packages as well.

```
user $ sudo transactional-update -n run zypper -n aloc <locale>
```

NOTE: Japanese requires a lot of heavy packages. In particular, the "ibus-mozc" package might fail to be added with the locale. It should be installed manually.

```
user $ sudo transactional-update pkg install ibus-mozc
```

---

## Steam flatpak opens, but can't start games

In case you run into this issue, where Steam opens, but games are not launching - that otherwise would - make sure that the Steam flatpak is allowed to run in the background:

```
user $ flatpak permission-set background background com.valvesoftware.Steam yes
```

---

## Changing the kernel cmdline (boot)

NOTE: If you change, this you will likely need to [remeasure boot integrity](https://github.com/AeonDesktop/Project/wiki/Encryption#remeasuring-boot-integrity) afterwards.

Edit the file `/etc/kernel/cmdline`:

```
user $ sudo vim /etc/kernel/cmdline
```

Then run this command to update the initrd:

```
user $ sudo transactional-update initrd
```