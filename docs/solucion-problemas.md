# Solución de problemas

## PowerShell bloquea `npm.ps1`

**Síntoma:** aparece un mensaje sobre políticas de ejecución.

**Solución:** utiliza el ejecutable de Windows:

```powershell
npm.cmd install
npm.cmd run dev
```

## El puerto ya está ocupado

Inicia Vite en otro puerto:

```powershell
npm.cmd run dev -- --port 5174
```

Para Docker, cambia el puerto del host:

```powershell
docker run --rm -p 8081:80 luis-nativi-portfolio
```

## Una imagen o un PDF devuelve 404

- Confirma que el archivo esté dentro de `public/`.
- Revisa mayúsculas, minúsculas y extensión.
- Usa rutas como `/certificates/archivo.pdf`.
- Reconstruye el proyecto si pruebas el build o el contenedor.

## El botón CV no funciona

Actualmente `cvUrl` contiene `'#'` y el enlace está deshabilitado por diseño. Agrega el PDF a `public/` y sustituye el valor, por ejemplo:

```ts
cvUrl: '/Luis-Nativi-CV.pdf'
```

## MkDocs no reconoce un comando

Usa el módulo de Python explícitamente:

```powershell
python -m pip install mkdocs-material pymdown-extensions
python -m mkdocs serve
```
