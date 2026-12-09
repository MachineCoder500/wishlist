# Historial de cambios

Este archivo resume los cambios visibles de la aplicación por versión. La sección base reúne cambios anteriores a la primera versión identificada en el código (`v1.2.0`).

## [v1.2.4] - 2026-12-09

### Añadido
- Acción para agregar individualmente a la wishlist cada resultado de comparación y de sugerencias Top 5, sin cerrar el modal.

## [v1.2.3] - 2026-12-09

### Mejorado
- Los filtros de precio se inicializan en $10.000 y $4.000.000; los campos agregan separadores de miles y convierten el valor completo al consultar.

## [v1.2.2] - 2026-12-09

### Añadido
- Botón para tomar o seleccionar una foto y analizar el objeto mediante el Worker de visión.
- Modal con objeto detectado, búsqueda sugerida, confianza, valores estimados, resultados de tiendas y variantes.
- Acciones desde el análisis para agregar a la wishlist, comparar precios o consultar sugerencias Top 5.

### Mejorado
- Compresión de la imagen antes de enviarla y estados claros para carga y errores.

## [v1.2.1] - 2026-12-09

### Añadido
- Filtros opcionales de precio mínimo y máximo en CLP para sugerencias Top 5 y comparación de precios.
- Reconsultas desde los modales con el rango aplicado, incluyendo la actualización de precios.

### Cambiado
- El botón 💡 de sugerencias está disponible en todos los artículos que tienen título, no solo en búsquedas genéricas.

## [v1.2.0] - 2026-12-09

### Añadido
- Indicador discreto de versión bajo el título y favicon con el emoji 🎁.
- Sugerencias Top 5 consultadas al Worker para la búsqueda ingresada, con selección de un modelo para iniciar su comparación.
- Desplegable de sucursales de referencia cercanas para Falabella, Paris y Ripley, con distancia aproximada y enlace a Google Maps.
- Geolocalización para calcular la cercanía, con respaldo a coordenadas de Ñuñoa, Santiago.

### Mejorado
- Comparador de precios con resultados del Worker, oferta más económica y enlaces por tienda.
- Presentación de las sucursales como referencias; la distancia no confirma disponibilidad de stock en tienda.

## Base del proyecto (antes de v1.2.0) - 2026-12-09

### Añadido
- Aplicación inicial de wishlist para gestionar artículos y conservarlos en el navegador.
- Comparador conectado al Cloudflare Worker para consultar precios de Falabella, Paris y Ripley.
- Prioridad 🔥 para destacar artículos y ordenarlos primero al compartir la wishlist por WhatsApp.
