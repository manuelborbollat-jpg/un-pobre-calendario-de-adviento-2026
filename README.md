# Un pobre calendario de adviento 🎄💗

Calendario de Adviento estático, creado con HTML, CSS y JavaScript. Se puede publicar gratis con GitHub Pages.

## Abrir y editar

Abre `index.html` en un navegador para revisar el calendario. **El modo vista previa está desactivado** (`PREVIEW_MODE=false`): las sorpresas usan la fecha local del dispositivo. Del 1 al 24 de diciembre de 2026 se abre el día correspondiente y quedan disponibles todos los anteriores. Después de abrir la ventana del día, aparece un contador hasta las 00:00 locales; al llegar a medianoche, la página se actualiza para habilitar la siguiente. Las ventanas abiertas se guardan en `localStorage` para que sigan abiertas al recargar en ese mismo navegador y dispositivo. Para probar todo antes de publicar, cambia temporalmente `PREVIEW_MODE` a `true` y vuelve a dejarlo en `false` al terminar.

## Personalizar fotos, audio y video

- La foto del día 5 ya está en `fotos/dia-05.jpeg`. El dibujo de tulipanes y rosas del día 11 está en `imagenes/ramo-dia-11.svg`.
- Crea `audio/`, añade una pista con permiso de uso como `ambiental.mp3`, y actualiza la fuente del elemento `ambient` en `index.html` para habilitar el botón de música.
- La nota de voz del día 10 está en `audio/nota-dia-10.mp4` y se reproduce desde el calendario.
- El minijuego de ritmo del día 14 reproduce el audio oficial de “emails i can’t send” desde YouTube y sigue el tiempo del reproductor para sincronizar las flechas. Necesita conexión a internet y que el video esté disponible para reproducirse en la región.
- Para el día 24, sube el video a YouTube como **No listado** y envíale el enlace a Grace cuando te pregunte por su sorpresa. El video no se reproduce dentro de la página todavía; la pantalla final comunica el paso que acordaste.
- Las respuestas de los días 8, 12 y 21–23 se envían por AJAX a `manuel.borbollat@gmail.com` con FormSubmit. La respuesta del día 22 pide exactamente 15 palabras. La primera respuesta puede generar un correo de activación del servicio que tendrás que confirmar. El sitio debe estar publicado en un servidor para que los envíos funcionen. La dirección de correo está en el JavaScript público; después de activar FormSubmit, puedes sustituirla por la URL aleatoria que ofrece para no exponerla directamente.
- El día 15 es un minijuego para decorar un árbol navideño. El día 16 es un cuento interactivo con finales distintos según las opciones elegidas.
- Los días 17–20 muestran la carta personal en cuatro partes. Los días 21–23 piden una respuesta y muestran el aviso «Mañana es la última sorpresa» al final del día 23. El día 24 invita a Grace a escribirte para que le envíes el enlace del video.

## Publicar gratis con GitHub Pages

1. Crea un repositorio público en GitHub y sube el contenido de esta carpeta (incluido `index.html` en la raíz del repositorio).
2. En GitHub, abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`, y guarda.
4. Espera a que GitHub Pages publique el sitio; la URL aparecerá en la sección Pages.

La página usa FormSubmit como servicio externo únicamente para el envío del comentario del día 8; el resto funciona en el navegador sin servidor ni base de datos. El bloqueo por fecha es una experiencia de interfaz, no un control de acceso de seguridad: alguien que edite su reloj o el código puede saltárselo.
