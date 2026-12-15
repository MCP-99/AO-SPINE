# Estado del proyecto

_Última actualización: 2026-12-15_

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
| RAY-06 | Adegeest | **Include** | Región mezclada y ventana de 30 días — resueltos 2026-12-04, ver abajo |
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

- **Adegeest** (Table 4 y 6 del PDF): complicaciones a 30 días por tipo AO — A 40/121 (33.1%), B 34/97 (35.1%), C 55/103 (53.4%), p=0.009. OR ajustado (Tipo C vs. A+B) 2.13 (IC95% 1.11-4.14) p=0.024.
- **Donnarumma**: 10/22 (45%) con mejoría neurológica a 1 año. El propio artículo tiene una inconsistencia interna (el desglose "2 grados en 4 + 1 grado en 4" solo suma 8, no 10) — no es error nuestro, no resoluble (PROSPERO prohíbe contactar autores). Usamos la cifra principal (10/22).
- **Zou**: de los 28 pacientes con déficit basal, los 28 mejoraron ≥1 grado (100%, nadie empeoró) — reconstruido y confirmado con Table 2 del PDF.
- **Fleiderman**: única cohorte Tipo C toracolumbar completa. 7/14 (50%) de los pacientes con déficit parcial mejoraron ≥1 grado Frankel; 0/27 de los pacientes con déficit completo mejoraron. Complicaciones precoces (<30 días) 11/64 (17.2%), tardías 6/64 (9%) reportadas aparte.

**Riesgo de sesgo (NOS) — las 4 revisadas por Matías Costa Paz (2do autor, 2026-12-04), sin cambios:**
- Zou: 8/9 (riesgo bajo-moderado).
- Adegeest: **8/9 (riesgo bajo-moderado)** — a diferencia de los otros 3, SÍ tiene comparador interno real (Tipo A/B como referencia de Tipo C, misma cohorte) y su modelo multivariable ajusta por edad/ASA/lesión medular → 2/2 estrellas de comparabilidad. Pierde 1 estrella solo por falta de evaluador ciego (igual que los otros 3).
- Donnarumma: 5/9 (riesgo alto — serie de un solo brazo, sin comparador).
- Fleiderman: 5/9 (riesgo alto — mismo patrón que Donnarumma: serie de un solo subtipo, sin comparador).

**Nota sobre el "segundo evaluador" (resuelto 2026-12-04):** Matías confirmó que la extracción y el NOS de los 4 estudios están OK. Esto se documenta en el manuscrito como "revisado por un segundo autor", aclarando que no fue una re-extracción ciega independiente completa con reconciliación formal (el proceso exacto que pedía el protocolo §6.2/§7) — si en algún momento quieren formalizar ese paso antes de someter a la revista, está anotado como posibilidad en el DRAFT STATUS del manuscrito.

## 🎯 Metaanálisis vs. revisión narrativa — CONFIRMADO por el PI (2026-12-03)

El PI confirmó el pivote. El manuscrito completo (`manuscript/AO_Spine_manuscript_draft_full.docx`) ya está redactado sobre esta base. Resumen de la lógica aplicada:

1. **4 estudios Include (6 "brazos"), y ninguno comparte región + subtipo AO exacto con otro.** Donnarumma (cervical-C), Zou (toracolumbar-A3) y Fleiderman (toracolumbar-C) son, cada uno, el único estudio de su combinación región×subtipo.
2. **Adegeest es el único que compara los 3 subtipos (A/B/C) entre sí**, pero mezcla cervical y toracolumbar sin desglose por región, y mide un outcome distinto (complicaciones a 30 días) del que miden Donnarumma/Zou/Fleiderman (recuperación neurológica).
3. **Denominadores de recuperación neurológica no son uniformes**: Donnarumma usa la cohorte completa (10/22), Zou y Fleiderman usan los pacientes con déficit basal (28/28 y 7/14).

**⚠️ Ajuste importante respecto a lo que te dije antes (al redactar el manuscrito encontré un problema adicional):** había propuesto un metaanálisis exploratorio de "complicaciones en Tipo C" agrupando Donnarumma + Adegeest-C + Fleiderman. Al revisar la extracción con más detalle para escribir los Resultados, noto que **Donnarumma no mide lo mismo que los otros dos**: su "0/22" es específicamente *complicación neurológica por el tratamiento*, mientras que Adegeest (55/103) y Fleiderman (11/64) miden *complicaciones quirúrgicas/perioperatorias generales* (infección, fístula de LCR, hematoma, etc.). Son constructos distintos — poolearlos sería mezclar peras con manzanas. Eso deja solo 2 estudios (Adegeest-C, Fleiderman) con el mismo constructo, y ni siquiera esos dos se solapan en su IC 95% (Adegeest 53.4% [43.3-63.3] vs. Fleiderman 17.2% [8.9-28.7] — no se tocan). **Decisión final: tampoco se poolean estos dos.** El manuscrito presenta las 6 estimaciones una por una, con su IC 95% exacto (Clopper-Pearson), sin ninguna línea de resumen metaanalítica en ningún punto del trabajo — ni siquiera como análisis exploratorio. Esto es más defendible ante un revisor de Global Spine Journal que forzar un n=2 con ICs que no se tocan.

**Lo que el manuscrito SÍ hace en Métodos:** documenta explícitamente que se evaluó y se descartó esta posibilidad exploratoria, con el razonamiento de arriba — convierte lo que podría verse como una limitación en un punto metodológico sólido.

Esto implica un **cambio respecto a lo registrado en PROSPERO** (que planteaba metaanálisis). Ya está documentado en el nuevo borrador del manuscrito (sección "Study Design and Registration" + "Data Synthesis and Statistical Analysis"), igual que la desviación de EMBASE — no debería hacer falta una enmienda formal en PROSPERO, pero es tu decisión final (punto 5 de "Decisiones pendientes" abajo).

## ⚠️ Decisiones pendientes del PI

1. **[RESUELTO 2026-12-04] Adegeest mezcla cervical y toracolumbar.** Releí el PDF completo con cuidado: confirmo que **no existe ninguna tabla que cruce región × tipo AO** en todo el artículo — es irresoluble de verdad, no es que faltara buscar mejor. Además encontré dos cosas nuevas al releerlo: (a) el criterio de inclusión del estudio es **"edad > 15 años"** (no ≥18) — riesgo mínimo en la práctica porque la edad mediana de la cohorte es 56-77 años; (b) hay una **inconsistencia interna del propio artículo**: la Tabla 2 dice n=394 con 151 complicaciones, pero la Tabla 4 (de donde salen los números por tipo AO) suma 415 pacientes con 163 complicaciones — mismo tipo de problema que ya teníamos con Donnarumma (8≠10), no resoluble por la regla de no contactar autores. **Decisión: se mantiene incluido** (es el único estudio con comparación directa de los 3 tipos AO en la misma cohorte) y se documentan las 3 ambigüedades como limitación explícita, con el hallazgo interpretado como aplicable a "una población quirúrgica mixta cervical/toracolumbar", no atribuible a ninguna región específica. Ya reflejado en el manuscrito (Tabla 1 nota al pie, Limitaciones, y nuevo puntaje NOS 8/9).
2. **[RESUELTO 2026-12-04] Adegeest mide complicaciones a 30 días.** Confirmé en el texto que es el diseño original del estudio ("time window from trauma up to thirty days after surgery"), consistente con la convención quirúrgica estándar (tipo NSQIP). **Decisión: se acepta la ventana de 30 días para el outcome SECUNDARIO de complicaciones** — el requisito de ≥3 meses del protocolo (§4.1) se interpreta como aplicable específicamente al outcome PRIMARIO (recuperación neurológica), que es como está redactado tanto en el protocolo como en el manuscrito. Esto además mantiene a Adegeest y Fleiderman comparables entre sí (ambos miden complicaciones a 30 días). Ya reflejado en el manuscrito (Eligibility Criteria).
3. **Timeline de PROSPERO**: fecha de fin registrada **11 de diciembre de 2026** (~1 semana desde hoy). Con el screening cerrado, la extracción/NOS confirmados por Matías, y el manuscrito prácticamente completo, esto ya es alcanzable. Sigue siendo tu decisión si quieren acelerar el sometimiento a la revista o pedir una prórroga/enmienda de fecha en PROSPERO.
4. **[RESUELTO 2026-12-04] Protocolo EN vs. ES** (Cochrane CENTRAL n=9/60 registrado vs. n=10/61 real): **se hace la nota de desviación en Métodos**, sin enmienda formal en PROSPERO (tu decisión, confirmada). Ya agregada al manuscrito (sección "Information Sources and Search Strategy"), con la misma lógica que la desviación de EMBASE.
5. **[CONFIRMADO 2026-12-03]** Pivote a revisión sistemática con síntesis narrativa estructurada (SWiM), sin ningún pooling cuantitativo. Ya reflejado en el manuscrito completo.

**Con esto, los 5 puntos de esta lista quedan resueltos o en manos tuyas solo para timing (punto 3).**

## Estado del manuscrito

**Borrador completo** (`manuscript/AO_Spine_manuscript_draft_full.docx`, 14 páginas): Introducción, Métodos (con el pivote documentado), Resultados (con Tabla 1 de características, Tabla 2 de outcomes por brazo, y síntesis narrativa por outcome: recuperación neurológica, complicaciones quirúrgicas, reoperación, PROMs, riesgo de sesgo), Discusión (incluyendo Limitaciones e Implicaciones para investigación futura), Conclusión, y Referencias (10 citas). Reemplaza al archivo anterior de solo Introducción/Métodos.

**Ya resuelto (2026-12-04):**
- Autores en orden final: **Matías Costa Paz, Ignacio Yaven, Enrique Gobbi** (confirmado por el PI).
- Author Contributions (contribución equitativa de los 3 autores), Funding (sin financiamiento externo) y Conflict of Interest (sin conflictos) — agregados al manuscrito.

**Ya resuelto (2026-12-04):** Figura 1 (diagrama de flujo PRISMA 2020) generada e insertada en el manuscrito, reemplazando el placeholder (`manuscript/figure1_prisma_flow.png`).

**Ya resuelto (2026-12-04):** los 2 temas de Adegeest (región mezclada, ventana de 30 días) y la nota de desviación PROSPERO EN/ES — ver "Decisiones pendientes del PI" arriba. Adegeest ahora tiene puntaje NOS (8/9). El segundo-evaluador quedó confirmado por Matías para los 4 estudios.

**No quedan placeholders de contenido dentro del manuscrito.** Lo que falta es pulido final (estilo, formato de referencias) y la decisión de timing/sometimiento.

## ⬜ Pendiente

1. Decidir timing de sometimiento dado el plazo de PROSPERO (punto 3 de "Decisiones pendientes").
2. Revisión final de estilo/formato antes de someter a Global Spine Journal.
3. Sometimiento a Global Spine Journal.

## 🔎 Revisión editorial externa (2026-12-14) — qué era real y qué no

Recibimos una evaluación editorial externa muy extensa (estilo revisor de *Spine*/*European Spine Journal*). La traté como hay que tratar cualquier crítica externa: verificando cada afirmación comprobable contra las fuentes primarias antes de actuar, no aceptándola ni rechazándola en bloque.

**Hallazgo real más grave, confirmado y corregido:** Donnarumma et al. dice textualmente *"The youngest was a 16-year-old male patient"* — un paciente menor de 18 años en un estudio incluido bajo el criterio "adultos ≥18 años". No es una ambigüedad, es una violación real del criterio de inclusión. No se puede aislar a ese paciente (el artículo no reporta resultados por edad). Hice un cálculo de sensibilidad: excluirlo movería la tasa de recuperación del 45.5% reportado a un rango de 42.9-47.6% — cambio mínimo. **Decisión: se mantiene incluido, con la desviación declarada explícitamente** en el manuscrito (Tabla 1 nota b, Limitaciones) en vez de ocultarla. Lo mismo ya se había hecho con el "edad >15" de Adegeest — ahora es un patrón consistente, no un doble estándar.

**Otro hallazgo real, confirmado y corregido:** la tabla de `search_strategy/search_strategies.md` y el manuscrito decían "2011–present" (PubMed) y "2016–present" (Cochrane CENTRAL, LILACS), pero el protocolo original (`protocol/protocol_en.md`) dice explícitamente *"No publication date restriction"* — y de hecho así fue: así se explica que Fleiderman (LILACS, 2008) haya sido recuperado por la búsqueda real. La tabla con rangos de fecha específicos era un error de transcripción heredado de mucho antes en el proyecto, nunca verificado hasta ahora. Corregido en ambos archivos.

**Afirmación del reviewer que NO era correcta:** dijo que el registro de ensayo clínico excluido en el diagrama PRISMA (*"Trial registry, no linked results publication"*) era inconsistente con que no buscamos ClinicalTrials.gov. Revisé nuestro propio tracking: ese registro (ChiCTR2600128437, COCH-02) salió de **Cochrane CENTRAL**, no de ClinicalTrials.gov — Cochrane CENTRAL indexa registros de ensayos como parte de su propio corpus. No hay inconsistencia ahí.

**Otras correcciones que sí apliqué** (válidas, de menor magnitud): reoperación de Zou (0/43) pasó de ser un valor inferido a "Not reported" (la ausencia de falla mecánica no es lo mismo que ausencia de reoperación); se agregó el Abstract estructurado que faltaba; se separó conceptualmente SLIC/TLICS de AO Spine en la Introducción (no son sistemas intercambiables) y se agregó una justificación explícita de por qué Magerl/AO (Fleiderman, 2008) sí se trata como equivalente a AO Spine toracolumbar Tipo C; se aclaró que "predictive validity" en este trabajo significa evidencia de asociación, no discriminación/calibración validada; se suavizaron 3 frases autojustificativas de la Discusión que el reviewer señaló con razón; se agregó una nota sobre la unidad de análisis ambigua de las complicaciones de Fleiderman (eventos vs. pacientes).

**Lo que el reviewer pidió, con la decisión final del PI (2026-12-14):**
1. **[DECIDIDO] No se rehace la búsqueda** en EMBASE/Scopus ni la búsqueda manual de referencias/citas. Queda como limitación declarada (ya documentada en Métodos/Limitaciones).
2. **[DECIDIDO] No se cambia el título** del manuscrito. Se mantiene alineado con el título registrado en PROSPERO.
3. **[DECIDIDO] No se reemplaza Newcastle-Ottawa por JBI.** Se mantiene NOS para los 4 estudios, como está.
4. **[DECIDIDO] No se excluye a Donnarumma ni a Fleiderman.** Se mantienen incluidos con sus desviaciones declaradas explícitamente (edad de 16 años en Donnarumma; equivalencia Magerl/AO en Fleiderman), tal como quedó en el manuscrito.

## ✅ PROSPERO — CERRADO (2026-12-14)

El PI confirma que el registro en PROSPERO (CRD420261419101) ya fue marcado como completado/finalizado. No se pide prórroga ni enmienda de fecha.

## 🔎 Tercera ronda de revisión editorial externa (2026-12-14, misma tarde) — ya sobre la versión corregida

Llegó una segunda evaluación editorial externa, esta vez sobre la versión ya corregida (con abstract, aclaraciones metodológicas, etc.). Encontró 2 problemas reales que corregí, más una serie de mejoras de precisión menores que también apliqué:

**Confirmado y corregido — error real, y viene de MUCHO antes en el proyecto:** el acrónimo **"CSISS"** que usábamos para la clasificación AO Spine subaxial cervical **no es correcto** — verificado con búsqueda externa: CSISS es un sistema distinto (*Cervical Spine Injury Severity Score*), no la clasificación AO Spine. Esto no se originó en el manuscrito: **estaba en el protocolo original registrado en PROSPERO** (`protocol/protocol_en.md` y `protocol_es.md`, desde el principio del proyecto). Corregido en el manuscrito y en las copias locales del protocolo (esto no altera el registro ya cerrado en PROSPERO, solo nuestra documentación interna).

**Confirmado y corregido — válido:** el abstract y resultados presentaban "450 pacientes" como si fuera un número limpio de pacientes únicos, cuando en realidad es la suma de los denominadores de los 6 brazos, y el propio Adegeest tiene una inconsistencia interna entre 321/394/415 pacientes según la tabla. Reescribí el abstract y resultados para aclarar que 450 es la suma de denominadores reportados, no un número confirmado de pacientes únicos.

**Otras mejoras de precisión aplicadas:**
- "Type C independently associated with complications" → acotado explícitamente a "en la cohorte de Adegeest" en vez de sonar como un hallazgo generalizable, tanto en el abstract como en Discusión.
- La equivalencia Magerl/AO = AO Spine Tipo C (Fleiderman) pasó de "equivalente" a "equivalencia morfológica operacional adoptada por los autores" — evita sonar como que son el mismo sistema.
- Agregada una aclaración de que el puntaje NOS mide riesgo de sesgo de diseño, no es una nota de certeza de la evidencia.
- "comprehensive search" en la Discusión → se sacó "comprehensive" y se agregó explícitamente que no incluyó EMBASE/Scopus ni las búsquedas complementarias planeadas.
- Arreglado el corte feo de "Netherlands" en la Tabla 1 (ancho de columna).
- **Sacadas las marcas de borrador** (`DRAFT — not for distribution` del encabezado, y el cuadro `DRAFT STATUS`) — ya no corresponden, dado que el contenido científico quedó cerrado por decisión tuya.

**Puntos que el reviewer repitió y que YA habías decidido vos (no se tocaron):** cambiar NOS por JBI, rehacer la búsqueda en EMBASE/Scopus. Se mantienen como estaban, por tu decisión anterior.

## 🔧 Cambio de herramienta de riesgo de sesgo: NOS → JBI para las series de un solo brazo (2026-12-14)

Revertiste tu decisión anterior y pediste el cambio. Resumen de lo hecho:

- **Zou y Adegeest se quedan con NOS** (8/9 cada uno) — ambos tienen un comparador interno real (técnica quirúrgica y tipo AO, respectivamente), así que NOS sigue siendo la herramienta correcta para ellos.
- **Donnarumma y Fleiderman pasan a evaluarse con el checklist JBI de series de casos** (10 ítems), por ser series de un solo brazo sin comparador, donde el dominio de "comparabilidad" de NOS no se puede puntuar de forma significativa.
  - Donnarumma: **9/10** criterios cumplidos (Unclear solo en el reporte del outcome, por la inconsistencia interna ya conocida del propio artículo, 8≠10).
  - Fleiderman: **8/10** criterios cumplidos (Unclear en inclusión consecutiva no declarada explícitamente, y en el reporte del outcome por la ambigüedad de complicaciones-eventos-vs-pacientes).
  - Nueva planilla: `risk_of_bias/JBI_case_series_template.csv`.
- **Punto importante que dejé explícito en el manuscrito:** JBI no tiene ningún dominio que evalúe si el estudio tiene comparador — por eso Donnarumma y Fleiderman salen "bien" en JBI (9/10 y 8/10) a pesar de ser, con NOS, "alto riesgo" (5/9). Esto NO es una contradicción: son herramientas que miden cosas distintas (JBI mide calidad del reporte interno de una serie de casos; NOS mide comparabilidad/control de confusión). La limitación real de este review — que ningún estudio de un solo subtipo puede, por diseño, sostener una comparación entre subtipos AO — se mantiene igual de cierta con cualquiera de las dos herramientas. Lo aclaré explícitamente en Métodos, en la Tabla 1 (nota al pie d) y en Resultados, para que no se preste a una lectura equivocada tipo "JBI dice que son de bajo riesgo, entonces la evidencia es sólida".
- Referencias renumeradas (agregada la cita de JBI: Moola S, Munn Z, Tufanaru C, et al. JBI Manual for Evidence Synthesis. JBI; 2020).

## 🔎 Cuarta ronda de revisión editorial externa (2026-12-14, misma tarde) — con .docx adjunto

El PI adjuntó un nuevo archivo editado externamente (`AO_Spine_manuscript_final_editorial_revision.docx`), junto con un texto que preserva explícitamente la decisión NOS/JBI ya tomada. En vez de fusionar ese .docx tal cual, lo usé solo como lista de sugerencias: hice un diff completo (`pandoc` a markdown + `diff`) contra mi propia versión y evalué cada cambio por separado contra las fuentes primarias.

**Adoptado — hallazgo real, aunque mal ejecutado:** la Figura 1 (diagrama PRISMA) de ese archivo sí cambiaba el texto de "450 patients" a algo más preciso, pero el texto quedaba con un tamaño de fuente inconsistente y se salía del recuadro. En vez de usar esa imagen parcheada, regeneré la Figura 1 desde el script fuente (`prisma_diagram.py`) con el texto correcto bien formateado: "6 study-by-AO-subgroup arms (denominators sum to 450; not a unique-patient count)". Verificado visualmente — ahora entra bien dentro del recuadro.

**Adoptado — hallazgo real que se me había pasado:** la Conclusión todavía tenía una frase sobrante de antes de la ronda anterior de ajustes ("AO Type C injuries carry a higher complication burden than Types A and B, independent of other factors"), que ya había sido corregida en el Abstract y la Discusión pero no en la Conclusión. Corregida a "Type C morphology was associated with higher odds of complications than Types A and B combined, after adjustment for selected covariates within that cohort; this should not be read as a validated, generalizable predictive property of the AO classification."

**Rechazado — error introducido por esa herramienta externa:** en el párrafo de "Risk of Bias Assessment" de Métodos, el superíndice de la cita 5 (de NOS) aparecía mal ubicado, pegado a la palabra "of" en vez de a "(NOS)" — quedaba "a score of⁵ or fewer" en vez de "(NOS)⁵, with a score of 5 or fewer". Verificado en mi propia versión que la cita está correctamente ubicada; no se adoptó ese cambio.

**Confirmado que ya estaba bien (sin cambios necesarios):** el resto de los puntos que ese archivo tocaba — distinción cohorte-vs-serie-de-casos en Study Characteristics, nota al pie c (equivalencia Magerl/AO), nota al pie f (terminología AIS/ASIA), el punto "Sixth" de Limitaciones (que Zou no es un comparador entre subtipos AO), y la advertencia sobre no comparar las tasas de recuperación neurológica como rendimiento predictivo — ya estaban todos correctamente redactados en mi versión desde la ronda anterior.

**Decisión de herramienta de riesgo de sesgo:** se mantiene exactamente como está — NOS para Adegeest y Zou, JBI para Donnarumma y Fleiderman — tal como el PI pidió explícitamente preservar.

**Puntos que el reviewer marcó como "sin resolver" pero que ya fueron decisión explícita del PI en rondas anteriores (no se tocaron):** la inconsistencia numérica de Adegeest (321/394/415) ya está declarada como limitación, sin intento de reconciliación inventada, por política de no contactar autores; la falta de planillas de riesgo de sesgo por dominio reproducibles — **esto sí es accionable y quedó pendiente de decisión** (ver abajo); la escasez de comparaciones reales entre subtipos AO es la conclusión central del review, no un defecto a resolver.

### Pendiente de decisión (no implementado)

**Tabla Suplementaria con las planillas de riesgo de sesgo por dominio.** El reviewer externo señaló que no hay forma de que un revisor de la revista reproduzca los puntajes NOS/JBI sin ver el desglose ítem por ítem. Esos datos ya existen en `risk_of_bias/NOS_cohort_template.csv` y `risk_of_bias/JBI_case_series_template.csv`. Se podría convertir eso en una Tabla Suplementaria S1 formal dentro del manuscrito. No lo hice todavía porque es una adición de contenido, no una corrección — queda a decisión del PI.

## 🔬 Auditoría científica de cierre (2026-12-15) — los 5 puntos pedidos por el PI

El PI pidió cerrar 5 problemas científicos puntuales antes de pensar en el envío. Volví a las fuentes primarias (releí completos los PDF de Adegeest, Donnarumma y Zou) para resolver cada uno, en vez de solo repasar el texto del manuscrito.

**1. Adegeest: discrepancia 321/394/415 — parcialmente resuelta con el mecanismo exacto.** Releyendo el artículo de Adegeest con atención a sus Tablas 2 y 4, encontré el mecanismo preciso detrás de la discrepancia, que antes solo estaba declarada como "no resoluble":
- **394** es el total de la cohorte según el abstract y la Tabla 2 del artículo (241 cervical + 91 torácico + 62 lumbar).
- **415** es el total de la propia Tabla 4 del artículo (la que cruza complicación sí/no por variable), y es internamente consistente: sus filas y columnas, incluida la de clasificación AO, suman exactamente 415 (121 Tipo A + 97 Tipo B + 103 Tipo C + 94 pacientes con clasificación AO no informada/no clara = 415).
- **321** (121+97+103) es la suma de los tres subgrupos AO dentro de esa Tabla 4 — y es exactamente el número que usamos en nuestra Tabla 1 y Tabla 2, correctamente extraído.
- Lo que **no se puede resolver** (sin contactar a los autores, prohibido por protocolo) es por qué el total de la Tabla 4 del propio artículo (415) no coincide con el total del abstract/Tabla 2 (394) — una inconsistencia de 21 pacientes que es un error de los autores originales, no nuestro. Esto ya estaba documentado como "no resoluble" en rondas anteriores; ahora el manuscrito explica el mecanismo completo (qué parte sí se pudo rastrear y cuál no), en vez de solo declarar la discrepancia. Actualizado en el Abstract, en Resultados (Study Selection), en la nota al pie a de la Tabla 1, y en Limitaciones.

**2. Riesgo de sesgo: verificación ítem por ítem contra las fuentes primarias — confirmado, sin cambios de puntaje.** Releí Adegeest, Donnarumma y Zou completos y crucé cada ítem de NOS (Adegeest, Zou) y JBI (Donnarumma, Fleiderman) contra el texto real:
- **Zou (NOS 8/9):** confirmé contra el texto que los dos grupos quirúrgicos son comparables en sexo/edad/mecanismo/nivel/ASIA/TLICS/Cobb/invasión de canal (todos P>0.05, Tabla 1-2 del artículo), que el seguimiento fue 12-19 meses sin pérdidas (43/43), y que no se declara evaluador ciego para el ASIA final (outcome_assessment=0, correcto). Los 8/9 quedan justificados ítem por ítem.
- **Adegeest (NOS 8/9):** confirmé el ajuste multivariable por edad, ASA y lesión medular (Tabla 6 del artículo) y el resto de los ítems — ya estaban bien documentados en `risk_of_bias/NOS_cohort_template.csv`.
- **Donnarumma (JBI 9/10):** confirmé contra el texto el criterio de inclusión (C3-C7, desplazamiento), "consecutive patients... operated by one main surgeon from January 2007 to December 2016" (Q4), y sobre todo **verifiqué el detalle exacto de la inconsistencia interna** del propio artículo: el texto dice literalmente "2 Frankel grade in 4, and 1 Frankel grade in 4" = 4+4=8 pacientes, pero el resultado reportado es "10 cases (45%)" — una discrepancia de 8 vs. 10 que ya estábamos señalando correctamente (de ahí el "Unclear" en Q8 de JBI).
- **Fleiderman (JBI 8/10):** no hay PDF local (solo el link a la revista chilena), así que este no se pudo re-verificar contra la fuente en esta ronda; se mantiene el puntaje ya documentado.
- No se encontraron errores en los puntajes existentes — se mantienen sin cambios, ahora con mayor confianza porque fueron re-verificados contra el texto completo.

**3. Comparaciones AO / validez predictiva — ya estaba bien resuelto, sin overclaiming encontrado.** Repasé cada mención de "predictive validity", "predicts", "validated" y "generalizable" en todo el manuscrito (14 ocurrencias). Todas están correctamente acotadas: la Introducción define explícitamente que "predictive validity" en este review significa evidencia de asociación, no discriminación/calibración validada; cada hallazgo concreto (sobre todo el de Adegeest) incluye la advertencia explícita de que es un hallazgo dentro de esa cohorte y no debe leerse como una propiedad predictiva validada y generalizable de la clasificación AO. No encontré ninguna frase que sugiriera que se validó la capacidad predictiva entre subtipos. Sin cambios necesarios acá.

**4. Frankel vs. ASIA — ya estaba bien resuelto, reforzado para mayor claridad.** El manuscrito ya distinguía correctamente las escalas por nota al pie (Donnarumma y Fleiderman = Frankel; Zou = AIS/ASIA), y los Métodos ya aclaraban que "these are not identical instruments". Agregué una frase explícita en el cuerpo del texto de Resultados (no solo en la nota al pie) aclarando que las 3 estimaciones de recuperación neurológica no se pueden comparar ni por combinación región-subtipo ni por escala de medición uniforme, nombrando qué estudio usó cada escala directamente en la oración.

**5. Discusión — ya estaba bien acotada, sin cambios de fondo.** Repasé Discusión y Conclusión completas: cada afirmación relevante ya incluye la advertencia de que no debe generalizarse más allá de la cohorte que la produjo. No encontré ninguna conclusión que excediera la evidencia disponible.

## 🔎 Quinta ronda de revisión editorial externa (2026-12-15) — simulando revisor de *The Spine Journal*/*European Spine Journal*

Nueva revisión externa, esta vez en tono de revisor exigente de una revista de primer nivel. Encontró varios puntos genuinamente nuevos (no repetidos de rondas anteriores) que corregí:

**Bug real encontrado: colisión de letras de nota al pie entre Tabla 1 y Tabla 2.** La Tabla 1 usaba las notas a-d, y la Tabla 2 **reutilizaba las mismas letras c y d con significados completamente distintos** (c = "equivalencia Magerl/AO" en Tabla 1, pero "complicaciones generales" en Tabla 2; d = "distinción NOS/JBI" en Tabla 1, pero "grado Frankel de Donnarumma" en Tabla 2). Esto podía confundir seriamente a un revisor. Corregido: ahora la Tabla 2 continúa la numeración desde donde termina la Tabla 1 (e, f, g, h, i, j, k), sin colisiones. Revisé y corregí también las 2 referencias cruzadas internas ("see Table 2, footnote d/c") que apuntaban a las letras viejas.

**Hallazgo real verificado contra la fuente: cita 11 (Adegeest) tenía un número de fascículo inventado.** Releí el PDF original — el artículo se publica como "Acta Neurochirurgica (2025) 167:28" (formato de artículo continuo, sin número de fascículo), pero nuestra referencia decía "167(1):28", agregando un "(1)" que no figura en ninguna parte del artículo. Corregido. De paso verifiqué la cita 12 (Fleiderman) contra el registro LILACS — "Rev. chil. ortop. traumatol. 49(2): 71-78, 2008" — coincide exactamente, sin cambios.

**"Dose-like gradient" de Adegeest — observación estadística correcta, corregida.** El reviewer notó que no hay un gradiente progresivo real entre Tipo A (33.1%) y B (35.1%) — la diferencia real está solo entre A/B y C. Cambiado a una descripción más sobria ("similar entre A y B, mayor en C") en vez de "gradiente" en Discusión y Resultados.

**Caveat de Zou/NOS reforzado.** Ya estaba parcialmente aclarado, pero agregué una frase explícita en Resultados diciendo que el puntaje NOS 8/9 de Zou no debe leerse como bajo riesgo de sesgo *para la pregunta real de este review* (si el subtipo AO se asocia con el resultado) — su comparador es entre técnicas quirúrgicas, no entre subtipos AO, así que para esa pregunta específica sigue siendo equivalente a una serie de un solo subtipo.

**Apéndice Suplementario de búsqueda — faltante real, ahora agregado.** El texto de Métodos prometía "Full, reproducible search strings... are provided in the Supplementary Appendix", pero ese apéndice **no existía** en el documento. Agregué una sección nueva al final del manuscrito con las 3 cadenas de búsqueda completas (PubMed, Cochrane CENTRAL, LILACS), tomadas de `search_strategy/search_strategies.md`.

**Reducción de redundancia (punto de "se nota la IA").** El reviewer tiene razón en que Limitaciones repetía, casi palabra por palabra, el mecanismo completo de la discrepancia de Adegeest que ya está en la nota al pie de la Tabla 1. Comprimí el párrafo de Limitaciones (~32% más corto) para que remita a la nota al pie en vez de repetirla entera, sin perder ningún dato. También suavicé 2 frases "editorializantes" señaladas explícitamente por el reviewer ("This scarcity is itself a principal finding...", "This is the most actionable target...").

**Punto ya decidido, no se repite el cambio:** cambiar el título de *Predictive Validity* a *Association* — es la **tercera vez** que una revisión externa independiente sugiere este mismo cambio. Dado que ya es la tercera recurrencia del mismo punto, no lo cambié unilateralmente (el PI ya dijo "dejémoslo así" dos veces), pero vale la pena que el PI lo reconsidere con este dato: 3 revisores independientes coincidieron en lo mismo.

**Puntos del reviewer no implementados, por ser decisión de contenido/alcance, no corrección:** (1) contextualizar la Discusión con estudios excluidos como referencia (son 11 estudios excluidos, citarlos agregaría contenido nuevo, no corregir un error); (2) mejorar la resolución/legibilidad de la Figura 1 (ya se regeneró en la ronda anterior con buena resolución nativa, no identifiqué un problema real de legibilidad al revisarla de nuevo); (3) declaraciones de disponibilidad de datos / aprobación ética / uso de IA — son requisitos específicos de cada revista, se completan recién cuando se elija la revista de destino.

## Próximo paso inmediato

El manuscrito queda congelado en su contenido científico — no hay más cambios de fondo pendientes, salvo la Tabla Suplementaria opcional de riesgo de sesgo por dominio (ver arriba) y la reconsideración del título (3 revisores independientes la sugirieron). Lo único que falta es el **sometimiento**: en cuanto el PI defina la revista elegida (Global Spine Journal u otra), ajustar el formato/estilo a esa revista específica y someter. Avisar cuando esté definida la revista.
