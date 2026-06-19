# Despliegue

Hay dos publicaciones diferentes: el portfolio y esta documentación académica.

## Publicar la documentación en GitHub Pages

Desde la raíz de este proyecto MkDocs:

```powershell
python -m mkdocs build --strict
python -m mkdocs gh-deploy
```

`gh-deploy` crea o actualiza la rama `gh-pages`. En GitHub, selecciona **Settings → Pages → Deploy from a branch**, rama `gh-pages` y carpeta `/ (root)`.

!!! note
    En esta computadora se debe usar `python -m pip` y `python -m mkdocs`, porque `pip` no está agregado al PATH.

## Publicar el portfolio

El portfolio produce archivos estáticos mediante:

```powershell
npm.cmd run build
```

La carpeta `dist/` puede desplegarse en servicios de hosting estático. Si se utiliza Docker, el proveedor debe ejecutar la imagen y exponer el puerto 80.

## Validación previa

- Ejecutar builds sin errores.
- Revisar enlaces y PDF.
- Confirmar que no haya secretos en el repositorio.
- Validar rutas públicas bajo el dominio final.
- Probar una vista móvil real.

Para mantener un historial claro antes de desplegar, revisa [Control de versiones](control-versiones.md).
