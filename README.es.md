# Demy Landing

[English](./README.md) | [Español](./README.es.md)

![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000)

El sitio público de **Demy**, el producto multiplataforma de Nistra para la gestión de academias. Presenta el producto, explica su funcionamiento, muestra precios y equipo, y ofrece a las academias un canal directo de contacto.

## Experiencia

- Diseño adaptable para escritorio y dispositivos móviles.
- Contenido en inglés y español con selector de idioma integrado.
- Secciones de funcionalidades, funcionamiento, testimonios, precios, preguntas frecuentes, equipo y contacto.
- Navegación accesible, menú móvil, modales y tarjetas interactivas.
- Flujo de desarrollo con Vite y estilos con Tailwind CSS.

## Vista previa del producto

![Hero de la landing de Demy en inglés](./docs/screenshots/hero-desktop.png)

<table>
  <tr>
    <td><img src="./docs/screenshots/features-desktop.png" alt="Resumen de funcionalidades de Demy" /></td>
    <td><img src="./docs/screenshots/pricing-desktop.png" alt="Planes de precios de Demy" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="./docs/screenshots/hero-mobile.png" alt="Landing móvil de Demy" width="320" /></td>
  </tr>
</table>

## Ejecución local

### Requisitos

- Node.js 20+
- npm

```bash
npm ci
npm run dev
```

Vite mostrará la URL local. Para probar desde otro dispositivo en la misma red:

```bash
npm run dev -- --host 0.0.0.0
```

## Build de producción

```bash
npm run build
npm run preview
```

El resultado de producción se genera en `dist/`.

## Estructura del proyecto

```text
src/
├── assets/       # Imágenes, logotipos e iconos del producto
├── css/          # Estilos globales y componentes de secciones
├── js/           # Comportamiento de UI y utilidades de i18n
└── locales/      # Contenido en inglés y español
```

## Ecosistema Demy

- [Backend API](https://github.com/nistrahq/demy-api)
- [Aplicación de administradores](https://github.com/nistrahq/demy-admins)
- [Aplicación de docentes](https://github.com/nistrahq/demy-teachers)
- [Aplicación de estudiantes](https://github.com/nistrahq/demy-students)

Explora el producto completo desde el [perfil de la organización Nistra](https://github.com/nistrahq).
