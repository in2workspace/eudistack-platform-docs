# Manage credentials

How to view, verify and delete credentials from the wallet.

---

## How to access the credentials

Tap the *Credentials* tab in the bottom navigation bar.

![Bottom navigation bar — Credentials tab](../../assets/img/users/wallet-eudiw/nav-bottom-vc.png){ width="240" }

---

## Credentials List

??? "View listing"
    The *My attestations* screen shows one card per credential with:

    - Credential type and the status label (**Credential verified**, **Credential expired** or **Credential revoked**).
    - Name and issuer ID.
    - Status:

        - **Valid**: the credential is current and can be used for presentations.
        - **Expired**: the credential has passed its expiry date and cannot be presented.
        - **Revoked**: the issuer has invalidated the credential; it cannot be used for presentations.

    - Expiry.

    The **Type**, **Issuer** and **Status** filters narrow the list. The **Show data** and **Hide data** buttons show or hide the data on the cards.

    ![My attestations screen with the filters and the credential cards](../../assets/img/users/wallet-eudiw/vc-list.png){ width="240" }

---

## Actions

??? "View details of a credential"
    Tap a credential card to open its details: the credential verification at the top and, below, all its attributes.

    ![Credential details with the verification and the credential info](../../assets/img/users/wallet-eudiw/vc-detail.png){ width="240" }

??? "Verify credential"
    The *Credential Verification* block, at the top of the details, shows the issuance date, the expiration date, the issuer and the revocation status.

    ![Credential Verification block with the Check credential status button](../../assets/img/users/wallet-eudiw/vc-verification-button.png){ width="240" }

    Tap **Check credential status** to check it again at that moment.

    ![Credential status check in progress](../../assets/img/users/wallet-eudiw/vc-verification.png){ width="240" }

??? "Delete a credential"
    Tap **Delete credential**, at the bottom of the details, and confirm with **Yes, delete**. The credential is permanently deleted from the wallet.

    ![Close and Delete credential buttons in the details](../../assets/img/users/wallet-eudiw/vc-delete-button.png){ width="240" }

    !!! warning "This action cannot be undone"
        If you need to use it again, you will have to request it from the issuer again.

---

## Activity

The history of presentations and receptions is viewed in **[⋮ menu → Activity](settings.md#actividad)**.
