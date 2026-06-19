# Introducción

## Propósito

El portfolio funciona como una carta de presentación técnica para reclutadores y equipos internacionales. Su contenido está escrito en inglés y destaca experiencia práctica en Microsoft Dynamics 365 Business Central, AL, bases de datos, reportes e integración de sistemas.

## Funcionalidades verificadas

- Hero con fotografía, ubicación, disponibilidad y acciones de contacto.
- Navegación interna mediante anchors a cada sección.
- Secciones About, Education, Experience, Projects y Certifications.
- Cinco certificaciones visibles con previews y enlaces a PDF.
- Diseño responsive con 3, 2 y 1 columnas para certificados según el ancho.
- Enlaces a correo, GitHub y LinkedIn.
- Build de producción servido por Nginx dentro de Docker.

![Vista móvil del portfolio](img/portfolio-mobile.png){ width="390" }

## Tecnologías

| Tecnología | Responsabilidad |
|---|---|
| React 19 | Composición declarativa de la interfaz |
| TypeScript 5.9 | Tipado del código y soporte de mantenimiento |
| Vite 8 | Servidor de desarrollo y compilación |
| Tailwind CSS 3 | Clases utilitarias y pipeline de estilos |
| CSS personalizado | Layout, tarjetas, paleta y breakpoints |
| Lucide React | Iconos accesibles y consistentes |
| Docker + Nginx | Empaquetado y servicio de archivos estáticos |

!!! info "Alcance de esta documentación"
    Se describe únicamente lo comprobado en la rama `H001-certificaciones`. Las ideas futuras aparecen separadas en [Mejoras futuras](mejoras-futuras.md).
