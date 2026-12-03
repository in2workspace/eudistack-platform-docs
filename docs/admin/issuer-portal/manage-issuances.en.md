# Manage issuances

Consult and operate on already issued credentials.

---

## List of issued credentials

??? "View list"
    The *Issued credentials* screen lists all issuances with:

    - Organization ID.
    - Subject (recipient).
    - Type (Employee, Machine…).
    - Status, shown as an icon (see [Statuses](#statuses-during-the-issuance-flow)).
    - Issued on, expires on and last updated dates.

    Search by subject, filter by **Organization ID**, **Credential type** or **Credential status**, and change the order with **Sort by**. **Clear all** removes the filters.

    ![List of issued credentials with the search, the filters and the status column](../../assets/img/admin/issuer-portal/list-credential.png){ width="640" }

    Click the eye icon of a row to access the [detail of that issuance](#credential-details).

---

## Credential details

??? "View detail"
    The detail opens in a side panel over the list. It shows the credential type, a label with its status (for example, *Credential is valid*), the issuing organization and the **Mandatee**, **Mandator** and **Power** data.

    At the bottom are the buttons of the [actions](#actions) available for the status, and **Close**.

    ![Credential detail panel with the mandatee, the mandator and the powers](../../assets/img/admin/issuer-portal/credential-detail.png){ width="400" }

---

## Statuses during the issuance flow

??? "View statuses"
    In the list, the status of each issuance is shown as an icon; in the detail, as a text label. Each status determines which actions are available; see the [Actions](#actions) section for more information.

    - ![Draft status icon](../../assets/img/admin/issuer-portal/draft.png){ width="40" style="vertical-align: middle;" } **Draft**: offer sent, not yet accepted by the recipient.
    - ![Issued status icon](../../assets/img/admin/issuer-portal/issued.png){ width="40" style="vertical-align: middle;" } **Issued**: the recipient has accepted the credential but its validity period has not started yet.
    - ![Valid status icon](../../assets/img/admin/issuer-portal/valid.png){ width="40" style="vertical-align: middle;" } **Valid**: the recipient has accepted the credential and it is in their wallet within its validity period.
    - ![Withdrawn status icon](../../assets/img/admin/issuer-portal/withdrawn.png){ width="40" style="vertical-align: middle;" } **Withdrawn**: the issuer has cancelled the offer before the recipient accepted it.
    - ![Revoked status icon](../../assets/img/admin/issuer-portal/revoked.png){ width="40" style="vertical-align: middle;" } **Revoked**: the issuer has explicitly revoked the credential; it stops being valid even if it has not reached its expiry date.
    - ![Expired status icon](../../assets/img/admin/issuer-portal/expired.png){ width="40" style="vertical-align: middle;" } **Expired**: the credential has passed its validity date. It uses the same icon as *Revoked*; the label in the detail tells them apart. The same happens with *Issued* and *Draft*.
    - ![Archived status icon](../../assets/img/admin/issuer-portal/archived.png){ width="40" style="vertical-align: middle;" } **Archived**: the issuer has archived a withdrawn, revoked or expired credential.

---

## Actions

??? "View actions"
    Actions are performed from the credential detail and ask for confirmation. Only some actions are available depending on the issuance status.

    - **Withdraw**: available when the credential is in **Draft**. It cancels the offer before the recipient accepts it. If the offer did not arrive or some data is incorrect, withdraw the current issuance and issue a new credential with the correct data.

        ![Withdraw and Close buttons in the detail of a draft credential](../../assets/img/admin/issuer-portal/withdraw.png){ width="400" }

    - **Revoke**: available when the credential is **Valid**. It asks for a reason, which is recorded and not shared with the holder. It marks the credential as revoked in the public Status List (any verifier will be able to check it). It cannot be undone.

        ![Revoke and Close buttons in the detail of a valid credential](../../assets/img/admin/issuer-portal/revoke.png){ width="400" }

    - **Archive**: available when the credential is **Withdrawn**, **Revoked** or **Expired**. It cannot be undone.
