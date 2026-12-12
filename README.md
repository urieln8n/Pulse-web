# Pulse NFC Studio — web estática

## Antes de publicar
Abre `public/index.html`, busca `var WHATSAPP = "34XXXXXXXXX";` y pon tu número con prefijo, sin + ni espacios (ej. 34600111222).

## Publicar en pulse.andresrendon.com (Cloudflare)
En esta carpeta:

    npx wrangler login      # solo la primera vez
    npx wrangler deploy

`wrangler.jsonc` ya trae el dominio `pulse.andresrendon.com`; Cloudflare crea el registro DNS solo, porque andresrendon.com está en tu cuenta.

## Cambiar algo después
Edita `public/index.html` y vuelve a ejecutar `npx wrangler deploy`.

