# El Último Camino — Iteración 2.1

- Portada original `velo.svg`, retratos de tinta vectoriales y composición nocturna. Línea de viaje, decisiones planas y HUD compacto arriba del relato. Reducción de movimiento respetada.
- 6/6 pruebas preexistentes en Chromium a 320×568, 393×852, 844×390 y 1280×900 (24 resultados). Sin desbordamiento horizontal ni errores JavaScript en las pantallas inspeccionadas.
- Cuatro recorridos completos mediante pulsaciones: derrotas en 320 y 844 (70 acciones), victorias en 393 y 1280 (50 acciones cada una), con eventos, decisiones diferidas, campamento y jefe final. Se comprobó recarga y continuación desde el primer evento en cada tamaño.
- Datos, sonidos existentes, guardado y lógica intactos. `game.js` solamente cambia tres cadenas de presentación (título, etiqueta y pie de portada). No se ha probado un iPhone físico.
