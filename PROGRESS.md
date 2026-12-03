# Estado del proyecto

_Última actualización: 2026-12-03_

## ✅ Completado

- Propuesta y PICO definidos (bloqueado, ver `protocol/protocol_en.md` §3).
- Protocolo PROSPERO redactado y registrado, **inglés y español sincronizados** (`protocol/protocol_en.md`, `protocol/protocol_es.md`). Registro oficial: **CRD420261419101** (`protocol/PROSPERO_registration_CRD420261419101.pdf`), registrado 18/06/2026.
- Estrategia de búsqueda ejecutada en 3 bases de datos (PubMed/MEDLINE, Cochrane CENTRAL, LILACS).
- Importación a Rayyan: **37 registros** (PubMed + LILACS, deduplicados).
- **Screening de título/abstract CERRADO** (confirmado por el PI, 2026-10-21) — 15 artículos pasaron a texto completo, 32 excluidos.
- Lista de los 15 en formato Vancouver enviada a la biblioteca CEMIC (`screening/fulltext_request_list_vancouver.md`).
- Infraestructura del repositorio: formulario de extracción de datos, templates de riesgo de sesgo (NOS / RoB 2.0), script R de metaanálisis, planilla de elegibilidad a texto completo.
- **Borrador de manuscrito — Introducción y Métodos** — `manuscript/AO_Spine_manuscript_draft_intro_methods.docx`.

## Screening de texto completo — estado (15 artículos)

| ID | Autor | Decisión | Nota |
|---|---|---|---|
| RAY-03 | Shaharudin | Exclude | No diferencia resultado por tipo AO |
| RAY-04 | Leidinger | Exclude | No diferencia resultado por tipo AO |
| RAY-06 | Adegeest | **Include** | ⚠️ 2 temas abiertos, ver abajo |
| RAY-09 | Waterkeyn | **Exclude** (2026-12-03) | Outcome (ASIA/muerte) solo por manejo Qx/no-Qx, nunca por tipo AO |
| RAY-14 | Joaquim | Exclude | No diferencia resultado por tipo AO |
| RAY-20 | Li | Exclude | No diferencia resultado por tipo AO |
| RAY-25 | Donnarumma | **Include** | Extraído y verificado contra el PDF |
| RAY-26 | Tee | **Exclude** (2026-12-03) | Outcome (TMS) solo gráfico, sin tabla numérica; tipos A+B combinados en 4/6 nodos |
| RAY-29 | Bäcker | Exclude | No diferencia resultado por tipo AO |
| RAY-30 | Zou | **Include** | Extraído y verificado contra el PDF |
| RAY-37 | Fleiderman | **Include** (2026-12-03) | Cohorte Tipo C toracolumbar completa (n=64), extraído y verificado |
| COCH-02 | ChiCTR2600128437 | **Exclude** (2026-11-18) | Confirmado por el PI — registro de ensayo sin publicación de resultados |
| COCH-03 | El Hewala | Pendiente | Versión completa 2019 localizada, acceso abierto — **sigue sin llegar el PDF** |
| COCH-04 | Pandey | **Exclude** (2026-12-03) | Compara técnica Qx, no subgrupo AO; población neurológicamente intacta |
| COCH-10 | Jaiswal | Exclude | No diferencia resultado por tipo AO |

**Resumen: 4 Include, 10 Exclude, 1 pendiente** (falta solo El Hewala 2019 — el PDF nunca llegó en la última tanda de 4 archivos).

### Estudios Include — resumen de los 6 "brazos" extraídos

| Estudio | Región | Subtipo AO | n | Recuperación neurológica | Complicaciones |
|---|---|---|---|---|---|
| Adegeest 2025 | mixta (sin desglosar) | A | 121 | no reportada por tipo | 40/121 (33%) a 30 días |
| Adegeest 2025 | mixta (sin desglosar) | B | 97 | no reportada por tipo | 34/97 (35%) a 30 días |
| Adegeest 2025 | mixta (sin desglosar) | C | 103 | no reportada por tipo | 55/103 (53%) a 30 días |
| Donnarumma 2017 | cervical subaxial | C | 22 | 10/22 (45%) | 0/22 |
| Zou 2017 | toracolumbar | A3 | 43 | 28/28 (100% de los con déficit) | 0/43 |
| Fleiderman 2008 | toracolumbar | C | 64 | 7/14 (50% de los con déficit parcial); 0/27 con déficit completo | 11/64 (17%) a 30 días |

Ningún estudio comparte simultáneamente región + subtipo AO exacto con otro, salvo Tipo C como categoría amplia (Donnarumma, Adegeest-C, Fleiderman — pero en 3 regiones/poblaciones distintas).

### Nota — El Hewala (COCH-03)

El abstract de congreso que teníamos (Global Spine J. 2017;7(2 Suppl):53S) es la versión preliminar. Hay una versión completa, de acceso abierto:

> ElHewala T, ElAdawy A. Could Intermediate Screw in Thoracolumbar Fracture Fixation Save Motion Levels? Egyptian Spine Journal. 2019;30(1):2-11. doi:10.21608/ESJ.2019.10129.1092 — DOAJ, n=50 (25+25), 2009-2014.

Por la regla de datos duplicados del protocolo (§4.2: usar la publicación con mayor n/seguimiento), usar esta versión en vez del abstract de 2017.

## Extracción de datos — 4 Include (6 brazos), verificada contra los PDFs completos

`data_extraction/data_extraction_form.csv` (PDFs en `screening/fulltext_pdfs/`):

- **Adegeest** (Table 4 y 6 del PDF): complicaciones a 30 días por tipo AO — A 40/121 (33.1%), B 34/97 (35.1%), C 55/103 (53.4%), p=0.009. OR ajustado (Tipo C vs. A+B) 2.13 (IC95% 1.11-4.14) p=0.024. **⚠️ 2 temas abiertos — ver "Decisiones pendientes" abajo.**
- **Donnarumma**: 10/22 (45%) con mejoría neurológica a 1 año. El propio artículo tiene una inconsistencia interna (el desglose "2 grados en 4 + 1 grado en 4" solo suma 8, no 10) — no es error nuestro, no resoluble (PROSPERO prohíbe contactar autores). Usamos la cifra principal (10/22).
- **Zou**: de los 28 pacientes con déficit basal, los 28 mejoraron ≥1 grado (100%, nadie empeoró) — reconstruido y confirmado con Table 2 del PDF.
- **Fleiderman** (nuevo, 2026-12-03): única cohorte Tipo C toracolumbar completa. 7/14 (50%) de los pacientes con déficit parcial mejoraron ≥1 grado Frankel; 0/27 de los pacientes con déficit completo mejoraron. Complicaciones precoces (<30 días) 11/64 (17.2%), tardías 6/64 (9%) reportadas aparte.

**Riesgo de sesgo (NOS), borrador:**
- Zou: 8/9 (riesgo bajo-moderado).
- Donnarumma: 5/9 (riesgo alto — serie de un solo brazo, sin comparador).
- Fleiderman: 5/9 (riesgo alto — mismo patrón que Donnarumma: serie de un solo subtipo, sin comparador).
- Adegeest: sin puntuar, pendiente de resolver los temas abiertos.

**Pendiente para los 4:** segundo evaluador/extractor independiente (protocolo §6.2 y §7 piden 2 personas con reconciliación).

## 🎯 ¿Metaanálisis o revisión narrativa? — Respuesta a la pregunta del PI (2026-12-03)

Con el screening de texto completo cerrado (salvo El Hewala), la respuesta corta es: **tenés razón — con esta cantidad y heterogeneidad de estudios, un metaanálisis cuantitativo clásico (pooling de todos los subtipos AO) no es viable.** Esto no es un fracaso del proyecto: es un hallazgo real sobre lo poco que se ha publicado comparando outcomes por subtipo AO.

**Por qué no alcanza:**
1. **4 estudios Include (6 "brazos"), y ninguno comparte región + subtipo AO exacto con otro.** Donnarumma (cervical-C), Zou (toracolumbar-A3) y Fleiderman (toracolumbar-C) son, cada uno, el único estudio de su combinación región×subtipo — un metaanálisis necesita ≥2-3 estudios *comparables* por estrato, no solo estudios que midan "algo parecido".
2. **Adegeest es el único que compara los 3 subtipos (A/B/C) entre sí**, pero mezcla cervical y toracolumbar sin desglose por región (tema pendiente #1 abajo), y mide un outcome distinto (complicaciones a 30 días, no recuperación neurológica) del que miden Donnarumma/Zou/Fleiderman.
3. **Definiciones de outcome y denominadores no son uniformes**: Donnarumma usa como denominador la cohorte completa (10/22), Zou y Fleiderman usan como denominador los pacientes con déficit basal (28/28 y 7/14) — esto ya es una inconsistencia metodológica entre estudios primarios que un pooling ciego escondería en vez de explicar.
4. Con *n*=1 estudio por estrato región×subtipo, un IC del 95% calculado por random-effects (DerSimonian-Laird) sería matemáticamente indefinido o trivial (no hay heterogeneidad entre-estudios que estimar) — no aporta nada sobre simplemente reportar el estudio individual.

**Lo único defendible como metaanálisis exploratorio:** agrupar los 3 brazos "Tipo C" (Donnarumma n=22, Adegeest n=103, Fleiderman n=64 — total n=189) en un único `metaprop` de tasa de complicaciones, ignorando la región. Es el único subtipo con 3 estudios independientes. Igual lo marcaría como análisis de sensibilidad/exploratorio, no como resultado primario, porque "Tipo C" en cervical, toracolumbar mixto y toracolumbar puro no es exactamente la misma población clínica.

**Recomendación concreta:** reencuadrar el trabajo como **revisión sistemática con síntesis narrativa/estructurada** (enfoque SWiM — *Synthesis Without Meta-analysis*), que es un diseño PRISMA-reconocido y perfectamente publicable en Global Spine Journal:
- Reportar cada estudio individualmente (tabla de evidencia + forest-plot-style sin pooling: cada punto con su IC 95%, sin línea de resumen).
- Agregar, como análisis exploratorio secundario, el `metaprop` de complicaciones en Tipo C (los 3 brazos), con sus limitaciones explícitas (heterogeneidad clínica alta, I² probablemente no interpretable con k=3).
- Discutir la escasez de evidencia comparativa por subtipo AO como un hallazgo en sí mismo (brecha de investigación) — es un ángulo de discusión fuerte para el paper.
- Esto implica un **cambio respecto a lo registrado en PROSPERO** (que planteaba metaanálisis). Como ya hicimos con la desviación de EMBASE, hay que **documentarlo explícitamente en Métodos** ("se planificó un metaanálisis; dada la escasez y heterogeneidad de los estudios elegibles, se optó por síntesis narrativa estructurada siguiendo SWiM, con un análisis de subgrupo exploratorio limitado a Tipo C"). Esto puede bastar sin enmienda formal de PROSPERO, pero lo sumo como quinto punto pendiente del PI abajo.

## ⚠️ Decisiones pendientes del PI

1. **Adegeest mezcla cervical y toracolumbar** — la cohorte (n=394: 241 cervical + 91 torácico + 62 lumbar) no desglosa las complicaciones por tipo AO (Table 4) por región, y no se puede confirmar si "cervical" excluye C0-C2. Opciones: buscar tabla suplementaria, usar solo en análisis de sensibilidad combinado, o excluir. **Con solo 4 estudios Include, esto importa menos de lo que parecía** — ya no hay un "pool por región" del que Adegeest pudiera distorsionar; sigue siendo relevante para la tabla de evidencia y la discusión de heterogeneidad.
2. **Adegeest mide complicaciones a 30 días**, y el protocolo exige seguimiento mínimo de 3 meses (§4.1). ¿Ese criterio aplica solo al outcome primario (recuperación neurológica), o también excluye este outcome secundario? Nota: Fleiderman también reporta sus complicaciones "precoces" a 30 días, así que ambos quedarían parejos en ese horizonte temporal si se decide incluirlos.
3. **Timeline de PROSPERO**: fecha de fin registrada **11 de diciembre de 2026** (~1 semana desde hoy), con extracción final, riesgo de sesgo (2do evaluador), síntesis y manuscrito completo todavía pendientes. Con el screening ya cerrado esto es más alcanzable, pero sigue siendo una ventana muy ajustada. ¿Acelerar o enmendar el registro en PROSPERO?
4. **Protocolo EN vs. ES**: ambos siguen diciendo Cochrane CENTRAL n=9 y total n=60 (el real es n=10/61, ver `search_strategy/search_strategies.md`). ¿Enmienda formal en PROSPERO o alcanza con documentarlo en el manuscrito?
5. **NUEVO — Metaanálisis vs. síntesis narrativa**: ver sección "🎯 ¿Metaanálisis o revisión narrativa?" arriba. Mi recomendación es pivotar a revisión sistemática con síntesis narrativa estructurada (SWiM) + un metaanálisis exploratorio acotado a Tipo C (3 estudios). Esto es un cambio respecto a lo registrado en PROSPERO y debería documentarse en Métodos como la desviación de EMBASE. ¿De acuerdo?

## ¿Cuándo arrancar el escrito del manuscrito?

**Ya se puede avanzar:** Introducción y Métodos (ya redactados, ver `manuscript/AO_Spine_manuscript_draft_intro_methods.docx` — el párrafo de síntesis estadística de Métodos va a necesitar un ajuste una vez que el PI confirme el punto 5 de arriba).

**Resultados y Discusión: ya se puede empezar a redactar** — el screening de texto completo está cerrado (4 Include confirmados, solo falta El Hewala, que no cambiaría la conclusión general sobre inviabilidad del metaanálisis clásico aunque se incluya).

## ⬜ Pendiente

1. Conseguir el texto completo de El Hewala 2019 (único que falta de los 15).
2. Confirmar con el PI el pivote a síntesis narrativa (punto 5 arriba) y, si aprueba, correr el `metaprop` exploratorio de Tipo C.
3. Extracción de datos + NOS/RoB2 de los 4 Include (6 brazos) — con segundo evaluador independiente.
4. Resolver los 2 temas abiertos de Adegeest (región mezclada, ventana de 30 días) antes de cerrar la tabla de evidencia.
5. Resultados, Discusión, Conclusión del manuscrito.
6. Sometimiento a Global Spine Journal.

## Próximo paso inmediato

1. Ignacio confirma el pivote a revisión narrativa + metaanálisis exploratorio de Tipo C (punto 5 de arriba).
2. En paralelo, decidir los puntos 1, 2 y 4 (región/ventana de Adegeest, timeline PROSPERO, enmienda EN/ES).
3. Conseguir un segundo evaluador (Matías u otro) para el NOS y la extracción de los 4 estudios ya cargados.
4. Si llega El Hewala, incorporarlo (no debería cambiar el veredicto de síntesis narrativa, dado que agregaría un quinto estudio sin solapar región+subtipo con ninguno de los otros 4).
