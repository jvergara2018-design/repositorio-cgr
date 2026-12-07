# Propuesta de diseño – 06-12-2026: Boletines, Plazos y calculadora de plazos

Pendiente de aprobación. No modifica el sitio publicado. Para verla: https://jvergara2018-design.github.io/repositorio-cgr/propuesta/

## Boletines
- **Computador:** lista de los boletines a la izquierda (fecha, título y cantidad de documentos) con buscador, y el boletín elegido a la derecha, en el mismo estilo del Repositorio.
- **Visor del boletín:** resumen y viñetas justificados, «Lo más importante» y «Qué revisar en tus sumarios» en dos columnas, **«‹ Anterior / Siguiente ›»** para recorrer los boletines y los **documentos del boletín como tarjetas** (tipo, número, fecha y título, con color de prioridad). Al tocar uno se abre su ficha (en el computador, en el visor del Repositorio). Se mantiene «Ver estos N documentos en el repositorio».
- **Teléfono:** buscador y selector «Elegir boletín» arriba, y el mismo visor debajo (ya no hay una página de miles de píxeles con todos los boletines).

## Plazos
- **Calculadora de plazos** (a la izquierda y fija en el computador; arriba en el teléfono):
  - Elegir el trámite (los 21 plazos de las tablas, agrupados) o un plazo personalizado; fecha de notificación; plazo en **días hábiles, días corridos, meses o años**.
  - **Carta certificada:** si se marca, la fecha es la del despacho y se suma 3 días hábiles para la notificación.
  - Resultado: **fecha de vencimiento**, **estado** («Quedan N días hábiles», «Vence hoy», «Vencido hace N días», con color e ícono), los pasos del cómputo y qué días no se contaron (fines de semana y feriados con su nombre).
  - **Calendario** del período: notificación, días que se cuentan, fines de semana, feriados, vencimiento y hoy.
  - **Copiar resultado** y **Agregar al calendario** (archivo .ics con aviso el día anterior; en el iPhone se agrega al Calendario).
  - Días hábiles = lunes a viernes sin feriados (art. 145 del Estatuto; dictamen 84.495/2016, enlazado a su ficha; Ley 19.880 art. 25). Feriados chilenos calculados con sus reglas de traslado (San Pedro y San Pablo, 12 de octubre, Iglesias Evangélicas, 17 o 20 de septiembre, 2 de enero, Semana Santa, Pueblos Indígenas). Se pueden agregar feriados regionales o interferiados, que el navegador recuerda.
  - Verificado a mano: 5 días hábiles desde el 04-12-2026 → lunes 14-12-2026 (salta el 8 de diciembre); 10 hábiles desde el 15-09-2026 → 30-09-2026; 1 mes desde el 31-01-2026 → 02-03-2026; carta despachada el 04-12-2026 + 5 hábiles → 17-12-2026; 4 años desde el 08-12-2022 → 09-12-2026.
- **Tablas:** buscador de trámites y botón **«Calcular»** en cada fila, que carga ese plazo en la calculadora y marca la fila.

Resultado de la calculadora: referencial; la nota lo indica en pantalla.

## Capturas
Boletines (computador): ![boletines](despues-escritorio.png)

Plazos y calculadora (computador): ![plazos](despues-plazos.png)

Calculadora (teléfono): ![teléfono](despues-movil.png)
