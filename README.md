# athena-notas

Una caja de texto para meter notas en Athena, mi sistema personal de conocimiento.
Servida con GitHub Pages.

## Por qué existe

Cuando se me ocurre algo tengo entre cinco y diez segundos antes de perderlo.
Abrir Notion, elegir base y rellenar propiedades no cabe en ese tiempo.
Esta página cabe: se abre, se escribe, se cierra.

## Cómo funciona

La página no habla ni con Notion ni con Athena. Hace un POST contra un Worker de
Cloudflare que actúa de buzón siempre encendido, y Athena recoge después. Si mi
ordenador está apagado, la nota no se pierde.

Antes pasaba por n8n a través de un túnel, que solo respondía con el portátil
encendido. Migrada al buzón el 12 de agosto de 2026.

## El token

No está en el código ni en el repositorio: esta página es pública. Se pide una vez
por navegador y se guarda solo en `localStorage`.

Si el Worker contesta 401, la página **borra el token guardado** en vez de seguir
fallando igual cada vez. Un error que se repite idéntico no dice qué hacer; este
vuelve a preguntar. Y hay un enlace para cambiarlo a mano cuando haga falta.

## Atajos

- `Ctrl` + `Enter` (o `Cmd` + `Enter`) envía sin tocar el botón.
- El modo oscuro recuerda tu elección; si no has elegido, sigue al sistema.

---

*Última actualización: 22/08/2026*
