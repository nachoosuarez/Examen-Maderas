# Examen 2025-02 — Resolución

Fuente: `Examenes/Examen-2025-02-Letra.pdf` (3 páginas). No hay solución oficial en el repo para este examen (no existe archivo "Solución" asociado) — no se dispone de contraste directo para ninguna parte.

## Datos generales del examen

**Parte teórica** (35 puntos):
1. Diferencias visibles conífera/frondosa: en el árbol, a nivel macroscópico y microscópico (7 pts)
2. Evaluación de la durabilidad natural y tratamientos protectores para clases de uso 3.1+ (12 pts)
3. Parámetros de las ecuaciones de Johansen y el efecto soga (8 pts)
4. Modos de falla de una unión a corte doble madera-madera-madera con un perno (8 pts)

**Parte práctica** (65 puntos): pórtico plano formado por una viga AB (madera laminada encolada de conífera, GL24h, sección 120×400 mm²) y un pilar doble CD (madera aserrada de frondosa, D18, sección compuesta 2×(60×200) mm², cordones separados 120 mm, separadores con pernos cada 625 mm — sección total inscripta en un rectángulo de 240×200 mm²).

### Esquema estructural (de la figura, pág. 3 de la letra)

- **A** (extremo izquierdo de la viga): apoyo **fijo/articulado** (restringe horizontal y vertical).
- **B** (extremo derecho de la viga): apoyo **móvil/rodillo** (restringe solo vertical).
- **C**: punto sobre la viga AB, a 1.50 m de A (y, por simetría de la figura, a 1.50 m de B — luz total A–B = 3.00 m), donde la cabeza del pilar doble CD se conecta a la viga mediante un **único perno de 16 mm de diámetro** (f_u,k=800 MPa) mostrado en el detalle "ALZADO UNIÓN / PLANTA UNIÓN". Esta unión presenta una **holgura vertical de 0.5 mm**: la viga puede descender hasta 0.5 mm en C sin transmitir esfuerzo al pilar (el pilar no colabora, la viga se comporta como biapoyada A-B); superada esa holgura, el perno empieza a tomar esfuerzo y la estructura pasa a comportarse como **hiperestática** (viga apoyada en A, B y, adicionalmente, sobre el pilar en C).
- **D** (pie del pilar CD): apoyo fijo/articulado en el terreno.
- Altura del pilar C–D: **2.50 m**.

### Cargas

| Carga | Valor | Aplicación | Tipo/duración | Factores de combinación |
|---|---|---|---|---|
| Permanente (q_PP) | 40 kN/m | Distribuida sobre toda la viga AB | Permanente, **γ_inf=0.8** | — |
| Sobrecarga de uso (P_SCU) | 20 kN | Puntual sobre la viga, en C | Media duración | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento (q_v) | 8 kN/m | Distribuida sobre el pilar CD, horizontal | Corta duración | ψ₀=0.6, ψ₁=0.2, ψ₂=0 |

Se desprecia el peso propio de la estructura. Estructura protegida al interior (**Clase de Servicio 1**).

**Nota sobre la holgura y las combinaciones pedidas:** las tres partes prácticas (a, b, c) piden combinaciones cuya acción variable principal es, en dos casos, la sobrecarga de uso (Partes a y b) — que actúa precisamente en el punto C, sobre la viga, en el sentido de cerrar la holgura — y en un caso (Parte c) el viento como principal minimizando las cargas gravitatorias. Corresponde, en cada parte, determinar si la carga vertical neta en C (permanente + sobrecarga, con sus coeficientes de la combinación en cuestión) supera el umbral que cierra la holgura de 0.5 mm y activa el comportamiento hiperestático del pilar, o si —como en la Parte c, que minimiza las cargas gravitatorias— el pilar permanece descargado y la viga se comporta como biapoyada simple A-B. Este análisis se retoma en el desarrollo de cada parte práctica.

---

## Parte teórica

### Pregunta 1 (7 puntos)

**Enunciado:** "Antes de que un experto identifique la especie, se desea determinar si se trata de una conífera o una frondosa. ¿Cuáles son las principales diferencias visibles en el árbol? ¿Y a nivel macroscópico y microscópico?"

**Concepto:** coníferas (gimnospermas, *softwood*) y frondosas (angiospermas, *hardwood*) son los dos grandes grupos botánicos de especies madereras (de ~16 000 especies madereras conocidas, ~2000 comerciales: ~500 coníferas y ~1500 frondosas — boreales, australes y tropicales, S02E01 p.4). La distinción puede hacerse en tres niveles de observación crecientes en detalle, sin necesidad de identificar la especie: en el árbol en pie, en la sección de madera a simple vista/lupa (macroscópico), y al microscopio (microscópico).

**Desarrollo:**

**1) Diferencias visibles en el árbol (en pie, sin cortar)** (S02E01 p.5-8):
- **Hojas:** coníferas presentan hojas **aciculares** (acículas, lineales, tipo "aguja"), generalmente perennes; frondosas presentan **hojas anchas** (laminares), típicamente caducas (se pierden estacionalmente) — de ahí el nombre inglés *deciduous* para frondosas.
- **Órganos reproductivos/semillas:** coníferas son gimnospermas, con semillas desnudas agrupadas en **piñas o conos**; frondosas son angiospermas, con **flores, frutos y semillas** (semilla protegida dentro del fruto).
- **Presencia de resina:** muchas coníferas (p.ej. género *Pinus*) presentan **madera con resina** (canales resiníferos, detectable incluso en el árbol en pie por exudación); las frondosas, en general, son **sin resina** (S02E01 p.8).

**2) Diferencias a nivel macroscópico (sección de madera, a simple vista o lupa)** (S02E01 p.42-47):
- **Anillos de crecimiento — presencia/ausencia de poros (vasos) visibles:** las coníferas no poseen vasos (su tejido es más homogéneo, ver estructura microscópica abajo), por lo que el anillo de crecimiento se percibe solo por el contraste de densidad entre madera de primavera (más clara) y madera de verano (más oscura), con transición **gradual**. Las frondosas sí poseen vasos, visibles a simple vista como poros — según su distribución dentro del anillo se clasifican en:
  - **Anillo poroso:** concentración de vasos de gran diámetro en la madera de primavera (transición abrupta primavera→verano); a mayor anchura del anillo, **mayor** densidad (más proporción de madera de verano, de espesor de pared variable pero mayor densidad relativa).
  - **Anillo difuso:** vasos distribuidos de forma más uniforme en todo el anillo, sin concentración marcada (p.ej. *Eucalyptus globulus*), transición menos marcada entre primavera y verano.
  
  En contraste, en **coníferas** a mayor anchura del anillo de crecimiento, **menor** densidad (mayor proporción relativa de madera de primavera, de pared delgada) — relación de densidad-anchura de anillo **opuesta** a la de las frondosas de anillo poroso.
- **Canales resiníferos:** visibles macroscópicamente en coníferas resinosas (*Pinus*), longitudinales y radiales; ausentes en frondosas.
- **Radios leñosos:** presentes en ambos grupos, pero relativamente más conspicuos en el corte radial de muchas frondosas (p.ej. *Quercus*, robles, con radios anchos característicos) que en la mayoría de las coníferas.

**3) Diferencias a nivel microscópico** (S02E01 p.64-69; ver tema 12 de `RESUMEN_TEORICO.md` para el desarrollo completo de coníferas):
- **Coníferas:** estructura celular **homogénea y simple** — un único tipo celular, la **traqueida** (90-95% del volumen), cumple **ambas** funciones estructurales, sostén **y** conducción de savia, orientada longitudinalmente; se diferencia en traqueidas de madera de primavera (pared delgada, lumen amplio, función conductora) y de madera de verano (pared gruesa, lumen reducido, función de sostén) dentro de cada anillo. El 5-10% restante son **radios leñosos** (traqueidas/parénquima orientado radialmente, función de almacenamiento y de trabazón entre traqueidas longitudinales), y en el género *Pinus* existen además **canales resiníferos** (longitudinales y radiales).
- **Frondosas:** estructura celular **heterogénea y compleja** — a diferencia de las coníferas, las funciones de sostén y conducción están **separadas en dos tipos celulares distintos**: **fibras** (paredes gruesas, lumen reducido, función de sostén mecánico) y **vasos o tráqueas** (elementos de gran diámetro, dispuestos longitudinalmente y comunicados entre sí en toda la altura del árbol, función exclusiva de conducción de savia — son los poros visibles macroscópicamente). También poseen radios leñosos (más desarrollados que en coníferas) y parénquima axial de almacenamiento.
- **Consecuencia para la anisotropía:** en ambos casos, la orientación predominantemente longitudinal de los elementos celulares (traqueidas en coníferas, fibras+vasos en frondosas) es la causa microscópica de que E_L≫E_R>E_T en la madera (comportamiento ortótropo, ver tema 12/13 de `RESUMEN_TEORICO.md`), pero la mayor complejidad/heterogeneidad celular de las frondosas explica por qué su estructura microscópica es más variable entre especies que la de las coníferas.

**Tabla resumen:**

| Nivel | Conífera (gimnosperma, *softwood*) | Frondosa (angiosperma, *hardwood*) |
|---|---|---|
| En el árbol — hojas | Acículas (lineales) | Hojas anchas (laminares) |
| En el árbol — semillas | Piñas/conos (semilla desnuda) | Flores, frutos y semillas |
| En el árbol — resina | Con resina (frecuente, p.ej. *Pinus*) | Sin resina (en general) |
| Macroscópico — vasos/poros | Ausentes (sin vasos) | Presentes (poros visibles), anillo poroso o difuso |
| Macroscópico — densidad vs. anchura de anillo | A mayor anchura, menor densidad | A mayor anchura, mayor densidad (anillo poroso) |
| Macroscópico — canales resiníferos | Presentes en especies resinosas | Ausentes |
| Microscópico — función longitudinal | Traqueidas (90-95%): sostén **y** conducción | Fibras (sostén) y vasos (conducción) **separados** |
| Microscópico — heterogeneidad | Estructura homogénea y simple | Estructura heterogénea y compleja |

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S02E01 - Anatomía y especies (p.4-8 especies y diferencias visibles en el árbol; p.42-47 anillos de crecimiento y estructura macroscópica; p.64-69 estructura microscópica); S01E03 - Contexto nacional (especies principales explotadas en Uruguay); `RESUMEN_TEORICO.md` §12 (estructura microscópica/sub-microscópica y constantes elásticas ortótropas, desarrollo previo centrado en coníferas).

---

### Pregunta 2 (12 puntos)

**Enunciado:** "Una vez identificada la especie, ¿cómo se evalúa su durabilidad? Si su durabilidad natural no es suficiente para su uso al exterior, ¿qué tratamientos podrían aplicarse para permitir su uso en clases de uso 3.1 y superiores? ¿Qué aspectos deben considerarse para aplicar estos tratamientos?"

**Concepto:** la evaluación de durabilidad y la eventual necesidad de tratamiento protector se resuelven mediante un procedimiento en cadena (S05E02 p.28): (1) se determina la **clase de uso** exigida por el destino de la pieza (función del riesgo de humectación, independiente de la especie, EN 335); (2) se compara contra la **durabilidad natural** de la especie (EN 350-2, propiedad intrínseca del material); (3) si la durabilidad natural no alcanza, se evalúa la **impregnabilidad** de la especie (EN 350-2, capacidad de penetración de un tratamiento); (4) según el resultado, se aplica un **tratamiento protector** con el nivel de penetración exigido por la clase de uso (CTE-SE-M).

**Desarrollo:**

**1) Evaluación de la durabilidad — ¿cómo se mide y contra qué se compara?**

- **Clase de uso** (EN 335:2013, S05E02 p.6-13): clasifica el **destino/exposición** de la pieza en servicio (no la especie), en función del grado de humedad que puede alcanzar y del riesgo de ataque biótico asociado: **CU1** (interior, sin exposición, CH<20%, ataque de hongos insignificante), **CU2** (bajo cubierta, humectación ocasional posible, CH puede superar 20% localmente), **CU3.1** (exterior, sin contacto con el suelo, la madera no permanece húmeda tiempos prolongados y el agua no se acumula — protección por diseño/orientación adecuada para evacuar o secar rápido), **CU3.2** (exterior, sin contacto con el suelo, pero la madera SÍ permanece húmeda tiempos prolongados y el agua se acumula — sin diseño que evacúe el agua), **CU4** (contacto con el suelo o agua dulce), **CU5** (contacto con agua salada, incluye ataque de xilófagos marinos: *Limnoria*, *Teredo*, *Pholads*).
- **Durabilidad natural** (EN 350-2, S05E02 p.30-38): resistencia intrínseca de la madera de **duramen** a hongos, insectos y xilófagos marinos, clasificada en 5 clases (1=muy durable a 5=no durable) frente a hongos, y en escalas de sensibilidad frente a insectos/termitas y xilófagos marinos. **La madera de albura de cualquier especie se considera siempre Clase 5 (no durable) frente a hongos y siempre atacable frente a insectos/termitas/xilófagos marinos** — la durabilidad natural favorable, cuando existe, es una propiedad exclusiva del duramen.
- **Caso de las especies uruguayas (S05E02 p.37, 39):** no existen datos de durabilidad natural de *P. taeda*/*P. elliottii* de procedencia uruguaya; por asignación desde EN 350-2 (procedencia Centro/Norteamérica), estas coníferas **no presentan durabilidad natural frente a hongos y son sensibles a insectos**. Además, la madera utilizada en Uruguay proviene de ejemplares **jóvenes que no llegan a formar duramen** → debe considerarse en la práctica como si fuera toda **albura**: no durable frente a hongos, sensible a insectos. (*E. grandis* tiene algo más de dato local — Böthig et al. 2008 — con madera adulta/de transición "durable" frente a *G. trabeum* pero madera juvenil solo "moderadamente durable", y "moderada a seriamente atacable" por termitas en ambos casos.)
- **Conclusión práctica:** dado que ninguna de las especies estructurales uruguayas tiene durabilidad natural garantizada, **en la práctica siempre debe evaluarse la necesidad de tratamiento** para cualquier uso con exposición a humedad (CU≥2, y en particular CU3.1 en adelante), salvo que se emplee exclusivamente en interior seco (CU1).

**2) Si la durabilidad natural no alcanza — ¿la especie admite tratamiento? (impregnabilidad, EN 350-2, S05E02 p.42-44)**

La **impregnabilidad** es la capacidad de una especie/pieza a la penetración de un líquido protector, clasificada en escala (1=impregnable a 4=no impregnable, escala típica de duramen). **La albura es, en general, impregnable** en la mayoría de las especies (incluidas las uruguayas: al no formar duramen, su madera —toda ella equivalente a albura— es impregnable), lo que hace viable el tratamiento en profundidad como solución para compensar la durabilidad natural insuficiente.

**3) Tratamientos aplicables para permitir el uso en CU3.1 y superiores (S05E04)**

El CTE-SE-M exige, según la clase de uso, un **nivel de penetración (NP)** creciente del tratamiento (S05E02 p.51-57): NP1 (superficial, CU1-CU2) → **NP2 (penetración media, profundidad≥3mm, CU3.1)** → NP3 (media, ≥6mm, CU3.2) → NP5 (profunda, total en albura, CU4) → NP6 (profunda, total en albura + 6mm en duramen, CU5). Es decir, **a partir de CU3.1 ya no alcanza con protección superficial** (NP1): se exige penetración en profundidad. Opciones (S05E04 p.3-29):

- **Protección superficial (recubrimientos — pinturas, barnices, lasures, aceites):** solo logra NP1 (penetración superficial). **Insuficiente por sí sola desde CU3.1 en adelante** (aunque puede combinarse como capa final decorativa/complementaria sobre una pieza ya impregnada en profundidad). El barniz a poro abierto (más adecuado en clases de servicio 2-3, admite tratamientos insecticida/fungicida asociados, se adapta a los movimientos higroscópicos de la madera) se distingue del barniz a poro cerrado (superficie lisa, sin tratamiento protector propio) y del lasur (acabado semi-transparente).
- **Protección en profundidad — impregnación** (la opción que sí logra NP2 y superiores, necesaria para CU3.1+): introducción a presión de un producto biocida formulado según el destino final: interior (boratos, insecticidas — nivel de exigencia menor), **exterior expuesta —el caso típico de CU3.1/3.2— (amonio cuaternario de cobre ACQ; cromo-cobre-boro CCB; bis-(N-ciclohexildiazeniumdioxil)-cobre Cu-HDO)**, contacto con el suelo (creosota; cromo-cobre-arsénico CCA, CU4), contacto con agua marina (creosota; CCA, CU5).
- **Modificación de la madera (alternativa sin biocidas, actúa a nivel celular sobre celulosa/hemicelulosa/lignina):**
  - **Modificación térmica** (ThermoWood® 100-230°C vapor+agua; PlatoWood® 160-190°C vapor; RetiWood® 200-240°C nitrógeno; Bois Perdure® 200-240°C vapor; OHT® 180-200°C aceite vegetal): mejora durabilidad, reduce higroscopia y mejora estabilidad dimensional, proceso relativamente simple — pero **disminuye las propiedades mecánicas**, oscurece la madera, reduce resistencia a la abrasión y aumenta tendencia a fendas/rajaduras (desventaja relevante para uso **estructural**, no solo decorativo).
  - **Modificación química — acetilación:** satura la pared celular con anhídrido acético, reemplazando grupos hidroxilo libres de celulosa/hemicelulosa; los hongos xilófagos "mueren de hambre" (no reconocen el sustrato modificado) → mejora durabilidad y estabilidad dimensional, sin ser en sí un biocida.
  - **Modificación química — furfurilación:** tratamiento con alcohol furfurílico (derivado no biocida de subproductos agrícolas); confiere resistencia a hongos e insectos, reduce la higroscopia, mejora estabilidad dimensional y aumenta la dureza (además oscurece la madera).

**4) Aspectos a considerar al aplicar estos tratamientos**

- **Impregnabilidad real de la pieza:** el tratamiento en profundidad exige que la especie/parte de la pieza (duramen vs. albura) sea impregnable; en especies de duramen poco impregnable puede no lograrse la penetración NP exigida sin medidas adicionales (p.ej. incisión), mientras que las especies uruguayas (esencialmente todo albura por su juventud) son favorables a este respecto.
- **Nivel de penetración y retención exigidos según la clase de uso de destino** (NP2 mínimo para CU3.1, creciente para 3.2/4/5) — el tratamiento debe verificarse (penetración en mm/%, retención en kg/m³) y no solo aplicarse.
- **Compatibilidad con el proceso constructivo, en particular en madera laminada encolada (S05E02 p.59-61):** el momento de aplicación del tratamiento varía según la clase de uso — en CU2 se protege la pieza terminada (después de cepillado, mecanizado de aristas y taladros, para no dejar puntos sin proteger); en **CU3.1 se puede proteger la pieza terminada o las láminas antes de encolar**; en CU3.2/CU4 debe protegerse **sobre las láminas antes de encolar**, y el producto debe ser **compatible con el proceso de encolado** (no interferir con la adhesión).
- **Restricciones normativas/ambientales de los biocidas:** varias formulaciones históricamente usadas (pentaclorofenato de sodio, creosota, CCA/cromo, quinolato y naftenato de cobre, ácido/óxido bórico) están **restringidas o prohibidas** en distintas jurisdicciones y fechas (Directivas Europeas 1998/8/CE y 2003/2/CE, REACH 2006/12, restricciones similares en EEUU/Japón) — debe verificarse qué formulación está permitida en el país/uso previsto.
- **Compromiso con las propiedades mecánicas:** en particular la modificación térmica mejora durabilidad y estabilidad dimensional pero **reduce resistencia mecánica** — debe evaluarse si el elemento es estructural (donde ese compromiso puede ser inaceptable) o de uso no estructural/decorativo.
- **Complementariedad con la protección por diseño (S05E03):** el tratamiento químico/térmico no sustituye al buen diseño constructivo — se recomienda, en paralelo, evitar la retención de agua en uniones expuestas al exterior, separar los pilares del suelo (≥20 cm, con barrera anti-humedad) y las vigas de los muros (≥15 mm, con ventilación), y elegir revestimientos/aceros en uniones según la clase de servicio (CTE-SE-M/EC5) — la durabilidad en servicio depende de la combinación de tratamiento **y** diseño, no de uno solo.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S05E01 - Agentes que degradan la madera (contexto de agentes bióticos: hongos, insectos, xilófagos marinos); S05E02 - Clases de uso, durabilidad e impregnabilidad (p.6-13 clases de uso EN 335; p.28 diagrama de decisión; p.30-38 durabilidad natural EN 350-2 y casos uruguayos; p.42-44 impregnabilidad EN 350-2; p.51-57 niveles de penetración NP1-NP6 CTE-SE-M; p.59-61 protección de MLE según etapa del proceso); S05E03 - Protección por diseño (uniones exteriores evitando retención de agua; apoyos de pilares ≥20cm del suelo con barrera anti-humedad; encuentros viga-muro ≥15mm con ventilación); S05E04 - Tratamientos protectores (protección superficial, en profundidad, modificación térmica y química).

---
