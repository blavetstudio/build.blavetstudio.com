# Blavet Build — build.blavetstudio.com

Landing del servicio Blavet Build: webs estáticas (Astro + Netlify) que el cliente modifica pidiendo cambios por WhatsApp a un agente de IA.

Esta web es también el primer piloto del sistema: está montada igual que las webs de cliente.

## Estructura

```
src/data/site.json      ← TODO el contenido (textos, precios, contacto). Lo único que el agente debería editar.
src/components/         ← piezas de diseño (bloqueadas para el agente)
src/layouts/            ← plantilla HTML base
src/pages/index.astro   ← montaje de la página
src/styles/global.css   ← tokens de diseño y estilos
public/                 ← favicon y ficheros estáticos
netlify.toml            ← build para Netlify
```

Regla del sistema: **el contenido vive en `src/data/`, el diseño en el resto**. El agente solo toca contenido; los cambios de diseño los hace Blavet Studio.

## Desarrollo

```bash
nvm use          # Node 26 (ver .nvmrc)
npm install
npm run dev       # http://localhost:4321
npm run build     # genera dist/
```

## Publicación (Netlify, plan gratuito)

1. Crear el repo en GitHub y subir el proyecto.
2. En Netlify: *Add new project → Import from Git* → elegir el repo. Netlify lee `netlify.toml` (build `npm run build`, carpeta `dist`).
3. Dominio: añadir `build.blavetstudio.com` y crear el CNAME en el DNS de blavetstudio.com apuntando al subdominio `*.netlify.app` que asigne Netlify.

## Flujo de cambios del agente (siguiente fase)

1. WhatsApp (Cloud API) → webhook → se comprueba que el número está autorizado.
2. El agente edita `src/data/*.json` en una rama nueva y hace commit.
3. Netlify genera un deploy preview → el enlace se envía por WhatsApp.
4. El cliente responde «ok» → merge a `main` → producción.
5. «Deshaz lo último» → `git revert` del último merge.

Si el cliente deja de pagar: se desactiva su número en el webhook. La web sigue publicada.

## Pendiente antes de publicar

- [ ] Número real de WhatsApp en `contact.whatsapp` (formato internacional sin `+`, p. ej. `34612345678`)
- [ ] Email de contacto real en `contact.email`
- [ ] Revisar precios en `pricing.plans`
