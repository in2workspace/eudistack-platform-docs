# Recibir credenciales

Cómo aceptar una credencial verificable emitida por un Issuer.

---

## Métodos disponibles

- **QR en pantalla**: el portal del Issuer muestra un código QR y un botón para copiar el enlace. Escanear el QR con el wallet o abrir el enlace para añadir la credencial.
- **Por email**: se recibe un correo con un código QR y un botón *Abrir en Wallet*. Escanear el QR o pulsar el botón para añadir la credencial.

---

## Pasos

??? "1. Recibir la oferta"
    Desde el portal del Issuer (QR en pantalla) o por email (con QR y botón *Abrir en Wallet*).

    === "QR en pantalla"
        ![La oferta de QR por el portal del Issuer](../../assets/img/users/wallet-eudiw/issuer-qr-ui.png){ width="400" }

        Para escanear el QR desde el wallet: pulsar la pestaña *Escáner QR* en la barra de navegación inferior.

        ![Barra de navegación inferior del wallet con las pestañas Escáner QR y Credenciales](../../assets/img/users/wallet-eudiw/nav-bottom-qr.png){ width="240" }

        Apuntar la cámara al código QR. Si no es posible escanearlo, pulsar *Introduce el código manualmente*, pegar el enlace copiado en **Código de acceso** y pulsar **Continuar**.

        ![Pantalla Escanea tu código QR del wallet](../../assets/img/users/wallet-eudiw/wallet-scan.png){ width="240" }

        ![Diálogo Introduce el código manualmente con el campo Código de acceso](../../assets/img/users/wallet-eudiw/wallet-scan-manual.png){ width="240" }

        ??? warning "Validez del QR"
            - **QR en pantalla**: válido durante **10 minutos** desde que aparece en pantalla.
          
    === "Por email"
        ![La oferta de QR y enlace por el correo](../../assets/img/users/wallet-eudiw/email-qr.png){ width="400" }

        Para escanear el QR desde el wallet: pulsar la pestaña *Escáner QR* en la barra de navegación inferior.

        ![Barra de navegación inferior del wallet con las pestañas Escáner QR y Credenciales](../../assets/img/users/wallet-eudiw/nav-bottom-qr.png){ width="240" }

        Apuntar la cámara al código QR. Si el correo está abierto en el mismo dispositivo que el wallet, pulsar **Abrir en Wallet**.

        ![Pantalla Escanea tu código QR del wallet](../../assets/img/users/wallet-eudiw/wallet-scan.png){ width="240" }

        ??? warning "Validez del QR"
            - **QR por email**: válido durante **10 minutos** desde el momento del envío,
              no desde que se abre el correo. Si el correo tarda en llegar o se abre
              más tarde, el tiempo disponible puede ser menor.

              Si el QR ha expirado, usar el enlace **Solicitar uno nuevo** del correo.

??? "2. El wallet muestra la oferta"
    La pantalla *Verifica los datos de tu nueva credencial* muestra el tipo de credencial, sus datos y sus poderes. La barra superior indica el tiempo que queda: pulsar **Aceptar credencial** antes de que se agote.

    ![Pantalla Verifica los datos de tu nueva credencial con la barra de tiempo y el botón Aceptar credencial](../../assets/img/users/wallet-eudiw/new-vc-offer.png){ width="320" }


    ??? warning "La credencial no se añade si se rechaza o expira el tiempo"
        Si se pulsa **Rechazar** o el tiempo se agota sin confirmar, el wallet muestra *Oferta de credencial rechazada* y la credencial no se almacena.
        
        ![Botones Rechazar y Aceptar credencial de la oferta](../../assets/img/users/wallet-eudiw/new-vc-cancel.png){ width="320" }

        ![Aviso Oferta de credencial rechazada en la lista de credenciales](../../assets/img/users/wallet-eudiw/new-vc-reject.png){ width="320" }

        Si el tiempo expira, pulsar el enlace **Solicitar uno nuevo** del correo recibido: el sistema reenvía el correo de oferta desde el que es posible **escanear el QR** o pulsar **Abrir en Wallet** de nuevo.

        ![Correo de incidencia temporal con enlace Solicitar uno nuevo](../../assets/img/users/wallet-eudiw/email-resend.png){ width="320" }

        <div style="text-align: right" markdown>
          [Solución de problemas :material-arrow-right:](../troubleshooting.md){ .md-button }
        </div>

??? "3. Confirmar con el passkey del dispositivo"
    Tras la confirmación con passkey (huella dactilar, reconocimiento facial o PIN), la credencial se almacena en el wallet.

??? "4. La credencial aparece en la pestaña *Credenciales*"
    La credencial aparece en *Mis atestaciones*.

    ![Credencial añadida en Mis atestaciones](../../assets/img/users/wallet-eudiw/new-vc.png){ width="240" }

## Errores comunes

Consulta [solución de problemas](../troubleshooting.md) si la oferta no se abre, el QR no escanea o aparece un error tras la confirmación.
