# Reporte de accesibilidad - Comercial Nazareth

Fecha de revisión: 11 de junio de 2026  
Alcance: `src/frontend/index.html`, `productos.html`, `ofertas.html`, `nosotros.html` y `contacto.html`

## Resultado

La revisión del código confirma que el prototipo incorpora prácticas de accesibilidad
compatibles con WCAG y está preparado para una auditoría final con Lighthouse o WAVE.

## Evidencia verificada

- Las páginas usan elementos semánticos: `header`, `nav`, `main`, `section`, `article`,
  `aside`, `form` y `footer`.
- Todas las páginas incluyen un enlace para saltar directamente al contenido principal.
- La navegación principal tiene nombre accesible y la página activa usa `aria-current`.
- Las imágenes informativas tienen texto alternativo; las decorativas usan `alt=""` o
  `aria-hidden="true"`.
- Los botones principales y controles del carrito tienen nombres accesibles.
- Los formularios usan etiquetas asociadas, campos obligatorios, tipos de entrada
  apropiados y atributos `autocomplete`.
- Los mensajes dinámicos y el conteo de resultados emplean regiones `aria-live`.
- El buscador tiene etiqueta accesible y los filtros están agrupados.
- El carrusel, modal y panel lateral usan componentes Bootstrap con atributos ARIA.
- Los estilos respetan `prefers-reduced-motion` para personas sensibles al movimiento.
- El diseño cuenta con puntos de quiebre para móviles, tabletas y escritorio.

## Pruebas manuales recomendadas antes de presentar

1. Ejecutar la aplicación con `npm start` y abrir `http://localhost:3000`.
2. Navegar todas las páginas únicamente con `Tab`, `Shift + Tab`, `Enter` y `Escape`.
3. Confirmar que el foco sea visible y siga un orden lógico.
4. Ejecutar Lighthouse desde Chrome DevTools, categoría Accessibility, y exportar el
   reporte HTML junto con esta entrega.
5. Revisar las páginas con WAVE para detectar posibles contrastes dependientes del
   renderizado final.

## Observación

Esta revisión documenta la evidencia presente en el código. El puntaje numérico de
Lighthouse depende del navegador, recursos externos y entorno donde se ejecute.
