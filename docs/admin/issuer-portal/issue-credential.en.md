# Issue a credential

Steps to issue a credential from the Issuer Portal. The portal offers two methods: the standard one, available to any user, and an advanced one reserved for the tenant administrator to issue on behalf of another organization.

| Method | Who can use it? | Organization representative |
|---|---|---|
| **Add credentials** | Any portal user | Taken automatically from the logged-in user |
| **New credential (on behalf)** | Tenant administrator only | Entered manually; allows issuing on behalf of another organization |

---

## Steps — Add credentials

??? "1. Log in"
    Log in to the Issuer Portal with the organizational credential.

    → See [Present credentials](../../users/wallet-eudiw/present-credentials.md)

??? "2. Click *Add credentials*"
    After logging in, the portal shows the list of issued credentials. Click **Add credentials** to start the issuance.

    ![List of issued credentials with the Add credentials button](../../assets/img/admin/issuer-portal/create-new-credential.png){ width="640" }

??? "3. Select the credential type"
    In **Select credential type**, choose the type to issue (depends on the catalog configured for the organization). A short description of the chosen type appears below the selector. If you change the type after starting the form, the portal warns that your progress will be lost.

    ![Credential type selector](../../assets/img/admin/issuer-portal/select-credential-type.png){ width="480" }

    === "LEAR Credential Employee"
        Credential issued to a **person** (an employee of the organization). It allows them to identify themselves and prove their powers or roles within the organization to external services.

        **When to use it:** when you want to grant access to or accredit a specific employee.

        **Required recipient data:** first name, last name, email and, optionally, employee ID.

    === "LEAR Credential Machine"
        Credential issued to a **machine, service or application** (not to a person). It allows a system to identify itself automatically to other services.

        **When to use it:** when you want to accredit a service or application of the organization.

        **Required data:** the service domain and, optionally, an IP address.

??? "4. Select format, grant type and delivery method"
    Three options are configured below the type. The available options depend on the credential type and on the organization's configuration.

    ![Credential format, Grant type and Delivery method cards](../../assets/img/admin/issuer-portal/type-deliver.png){ width="640" }

    === "Credential format"
        The format determines how the credential is structured and protected.

        - **W3C VC Data Model v2.0** — Standard format and the most compatible with external services.
        - **SD-JWT VC** — Lets the holder show only the necessary data in each presentation, without revealing the rest. Recommended when data privacy is a priority.

            → For more technical information about this format, see [SD-JWT VC](../../developers/concepts/sd-jwt-vc.md).

    === "Grant type"
        The main difference is whether a PIN is required to accept the credential.

        - **Authorization Code** — The recipient accepts the credential directly from the email or QR code.
        - **Pre-Authorized Code** — The recipient receives a PIN by email after logging in to the wallet, and must enter it to accept the credential.

    === "Delivery method"
        How the credential is delivered. Pick one. The email or QR offer expires after **10 minutes**.

        - **Email** — An email with the offer is sent.
        - **QR Code** — The portal displays a QR code on screen.
        - **Direct** — LEAR Credential Machine only. The portal shows the signed credential so you can copy it and hand it to the service.

??? "5. Fill in the recipient data"
    The **Mandator** data (the logged-in user) is shown at the top, in *Holder information / Mandator*, and is not editable.

    === "LEAR Credential Employee"
        Fill in the **Mandatee** fields and add at least one power in **Powers**.

        ![Issuance form for LEAR Credential Employee](../../assets/img/admin/issuer-portal/form-employee.png){ width="640" }

    === "LEAR Credential Machine"
        Fill in the **Domain** and, if needed, the **IP Address**, and add at least one power in **Powers**.

        ![Issuance form for LEAR Credential Machine](../../assets/img/admin/issuer-portal/form-machine.png){ width="640" }

    **Powers:** powers are grouped by domain. Turn on each function with its switch and tick the allowed actions. The credential cannot be created without at least one power.

    ![Powers section with the Product Offering function on and the Create action ticked](../../assets/img/admin/issuer-portal/powers.png){ width="640" }

    ??? info "Available powers"
        Powers may vary by organization. The following are some examples.

        | Function | Actions | Description |
        |---|---|---|
        | **Onboarding** | Execute | Allows managing the onboarding process for new participants. |
        | **Product offering** | Create, Update, Delete | Allows creating, modifying and deleting product or service offerings. |
        | **Certification** | Upload, Attest | Allows uploading and attesting certifications on behalf of the organization. |

??? "6. Confirm and create"
    Click **Create new credential**.

    ![Create new credential button on the issuance form](../../assets/img/admin/issuer-portal/click-create-credentail.png){ width="320" }

    The portal warns that, once created, the credential cannot be edited. Click **Accept** to complete the issuance.

    ![Create credential dialog with the warning that it cannot be edited](../../assets/img/admin/issuer-portal/confirm-create-credential.png){ width="400" }

    The result varies depending on the selected delivery method:

    - **Email**: the recipient receives an email with the QR code, valid for 10 minutes, and the **Open in Wallet** button. If the QR code has expired, they can ask for another one with the **Request a new one** link in the email.

        ![Credential offer email with QR code, Open in Wallet button and Request a new one link](../../assets/img/admin/issuer-portal/issuer-qr-email.png){ width="320" }

    - **QR Code**: the portal shows the *Create credential* dialog with the QR code and the **Copy link** button. The recipient scans the QR code with the wallet or pastes the link manually. Click **Close** to go back to the list.

        ![Create credential dialog with the QR code and the Copy link button](../../assets/img/admin/issuer-portal/issuer-qr-ui.png){ width="320" }

    ??? warning "LEAR Credential Machine: save the private key"
        For a machine credential, the result dialog shows the generated **Private key**, used to sign the credential's presentations. It is shown only once: copy it with **Copy** and store it safely. With **Direct** delivery, the dialog also shows the **Signed credential** to copy. If you close without copying, the portal warns that it cannot be recovered.

        ![Result dialog with the private key and the signed credential (Direct delivery)](../../assets/img/admin/issuer-portal/popup-create-vc-machine.png){ width="400" }

        ![Result dialog with the private key and the QR code (QR Code delivery)](../../assets/img/admin/issuer-portal/result-machine-qr.png){ width="400" }

??? info "Check the status in the list"
    The newly created credential appears at the top of the list of issued credentials.

    ![First rows of the list of issued credentials](../../assets/img/admin/issuer-portal/new-credential.png){ width="640" }

    With email or QR delivery, the status is **Draft** until the recipient accepts the credential in their wallet; it then becomes **Valid** automatically.

    → See [Manage issuances](manage-issuances.md#statuses-during-the-issuance-flow)

---

## Steps — New credential (on behalf)

**Available only to the tenant administrator.** The steps are the same as in [Add credentials](#steps-add-credentials), with these differences:

??? "2. Click *New credential (on behalf)*"
    In the list of issued credentials, click **New credential (on behalf)**.

    ![Credentials table with the New credential (on behalf) button](../../assets/img/admin/issuer-portal/create-new-credential-on-behalf.png){ width="640" }

??? "5. Fill in the mandator and recipient data"
    Unlike the standard method, the **Mandator** section is not filled in automatically: you must manually enter the data of the issuing organization's representative.

    === "LEAR Credential Employee"
        Fill in the **Mandatee** fields, the **Mandator** fields and add at least one power in **Powers**.

        ![On-behalf issuance form for LEAR Credential Employee](../../assets/img/admin/issuer-portal/form-employee-on-behalf.png){ width="640" }

    === "LEAR Credential Machine"
        Fill in the **Domain** and, if needed, the **IP Address**, the **Mandator** fields and add at least one power in **Powers**.

        ![On-behalf issuance form for LEAR Credential Machine](../../assets/img/admin/issuer-portal/form-machine-on-behalf.png){ width="640" }

---

## Check the status of issuances

To check the possible statuses of a credential, see [Manage issuances → Issuance statuses](manage-issuances.md#statuses-during-the-issuance-flow).
