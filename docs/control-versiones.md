# Control de versiones

El repositorio del portfolio utiliza `main` como rama principal. El trabajo de certificaciones se encuentra en `H001-certificaciones`, actualmente un commit por delante de su remoto al momento de preparar esta documentación.

## Flujo recomendado

```powershell
git status
git switch H001-certificaciones
git pull --rebase
git add src public
git commit -m "feat: update portfolio content"
git push origin H001-certificaciones
```

Después, abre un pull request hacia `main` y describe qué cambió y cómo se verificó.

## Convenciones útiles

| Prefijo | Uso |
|---|---|
| `feat` | Nueva funcionalidad o sección |
| `fix` | Corrección de comportamiento |
| `docs` | Documentación |
| `style` | Cambios visuales sin lógica |
| `chore` | Mantenimiento y dependencias |

!!! warning
    Ejecuta `git status` antes de cambiar de rama. No descartes archivos locales que no reconozcas; podrían pertenecer a otro trabajo en curso.
