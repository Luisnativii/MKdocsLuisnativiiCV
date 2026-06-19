# Certificaciones

La sección presenta una imagen previa, fecha, nombre, institución emisora y enlace al PDF. Los datos provienen de `certifications` en `src/data.ts`.

## Credenciales publicadas

| Certificación | Emisor | Fecha |
|---|---|---|
| Python Programming Basics | Huawei ICT Academy | Mayo 2026 |
| Complete Python Course 2024 | Udemy | Julio 2024 |
| Critical Thinking for Using Artificial Intelligence | Platzi | Mayo 2026 |
| Math Basics | Huawei ICT Academy | Mayo 2026 |
| Introduction to UI Design | UCA | Septiembre 2023 |

## Organización de archivos

```text
public/certificates/
├── previews/
│   ├── python-programming-basics.png
│   └── ...
├── Python-Programming-Basics.pdf
└── ...
```

!!! tip "Peso y privacidad"
    Optimiza los previews antes de publicarlos y verifica que los PDF no expongan identificadores personales innecesarios. Los archivos de `public/` son accesibles directamente.

## Añadir una credencial

1. Copia el PDF y su preview en las carpetas correspondientes.
2. Agrega el objeto en `src/data.ts`.
3. Confirma que ambas rutas responden.
4. Prueba la tarjeta en escritorio y móvil.
