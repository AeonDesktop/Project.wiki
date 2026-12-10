## Overview

Aeon utilises full disk encryption (FDE), which can protect your data if your device is lost or stolen.

Depending on your choice at installation time, Aeon's encryption will be set up in one of three modes

* [Low/None](https://github.com/AeonDesktop/Project/wiki/Encryption#low-mode): Automatically unlocks using an insecurely stored keyfile. Provides no real security but maximum convenience. 
* [Medium](https://github.com/AeonDesktop/Project/wiki/Encryption#medium-mode): Requires a passphase on boot. Secure, but can be inconvenient.
* [High](https://github.com/AeonDesktop/Project/wiki/Encryption#high-mode): Requires a trusted FIDO2 hardware key to be present in the system. Secure, convenient, but requires users to own a FIDO2 key.

---

## Recommended Mode

Aeon's developers recommend the following

* If you can, own a FIDO2 key and use the available High mode
* Else Medium should be considered a sufficient default
* Low/None should only be selected if you want an insecure system

Regardless of mode selected at installation time, it can be easily and securely changed post installation.

---

## Recovery Key

Regardless of which mode is selected, Aeon's installer will also create a recovery key as a backup method of decrypting the disk regardless of which mode is selected. It is recommended you keep your recovery key at hand to avoid unexpected lockouts that prevent you from working.

You should only be prompted for the recovery key in the following cases

- *Low/None Mode* - Your systems EFI partition was somehow tampered with/disrupted resulting in the lost of your keyfile.
- *Medium Mode* - You have forgotten your passphrase
- *High Mode* - Your FIDO2 key is not connected/detected by the system

---

## Changing Encryption Mode with aeon-crypt

To change your Encryption Mode, run the following command

```console
Aeon@localhost:~> sudo aeon-crypt
```
It will run through a wizard to change your Aeon system to the available Encryption Modes

---

## Legacy Aeon Encryption

Aeon used to use TPM based encryption. For users who installed before December 2026 they need to select their new Encryption Mode using aeon-crypt as described above