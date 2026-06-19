# Instalación

## Requisitos

- Git.
- Node.js compatible con las dependencias del proyecto.
- npm, incluido con Node.js.
- Docker Desktop, únicamente para el flujo con contenedores.

## Clonar el repositorio

```bash
git clone https://github.com/Luisnativii/CVluisnativii.git
cd CVluisnativii
```

## Instalar dependencias

En Windows, PowerShell puede impedir la ejecución de `npm.ps1`. El ejecutable `npm.cmd` evita ese bloqueo sin modificar la política del sistema.

=== "PowerShell (recomendado)"

    ```powershell
    npm.cmd install
    npm.cmd run dev
    ```

=== "Símbolo del sistema"

    ```batch
    npm install
    npm run dev
    ```

=== "Linux o macOS"

    ```bash
    npm install
    npm run dev
    ```

Abre [http://localhost:5173](http://localhost:5173) cuando Vite indique que el servidor está listo.

!!! warning "No uses `npm install` como administrador"
    Si ocurre un error de permisos, corrige la instalación de Node o la carpeta de trabajo. Elevar permisos puede generar archivos difíciles de mantener.

## Verificación

```powershell
npm.cmd run build
```

La compilación correcta crea `dist/`. Para un entorno aislado, continúa con la [guía de Docker](docker.md).
