# Gestionar credenciales

Cómo consultar, verificar y eliminar credenciales del wallet.

---

## Cómo acceder a las credenciales

Pulsar la pestaña *Credenciales* en la barra de navegación inferior.

![Barra de navegación inferior — pestaña Credenciales](../../assets/img/users/wallet-eudiw/nav-bottom-vc.png){ width="240" }

---

## Lista de Credenciales

??? "Ver listado"
    La pantalla *Mis atestaciones* muestra una tarjeta por credencial con:

    - Tipo de credencial y la etiqueta de estado (**Credencial verificada**, **Credencial caducada** o **Credencial revocada**).
    - Nombre e ID del emisor.
    - Estado:

        - **Válida**: la credencial está vigente y puede utilizarse para presentaciones.
        - **Caducada**: la credencial ha superado su fecha de caducidad y no puede presentarse.
        - **Revocada**: el emisor ha invalidado la credencial; no puede utilizarse para presentaciones.

    - Caducidad.

    Los filtros **Tipo**, **Emisor** y **Estado** acotan la lista. Los botones **Mostrar datos** y **Ocultar datos** muestran u ocultan los datos de las tarjetas.

    ![Pantalla Mis atestaciones con los filtros y las tarjetas de credenciales](../../assets/img/users/wallet-eudiw/vc-list.png){ width="240" }

---

## Acciones

??? "Ver detalles de una credencial"
    Pulsar la tarjeta de una credencial para abrir sus detalles: la verificación de la credencial arriba y, debajo, todos sus atributos.

    ![Detalles de una credencial con la verificación y la información de la credencial](../../assets/img/users/wallet-eudiw/vc-detail.png){ width="240" }

??? "Verificar credencial"
    El bloque *Verificación de la credencial*, arriba en los detalles, muestra la fecha de emisión, la fecha de caducidad, el emisor y el estado de revocación.

    ![Bloque Verificación de la credencial con el botón Comprobar estado de la credencial](../../assets/img/users/wallet-eudiw/vc-verification-button.png){ width="240" }

    Pulsar **Comprobar estado de la credencial** para volver a comprobarla en ese momento.

    ![Comprobación del estado de la credencial en curso](../../assets/img/users/wallet-eudiw/vc-verification.png){ width="240" }

??? "Eliminar una credencial"
    Pulsar **Eliminar credencial**, abajo en los detalles, y confirmar con **Sí, elimínala**. La credencial se elimina del wallet de forma permanente.

    ![Botones Cerrar y Eliminar credencial en los detalles](../../assets/img/users/wallet-eudiw/vc-delete-button.png){ width="240" }

    !!! warning "Esta acción no se puede deshacer"
        Si necesitas volver a usarla, deberás solicitarla de nuevo al emisor.

---

## Actividad

El historial de presentaciones y recepciones se consulta en **[menú ⋮ → Actividad](settings.md#actividad)**.
