# Laboratorio de ejecución

`respaldo.enc` es la copia completa de la app (código, datos y dibujos), cifrada con la clave de edición. El repo es
público: **nunca subir aquí el código ni los datos sin cifrar, ni la clave**.

- Abrir: `openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -in respaldo.enc | tar xz` (pide la clave).
- Dirección: https://laboratorio-ejecucion.pages.dev (Cloudflare Pages + KV). Publicar: en `web/`, `npm i javascript-obfuscator@5 terser && bash publica.sh`.
- Guardado: Firebase, colecciones `laboratorioEjecucion` y `laboratorioHistorial` (con `_prueba` al probar en local).
- Nunca subir datos de deportistas. La invitación de la raíz del repo se conserva intacta.
