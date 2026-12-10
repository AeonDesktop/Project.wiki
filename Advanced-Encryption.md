> Throughout this page all examples using `/dev/disk`**disk** should be replaced with the correct storage device name of your systems LUKS partition.
>
> You can find your correct storage device and partition like so (Keep in mind your output might look slightly different to the example shown)
> ```console
> Aeon@localhost:~> lsblk
> NAME          MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINTS
> zram0         253:0    0    15G  0 disk  [SWAP]
> nvme0n1       259:0    0 953.9G  0 disk  
> ├─nvme0n1p1   259:1    0     4G  0 part  /boot/efi
> └─nvme0n1p2   259:2    0 949.9G  0 part  <--- This one!
>  └─aeon_root 254:0    0 949.9G  0 crypt /home
>                                         ...
>```

This page is intended for advanced users only.

Incorrectly applying some changes discussed here can result in your system becoming unbootable and your data being impossible to recover.

If you do not know what you are doing, it's best to ignore all the information on this page.

---

## General Recommendations

### More Credentials can equal less Security

The LUKS cryptography stack used in Aeon allows for *any* valid credential to unlock the system's encrypted disk partition.

Therefore, only add more credentials if you are confident you can securely store them from potential attackers.

### Always keep one Recovery Key or Passphrase

Hardware-based credentials like FIDO2 are secure, reliable, and convenient, <ins>**but should only be used alongside at least one recovery key or passphrase.**</ins>

This is because hardware-based credentials are vulnerable to a number of hardware-specific risks:

- Hardware can fail
- FIDO2 keys can be lost

Also, many tools, including Aeon's installer and `systemd-cryptenroll`, expect a passphrase or recovery key and may prompt for it during security sensitive functions, such as during reinstallation or changing credentials.

Therefore, <ins>**make sure there is at least one key slot containing a recovery key or passphrase at all times.**</ins>

---

## Key Slot Layout

For users adding or removing credentials for their LUKS encryption, it's important to understand Aeon's default credentials are set up.

<ins>**It's not recommended to wipe any of these key slots unless you know precisely what you are doing.**</ins>

You can check the structure of your systems key slots by running:

```console
Aeon@localhost:~> sudo systemd-cryptenroll /dev/disk
```

- Key Slot 0: Empty (was used for temporary credentials during Installation)
- Key Slot 1: Keyfile, Passphrase or FIDO2 key depending on which [encryption mode](https://github.com/AeonDesktop/Project/wiki/Encryption#overview) was set
- Key Slot 2: Recovery Key

---

## Adding additional credentials

### Passphrase

To add an additional passphrase for unlocking the encrypted disk partition:

```console
Aeon@localhost:~> sudo systemd-cryptenroll /dev/disk --password
```

### Recovery Key

Recovery keys are mostly identical to passphrases, but are computer-generated instead of being chosen by a human, and thus have a guaranteed high entropy. The key uses a character set that is easy to type in.

A recovery key is designed to be used as a fallback if the hardware-based credentials are unavailable, they may also be used in place of regular passphrases whenever required.

This command generates and enrolls a new recovery key: <ins>**It will not remove your old one.**</ins>

```console
Aeon@localhost:~> sudo systemd-cryptenroll /dev/disk --recovery-key
```

Once generated, the new recovery key will appear with a corresponding QR code for it that you may scan with your phone.

### FIDO2 tokens

If you are using the "Low/None" or "Medium" encryption modes, adding a FIDO2 token will have little practical effect as only "High" mode has the appropriate configuration. Set your system to "High" mode with aeon-crypt before adding any FIDO2 tokens:

```console
Aeon@localhost:~> sudo aeon-crypt
```

FIDO2 tokens that supports the "HMAC-Secret" extension can be used with Aeon.

The following example would enroll a FIDO2 token to an encrypted LUKS2 block device.

```console
Aeon@localhost:~> sudo systemd-cryptenroll /dev/disk --fido2-device=auto
```
 
***

## Removing credentials

NOTE: <ins>**Do not attempt to remove the final credential as that may result in an unbootable system and data loss!**</ins>

Any credential used for unlocking the encrypted disk partition can be removed by running:

```console
Aeon@localhost:~> sudo systemd-cryptenroll --wipe-slot=$NUM /dev/disk
```

Where `$NUM` is the number of the key slot identified by:

```console
Aeon@localhost:~> sudo systemd-cryptenroll /dev/disk
```

***

## Designating New Recovery Keys

Recovery keys do not have to be the computer generated passphrases as created during Installation or with `systemd-cryptenroll --recovery-key`

Any passphrase or FIDO2 key slot can also be designated as a recovery key.

```console
Aeon@localhost:~> echo '{"type":"systemd-recovery","keyslots":["$NUM"]}' | sudo /usr/sbin/cryptsetup token import /dev/disk
```

Where `$NUM` is the number of the key slot desired to be used as a recovery key.

The key slot number you wish to use can be identified with:

```console
Aeon@localhost:~> sudo systemd-cryptenroll /dev/disk
```

This allows for advanced use cases like using a hardware FIDO2 key as a recovery key in the event of forgetting a password