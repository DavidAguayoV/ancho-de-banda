# Optimizar el consumo de tokens de mis skills de docencia UAI

## Contexto

Soy David Aguayo Vera, profesor de física (UAI / FACH). Armo mis clases Beamer con Claude Code, en Opus y con esfuerzo medio, usando estos skills:

- Núcleo para las clases: `uai-convenciones`, `docencia-latex-uai`, `metodo-claro-uai`, `revision-pedagogica-uai` y `control-calidad-clases-uai`.
- Otros: `estandarizacion-guias-uai`, `actualizacion-laboratorios-uai`, `lab-grading-uai`, `notas-intranet-uai` y `recorreccion-emarking-uai`. En estos solo revisar lo que repiten de `uai-convenciones`.

Los skills vienen sincronizados desde claude.ai. Búscalos en `~/.claude/plugins/` o `~/.claude/skills/`, con `find ~ -name SKILL.md -path "*uai*"`. **No edites los originales.** Trabaja sobre copias en `optimizacion_skills/` dentro de la carpeta actual. Al final las subo yo a claude.ai.

Quiero dejar optimizados dos flujos:

1. **Migrar una clase 2026-2 al formato 2027:** LuaLaTeX, `uaiestilo` v2.0 y las reglas nuevas de voz, cajas y secuencia de ejemplos.
2. **Hacer una clase desde cero** a partir del contenido que yo entrego.

El objetivo es gastar menos tokens **sin perder calidad**. Las reglas de voz, de física, de verificación de cifras y de estructura del cierre fijo **no se tocan**: son las que hacen que el resultado me guste. Se cambia cómo y cuándo se carga cada cosa, no lo que exige.

## Diagnóstico previo (de una conversación anterior; verifícalo)

- Para una clase se cargan unos 55 KB de skills:
  - `uai-convenciones`: unos 19,6 KB.
  - `docencia-latex-uai`: 16,4 KB.
  - `metodo-claro-uai`: 5,5 KB.
  - `references/cajas-y-convenciones.md` y `assets/muestra_clase.tex`: unos 13 KB.
- `uaiestilo.sty` pesa 37 KB. Nada impide leerlo, aunque no hace falta.
- Una clase UAI no necesita:
  - En `uai-convenciones`: la migración desde 2026, la licencia de MADE TOMMY, el preámbulo de guía, la pauta y el procedimiento completo para buscar imágenes.
  - En `docencia-latex-uai`: las secciones de FACH, ayudantía, guía, tarea y apuntes.
- Hay contenido duplicado:
  - La tabla de duración y el ritmo de FIS093 están en los dos skills.
  - La lista de comprobación repite reglas ya dichas.
- Probablemente lo más caro no son los skills:
  - Leer enteras la clase de referencia, la clase anterior y la siguiente.
  - El log completo de LuaLaTeX en cada compilación.
  - Mirar el PDF como imágenes frame por frame.
  - Reescribir el `.tex` completo para una corrección.
  - Rehacer trabajo cuando cambio la estructura o los ejemplos después de escrita la clase.

## Fase 1 — Análisis (no modifiques nada todavía)

Para cada skill del núcleo:

1. Mide su tamaño y el de cada archivo que referencia. Usa bytes; la regla aproximada es de 3,5 caracteres por token en español.
2. Clasifica cada sección en:
   - **siempre**: se usa en todas las clases;
   - **según el caso**: solo FACH, solo guías, solo figuras difíciles, etc.;
   - **duplicada**: indica dónde más está;
   - **obsoleta o contradictoria**.
3. Revisa qué archivos ordena leer el skill y si podría leer solo una parte. Por ejemplo, un `grep` del encabezado `%%%` y del frame «Próxima clase» de las clases vecinas.
4. Revisa el ciclo de compilación y verificación:
   - cuánto texto genera;
   - cuántas imágenes implica;
   - qué podría resumir un script.
5. Revisa si las instrucciones son lo bastante explícitas para funcionar bien con **esfuerzo medio**: pasos numerados, criterios verificables y nada que dependa de inferir mucho.

Entrega un informe breve en `optimizacion_skills/00_analisis.md` con:

- una tabla por skill: sección, tamaño, clasificación y propuesta;
- el ahorro estimado por clase, separado en tokens fijos (lo que se carga) y tokens por iteración (compilar y revisar);
- los riesgos: qué regla podría dejar de aplicarse si se mueve a `references/`.

## Fase 2 — Preguntas

Antes de proponer cambios, hazme las preguntas con AskUserQuestion, de a pocas y con opciones concretas. Incluye las tuyas y al menos estas:

1. **Guion previo.** ¿Acepto aprobar un guion de unas 15 líneas (secciones, ejemplos con sus números, historia) antes de que escribas el LaTeX? Hoy el skill dice que no me pidas el guion frame por frame.
2. **Alcance de la migración 2026 → 2027.** ¿Solo el formato (preámbulo, LuaLaTeX, desbordes)? ¿O también voz, cajas, secuencia de ejemplos y quitar CLARO a la vista? ¿Va como modo propio dentro de `docencia-latex-uai` o como skill aparte?
3. **Material de referencia.** ¿Qué clase uso como modelo de voz para hacer un extracto fijo de 4 o 5 frames dentro del skill, en vez de leer la clase completa cada vez?
4. **`metodo-claro-uai`.** Al hacer clases, ¿basta un resumen de 3 líneas dentro de `docencia-latex-uai`?
5. **Revisión visual.** ¿Hojas de contacto de 3×3 a baja resolución y volver a mirar solo los frames que cambiaron? ¿O quiero la revisión completa al final?
6. **Control de calidad.** ¿`control-calidad-clases-uai` se corre siempre al terminar, o solo cuando lo pido?
7. **Frecuencia de uso.** ¿Qué tan seguido hago clases FACH, FIS093, ayudantías y guías? Con eso se decide qué va al núcleo y qué a `references/`.
8. **Prueba piloto.** ¿Qué clase 2026-2 usamos para comparar antes y después?

## Fase 3 — Propuesta

Con mis respuestas, escribe `optimizacion_skills/01_propuesta.md`: los cambios concretos por skill, en orden de ahorro y esfuerzo. Considera al menos:

- Núcleo corto en cada `SKILL.md` y el resto en `references/` por caso (`clase-fach.md`, `ayudantia.md`, `guia-tarea.md`, `imagenes-reales.md`, `migracion-2026.md`), con una línea clara de cuándo leer cada uno.
- Eliminar duplicados: cada regla en un solo lugar, en `uai-convenciones`, con remisión.
- Instrucción explícita de no leer los `.sty`; los nombres de cajas y colores ya están en el skill.
- Un script `compilar.sh` (dos pasadas, `batchmode`) que imprima solo errores, `Overfull`, referencias indefinidas y fuentes faltantes.
- Un script de chequeo (lint) para las reglas mecánicas:
  - `\footnotesize`, `\claro`, `ojo`, `block`, `alerta` en clases;
  - más de una caja por frame;
  - «usted» y «Calcule»;
  - punto decimal en vez de coma;
  - `amssymb`, `\uailogos` y `\definecolor`;
  - conteo de frames.
- Un script de hojas de contacto, con la opción de regenerar solo ciertos frames.
- Regla de edición: corregir con ediciones puntuales, nunca reescribir el `.tex` completo.
- El flujo de cada caso (migrar y desde cero) como lista corta de pasos, con lo que se lee en cada paso.

Espera mi aprobación antes de implementar.

## Fase 4 — Implementación y prueba

1. Aplica los cambios aprobados en las copias de `optimizacion_skills/<skill>/`, con la misma estructura de carpetas del original. Incluye los scripts probados.
2. Haz la prueba piloto con la clase que elegí:
   - migra la clase con los skills nuevos;
   - registra los KB leídos, las compilaciones y las imágenes miradas;
   - compáralos con lo que leería el flujo actual.
3. Corre `control-calidad-clases-uai` sobre el resultado y confirma que no se perdió ninguna regla de voz ni de formato.
4. Escribe `optimizacion_skills/02_resultado.md` con:
   - el ahorro medido;
   - qué se verificó y qué no;
   - qué carpetas subir a claude.ai y en qué orden.

## Reglas

- En español.
- No sobrescribas ningún archivo mío ni ningún skill original.
- No te alargues en los informes: tablas y viñetas.
- No uses subagentes salvo que te lo pida.
- Si algo no está claro, pregunta antes de suponer.
