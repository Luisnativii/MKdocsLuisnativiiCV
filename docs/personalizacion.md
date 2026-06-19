# Personalización

## Editar información profesional

La mayor parte del contenido se encuentra en `src/data.ts`. Por ejemplo, una certificación sigue este contrato:

```ts
{
  name: 'Python Programming Basics',
  issuer: 'Huawei ICT Academy',
  date: 'May 2026',
  link: '/certificates/Python-Programming-Basics.pdf',
  preview: '/certificates/previews/python-programming-basics.png',
}
```

Para agregar un elemento, incorpora un objeto al arreglo correspondiente. React generará la tarjeta automáticamente.

## Modificar la interfaz

- `src/App.tsx`: orden de secciones, textos estructurales y marcado accesible.
- `src/styles.css`: colores, espaciado, grids y breakpoints.
- `tailwind.config.js`: tokens y configuración de Tailwind.

## Agregar recursos

1. Guarda el archivo en `public/`.
2. Usa una ruta absoluta desde la raíz pública.
3. Comprueba que el nombre respete mayúsculas y minúsculas.
4. Ejecuta el build antes de confirmar el cambio.

!!! warning "Enlaces incompletos"
    No publiques tarjetas con `link: '#'` como si fueran casos reales. El portfolio aplica la clase `is-disabled`, pero conviene sustituir esos valores por repositorios o demos válidas.

## Responsive

Las reglas actuales cambian en `900px` y `620px`. La cuadrícula de certificaciones pasa de tres columnas a dos y finalmente a una. Valida las tres vistas cuando agregues textos o imágenes con proporciones diferentes.
