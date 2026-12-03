# Estado del proyecto

_Última actualización: 2026-12-04_

## ✅ Completado

- Propuesta y PICO definidos (bloqueado, ver `protocol/protocol_en.md` §3).
- Protocolo PROSPERO redactado y registrado, **inglés y español sincronizados** (`protocol/protocol_en.md`, `protocol/protocol_es.md`). Registro oficial: **CRD420261419101** (`protocol/PROSPERO_registration_CRD420261419101.pdf`), registrado 18/06/2026.
- Estrategia de búsqueda ejecutada en 3 bases de datos (PubMed/MEDLINE, Cochrane CENTRAL, LILACS).
- Importación a Rayyan: **37 registros** (PubMed + LILACS, deduplicados).
- **Screening de título/abstract CERRADO** (confirmado por el PI, 2026-10-21) — 15 artículos pasaron a texto completo, 32 excluidos.
- Lista de los 15 en formato Vancouver enviada a la biblioteca CEMIC (`screening/fulltext_request_list_vancouver.md`).
- Infraestructura del repositorio: formulario de extracción de datos, templates de riesgo de sesgo (NOS / RoB 2.0), script R de metaanálisis, planilla de elegibilidad a texto completo.
- **Pivote a síntesis narrativa confirmado por el PI (2026-12-03)** — ver sección de abajo.
- **Borrador de manuscrito COMPLETO** (Introducción, Métodos, Resultados, Discusión, Conclusión, Referencias) — `manuscript/AO_Spine_manuscript_draft_full.docx` (reemplaza al archivo anterior de solo Introducción/Métodos).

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
| COCH-03 | El Hewala | **Exclude** (2026-12-04) | Versión completa 2019 leída — compara técnica Qx (LSF vs SSFIS), no subgrupo AO; población neurológicamente intacta |
| COCH-04 | Pandey | **Exclude** (2026-12-03) | Compara técnica Qx, no subgrupo AO; población neurológicamente intacta |
| COCH-10 | Jaiswal | Exclude | No diferencia resultado por tipo AO |

**Resumen: 4 Include, 11 Exclude, 0 pendientes — SCREENING DE TEXTO COMPLETO CERRADO (2026-12-04).**

### Nota final — El Hewala (COCH-03), cerrado

Llegó el PDF de la versión completa (Egyptian Spine Journal 2019;30(1):2-11, acceso abierto, n=50). Es un ensayo comparativo prospectivo no aleatorizado de **técnica quirúrgica** (fijación larga vs. corta con tornillo intermedio) en fracturas toracolumbares A3/A4, con población **exclusivamente neurológicamente intacta** por criterio de inclusión (no se puede evaluar recuperación neurológica) y sin desglose de ningún outcome por subtipo A3 vs A4 — ni siquiera se reporta el conteo de A3 vs A4 por grupo. Mismo patrón de exclusión que Pandey y Tee. Con esto, los 15 registros de texto completo quedan con decisión final.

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

## 🎯 Metaanálisis vs. revisión narrativa — CONFIRMADO por el PI (2026-12-03)

El PI confirmó el pivote. El manuscrito completo (`manuscript/AO_Spine_manuscript_draft_full.docx`) ya está redactado sobre esta base. Resumen de la lógica aplicada:

1. **4 estudios Include (6 "brazos"), y ninguno comparte región + subtipo AO exacto con otro.** Donnarumma (cervical-C), Zou (toracolumbar-A3) y Fleiderman (toracolumbar-C) son, cada uno, el único estudio de su combinación región×subtipo.
2. **Adegeest es el único que compara los 3 subtipos (A/B/C) entre sí**, pero mezcla cervical y toracolumbar sin desglose por región, y mide un outcome distinto (complicaciones a 30 días) del que miden Donnarumma/Zou/Fleiderman (recuperación neurológica).
3. **Denominadores de recuperación neurológica no son uniformes**: Donnarumma usa la cohorte completa (10/22), Zou y Fleiderman usan los pacientes con déficit basal (28/28 y 7/14).

**⚠️ Ajuste importante respecto a lo que te dije antes (al redactar el manuscrito encontré un problema adicional):** había propuesto un metaanálisis exploratorio de "complicaciones en Tipo C" agrupando Donnarumma + Adegeest-C + Fleiderman. Al revisar la extracción con más detalle para escribir los Resultados, noto que **Donnarumma no mide lo mismo que los otros dos**: su "0/22" es específicamente *complicación neurológica por el tratamiento*, mientras que Adegeest (55/103) y Fleiderman (11/64) miden *complicaciones quirúrgicas/perioperatorias generales* (infección, fístula de LCR, hematoma, etc.). Son constructos distintos — poolearlos sería mezclar peras con manzanas. Eso deja solo 2 estudios (Adegeest-C, Fleiderman) con el mismo constructo, y ni siquiera esos dos se solapan en su IC 95% (Adegeest 53.4% [43.3-63.3] vs. Fleiderman 17.2% [8.9-28.7] — no se tocan). **Decisión final: tampoco se poolean estos dos.** El manuscrito presenta las 6 estimaciones una por una, con su IC 95% exacto (Clopper-Pearson), sin ninguna línea de resumen metaanalítica en ningún punto del trabajo — ni siquiera como análisis exploratorio. Esto es más defendible ante un revisor de Global Spine Journal que forzar un n=2 con ICs que no se tocan.

**Lo que el manuscrito SÍ hace en Métodos:** documenta explícitamente que se evaluó y se descartó esta posibilidad exploratoria, con el razonamiento de arriba — convierte lo que podría verse como una limitación en un punto metodológico sólido.

Esto implica un **cambio respecto a lo registrado en PROSPERO** (que planteaba metaanálisis). Ya está documentado en el nuevo borrador del manuscrito (sección "Study Design and Registration" + "Data Synthesis and Statistical Analysis"), igual que la desviación de EMBASE — no debería hacer falta una enmienda formal en PROSPERO, pero es tu decisión final (punto 5 de "Decisiones pendientes" abajo).

## ⚠️ Decisiones pendientes del PI

1. **Adegeest mezcla cervical y toracolumbar** — la cohorte (n=394: 241 cervical + 91 torácico + 62 lumbar) no desglosa las complicaciones por tipo AO (Table 4) por región, y no se puede confirmar si "cervical" excluye C0-C2. Opciones: buscar tabla suplementaria, usar solo en análisis de sensibilidad combinado, o excluir. **Con solo 4 estudios Include, esto importa menos de lo que parecía** — ya no hay un "pool por región" del que Adegeest pudiera distorsionar; sigue siendo relevante para la tabla de evidencia y la discusión de heterogeneidad.
2. **Adegeest mide complicaciones a 30 días**, y el protocolo exige seguimiento mínimo de 3 meses (§4.1). ¿Ese criterio aplica solo al outcome primario (recuperación neurológica), o también excluye este outcome secundario? Nota: Fleiderman también reporta sus complicaciones "precoces" a 30 días, así que ambos quedarían parejos en ese horizonte temporal si se decide incluirlos.
3. **Timeline de PROSPERO**: fecha de fin registrada **11 de diciembre de 2026** (~1 semana desde hoy), con extracción final, riesgo de sesgo (2do evaluador), síntesis y manuscrito completo todavía pendientes. Con el screening ya cerrado esto es más alcanzable, pero sigue siendo una ventana muy ajustada. ¿Acelerar o enmendar el registro en PROSPERO?
4. **Protocolo EN vs. ES**: ambos siguen diciendo Cochrane CENTRAL n=9 y total n=60 (el real es n=10/61, ver `search_strategy/search_strategies.md`). ¿Enmienda formal en PROSPERO o alcanza con documentarlo en el manuscrito?
5. **[CONFIRMADO 2026-12-03]** Pivote a revisión sistemática con síntesis narrativa estructurada (SWiM), **sin ningún pooling cuantitativo** (ni siquiera el exploratorio de Tipo C — ver nota arriba). Ya reflejado en el manuscrito completo. Solo falta tu OK sobre si esto requiere enmienda formal en PROSPERO o alcanza con la nota en Métodos (mi recomendación: alcanza con la nota, igual que EMBASE).

## Estado del manuscrito

**Borrador completo** (`manuscript/AO_Spine_manuscript_draft_full.docx`, 14 páginas): Introducción, Métodos (con el pivote documentado), Resultados (con Tabla 1 de características, Tabla 2 de outcomes por brazo, y síntesis narrativa por outcome: recuperación neurológica, complicaciones quirúrgicas, reoperación, PROMs, riesgo de sesgo), Discusión (incluyendo Limitaciones e Implicaciones para investigación futura), Conclusión, y Referencias (10 citas). Reemplaza al archivo anterior de solo Introducción/Métodos.

**Todavía placeholder / pendiente dentro del manuscrito:**
- Figura 1 (diagrama de flujo PRISMA 2020) — no insertada todavía, solo referenciada como "(to be inserted)".
- Autores/contribuciones/financiamiento/conflictos de interés.
- Los 2 temas abiertos de Adegeest (región mezclada, ventana de 30 días) están documentados como limitación explícita en el texto, pero decime si querés que los resuelva de otra manera antes de la versión final.
- **El texto del manuscrito (Resultados, DRAFT STATUS) todavía dice "10 excluidos / 1 pendiente (El Hewala)" — hay que actualizarlo a "11 excluidos / 0 pendientes" ahora que cerró el screening (próxima tarea inmediata).**

## ⬜ Pendiente

1. Actualizar el manuscrito con el cierre de El Hewala (11 Exclude, 0 pendientes) — próximo paso inmediato.
2. Extracción de datos + NOS/RoB2 de los 4 Include (6 brazos) — con segundo evaluador independiente.
3. Resolver los 2 temas abiertos de Adegeest (región mezclada, ventana de 30 días) — hoy documentados como limitación, pero podrían resolverse con más información.
4. Insertar el diagrama de flujo PRISMA 2020 (Figura 1).
5. Completar autores/contribuciones/financiamiento/conflictos de interés y pulir referencias.
6. Decidir enmienda PROSPERO (punto 5 de arriba) y protocolo EN/ES (punto 4).
7. Sometimiento a Global Spine Journal.

## Próximo paso inmediato

1. Actualizar el manuscrito (Resultados + DRAFT STATUS) con el cierre definitivo del screening (4 Include, 11 Exclude, 0 pendientes).
2. Conseguir un segundo evaluador (Matías u otro) para el NOS y la extracción de los 4 estudios ya cargados.
