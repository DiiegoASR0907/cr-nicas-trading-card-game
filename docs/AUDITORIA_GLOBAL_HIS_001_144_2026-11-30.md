# Auditoría global de CRÓNICAS — ORÍGENES (HIS-001–HIS-144)

**Fecha:** 2026-11-30  
**Alcance:** revisión transversal de los seis archivos JSON publicados en data/historicos/.  
**Propósito:** comprobar integridad de la colección y su preparación para la plantilla maestra y los prototipos de cartas.

## 1. Resultado ejecutivo

La colección tiene **144 registros completos en cuanto a numeración**, distribuidos en seis archivos. Todos los códigos HIS-001–HIS-144 aparecen exactamente una vez, sin huecos ni códigos fuera del rango.

Los 144 registros contienen cinco highlight_facts cada uno (720 hechos en total), sin hechos duplicados literalmente dentro de una misma ficha. Los campos principales están presentes en todos los registros. No se detectaron nombres duplicados ni biografías idénticas.

**Conclusión:** se puede avanzar a la plantilla maestra y al prototipo visual. La colección no debe considerarse históricamente cerrada: los 144 registros mantienen verification_status: en_verificacion, lo cual debe respetarse en la documentación interna y en el flujo de producción.

## 2. Integridad estructural — aprobado

- Registros: 144.
- Códigos únicos: 144.
- Códigos faltantes: ninguno.
- Códigos duplicados: ninguno.
- Campos requeridos presentes: 144/144.
- Cinco hechos por ficha: 144/144.
- Hechos duplicados dentro de una ficha: ninguno detectado.
- Nombres duplicados: ninguno detectado.
- Biografías idénticas: ninguna detectada.
- Los seis archivos contienen las cantidades previstas: 36, 25, 30, 18, 18 y 17 registros.

## 3. Fuentes — requiere normalización antes de fijar el esquema de la plantilla

Se detectaron **439 entradas de fuente**:

- 326 entradas con estructura de objeto (title + url), presentes principalmente en HIS-037–HIS-144.
- 113 entradas en formato de texto libre, presentes en la parte inicial de la colección.
- 18 entradas de texto libre no contienen URL propia. Son referencias bibliográficas o a fuentes antiguas, no fichas sin fuentes; cada registro sigue teniendo al menos una fuente con enlace.
- Algunas referencias usan enlaces de nivel general o poco específicos (por ejemplo, páginas de entrada de Perseus, Project Gutenberg o Ctext). Deben reemplazarse por enlaces directos a la obra, capítulo o edición cuando sea posible.

**Acción recomendada:** adoptar una única estructura para todas las fuentes, por ejemplo:
{ "title": "...", "url": "...", "source_type": "primary|secondary|institutional", "note": "..." }
Los campos source_type y note pueden ser opcionales durante la transición. No inventar URL para referencias impresas o fuentes antiguas; conservar la referencia bibliográfica y marcarla como tal.

## 4. Estados y metadatos — requiere limpieza documental

- Los 144 registros tienen verification_status: en_verificacion.
- Los 144 registros tienen production_status: aprobado_produccion.
- En **67 fichas**, editorial_note todavía dice que queda pendiente el control de producción, aunque production_status ya está en aprobado_produccion. Es una nota heredada/desactualizada, no una razón para cambiar automáticamente el estado.
- El metadato raíz de bloque_final_128_144.json conserva un estado que indica aprobación editorial pendiente, mientras que production_approval.status indica aprobado_globalmente para HIS-001–HIS-144.

**Acción recomendada:** en una actualización documental separada, armonizar las notas y el estado raíz con la aprobación global registrada. Mantener verification_status en en_verificacion hasta que se complete una verificación histórica con evidencia. Aclarar que aprobado_produccion refleja la aprobación editorial del contenido, no la aprobación final de ilustración, plantilla ni arte impreso.

## 5. Clasificación e historicidad

La colección distingue entre personajes históricos, figuras históricas con tradición legendaria, semihistóricos y personajes legendarios. La distribución de categorías es:

- Gobernantes y Conquistadores: 31
- Guerreros y Generales: 27
- Líderes Políticos y Estadistas: 5
- Sabios, Científicos e Inventores: 30
- Exploradores y Navegantes: 18
- Líderes Espirituales y Religiosos: 18
- Semihistóricos y Legendarios: 15

La clasificación no debe usarse como una escala de veracidad. Para personajes legendarios o de historicidad debatida, la plantilla debe mostrar una etiqueta editorial discreta (por ejemplo, Histórico, Tradición legendaria, Semihistórico o Legendario) y evitar presentar sus relatos como biografía documental comprobada.

No se detectó una contradicción automática entre la categoría Semihistóricos y Legendarios y el campo historical_nature; la clasificación de cada caso deberá seguir su nota historiográfica y sus fuentes.

## 6. Longitud de los textos — decisión necesaria para diseño

Longitudes actuales aproximadas (caracteres):

| Campo | Mediana | Percentil 90 | Máximo |
|---|---:|---:|---:|
| Biografía | 270 | 533 | 639 |
| Curiosidad | 143 | 178 | 322 |
| Cada hecho | 102 | 148 | 230 |

Los textos son adecuados como contenido documental, pero no caben íntegramente junto a una ilustración abierta en una carta de 63 × 88 mm sin reducir demasiado la legibilidad.

**Acción recomendada para el prototipo:**
- Mantener el JSON como registro documental completo.
- Crear una capa de texto de carta (resumen editorial) sin reemplazar la biografía original.
- Diseñar la cara principal alrededor de ilustración, nombre, fechas y biografía breve.
- Ubicar los cinco hitos/legados, curiosidad y fuentes en el reverso o en una edición digital ampliada.
- No reducir la tipografía para hacer caber texto largo; priorizar lectura.

## 7. Preparación para plantilla y prototipos

Se recomienda iniciar el prototipo con **HIS-003 — Augusto**, cuya dirección conceptual ya fue aprobada por el usuario:

- marco ornamental negro y dorado;
- ilustración protagonista abierta;
- estilo anime épico de videojuego, intensidad C;
- fidelidad histórica por encima del espectáculo;
- sin estadísticas, rarezas ni atributos de combate;
- cinco campos históricos adaptados al personaje;
- dato destacado y fuentes.

La plantilla deberá separar claramente:
1. Datos documentales (JSON maestro).
2. Texto editorial para carta (resumen y etiquetas adaptadas a espacio).
3. Arte final (ilustración y composición aprobadas individualmente).

## 8. Límites de esta auditoría

Esta auditoría verificó estructura, integridad, consistencia de campos, estados, categorías y longitudes de texto. No equivale a una verificación historiográfica exhaustiva de cada afirmación ni a una validación de todos los enlaces. Los registros que permanecen en_verificacion deben continuar en ese estado hasta realizar una revisión de fuentes por afirmación.

## Dictamen

**Aprobado para iniciar plantilla maestra y prototipos**, con tres tareas documentales pendientes para una siguiente pasada: normalización de fuentes, armonización de metadatos/observaciones y preparación de resúmenes editoriales aptos para impresión. No se modificaron los 144 registros durante esta auditoría.
