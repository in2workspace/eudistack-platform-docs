# Dispositivos y claves — Wallet

El wallet permite acceder a tus credenciales desde varios dispositivos. Cada dispositivo se registra con su propio passkey (huella dactilar, reconocimiento facial o PIN), de modo que solo tú puedes autenticarte desde él.

---

## Sección Dispositivos

Disponible en **[menú ⋮ → Dispositivos conectados](../wallet-eudiw/settings.md#myDevices)**.

Muestra el **Dispositivo actual**, con la etiqueta *Este dispositivo*, y los **Otros dispositivos conectados**. Cada tarjeta indica:

- Nombre del dispositivo.
- Última actividad.
- Fecha en que se añadió.

??? "ver imagenes"
    ![Opción Dispositivos conectados del menú](../../assets/img/users/wallet-buisiness/my-divices.png){ width="320" }

    ![Tarjeta del dispositivo actual con la etiqueta Este dispositivo](../../assets/img/users/wallet-buisiness/detail-device.png){ width="320" }

---

## Acciones disponibles

Desde la tarjeta de cada dispositivo es posible:

??? "Renombrar"
    Actualiza el nombre del dispositivo para facilitar su identificación.

    Pulsar **Renombrar** en la tarjeta del dispositivo.

    ![Tarjeta del dispositivo con la opción Renombrar](../../assets/img/users/wallet-buisiness/rename-click.png){ width="320" }

    Introducir el nuevo nombre en el diálogo *Renombrar Passkey*. El nombre se actualiza de forma inmediata.

    ![Diálogo Renombrar Passkey con el nuevo nombre del dispositivo](../../assets/img/users/wallet-buisiness/rename-device.png){ width="240" }

??? "Eliminar"
    Borra el passkey y la vinculación del dispositivo. No será posible autenticarse desde ese dispositivo hasta volver a registrarlo.

    Pulsar **Eliminar dispositivo** en la tarjeta del dispositivo y confirmar. Solo aparece en los otros dispositivos: el dispositivo actual no se puede eliminar desde sí mismo.

    ![Tarjeta de otro dispositivo con las opciones Renombrar y Eliminar dispositivo](../../assets/img/users/wallet-buisiness/delete-click.png){ width="320" }

    Para volver a registrar el dispositivo, seguir los pasos de [Primeros pasos](getting-started.md).

---

## Cerrar sesión

**menú ⋮ → Cerrar sesión** cierra la sesión en este dispositivo sin eliminar el passkey. El dispositivo sigue registrado y puede usarse para autenticarse de nuevo.

![Menú del wallet con la opción Cerrar sesión](../../assets/img/users/wallet-buisiness/close-session.png){ width="240" }

Para volver a acceder, autenticarse con el passkey del dispositivo.

![Pantalla de inicio de sesión tras cerrar sesión](../../assets/img/users/wallet-buisiness/start-session.png){ width="240" }

El wallet vuelve a mostrar las credenciales.

![Lista de credenciales tras volver a autenticarse](../../assets/img/users/wallet-buisiness/access-confirmation.png){ width="240" }

---

## Buenas prácticas

- Registrar al menos **dos dispositivos** (principal + respaldo) para evitar perder el acceso.
- Eliminar los dispositivos que ya no estén en uso (móvil antiguo, ordenador devuelto a la empresa).
