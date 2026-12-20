---
tipo: sistema
version: 0.1
fecha: 2026-12-20
---

# Ontología mínima v0.1

Cada nota declara su `tipo` en el frontmatter. Los enlaces `[[...]]` en el frontmatter son las relaciones; Obsidian los muestra como grafo y DuckDB los lee con `read_yaml_frontmatter`.

## Lado del conocimiento (de Oscar)

| Tipo | Carpeta | Campos clave | Relaciones |
| --- | --- | --- | --- |
| concepto | `conocimiento/conceptos/` | codigo, familia, titulo, estado (consolidado, retirado), consolidado; en el cuerpo: en sus palabras, gatillo, cómo lo aplica, **preguntas que lo activan** | se_encadena_con → concepto |
| tension | `conocimiento/tensiones/` | codigo (T#), estado (abierta, resuelta), resolucion | conceptos → concepto |

## Puente

| Tipo | Carpeta | Campos clave | Relaciones |
| --- | --- | --- | --- |
| situacion | `empresas/<E>/situaciones/` | fecha, resultado (pendiente, funcionó, no funcionó, mixto), evidencia (URL con ?t=) | concepto → concepto · empresa → empresa · hipotesis/decision opcionales |
| propuesta | `bandeja/propuestas/` | fecha, caduca (fecha + 30 días), evidencia, codigo_propuesto (solo las heredadas de Drive), preguntas que lo activan | concepto (si extiende uno) · empresa |

## Lado de la empresa

| Tipo | Carpeta | Campos clave | Relaciones |
| --- | --- | --- | --- |
| empresa | `empresas/<E>/<E>.md` | nombre_completo, sector, desde, dominios | — |
| identidad | `empresas/<E>/identidad.md` | quien_es, nicho, propuesta_valor, voz, revisada | empresa |
| hipotesis | `empresas/<E>/hipotesis/` | codigo (SIGLA-H#), estado (hipótesis, tesis, refutada), fecha_limite | empresa · indicadores → indicador · concepto opcional |
| indicador | `empresas/<E>/indicadores/` | unidad, frecuencia, fuente, archivo_datos (CSV en `datos/`) | empresa |
| creencia | `empresas/<E>/creencias/` | quien_la_sostiene, estado (validada, no validada, parcial), evidencia | empresa · hipotesis opcional |
| decision | `empresas/<E>/decisiones/` | fecha, quien_decide, estado (propuesta, tomada, revertida) | empresa · hipotesis · situacion |
| capacidad | `empresas/<E>/capacidades/` | estado (activa, perdida, en construcción), depende_de, perdida_desde | empresa |

## Evidencia

No es un tipo de nota sino un campo: toda afirmación lleva una cita con enlace `https://app.fireflies.ai/view/<id>?t=<segundos>` o una cifra con `fuente` y `corte`. Las cifras se copian textuales; nunca se recalculan.

## Siglas de empresa

HYB Hybrytec · LMS Laboratorio María Salomé · RAN El Rancherito · COM Comfama
