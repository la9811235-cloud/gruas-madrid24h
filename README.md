# gruas-madrid

Proyecto React + Vite + Tailwind para la web de Grúas Madrid.

## Qué contiene
- `index.html` - entrada.
- `public/` - logo y hero.
- `src/` - código React (App.jsx), estilos y main.
- `api/` - función serverless para proteger formulario (`/api/form`).
- `package.json` - scripts (dev/build/preview).

## Quick start (local)
1. Instala dependencias:

```bash
npm install
```

2. Ejecuta en modo desarrollo:

```bash
npm run dev
```

3. Construir para producción:

```bash
npm run build
npm run preview
```

## Deploy rápido en Vercel
1. Ve a https://vercel.com y crea una cuenta o inicia sesión.
2. En el panel elige "New Project" y sube este ZIP o conecta tu repo de GitHub.
3. Vercel detecta el proyecto y lo despliega automáticamente.

## Protección contra clics y envíos abusivos

Este proyecto incluye una función serverless `/api/form` (ubicada en `/api/form.js`) que implementa un **rate-limit básico por IP (5 envíos por hora)**. Cuando se supera el límite, el usuario verá el siguiente mensaje amigable:

```
😅 “Demasiados clics seguidos. Respira un poco y vuelve en un momento.”
```

### Notas de producción
- La función usa un almacenamiento en memoria (`Map`) **sólo para demo/local**. En producción **debes** usar Redis (por ejemplo, Upstash) para compartir el contador entre instancias serverless.
- Se recomienda añadir verificación reCAPTCHA v3 o Cloudflare Turnstile para bloquear bots automáticamente.
- Para integrar Redis (Upstash) reemplaza la lógica del `store` por llamadas a Upstash y configura la URL/credenciales en variables de entorno.

