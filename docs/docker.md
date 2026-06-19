# Docker

El `Dockerfile` usa dos etapas para evitar incluir herramientas de desarrollo en la imagen final.

```mermaid
flowchart LR
    N["node:24-alpine"] --> I["npm ci"]
    I --> B["npm run build"]
    B --> D["dist/"]
    D --> G["nginx:1.27-alpine"]
    G --> P["Puerto 80"]
```

## Construir y ejecutar

```powershell
docker build -t luis-nativi-portfolio .
docker run --rm -p 8080:80 luis-nativi-portfolio
```

Abre [http://localhost:8080](http://localhost:8080).

## Decisiones técnicas

- `npm ci` instala exactamente lo definido en `package-lock.json`.
- La etapa final solo recibe `dist/` y `nginx.conf`.
- `try_files $uri $uri/ /index.html` permite que una ruta de SPA regrese a `index.html`.
- Los recursos estáticos reciben caché pública de 30 días.

!!! warning
    Reconstruye la imagen después de cambiar el frontend. El contenedor no incorpora recarga automática.

Consulta [Solución de problemas](solucion-problemas.md) si el puerto 8080 está ocupado o Docker no encuentra los archivos.
