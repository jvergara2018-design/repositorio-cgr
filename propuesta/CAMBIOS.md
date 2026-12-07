# Propuesta de diseño – 06-12-2026: mejor visualización de la información

Propuesta pendiente de aprobación. No modifica el sitio publicado (`index.html` de la raíz). Para verla en el teléfono: https://jvergara2018-design.github.io/repositorio-cgr/propuesta/

(Las propuestas del 03-11 al 01-12 ya se publicaron el 06-12-2026.)

## Cambios

**Nuevo (pedido del usuario): diseño de tres paneles según `repositorio_juridico.html`.** En el computador (pantallas de 1.000 px o más):
- **Panel izquierdo:** «Etapas del procedimiento» como lista con cantidades, y «Filtros adicionales» (categoría, subcategoría, materia, tipo, prioridad, origen) con «Limpiar filtros».
- **Panel central:** «Resultados de búsqueda» con el buscador, el orden (más recientes, prioridad, **más antiguos**, **título A–Z**), documentos por página y resultados en formato compacto (tipo · número · fecha, título, prioridad · efecto · materias). El seleccionado queda destacado en celeste.
- **Panel derecho: visor documental.** La ficha completa se muestra al lado, sin tapar la lista; al cambiar la búsqueda se muestra el primer resultado. «← Volver» sigue funcionando entre fichas relacionadas.
- **Paneles redimensionables** arrastrando los divisores (o con las flechas del teclado); el sitio recuerda los anchos.
- **Barra superior:** Repositorio / **☆ Favoritos** (se guardan en este navegador), **Resumen** (muestra las cifras y gráficos en el visor; tocar una barra filtra), **Exportar CSV** (descarga un archivo con separador «;» que Excel abre directo, protegido contra fórmulas) y Actualizar.
- No se incluyó «Importar JSON» del diseño de referencia: el sitio lee los datos de Supabase y una importación local no los cambiaría. Los documentos de demostración se reemplazaron por los 253 reales.
- **En el teléfono** se mantiene el flujo aprobado (lista, ficha a pantalla completa, «Atrás» la cierra), ahora con favoritos y «Exportar CSV».

Cambios anteriores de esta misma propuesta (siguen incluidos):

0. **Nueva distribución en el computador (el pedido principal).** Hoy, antes del primer documento hay que pasar por el encabezado, la barra de estado, tres filas de etapas y nueve filtros: el primero aparece a unos 1.400 px. Ahora:
   - **Columna lateral a la izquierda** («Buscar y filtrar») con el buscador, los filtros uno bajo otro y las **etapas del sumario como línea de tiempo vertical** del 1 al 10, con su cantidad a la derecha. La columna queda fija al bajar por la lista.
   - **«Quitar filtros»** aparece en la columna solo cuando hay algún filtro activo.
   - **Resultados a la derecha desde arriba**, con «Ordenar» y «Mostrar» en la cabecera de la lista, junto a «Tarjetas | Lista compacta».
   - **Encabezado y barra de estado más delgados**, y página algo más ancha (1.240 px) para aprovechar las pantallas grandes.
   - Resultado: el primer documento aparece a **456 px** del borde superior, visible al abrir la página.
   - En el teléfono se mantiene el orden ya aprobado (buscador arriba, «Más filtros», etapas deslizables); solo «Ordenar» y «Mostrar» pasan a quedar justo sobre la lista.

1. **Panel «Resumen» sobre la lista.** Cuatro cifras a la vista: documentos encontrados, cuántos son de prioridad alta, cuántos cambian el criterio (nuevo, modifica o deja sin efecto) y cuántos ingresaron en los últimos 7 días. Con «Ver 3 gráficos» se abren barras por tipo de documento, por efecto jurisprudencial y por año del documento. Todo se recalcula con la búsqueda y los filtros. **Tocar una barra filtra la lista** (por ejemplo, «Nuevo criterio» deja solo esos 26 documentos, con una etiqueta «Efecto: Nuevo criterio ✕» para quitarlo). Los gráficos quedan plegados por defecto y el sitio recuerda si los dejaste abiertos.
2. **Vista «Lista compacta».** Junto al contador hay un selector «Tarjetas | Lista compacta». La lista compacta muestra una fila por documento (título, prioridad, número, fecha, tipo y efecto), sin vista previa. 25 documentos ocupan unos 1.900 px en vez de 6.100 px, y sirve para recorrer muchos de un vistazo. El sitio recuerda la vista elegida.
3. **Tarjetas más fáciles de leer.** El efecto (Reitera criterio, Nuevo criterio…) pasa a la fila de etiquetas superior; los que cambian el criterio van con borde rojo. Las etapas se muestran como pastillas numeradas, con los mismos números del panel «Etapas del sumario».
4. **Ficha: dónde se aplica en el sumario.** Bajo el título, una franja con las 10 etapas del procedimiento marca en azul las que corresponden al documento (por ejemplo, 9 y 10). Reemplaza la fila «Etapa del sumario» de la tabla. El «Criterio jurídico» queda destacado con una franja azul.

No se tocaron colores base, tipografía, los dos modos de datos (REST público y conector de claude.ai), Mi seguimiento ni la pestaña Abogado (beta). Los gráficos usan un solo color (el azul de acciones) con el número visible en cada barra, así que no dependen del color. Se probó con datos reales del 06-12-2026 (253 documentos) en tamaño de teléfono y de computador: filtros desde los gráficos, quitar filtros, búsqueda sin resultados, vista compacta y ficha, sin errores de JavaScript. El código no usa sintaxis nueva (compatible con Safari antiguo) y las barras tocables no son `<button>` con contenido complejo.

## Capturas

Antes (teléfono): ![antes](antes-movil.png)

Después (teléfono, con los gráficos abiertos): ![después](despues-movil.png)

Después (escritorio): ![después escritorio](despues-escritorio.png)
