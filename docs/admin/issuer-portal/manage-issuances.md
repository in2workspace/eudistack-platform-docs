# Gestionar emisiones

Consultar y operar sobre credenciales ya emitidas.

---

## Lista de credenciales emitidas

??? "Ver listado"
    La pantalla *Credenciales emitidas* lista todas las emisiones con:

    - ID de organización.
    - Sujeto (destinatario).
    - Tipo (Empleado, Máquina…).
    - Estado, con un icono (ver [Estados](#estados-durante-el-flujo-de-emision)).
    - Fechas de emisión, de caducidad y de última actualización.

    Busca por sujeto, filtra por **ID de organización**, **Tipo de credencial** o **Estado de la credencial** y cambia el orden con **Ordenar por**. **Limpiar todo** quita los filtros.

    ![Lista de credenciales emitidas con la búsqueda, los filtros y la columna de estado](../../assets/img/admin/issuer-portal/list-credential.png){ width="640" }

    Pulsar el icono del ojo de una fila para acceder al [detalle de esa emisión](#detalles-de-la-credencial).

---

## Detalles de la credencial

??? "Ver detalle"
    El detalle se abre en un panel lateral sobre la lista. Muestra el tipo de credencial, una etiqueta con su estado (por ejemplo, *Credencial válida*), la organización emisora y los datos de la **Persona mandatada**, el **Mandante** y los **Poderes**.

    Abajo están los botones de las [acciones](#acciones) disponibles según el estado y **Cerrar**.

    ![Panel de detalle de una credencial con la persona mandatada, el mandante y los poderes](../../assets/img/admin/issuer-portal/credential-detail.png){ width="400" }

---

## Estados durante el flujo de emisión

??? "Ver estados"
    En la lista, el estado de cada emisión se muestra con un icono; en el detalle, con una etiqueta de texto. Cada estado determina qué acciones están disponibles; consultar el apartado [Acciones](#acciones) para más información.

    - ![Icono de estado Borrador](../../assets/img/admin/issuer-portal/draft.png){ width="40" style="vertical-align: middle;" } **Borrador**: oferta enviada, todavía no aceptada por el destinatario.
    - ![Icono de estado Emitida](../../assets/img/admin/issuer-portal/issued.png){ width="40" style="vertical-align: middle;" } **Emitida**: el destinatario ha aceptado la credencial pero todavía no ha empezado su periodo de validez.
    - ![Icono de estado Válida](../../assets/img/admin/issuer-portal/valid.png){ width="40" style="vertical-align: middle;" } **Válida**: el destinatario ha aceptado la credencial y está en su wallet en periodo de validez.
    - ![Icono de estado Retirada](../../assets/img/admin/issuer-portal/withdrawn.png){ width="40" style="vertical-align: middle;" } **Retirada**: el emisor ha cancelado la oferta antes de que el destinatario la aceptara.
    - ![Icono de estado Revocada](../../assets/img/admin/issuer-portal/revoked.png){ width="40" style="vertical-align: middle;" } **Revocada**: el emisor ha revocado la credencial explícitamente; deja de ser válida aunque no haya alcanzado su fecha de caducidad.
    - ![Icono de estado Expirada](../../assets/img/admin/issuer-portal/expired.png){ width="40" style="vertical-align: middle;" } **Expirada**: la credencial ha superado su fecha de validez. Usa el mismo icono que *Revocada*; la etiqueta del detalle indica cuál es. Lo mismo ocurre con *Emitida* y *Borrador*.
    - ![Icono de estado Archivada](../../assets/img/admin/issuer-portal/archived.png){ width="40" style="vertical-align: middle;" } **Archivada**: el emisor ha archivado una credencial retirada, revocada o expirada.

---

## Acciones

??? "Ver acciones"
    Las acciones se realizan desde el detalle de la credencial y piden confirmación. Solo algunas acciones están disponibles según el estado de la emisión.

    - **Retirar**: disponible cuando la credencial está en **Borrador**. Cancela la oferta antes de que el destinatario la acepte. Si la oferta no llegó o algún dato es incorrecto, retirar la emisión actual y emitir una nueva credencial con los datos correctos.

        ![Botones Retirar y Cerrar del detalle de una credencial en borrador](../../assets/img/admin/issuer-portal/withdraw.png){ width="400" }

    - **Revocar**: disponible cuando la credencial está **Válida**. Pide un motivo, que queda registrado y no se comunica al titular. Marca la credencial como revocada en el Status List público (cualquier verifier podrá comprobarlo). No se puede deshacer.

        ![Botones Revocar y Cerrar del detalle de una credencial válida](../../assets/img/admin/issuer-portal/revoke.png){ width="400" }

    - **Archivar**: disponible cuando la credencial está **Retirada**, **Revocada** o **Expirada**. No se puede deshacer.
