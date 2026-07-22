# Qué pegarle a Manus

Vanessa: aquí tienes los textos listos para pegar en Manus, uno por uno.
No hace falta que entiendas el código. Pega cada bloque, deja que Manus lo
haga, y pasa al siguiente.

Los archivos que tienes que subir a Manus son cuatro:
`index.html`, `cuestionario.html`, `sitemap.xml`, `robots.txt`.

---

## 1. Publicar la home como página estática (esto arregla el SEO)

> Sube estos archivos a mi proyecto: `index.html`, `cuestionario.html`,
> `sitemap.xml` y `robots.txt`. Quiero que la home (`/`) se sirva como HTML
> estático, tal cual, **sin envolverla en la app de React**. El texto tiene
> que estar en el HTML que llega del servidor, no montarse con JavaScript en
> el navegador. `cuestionario.html` se sirve en `/cuestionario`. Deja el
> backend actual (tRPC, MySQL, Resend) funcionando igual que ahora.

**Cómo comprobar que quedó bien:** abre la home, clic derecho → "Ver código
fuente de la página". Si ves el texto de los titulares ahí escrito, está
bien. Si ves casi solo `<div id="root">` y scripts, sigue mal.

---

## 2. Conectar el formulario de la guía

En `index.html`, el formulario ya está hecho y llama a una ruta llamada
`/api/leads/capture`. Solo hay que conectarla a lo que ya tienes.

> Crea (o conecta) el endpoint `POST /api/leads/capture`. Recibe un JSON con
> `{ nombre, email, whatsapp, origen }`. Tiene que:
> 1. Guardar el lead con `trpc.leads.capture` (una sola guía, fusionada; ya
>    no hay guía de Colombia y guía de España por separado).
> 2. Mandar un correo a esa persona con la guía **adjunta al correo** (un
>    PDF adjunto de verdad, NO un enlace de descarga). El 71% de la gente
>    entra por el navegador interno de Instagram y ahí las descargas de PDF
>    fallan.
> 3. Mandarme a MÍ (Vanessa) un correo de aviso con los datos del lead
>    (nombre, correo y WhatsApp), igual que la notificación que tenía antes
>    cada vez que alguien descargaba la guía.
> 4. Devolver estado 200 si todo fue bien.
> Quita los PDF de las URLs públicas de CloudFront: que ya no se puedan
> bajar sin dejar los datos.

El teléfono (WhatsApp) ahora es **obligatorio** en el formulario de la guía,
así que siempre te llegará en ese aviso.

---

## 3. Conectar el cuestionario

En `cuestionario.html`, arriba del todo del código hay un bloque `CFG` con
las cosas a rellenar. Pídele a Manus:

> Crea el endpoint `POST /api/cuestionario`. Recibe un JSON con las 7
> respuestas (`p1`…`p6`, `nombre`, `whatsapp`, `email`) y un campo `ruta`
> (una letra de la A a la E). Tiene que mandarme un correo A MÍ (a Vanessa)
> con el nombre, el WhatsApp, la ruta asignada y las 7 respuestas en claro.
> Guarda también el lead. Devuelve 200.

Los valores del bloque `CFG` ya están puestos: tu WhatsApp (`34652343346`),
Calendly y el endpoint. **CV Boost se cobra por transferencia**, así que la
Ruta C no usa enlace de pago: manda a la persona a escribirte por WhatsApp y
tú le pasas los datos. No hay nada que rellenar ahí.

---

## 4. Remitente de los correos (Resend)

> Los correos salen hoy desde `onboarding@resend.dev`, que es el remitente
> de pruebas. Verifica mi dominio `dravanessaprieto.com` en Resend y cambia
> el remitente a algo como `hola@dravanessaprieto.com`. Después manda una
> guía de prueba a un correo que NO sea el mío y confirma que llega a la
> bandeja de entrada (no a spam).

---

## 5. Redirecciones de lo viejo (para no perder SEO)

> Pon estas redirecciones 301 permanentes:
> - `/quiz`  → `/cuestionario`
> - `/guia`  → `/` (la home; el formulario de la guía está abajo del todo)
> Y quita el botón flotante "DESCARGAR GUÍA" y los siete enlaces sueltos a
> Calendly. Calendly ya no se enlaza en ningún sitio: solo aparece dentro
> del resultado del cuestionario.

---

## 6. Las fotos de Vanessa

En `index.html` los dos huecos de foto de Vanessa ya son imágenes de verdad.
Solo hay que subir los dos archivos con **este nombre exacto**, dentro de una
carpeta `img/`:

- `img/vanessa-hero.jpg` → la de arriba del todo (vertical, ideal 1000×1250 px).
- `img/vanessa-quien-soy.jpg` → la del bloque oscuro "Yo estuve ahí"
  (vertical, ideal 900×1200 px). Al ir sobre fondo oscuro, la del vestido
  naranja queda muy bien aquí.

> Manus: crea la carpeta `img/` y sube ahí las dos fotos con esos nombres.

**Para compartir en WhatsApp/Instagram:** sube también una imagen de
1200×630 px llamada `og.jpg` en la raíz del sitio.

---

## Lo que queda pendiente (no bloquea el lanzamiento del resto)

- Las 3 fotos de los testimonios (Laura, María Camila, Isa) — solo con
  permiso escrito. Si falta alguna, se quita el círculo y el testimonio
  sigue funcionando.
- Los videos tuyos: si quieres, van en el hueco de vídeo del testimonio
  (sección "Quién ya salió"). Pásame el archivo o el enlace y lo coloco.
- Páginas de privacidad y aviso legal (`privacidad.html`, `aviso-legal.html`).
- Confirmar permisos de imagen de las tres clientas de los testimonios.
