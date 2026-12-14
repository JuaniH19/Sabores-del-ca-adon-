# Sabores del Cañadón

Sitio web de **Sabores del Cañadón**, la cocina de Vieja Rómula en la Reserva Cañadón de la Palma (Ruta 60 km 28, Maldonado, Uruguay).

Sitio estático (HTML + CSS, sin build) listo para deploy en **Cloudflare**.

## Estructura

```
public/                      ← todo lo que se publica
  index.html                 página principal
  politica-de-privacidad.html
  404.html                   página de error
  _headers                   headers de seguridad y caché
  favicon.svg, robots.txt
  img/                       fotos
wrangler.jsonc               configuración de Cloudflare
package.json                 scripts de wrangler
```

## Deploy en Cloudflare (desde GitHub)

1. Entrá a [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Import a repository**.
2. Conectá GitHub y elegí este repositorio.
3. Configuración:
   - **Build command:** *(vacío)*
   - **Deploy command:** `npx wrangler deploy`
4. **Save and Deploy**. Queda online en `https://sabores-del-canadon.<tu-subdominio>.workers.dev`.

Cada `git push` a `main` vuelve a publicar el sitio automáticamente.

### Alternativa: Cloudflare Pages

Si preferís Pages: **Workers & Pages** → **Create** → pestaña **Pages** → **Connect to Git**, con *Framework preset* `None`, *Build command* vacío y *Build output directory* `public`.

### Dominio propio

En el proyecto de Cloudflare → **Settings** → **Domains & Routes** → **Add** → **Custom domain**.

## Desarrollo local

```bash
npm install
npm run dev      # http://localhost:8787
npm run deploy   # publica desde tu compu (pide login de Cloudflare)
```

---

Sitio desarrollado por [ZAJUX](https://www.zajux.com).
