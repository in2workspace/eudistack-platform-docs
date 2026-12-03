# Emitir una credencial

Pasos para emitir una credencial desde el Portal Issuer. El portal ofrece dos métodos: el estándar, disponible para cualquier usuario, y uno avanzado reservado al administrador del tenant para emitir en nombre de otra organización.

| Método | ¿Quién puede usarlo? | Representante de la organización |
|---|---|---|
| **Añadir credenciales** | Cualquier usuario del portal | Se toma automáticamente del usuario que ha iniciado sesión |
| **Nueva Credencial (en nombre de)** | Solo el administrador del tenant | Se introduce manualmente; permite emitir en nombre de otra organización |

---

## Pasos — Añadir credenciales

??? "1. Iniciar sesión"
    Iniciar sesión en el Portal Issuer con la credencial organizativa.

    → Ver [Presentar credenciales](../../users/wallet-eudiw/present-credentials.md)

??? "2. Pulsar *Añadir credenciales*"
    Tras el acceso, el portal muestra la lista de credenciales emitidas. Pulsar **Añadir credenciales** para iniciar la emisión.

    ![Lista de credenciales emitidas con el botón Añadir credenciales](../../assets/img/admin/issuer-portal/create-new-credential.png){ width="640" }

??? "3. Seleccionar el tipo de credencial"
    En **Selecciona el tipo de credencial**, elegir el tipo a emitir (depende del catálogo configurado para la organización). Debajo del selector aparece una breve descripción del tipo elegido. Si se cambia de tipo con el formulario empezado, el portal avisa de que se perderá lo introducido.

    ![Selector del tipo de credencial](../../assets/img/admin/issuer-portal/select-credential-type.png){ width="480" }

    === "LEAR Credential Employee"
        Credencial emitida a una **persona** (empleado de la organización). Le permite identificarse y acreditar sus poderes o funciones dentro de la organización ante servicios externos.

        **Cuándo usarla:** cuando se quiere dar acceso o acreditar a un empleado concreto.

        **Datos requeridos del destinatario:** nombre, apellido, email y, opcionalmente, ID de empleado.

    === "LEAR Credential Machine"
        Credencial emitida a una **máquina, servicio o aplicación** (no a una persona). Permite que un sistema se identifique de forma automática ante otros servicios.

        **Cuándo usarla:** cuando se quiere acreditar un servicio o aplicación de la organización.

        **Datos requeridos:** dominio del servicio y, opcionalmente, dirección IP.

??? "4. Seleccionar formato, tipo de concesión y método de entrega"
    Debajo del tipo se configuran tres opciones. Las opciones disponibles dependen del tipo de credencial y de la configuración de la organización.

    ![Tarjetas Formato de credencial, Tipo de concesión y Método de entrega](../../assets/img/admin/issuer-portal/type-deliver.png){ width="640" }

    === "Formato de credencial"
        El formato determina cómo se estructura y protege la credencial.

        - **W3C VC Data Model v2.0** — Formato estándar y el más compatible con servicios externos.
        - **SD-JWT VC** — Permite al titular mostrar solo los datos necesarios en cada presentación, sin revelar el resto. Recomendado cuando la privacidad de los datos es prioritaria.

            → Para más información técnica sobre este formato, consulta [SD-JWT VC](../../developers/concepts/sd-jwt-vc.md).

    === "Tipo de concesión"
        La principal diferencia es si se requiere un PIN para aceptar la credencial.

        - **Authorization Code** — El destinatario acepta la credencial directamente desde el email o QR.
        - **Pre-Authorized Code** — El destinatario recibe un PIN por email tras iniciar sesión en el wallet, y debe introducirlo para aceptar la credencial.

    === "Método de entrega"
        Cómo se hace llegar la credencial. Se elige uno. La oferta por correo o QR caduca a los **10 minutos**.

        - **Correo electrónico** — Se envía un email con la oferta.
        - **Código QR** — El portal muestra un código QR en pantalla.
        - **Directo** — Solo para LEAR Credential Machine. El portal muestra la credencial firmada para copiarla y entregarla al servicio.

??? "5. Rellenar los datos del destinatario"
    Los datos del **Mandante** (el usuario que ha iniciado sesión) se muestran arriba, en *Información del titular / Mandator*, y no son editables.

    === "LEAR Credential Employee"
        Rellenar los campos de **Persona mandatada** y añadir al menos un poder en **Poderes**.

        ![Formulario de emisión para LEAR Credential Employee](../../assets/img/admin/issuer-portal/form-employee.png){ width="640" }

    === "LEAR Credential Machine"
        Rellenar el **Dominio** y, si aplica, la **Dirección IP**, y añadir al menos un poder en **Poderes**.

        ![Formulario de emisión para LEAR Credential Machine](../../assets/img/admin/issuer-portal/form-machine.png){ width="640" }

    **Poderes:** los poderes se agrupan por dominio. Activar cada función con su interruptor y marcar las acciones permitidas. Sin ningún poder no es posible crear la credencial.

    ![Sección Poderes con la función Product Offering activada y la acción Create marcada](../../assets/img/admin/issuer-portal/powers.png){ width="640" }

    ??? info "Poderes disponibles"
        Los poderes pueden variar según la organización. Los siguientes son algunos ejemplos.

        | Función | Acciones | Descripción |
        |---|---|---|
        | **Alta** | Ejecutar | Permite gestionar el proceso de incorporación de nuevos participantes. |
        | **Oferta de producto** | Crear, Actualizar, Eliminar | Permite crear, modificar y eliminar ofertas de productos o servicios. |
        | **Certificación** | Subir, Acreditar | Permite subir y acreditar certificaciones en nombre de la organización. |

??? "6. Confirmar y crear"
    Pulsar **Crear nueva credencial**.

    ![Botón Crear nueva credencial del formulario de emisión](../../assets/img/admin/issuer-portal/click-create-credentail.png){ width="320" }

    El portal avisa de que, una vez creada, la credencial no se puede editar. Pulsar **Aceptar** para completar la emisión.

    ![Diálogo Crear credencial con el aviso de que no se puede editar](../../assets/img/admin/issuer-portal/confirm-create-credential.png){ width="400" }

    El resultado varía según el método de entrega seleccionado:

    - **Correo electrónico**: el destinatario recibe un correo con el código QR, válido durante 10 minutos, y el botón **Abrir en Wallet**. Si el QR ha caducado, puede pedir otro con el enlace **Solicitar uno nuevo** del correo.

        ![Email de oferta de credencial con código QR, botón Abrir en Wallet y enlace Solicitar uno nuevo](../../assets/img/admin/issuer-portal/issuer-qr-email.png){ width="320" }

    - **Código QR**: el portal muestra el diálogo *Crear credencial* con el código QR y el botón **Copiar enlace**. El destinatario escanea el QR con el wallet o pega el enlace manualmente. Pulsar **Cerrar** para volver a la lista.

        ![Diálogo Crear credencial con el código QR y el botón Copiar enlace](../../assets/img/admin/issuer-portal/issuer-qr-ui.png){ width="320" }

    ??? warning "LEAR Credential Machine: guardar la clave privada"
        En una credencial de máquina, el diálogo de resultado muestra la **Clave privada** generada, que se usa para firmar las presentaciones de la credencial. Solo se muestra una vez: copiarla con **Copiar** y guardarla en lugar seguro. Con entrega **Directo**, el diálogo muestra también la **Credencial firmada** para copiarla. Si se cierra sin copiar, el portal avisa de que no se podrá recuperar.

        ![Diálogo de resultado con la clave privada y la credencial firmada (entrega Directo)](../../assets/img/admin/issuer-portal/popup-create-vc-machine.png){ width="400" }

        ![Diálogo de resultado con la clave privada y el código QR (entrega Código QR)](../../assets/img/admin/issuer-portal/result-machine-qr.png){ width="400" }

??? info "Comprobar el estado en la lista"
    La credencial recién creada aparece en la parte superior de la lista de credenciales emitidas.

    ![Primeras filas de la lista de credenciales emitidas](../../assets/img/admin/issuer-portal/new-credential.png){ width="640" }

    Con entrega por correo o QR, el estado es **Borrador** hasta que el destinatario acepta la credencial en su wallet; entonces pasa a **Válida** automáticamente.

    → Ver [Gestionar emisiones](manage-issuances.md#estados-durante-el-flujo-de-emision)

---

## Pasos — Nueva Credencial (en nombre de)

**Disponible únicamente para el administrador del tenant.** Los pasos son los mismos que en [Añadir credenciales](#pasos-anadir-credenciales), con estas diferencias:

??? "2. Pulsar *Nueva Credencial (en nombre de)*"
    En la lista de credenciales emitidas, pulsar **Nueva Credencial (en nombre de)**.

    ![Tabla de credenciales con el botón Nueva Credencial (en nombre de)](../../assets/img/admin/issuer-portal/create-new-credential-on-behalf.png){ width="640" }

??? "5. Rellenar los datos del mandante y del destinatario"
    A diferencia del método estándar, la sección **Mandante** no se rellena automáticamente: es necesario introducir manualmente los datos del representante de la organización emisora.

    === "LEAR Credential Employee"
        Rellenar los campos de **Persona mandatada**, los campos de **Mandante** y añadir al menos un poder en **Poderes**.

        ![Formulario de emisión en nombre de para LEAR Credential Employee](../../assets/img/admin/issuer-portal/form-employee-on-behalf.png){ width="640" }

    === "LEAR Credential Machine"
        Rellenar el **Dominio** y, si aplica, la **Dirección IP**, los campos de **Mandante** y añadir al menos un poder en **Poderes**.

        ![Formulario de emisión en nombre de para LEAR Credential Machine](../../assets/img/admin/issuer-portal/form-machine-on-behalf.png){ width="640" }

---

## Consultar el estado de las emisiones

Para consultar los posibles estados de una credencial, ver [Gestionar emisiones → Estados de las emisiones](manage-issuances.md#estados-durante-el-flujo-de-emision).
