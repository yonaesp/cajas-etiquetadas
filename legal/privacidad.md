# Política de privacidad de Cajas Etiquetadas (Labeled Boxes)

**Versión 1.5 · 11 de agosto de 2026**

[Read this policy in English](privacy.md)

> Generado desde el texto que lee la propia aplicación
> (`app/src/main/java/com/cajasorden/datos/Privacidad.kt`) con
> `scripts/generar_legales.py`. **No editar a mano.**

## En resumen

Cajas Etiquetadas no recoge ningún dato, no los guarda en ningún servidor y no los comparte con nadie. No hay cuentas, ni publicidad, ni analítica, ni seguimiento de ningún tipo.

La aplicación sí declara el permiso de internet, y conviene explicar para qué: lo necesita la facturación de Google Play, que es la que gestiona la compra de las funciones de pago. Es el único uso que se le da. Tu inventario, tus notas y tus fotos no se envían a ninguna parte.

Hasta la versión 1.0 de esta política la aplicación no pedía ese permiso, y aquí se decía. Se dice también ahora que ha cambiado.

## Qué datos maneja, y dónde están

Lo que escribes: los códigos de tus cajas, el nombre de las cosas que guardas, las notas y las fechas en que las metiste o las sacaste.

Y las fotos que le pongas a tus cosas, si has desbloqueado esa función. Se guardan reducidas dentro de la aplicación, no aparecen en la galería del teléfono y ninguna otra aplicación puede verlas.

Todo eso se guarda en el almacenamiento privado de la aplicación, dentro de tu teléfono. Ninguna otra aplicación puede leerlo, y nosotros tampoco.

## Permisos

Cámara. Para leer los códigos QR de tus etiquetas, y para hacer fotos de tus cosas si has desbloqueado esa función. Al escanear, las imágenes se analizan en el momento y no queda copia de ninguna; las fotos que haces a propósito sí se guardan, en tu teléfono, y las borras cuando quieras.

Internet y estado de la red. Los necesita la facturación de Google Play. La aplicación no los usa para nada más: no manda tu inventario, no consulta ningún servidor nuestro —no existe— y no hay publicidad ni analítica que pudiera usarlos.

Para elegir una foto de tu galería no hace falta ningún permiso: se usa el selector del propio Android, que nos entrega solo la imagen que tú señalas. La aplicación no puede ver el resto de tu galería.

Puedes usarla entera sin conceder el de la cámara. Solo perderías el escáner y poder hacer fotos.

## Cuando algo sale del teléfono, lo decides tú

La aplicación puede generar cuatro ficheros: una hoja de cálculo con tu inventario, una copia de seguridad, una copia .zip que además lleva tus fotos dentro, y un PDF con las etiquetas para imprimir.

La copia de seguridad y la copia .zip llevan además el historial de los últimos cambios, que guarda cómo estaba tu inventario antes de cada uno: eso incluye cosas que hayas borrado. Es lo que permite seguir deshaciendo después de cambiar de teléfono.

Y llevan los ajustes de cómo se ve la aplicación —el tema, si el mapa va en filas o en columnas, el orden de las cosas— para que al restaurar en otro aparato se vea igual. Puedes desactivarlo en Ajustes. **Lo que nunca sale de este teléfono es la carpeta que hayas elegido para las copias ni la compra**: la primera es un permiso de este aparato y en otro no valdría para nada.

Esos ficheros se guardan donde tú indiques, o se envían a la aplicación que tú elijas: el correo, la mensajería, la impresora. A partir de ese momento se rigen por las condiciones de esa otra aplicación, no por las nuestras.

## La copia de seguridad de Android

Android puede incluir los datos de la aplicación en la copia de seguridad automática de tu cuenta de Google, igual que hace con las demás aplicaciones que tienes instaladas.

Esa copia es tuya y va a tu cuenta: no tenemos acceso a ella ni podemos consultarla. Si prefieres que no se haga, se desactiva en los ajustes de Android, en Google y luego Copia de seguridad.

Conviene saber que esa copia automática lleva el inventario pero no las fotos. Si cambias de teléfono y quieres conservarlas, exporta la copia .zip desde Ajustes.

## Borrar y llevarte tus datos

Para borrarlo todo: desinstala la aplicación, o bórrala desde los ajustes de Android. No queda nada en ningún otro sitio.

Para llevártelos: exporta una copia de seguridad o una hoja de cálculo desde Ajustes. El fichero es tuyo y lo puedes abrir con otros programas.

## Las funciones de pago

Hay un pago único que desbloquea varias funciones: poner fotos a tus cosas, decir cuántas caben en cada caja, deslizar una fila para sacar y guardar, poner marcas a las cajas y estamparlas al imprimir, los tags para encontrar algo, combinar dos cajas en una, generar los códigos con tus propias palabras, y la copia .zip que se lleva las fotos dentro.

Todo lo demás es gratis y seguirá siéndolo: el inventario entero sin límite, buscar y guardar escribiendo, el mapa, las etiquetas para imprimir, el historial y las copias en Excel y .json.

El pago lo gestiona Google Play de principio a fin. La aplicación no ve ni guarda tu tarjeta, tu dirección ni ningún dato de pago: solo le pregunta a Google si la compra existe, y Google responde sí o no. Lo que Google haga con esos datos se rige por su propia política de privacidad.

Esa consulta no lleva nada tuyo: ni tu inventario, ni cuántas cajas tienes, ni tus fotos.

## Menores

La aplicación no está dirigida a menores de edad. Tampoco recoge datos de nadie, con lo que no recoge datos de menores.

## La copia automática

Puedes pedirle a la aplicación que guarde sola una copia de tu inventario. **Viene desactivada** y no se activa nunca sola: hay que encenderla y elegir una carpeta a mano.

La carpeta la eliges tú con el selector de Android, y puede estar donde quieras: en el propio teléfono, en la tarjeta, o en una carpeta que sincronices con Google Drive, OneDrive, Nextcloud o lo que uses.

⚠️ Esto es importante y conviene entenderlo: **la aplicación no se conecta a ninguno de esos servicios**. No tiene tu cuenta de Drive ni permiso para entrar en ella. Lo único que hace es escribir un fichero en la carpeta que le has señalado, exactamente igual que cuando pulsas «Guardar» a mano. Si esa carpeta está sincronizada, quien sube el fichero a la nube es la aplicación de ese servicio, con tu cuenta y bajo sus condiciones, no nosotros.

No hay ningún servidor nuestro por medio. No lo había antes y esto no lo cambia.

La copia lleva lo mismo que la que haces a mano: tus cajas, tus cosas y —si eliges el formato con fotos— tus fotos. Se guardan las cinco últimas y las anteriores se borran, y **solo se borran ficheros escritos por esta aplicación**: lo que tengas tú en esa carpeta no se toca.

Conviene saber una cosa: la copia lleva también el historial de los últimos cambios, para que al cambiar de teléfono puedas seguir volviendo atrás. Ese historial guarda cómo estaba tu inventario antes de cada cambio, así que **puede contener cosas que borraste**. Es tuyo y va a la carpeta que tú has elegido, pero es justo que lo sepas antes de elegirla.

Puedes apagarla cuando quieras. Al apagarla, la aplicación deja de escribir; las copias que ya hay siguen siendo tuyas y están donde las pusiste.

## Si en el futuro cambia algo

Esta política describe lo que hace la versión que tienes instalada.

Si alguna versión futura añadiera algo que salga del teléfono —por ejemplo, sincronizar el inventario entre tus propios dispositivos—, será opcional y vendrá desactivado. Se explicará con claridad antes de que puedas activarlo, y esta política se actualizará, con su fecha y su número de versión, antes de que la función esté disponible.

Mientras no veas un número de versión más alto que el de arriba, nada de esto ha cambiado.

## Responsable y contacto

La aplicación la desarrolla un particular en España, sin ninguna empresa detrás.

Como no se recogen ni se tratan datos personales fuera de tu dispositivo, no hay ningún fichero nuestro sobre el que ejercer derechos de acceso, rectificación o supresión: tus datos son tuyos y están en tu teléfono.

Para dudas, fallos o sugerencias: cajasetiquetadas@domochollos.com

## Historial de cambios

1.5 — 11 de agosto de 2026. La copia de seguridad lleva ahora el historial de los últimos cambios —que puede contener cosas borradas— y los ajustes de cómo se ve la aplicación, que se pueden dejar fuera desde Ajustes.

1.4 — 10 de agosto de 2026. Se añade la copia automática a una carpeta tuya, descrita en su propia sección. **Sigue sin haber ningún servidor nuestro**: la aplicación escribe un fichero donde tú le digas, y no se conecta a Drive ni a ningún otro servicio.

1.3 — 9 de agosto de 2026. Se enumeran todas las funciones que desbloquea el pago único, que antes eran dos y ahora son más. **No cambia nada de lo que la aplicación hace con tus datos**: sigue sin salir nada de tu teléfono, y el permiso de internet lo sigue usando solo la facturación de Google Play.

1.2 — 1 de agosto de 2026. Cambia la dirección de contacto, que pasa a ser un correo propio. No cambia nada de lo que la aplicación hace con tus datos.

1.1 — 1 de agosto de 2026. Se añaden las fotos de tus cosas y la copia .zip, ambas de pago. Con ellas entra el permiso de internet, que lo necesita la facturación de Google Play y no se usa para nada más. Se detalla en «Las funciones de pago» y en «Permisos».

1.0 — 30 de julio de 2026. Primera versión.
