# Receive credentials

How to accept a verifiable credential issued by an Issuer.

---

## Available methods

- **QR on screen**: the Issuer portal shows a QR code and a button to copy the link. Scan the QR with the wallet or open the link to add the credential.
- **By email**: you receive an email with a QR code and an *Open in Wallet* button. Scan the QR or tap the button to add the credential.

---

## Steps

??? "1. Receive the offer"
    From the Issuer portal (QR on screen) or by email (with QR and *Open in Wallet* button).

    === "QR on screen"
        ![The QR offer from the Issuer portal](../../assets/img/users/wallet-eudiw/issuer-qr-ui.png){ width="400" }

        To scan the QR from the wallet: tap the *QR Scan* tab in the bottom navigation bar.

        ![Bottom navigation bar of the wallet with the QR Scan and Credentials tabs](../../assets/img/users/wallet-eudiw/nav-bottom-qr.png){ width="240" }

        Point the camera at the QR code. If you cannot scan it, tap *Enter code manually*, paste the copied link in **Access code** and tap **Continue**.

        ![Scan your QR code screen in the wallet](../../assets/img/users/wallet-eudiw/wallet-scan.png){ width="240" }

        ![Enter code manually dialog with the Access code field](../../assets/img/users/wallet-eudiw/wallet-scan-manual.png){ width="240" }

        ??? warning "QR validity"
            - **QR on screen**: valid for **10 minutes** from when it appears on screen.
          
    === "By email"
        ![The QR offer and link from the email](../../assets/img/users/wallet-eudiw/email-qr.png){ width="400" }

        To scan the QR from the wallet: tap the *QR Scan* tab in the bottom navigation bar.

        ![Bottom navigation bar of the wallet with the QR Scan and Credentials tabs](../../assets/img/users/wallet-eudiw/nav-bottom-qr.png){ width="240" }

        Point the camera at the QR code. If the email is open on the same device as the wallet, tap **Open in Wallet**.

        ![Scan your QR code screen in the wallet](../../assets/img/users/wallet-eudiw/wallet-scan.png){ width="240" }

        ??? warning "QR validity"
            - **QR by email**: valid for **10 minutes** from the moment it is sent,
              not from when the email is opened. If the email takes time to arrive or is opened
              later, the available time may be shorter.

              If the QR has expired, use the **Request a new one** link in the email.

??? "2. The wallet shows the offer"
    The *Verify the details of your new credential* screen shows the credential type, its data and its powers. The bar at the top shows the time left: tap **Accept credential** before it runs out.

    ![Verify the details of your new credential screen with the time bar and the Accept credential button](../../assets/img/users/wallet-eudiw/new-vc-offer.png){ width="320" }


    ??? warning "The credential is not added if it is declined or the time runs out"
        If **Decline** is tapped or the time runs out without confirming, the wallet shows *Credential offer rejected* and the credential is not stored.
        
        ![Decline and Accept credential buttons of the offer](../../assets/img/users/wallet-eudiw/new-vc-cancel.png){ width="320" }

        ![Credential offer rejected notice in the credentials list](../../assets/img/users/wallet-eudiw/new-vc-reject.png){ width="320" }

        If the time expires, tap the **Request a new one** link in the email received: the system resends the offer email from which it is possible to **scan the QR** or tap **Open in Wallet** again.

        ![Temporary incident email with Request a new one link](../../assets/img/users/wallet-eudiw/email-resend.png){ width="320" }

        <div style="text-align: right" markdown>
          [Troubleshooting :material-arrow-right:](../troubleshooting.md){ .md-button }
        </div>

??? "3. Confirm with the device passkey"
    After confirming with the passkey (fingerprint, facial recognition or PIN), the credential is stored in the wallet.

??? "4. The credential appears in the *Credentials* tab"
    The credential appears in *My attestations*.

    ![Credential added in My attestations](../../assets/img/users/wallet-eudiw/new-vc.png){ width="240" }

## Common errors

See [troubleshooting](../troubleshooting.md) if the offer does not open, the QR does not scan or an error appears after confirmation.
