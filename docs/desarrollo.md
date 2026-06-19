# Ejecución local

## Scripts disponibles

| Comando | Resultado |
|---|---|
| `npm.cmd run dev` | Inicia Vite con recarga automática |
| `npm.cmd run build` | Genera el sitio de producción en `dist/` |
| `npm.cmd run preview` | Sirve localmente el build generado |

## Flujo diario

```powershell
npm.cmd run dev
```

Vite escucha en todas las interfaces porque el script usa `--host 0.0.0.0`. Los cambios en `src/` se reflejan automáticamente.

Antes de integrar cambios:

```powershell
npm.cmd run build
npm.cmd run preview
```

!!! note
    `preview` sirve para revisar el resultado compilado, pero no sustituye un servidor de producción. Para eso el proyecto utiliza [Nginx dentro de Docker](docker.md).

## Lista de verificación

- La navegación lleva a la sección correcta.
- Los enlaces externos abren en una pestaña nueva.
- Cada certificado abre su PDF.
- No hay desbordamiento horizontal a 390 px.
- El build termina sin errores de TypeScript o Vite.
