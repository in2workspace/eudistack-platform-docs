# Devices & keys — Wallet

The wallet lets you access your credentials from several devices. Each device is registered with its own passkey (fingerprint, facial recognition or PIN), so that only you can authenticate from it.

---

## Devices section

Available in **[⋮ menu → Connected Devices](../wallet-eudiw/settings.md#myDevices)**.

Shows the **Current device**, with the *This device* label, and the **Other connected devices**. Each card shows:

- Device name.
- Last active.
- Date it was added.

??? "view images"
    ![Connected Devices option in the menu](../../assets/img/users/wallet-buisiness/my-divices.png){ width="320" }

    ![Current device card with the This device label](../../assets/img/users/wallet-buisiness/detail-device.png){ width="320" }

---

## Available actions

From each device's card you can:

??? "Rename"
    Update the device name to make it easier to identify.

    Tap **Rename** on the device card.

    ![Device card with the Rename option](../../assets/img/users/wallet-buisiness/rename-click.png){ width="320" }

    Enter the new name in the *Rename Passkey* dialog. The name is updated immediately.

    ![Rename Passkey dialog with the device's new name](../../assets/img/users/wallet-buisiness/rename-device.png){ width="240" }

??? "Remove"
    Removes the passkey and the device's link. It will not be possible to authenticate from that device until it is registered again.

    Tap **Remove device** on the device card and confirm. It only appears on the other devices: the current device cannot remove itself.

    ![Card of another device with the Rename and Remove device options](../../assets/img/users/wallet-buisiness/delete-click.png){ width="320" }

    To register the device again, follow the steps in [Getting started](getting-started.md).

---

## Log out

**⋮ menu → Logout** ends the session on this device without removing the passkey. The device stays registered and can be used to authenticate again.

![Wallet menu with the Logout option](../../assets/img/users/wallet-buisiness/close-session.png){ width="240" }

To access again, authenticate with the device's passkey.

![Sign-in screen after logging out](../../assets/img/users/wallet-buisiness/start-session.png){ width="240" }

The wallet shows the credentials again.

![Credentials list after re-authenticating](../../assets/img/users/wallet-buisiness/access-confirmation.png){ width="240" }

---

## Best practices

- Register at least **two devices** (main + backup) to avoid losing access.
- Remove devices that are no longer in use (old phone, computer returned to the company).
