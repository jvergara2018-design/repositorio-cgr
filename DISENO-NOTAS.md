# Notas de diseño del sitio

Registro de decisiones para las revisiones semanales del diseño. Cada revisión debe leer este archivo antes de proponer cambios y actualizarlo al terminar.

## Línea aprobada (01-11-2026)
- Estilo institucional y sobrio: encabezado azul marino #132A4F, acciones #1F5AA6, fondo #F4F6F9, tarjetas blancas con borde #DCE1E8.
- Una sola tipografía sans (Source Sans 3 con respaldo del sistema).
- Tarjetas con franja izquierda de color según prioridad (rojo #B42318, ámbar, verde #1E6B45).
- La ficha se abre en un panel lateral con los datos en tabla.
- El usuario lo usa sobre todo en iPhone (Safari).

## Rechazado por el usuario
- Diseño "tipo expediente" (serifas, sellos de prioridad inclinados, fondo papel, tono violeta). No volver a esa línea.
- Tarjetas construidas como `<button>` con contenido complejo: Safari las dibuja mal.

## Funciones que deben mantenerse
- Un solo `index.html` para dos versiones: pública (GitHub Pages, lee Supabase por REST) y privada (claude.ai, lee por el conector `mcp` y usa `sample` para el abogado beta).
- Pestañas: Repositorio, Boletines, Plazos y Abogado (beta, solo en claude.ai).
- "Mi seguimiento" solo en claude.ai.
- Panel "Etapas del sumario" (filtro por etapa procesal, columna `etapas` en Supabase), agregado el 01-11-2026 a pedido del usuario.

## Historial de propuestas semanales
(La revisión semanal agrega aquí una línea por semana: fecha, cambios propuestos y si se publicaron o se descartaron.)
- 2026-11-03: propuesta con filtros plegables en el teléfono («Más filtros» con contador), campos de 16 px y botones de 44 px, mensaje de error con «Reintentar» y etiquetas más legibles en el teléfono, pendiente de aprobación.
- 2026-11-10: propuesta con primer toque que abre la ficha tras buscar, búsqueda sin tildes y números sin puntos, ficha en una columna en el teléfono, enlaces tocables y sin desborde en «Cómo ubicarlo», y foco visible/teclado (incluye la propuesta del 03-11 no publicada), pendiente de aprobación.
- 2026-11-17: propuesta con vista previa sin el encabezado «FICHA:», documentos relacionados tocables con «← Volver» entre fichas, buscador más arriba en el teléfono (encabezado compacto) y «Copiar tabla» solo en Repositorio (incluye las propuestas del 03-11 y 10-11 no publicadas), pendiente de aprobación.
- 2026-11-24: propuesta con subtítulos de los boletines como subtítulos (no viñetas), boletines anteriores plegados con «Ver detalle», y lista de documentos por tandas de 40 con «Mostrar 40 más» (incluye las propuestas del 03-11, 10-11 y 17-11 no publicadas), pendiente de aprobación.
- 2026-12-01: propuesta con «Atrás» del teléfono que cierra la ficha, enlace para compartir cada ficha (#doc=…), búsqueda sin resultados que explica por qué y sugiere palabras, y tarjetas con texto de 16 px en el teléfono (incluye las propuestas del 03-11, 10-11, 17-11 y 24-11 no publicadas), pendiente de aprobación.
- 2026-12-06: **publicadas** las propuestas del 03-11, 10-11, 17-11, 24-11 y 01-12, a pedido del usuario. La «lista por tandas de 40» se reemplazó por la paginación de 25/50/75 por página agregada al sitio el 06-12 (en el teléfono, la barra de páginas va al final de la lista y sus botones miden 44 px).
- 2026-12-06 (segunda): propuesta «mejor visualización de la información»: panel Resumen con cifras y gráficos que filtran, vista «Lista compacta», efecto y etapas numeradas en las tarjetas, franja de etapas en la ficha. Pendiente de aprobación.
- 2026-12-06 (tercera): a pedido del usuario (captura del escritorio), columna lateral con búsqueda, filtros y etapas como línea de tiempo vertical; resultados arriba a la derecha; encabezado más delgado. Se suma a la propuesta de visualización del mismo día. Pendiente de aprobación.
- 2026-12-06 (cuarta): el usuario entregó un diseño de referencia (repositorio_juridico.html, tres paneles). Propuesta: tres paneles en el computador (etapas y filtros, resultados, visor documental) con divisores redimensionables, favoritos, resumen en el visor y exportación CSV; el teléfono conserva el flujo aprobado. Pendiente de aprobación.
- 2026-12-06: **publicadas** a pedido del usuario las propuestas del 06-12 (resumen con gráficos, lista compacta, etapas numeradas, franja de etapas en la ficha y diseño de tres paneles según repositorio_juridico.html, con favoritos y exportación CSV). Nueva línea aprobada en el computador: tres paneles (etapas y filtros, resultados, visor documental).
- 2026-12-06: a pedido del usuario, texto justificado (con separación en sílabas) en los párrafos del visor documental / ficha, en computador y teléfono. Publicado.
- 2026-12-06 (sexta): a pedido del usuario (grabación de pantalla), Boletines con lista + visor y Plazos con calculadora de plazos (hábiles/corridos/meses/años, carta certificada, feriados chilenos, calendario, .ics) y botón «Calcular» por trámite. Pendiente de aprobación.
- 2026-12-06: **publicados** a pedido del usuario Boletines (lista + visor) y Plazos con calculadora de plazos.
- 2026-12-06: a pedido del usuario, la calculadora pasa a su propia pestaña «Calculadora» (formulario a la izquierda, resultado y calendario a la derecha) y «Plazos» queda solo con las tablas; «Calcular» en cada trámite abre la Calculadora con ese plazo. Publicado.
- 2026-12-06: el usuario considera redundantes las líneas que remiten de Plazos a Calculadora (y viceversa): las pestañas ya están a la vista. Se quitaron. No volver a agregar textos que solo indiquen dónde está otra pestaña.
- 2026-12-06: a pedido del usuario (simetría y uso del espacio), Calculadora con dos paneles iguales (mismo borde, títulos en versalitas «Calculadora de plazos» / «Resultado», igual altura según contenido) y resultado en dos columnas: datos a la izquierda, calendario grande a la derecha. Publicado. Preferencia del usuario: diseño simétrico, sin franjas ni estilos en un solo panel, sin espacios vacíos grandes.
- 2026-12-10: a pedido del usuario, interfaz de «Plazos» mejorada: barra con buscador, filtros por procedimiento (Todos / Investigación sumaria / Sumario administrativo / Recursos y control / Suspensión, reserva y prescripción, con conteo) y la nota de días hábiles arriba; plazos como pastilla azul; columnas de igual ancho en todas las tablas; conteo de trámites en cada título; en el teléfono, plazo arriba a la derecha y «Calcular» junto a la norma (tarjetas más cortas). Publicado.
