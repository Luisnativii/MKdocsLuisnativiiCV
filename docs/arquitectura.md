# Arquitectura

El proyecto es una aplicación frontend de una sola página. No contiene backend ni base de datos: React toma datos locales, genera componentes y Vite produce archivos estáticos.

```mermaid
flowchart LR
    D["src/data.ts<br/>Contenido"] --> A["src/App.tsx<br/>Componentes React"]
    S["src/styles.css<br/>Presentación"] --> A
    P["public/<br/>Imágenes y PDF"] --> B["Vite build"]
    A --> B
    B --> X["dist/"]
    X --> N["Nginx"]
    N --> U["Navegador"]
```

## Responsabilidad de archivos

| Ruta | Responsabilidad |
|---|---|
| `src/data.ts` | Perfil, educación, experiencia, proyectos, estadísticas y certificados |
| `src/App.tsx` | Estructura semántica y renderizado de listas |
| `src/styles.css` | Tema oscuro, grids, tarjetas y responsive |
| `src/main.tsx` | Montaje de React en el DOM |
| `public/` | Fotografía, previews y certificados PDF |
| `Dockerfile` | Build multietapa y preparación de producción |
| `nginx.conf` | Servicio estático, caché y fallback de SPA |

## Flujo de datos

`App.tsx` importa arreglos y objetos desde `data.ts`, y utiliza `map()` para producir tarjetas. Esta separación permite editar información sin reescribir la estructura visual.

!!! tip
    Mantén en `data.ts` el contenido repetible y reserva `App.tsx` para composición. Así se reduce el riesgo de introducir inconsistencias al actualizar el perfil.

## Recursos públicos

Vite copia `public/` directamente al build. Por eso las rutas comienzan desde la raíz:

```ts
photo: '/luis-nativi-claude.png'
link: '/certificates/Python-Programming-Basics.pdf'
```
