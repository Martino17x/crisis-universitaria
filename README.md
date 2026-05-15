# Crisis Universitaria Argentina 2026

Sitio web informativo sobre la crisis del sistema universitario nacional y el conflicto de financiamiento en la República Argentina al 13 de mayo de 2026.

## Tecnologías

- **Vite 8.0.12** - Build tool y dev server con Rolldown
- **Vanilla JavaScript** - Sin frameworks
- **CSS moderno** - Variables CSS, dark mode, diseño responsive

## Desarrollo

```bash
npm install
npm run dev
```

El sitio estará disponible en `http://localhost:5173/`

## Build para producción

```bash
npm run build
```

Los archivos optimizados se generarán en la carpeta `dist/`.

## Deploy en Netlify

Este proyecto está configurado para despliegue automático en Netlify:

1. Conecta tu repositorio a Netlify
2. Configura las siguientes opciones (ya están en `netlify.toml`):
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`

O haz deploy manualmente:

```bash
npm run build
netlify deploy --prod --dir=dist
```

## Características del diseño

- Tipografía profesional optimizada para lectura larga
- Soporte para dark mode
- Diseño responsive (mobile-first)
- Tablas con hover states
- Estructura semántica HTML5
- Sin patrones "vibecoded" (bordes decorativos, gradientes genéricos, etc.)
- Tokens CSS para consistencia
- Performance optimizado con Vite 8
