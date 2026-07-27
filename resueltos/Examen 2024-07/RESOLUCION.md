# Examen 2024-07 — Resolución

Fuente: `Examenes/Examen-2024-07-Letra.pdf` (2 páginas, 1 figura en página 2: esquema de la estructura + detalle de la unión con perno). No hay solución oficial en el repo para este examen (no existe archivo "Solución" asociado) — no se dispone de contraste directo para ninguna parte.

## Datos generales del examen

**Parte teórica** (35 puntos): contexto de una estructura de madera **aserrada** expuesta a la intemperie, con todos los elementos separados del suelo y detalles constructivos diseñados para evitar que el agua permanezca en contacto prolongado con la madera (enunciado común a las 4 preguntas).

1. ¿Qué son las clases de uso y de servicio? ¿A qué clase de uso y de servicio pertenece la estructura descrita? (5 pts)
2. Especie de madera aserrada nacional recomendada; ¿tratamiento protector? (12 pts)
3. Además de la durabilidad, ¿qué otros aspectos estructurales se ven afectados por el contenido de humedad? (9 pts)
4. ¿Cómo se incorpora en el cálculo estructural el efecto del contenido de humedad en esos aspectos? (9 pts)

**Parte práctica** (65 puntos): pórtico plano **triarticulado en escuadra** (no es un arco de dos aguas como en `resueltos/Examen 2024-12/RESOLUCION.md`, sino un pórtico en "L": pilar **AB vertical** + viga **BC horizontal**, unidos en ángulo recto), de madera de conífera, **MLE GL24h**.

### Esquema estructural (figura, pág. 2 de la letra — verificada con Python/PyMuPDF, recortes ampliados de los símbolos de apoyo)

- **A** (pie del pilar): apoyo **fijo/articulado** sobre el terreno (símbolo círculo+triángulo rayado).
- **B** (cabeza del pilar = arranque de la viga): **rótula** (círculo sin apoyo a tierra) — la tercera articulación que hace al pórtico **isostático**.
- **C** (extremo de la viga): apoyo **fijo/articulado** sobre el terreno (mismo símbolo que A), a la misma altura que B.
- **L = 3.00 m**: longitud horizontal de la viga BC (y separación horizontal entre A y C).
- **H = 3.00 m**: altura del pilar AB (y de C sobre el nivel de A).
- Geometría: A=(0,0); B=(0,H)=(0,3); C=(L,H)=(3,3). AB es **vertical**, BC es **horizontal**, se cruzan en ángulo recto en B.
- **Isostaticidad:** 2 barras, apoyos fijos en A y C (2 reacciones c/u = 4 incógnitas) + rótula interna en B (1 condición, M_B=0) + 3 ecuaciones de equilibrio global = 4 ecuaciones → determinado (mismo razonamiento que en 2024-12, pero geometría en escuadra en vez de dos aguas).

### Secciones

- **Pilar AB**: MLE GL24h, sección **doble rectangular compuesta**, 220×100 mm² total, formada por **2 cordones de 60×100 mm²** separados 100 mm entre sí (sección tipo "I" o doble cordón con separadores, ver S07E04 Anexo F — igual tipología que `resueltos/Examen 2025-02/RESOLUCION.md`, Parte b, a verificar el detalle de conexión de los cordones cuando se resuelva la Parte a/b práctica).
- **Viga BC**: MLE GL24h, sección rectangular simple **100×200 mm²**.

### Cargas

| Carga | Valor | Aplicación | Tipo/duración | Factores de combinación |
|---|---|---|---|---|
| Viento (P_v) | 20 kN, puntual | Horizontal, sobre el pilar AB, a 1.50 m de altura desde A (=H/2, punto medio de AB) | **Instantánea** | ψ₀=0.6, ψ₁=0.5, ψ₂=0 |
| Permanente (q_CP) | 1.5 kN/m, distribuida | Sobre toda la viga BC | Permanente | — |
| Sobrecarga de uso (q_SCU) | 1.0 kN/m, distribuida | Sobre toda la viga BC | **Media duración** | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |

A diferencia de 2024-12 (carga distribuida en ambas barras) y de 2025-02, aquí **cada barra recibe un tipo de carga distinto y exclusivo**: el pilar AB solo recibe el viento (puntual, horizontal), la viga BC solo recibe las cargas gravitatorias (distribuidas, verticales) — no hay superposición de cargas en una misma barra.

### Unión (Parte c)

Pilar doble (dos cordones de 60×100) y viga conectados mediante **un único perno** de **d=12 mm**, acero **f_u,k=1000 MPa**. Ver "ALZADO UNIÓN" y "PLANTA UNIÓN" en la figura: el perno atraviesa los dos cordones del pilar (a un lado y otro del alma/hueco central) y la viga queda entre ambos, en doble cortadura — a confirmar el detalle exacto (espesores de cada plano de corte) al resolver la Parte c.

**Partes prácticas:**
- **Parte a** (25 pts): flexo-compresión con inestabilidad de la viga BC, combinación accidental de incendio (viento principal, SCU concomitante); viga arriostrada ante pandeo lateral en todo el largo; expuesta al fuego en ambas caras laterales y en el canto inferior, t=30 min.
- **Parte b** (15 pts): deflexión total vertical cuasipermanente (CTE) del punto medio de BC; verificar límite de apariencia.
- **Parte c** (25 pts): comprobación de la unión con perno (despreciando efecto soga), combinación con SCU como acción principal y viento como concomitante.

*(Examen resuelto en su totalidad: 4/4 preguntas teóricas + Parte a + Parte b + Parte c. Ver "ESTADO: COMPLETO" al final del documento.)*

---

## Parte teórica

### Pregunta 1 (5 puntos)

**Enunciado:** "¿Qué son las clases de uso y de servicio? ¿A qué clase de uso y de servicio pertenece la estructura descrita?" (Estructura: madera aserrada, expuesta a la intemperie, todos los elementos separados del suelo, detalles constructivos diseñados para evitar que el agua permanezca en contacto prolongado con la madera.)

**Concepto:** son dos clasificaciones **distintas pero relacionadas**, ambas función del contenido de humedad que alcanza la madera en servicio, pero con objetivos diferentes: la **clase de uso** (EN 335) clasifica el **riesgo biótico** (ataque de hongos/insectos) de una pieza según su exposición, y determina qué durabilidad natural o tratamiento protector necesita (S05E02); la **clase de servicio** (EN 1995-1-1/EC5) clasifica el **ambiente higrotérmico** de la estructura, y determina qué valores de cálculo usar (k_mod, k_def) para las propiedades **mecánicas** de la madera (S02E03, S07E01). Para la estructura descrita (exterior, sin contacto con el suelo, diseñada para no acumular agua) corresponde **Clase de Uso 3.1** y, por la Tabla A.1 de correspondencia EN 1995-1-1/EN 335, **Clase de Servicio 3**.

**Desarrollo:**

**1) Clase de servicio — definición (S02E03 p.66, EN 1995-1-1 §2.3.1.3, imagen verificada):**

Las clases de servicio "se definen para asignar los valores resistentes y para el cálculo de deformaciones bajo unas condiciones ambientales determinadas" — son una clasificación del **ambiente en el que trabaja la estructura terminada** (temperatura y humedad relativa del aire), de la que se deriva el **contenido de humedad de equilibrio higroscópico (H.E.H.)** que alcanzará la madera:

| Clase de servicio | Condición ambiental | H.E.H. de la madera |
|---|---|---|
| **CS1** | T=20±2°C; H.R.>65% solo unas pocas semanas al año | ≈12% |
| **CS2** | T=20±2°C; H.R.>85% solo unas pocas semanas al año | ≈16% |
| **CS3** | H.R.>85% habitualmente (no solo unas semanas) | >20% |

Esta clasificación (S07E01 p.9, imagen verificada) es uno de los dos parámetros de entrada de **k_mod** (el otro es la duración de la carga, ver Pregunta 4) en la fórmula general de valores de cálculo del EC5:

X_d = k_mod·(X_k·k_h/γ_M)·k_sys

y también determina **k_def** (Tabla 3.2 EC5, `TABLAS.md`), el factor de deformación diferida usado en ELS (S08E01).

**2) Clase de uso — definición (S05E02 p.6, EN 335:2013, imagen verificada):**

"El concepto de clase de uso está relacionado con la **probabilidad de que un elemento estructural sufra ataques por agentes bióticos** [hongos, insectos, xilófagos marinos], y principalmente es función del **grado de humedad** que llegue a alcanzar durante su vida de servicio." Es una clasificación de **exposición/riesgo biológico**, no de propiedades mecánicas — sus 6 categorías (CU1 a CU5, con CU3 dividida en 3.1/3.2) se definen según el destino constructivo de la pieza (interior/exterior, contacto con el suelo o agua) y determinan, junto con la durabilidad natural de la especie, si se necesita tratamiento protector y con qué nivel de penetración (ver `RESUMEN_TEORICO.md` §18 y Pregunta 2 de este mismo examen).

**3) Relación entre ambas clasificaciones (S05E02 p.14-15, EN 1995-1-1 Tabla A.1, imagen verificada):**

Aunque conceptualmente distintas (una es mecánica, la otra es biológica), ambas derivan del mismo dato físico de fondo —el contenido de humedad que alcanza la madera— por lo que la norma establece una tabla de correspondencia **orientativa** (no biunívoca: una misma clase de servicio puede admitir más de una clase de uso posible):

| Clase de servicio (EN 1995-1-1) | Clase de uso posible correspondiente (EN 335:2012) |
|---|---|
| CS1 | CU1 |
| CS2 | CU1; o CU2 si hay humectación ocasional (p.ej. condensación) |
| CS3 | CU2; o CU3 (o superior) si la pieza se usa en exterior |

**4) Clasificación de la estructura del enunciado:**

La estructura es "de madera aserrada expuesta a la intemperie [...] todos los elementos de madera están separados del suelo y los detalles constructivos están diseñados para evitar que el agua permanezca en contacto prolongado con la madera" — comparando literalmente contra las definiciones de S05E02 p.10 (Clase de Uso 3.1, imagen verificada): "la madera no permanece húmeda durante largos periodos de tiempo y el agua no se acumula [...] protección por diseño u orientación de los componentes para evacuar el agua o para secar rápidamente" — coincide exactamente con la descripción del enunciado. Se descarta CU3.2 (que exige lo contrario: "el agua se acumula, los componentes no están diseñados [...] para evacuar el agua", S05E02 p.11) y se descarta CU4 (no hay contacto con el suelo, dato explícito del enunciado).

**→ Clase de Uso: CU3.1** (exterior, sin contacto con el suelo, sin acumulación de agua).

Por la Tabla A.1 de correspondencia (punto 3): CU3 "o superior si se usa exteriormente" corresponde a **CS3** — y, en sentido inverso, CS3 es la única clase de servicio cuya clase de uso posible incluye CU3 en la tabla (CS1→CU1, CS2→CU1/CU2, CS3→CU2/CU3+). Es coherente además con el criterio físico de fondo: una pieza exterior sin protección de cubierta está sometida a lluvia directa y HR ambiente alta de forma recurrente (no solo "unas pocas semanas al año" como en CS1/CS2) → H.E.H.>20%, definición de CS3 (punto 1).

**→ Clase de Servicio: CS3.**

**Resultado final: la estructura pertenece a la Clase de Uso 3.1 y a la Clase de Servicio 3.**

Esta clasificación condiciona todo el resto del examen: los valores de cálculo de la Parte práctica deberán usar **k_mod y k_def de Clase de Servicio 3** (`TABLAS.md`, valores más desfavorables que CS1/CS2 — p.ej. k_mod,instantáneo=0.90 en vez de 1.10 para MLE, ver Pregunta 4), y la Pregunta 2 deberá evaluar el tratamiento protector exigido para CU3.1 (nivel de penetración NP2, `TABLAS.md` §"Clases de uso...").

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S02E03 - Propiedades mecánicas (p.66 definición de clase de servicio —T/H.R./H.E.H. por clase—, imagen verificada); S05E02 - Clases de uso, durabilidad e impregnabilidad (p.6 definición de clase de uso, imagen verificada; p.10 Clase de Uso 3.1, imagen verificada; p.11 Clase de Uso 3.2, imagen verificada; p.14-15 Tabla A.1 EN 1995-1-1/EN 335, correspondencia clases de servicio vs. clases de uso, imagen verificada); S07E01 - Flexión simple y tracción-compresión paralela a la fibra (p.6 fórmula general X_d=k_mod·(X_k·k_h/γ_M)·k_sys; p.9 Tabla 3.1 EC5 k_mod por clase de servicio y duración de carga, imagen verificada); `TABLAS.md` §"EC5 — Tabla 3.1: valores de k_mod" y §"Clases de uso, durabilidad natural e impregnabilidad".

---

### Pregunta 2 (12 puntos)

**Enunciado:** "Suponiendo que la estructura se construya con madera aserrada de origen nacional, ¿qué especie recomendaría utilizar? ¿Sugeriría algún tratamiento protector para la madera? De ser afirmativo, especifique y desarrolle."

**Concepto:** la elección de especie para madera aserrada **estructural** de origen nacional no es solo una cuestión de propiedades mecánicas de la madera en sí, sino de qué especie cuenta efectivamente con **clasificación estructural normalizada y certificada** en Uruguay (S01E03 p.17) — con esa especie ya elegida, la necesidad de tratamiento protector se decide comparando la clase de uso de la estructura (CU3.1, determinada en la Pregunta 1) contra la durabilidad natural de esa especie (EN 350-2, procedimiento en cadena de `RESUMEN_TEORICO.md` §18).

**Desarrollo:**

**1) Especie recomendada — pino (*P. taeda*/*P. elliottii*) (S01E03 p.16-17, imagen verificada):**

Uruguay depende casi exclusivamente de plantaciones forestales de rápido crecimiento —pino y eucalipto, Ley Forestal N.º 15.939 (1987)— con más del 70% certificado FSC/ISO14001: *E. globulus* (38%), *E. grandis* (24%), *P. taeda* (20%), *P. elliottii* (5%). Sin embargo, para **madera aserrada** (no para productos de ingeniería), el mercado nacional solo ofrece **certificación de calidad estructural para la madera de pino** (p.ej. Arboreal, bajo UNIT 1261:2018) — **la madera aserrada de eucalipto se comercializa sin certificación de calidad estructural** en el país, aunque exista una norma de clasificación visual específica para ella (UNIT 1262). Es decir: aunque el eucalipto (*E. grandis* en particular) tiene mejores indicadores de durabilidad natural que el pino (ver punto 2), **no es la opción recomendable para madera aserrada estructural nacional hoy**, porque no hay garantía normativa/certificada de que una pieza dada cumpla la clase resistente asumida en el cálculo — un punto crítico para cualquier verificación de EM, que parte siempre de un valor característico de tabla (EN 338, vía UNIT 1261) asociado a una clasificación visual certificada.

**→ Especie recomendada: pino (*Pinus taeda* o *Pinus elliottii*), clasificado visualmente según UNIT 1261:2018** (ver `RESUMEN_TEORICO.md` §1), asignado a clase resistente **C14** (calidad EC1) o **C18/C22** aprox. (calidad EC0, según la correlación de la norma) — la calidad exacta depende del rendimiento de aserrío y clasificación de cada partida, pero el punto central de la respuesta es la disponibilidad de **certificación estructural**, no la clase resistente numérica en sí.

**2) ¿Necesita tratamiento protector? — SÍ (evaluación en cadena, S05E02 p.28, `RESUMEN_TEORICO.md` §18):**

- **Clase de uso de destino:** CU3.1 (Pregunta 1) — exterior, sin contacto con el suelo, sin acumulación de agua.
- **Durabilidad natural del pino nacional (EN 350-2, por asignación desde procedencia centro/norteamericana, sin ensayo local, S05E02 p.37):** **no durable** frente a hongos, **sensible** a insectos. Además, las plantaciones uruguayas son de **ejemplares jóvenes que no llegan a formar duramen** — la pieza aserrada se comporta en la práctica **toda como albura** (Clase 5/no durable frente a hongos, siempre atacable frente a insectos, por definición — ver `RESUMEN_TEORICO.md` §18).
- **Conclusión:** la durabilidad natural del pino **no alcanza** para CU3.1 (que exige, como mínimo, cierta resistencia a humectación intermitente exterior) → **se requiere tratamiento protector**.

**3) Impregnabilidad — ¿la especie admite el tratamiento? SÍ (EN 350-2, S05E02 p.42-44):**

La albura es, en general, impregnable en la mayoría de las especies, y el pino nacional —al no formar duramen— es efectivamente toda albura: **impregnable**, lo que hace viable el tratamiento en profundidad.

**4) Tratamiento recomendado — impregnación en profundidad, nivel NP2 (CTE-SE-M, S05E02 p.51-57, `TABLAS.md`):**

Para CU3.1 se exige un nivel de penetración **NP2** (penetración media, ≥3 mm) — insuficiente la protección meramente superficial (NP1: pinturas, barnices, lasures), que solo alcanza para CU1-CU2. Se recomienda **impregnación a presión** con una formulación apta para exterior expuesto sin contacto con el suelo (S05E04 p.12-13): **amonio cuaternario de cobre (ACQ)**, **cromo-cobre-boro (CCB)**, o **Cu-HDO** — no corresponde creosota ni CCA (reservadas a CU4/CU5, contacto con suelo/agua, y además restringidas normativamente en varias jurisdicciones: Directivas UE 1998/8/CE, 2003/2/CE, REACH).

**5) Aspectos adicionales a considerar (S05E02 p.59-61, S05E03):**

- **Momento de aplicación:** al ser madera aserrada simple (no MLE), el tratamiento se aplica sobre la **pieza terminada** (tras el mecanizado de aristas, cortes y taladros de las uniones — no dejar puntos sin proteger).
- **Complementariedad con protección por diseño (S05E03):** el enunciado ya indica que "los detalles constructivos están diseñados para evitar que el agua permanezca en contacto prolongado con la madera" (lo que de hecho define la CU3.1, Pregunta 1) — esto reduce el riesgo pero **no sustituye** el tratamiento químico; ambas medidas son complementarias, no alternativas.
- **Alternativa sin biocidas (mencionable, no la recomendación principal):** modificación térmica o química (acetilación/furfurilación) mejorarían durabilidad sin biocidas, pero la modificación térmica **reduce resistencia mecánica** — poco adecuada para un elemento estructural como el pilar/viga de la Parte práctica; se prioriza la impregnación química convencional (NP2) como solución estándar y de menor compromiso mecánico.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S01E03 - Contexto nacional (p.16 especies forestales y superficie plantada, imagen verificada; p.17 "Madera aserrada: madera de pino con certificación de calidad estructural (Arboreal); madera de eucalipto sin certificación de calidad estructural", imagen verificada); S05E02 - Clases de uso, durabilidad e impregnabilidad (p.28 diagrama de decisión; p.37 durabilidad/sensibilidad de *P. taeda*/*P. elliottii*; p.42-44 impregnabilidad; p.51-57 niveles de penetración NP1-NP6; p.59-61 momento de aplicación del tratamiento); S05E04 - Tratamientos protectores (formulaciones por destino; modificación térmica/química); Pregunta 1 de esta misma resolución (clasificación CU3.1); `RESUMEN_TEORICO.md` §18 (desarrollo conceptual completo, ya aplicado en `resueltos/Examen 2025-02/RESOLUCION.md`, Pregunta 2).

---

### Pregunta 3 (9 puntos)

**Enunciado:** "Además de la durabilidad, ¿qué otros aspectos estructurales se ven afectados por el contenido de humedad en la madera?"

**Concepto:** por debajo del punto de saturación de las fibras (PSF≈30%), el contenido de humedad (CH) de la madera afecta simultáneamente dos aspectos de interés estructural, además de la durabilidad (biótica): la **resistencia mecánica y la rigidez** (con distinta sensibilidad según la propiedad y el modo de esfuerzo) y la **estabilidad dimensional** (hinchazón/merma, anisótropa según la dirección) — ambos, a diferencia de la durabilidad, son fenómenos **físico-mecánicos** intrínsecos a la madera como material, no una interacción con agentes bióticos externos.

**Desarrollo:**

**1) Resistencia mecánica y módulo de elasticidad (S02E03 p.65, imagen verificada):**

"Para contenido de humedad < 30% = P.S.F.": a mayor contenido de humedad de la madera, **disminuyen tanto la resistencia como el módulo de elasticidad** — y viceversa, madera más seca (hasta CH=0%) es más resistente y más rígida. Esta sensibilidad **no es uniforme entre propiedades**:

| Propiedad mecánica | Sensibilidad al contenido de humedad |
|---|---|
| Resistencia a **compresión paralela** | **Muy sensible** al contenido de humedad |
| Resistencia a **tracción paralela** | Poca influencia — en madera con muchos defectos (nudos, etc.), la resistencia ya está gobernada por las singularidades, no tanto por el CH |
| Resistencia a **flexión** | Poca influencia **en los valores característicos** (aunque interviene en el ensayo, el efecto queda diluido frente a la variabilidad natural que domina el percentil 5%) |

Los propios ensayos normalizados para determinar las propiedades mecánicas (EN 408, ver `RESUMEN_TEORICO.md` §3) se realizan en condiciones controladas de **20±2°C y 65±5%HR** (H.E.H.≈12% en coníferas) precisamente para poder comparar resultados entre laboratorios/ensayos sin la interferencia de esta sensibilidad al CH — de ahí que los valores característicos de tabla (EN 338/EN 14080) estén referidos, por convención, a **CH=12%** (ver tema 14).

**2) Estabilidad dimensional — hinchazón y merma (S02E02 p.27-33, imagen verificada):**

Por debajo del PSF, la madera es un material **higroscópico**: sus dimensiones cambian con el contenido de humedad ambiental — **hinchazón** (aumento de dimensiones) si sube el CH, **merma o contracción** (disminución) si baja, hasta CH=0% (madera anhidra). Es un fenómeno **anisótropo** (distinta magnitud según la dirección respecto a la fibra: tangencial > radial ≫ axial/longitudinal — ver anatomía de la madera, disposición de fibras y radios leñosos), cuantificado mediante el **coeficiente de contracción volumétrica** C_v=(V_s−V_0)/V_0×100 y los coeficientes de contracción radial/tangencial (ver `RESUMEN EXAMEN/Formulario/FORMULARIO.md` si se agrega fórmula en un examen futuro que la requiera para el cálculo).

**Relevancia estructural** (no solo un fenómeno físico aislado): los cambios dimensionales cíclicos por variación de humedad ambiental, en un elemento **restringido** (p.ej. por una unión rígida, o por estar encolado a otras láminas con distinto CH — ver ensayo de delaminación, `RESUMEN_TEORICO.md` §24), inducen **tensiones internas** que pueden provocar fendas, alabeos, o —en el caso particular de la MLE— delaminación en la línea de cola. En piezas de gran escuadría o de sección compuesta, la merma diferencial entre caras puede además afectar el ajuste geométrico de las uniones (holguras, como en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte a) a lo largo de la vida útil de la estructura.

**Resumen — tres aspectos afectados por el CH (uno biótico, dos físico-mecánicos):**

| Aspecto | Efecto de ↑CH (hasta PSF) | Referencia |
|---|---|---|
| Durabilidad (biótica) | ↑ riesgo de ataque de hongos/insectos (Pregunta 2) | S05E02 |
| Resistencia y rigidez | ↓ resistencia (esp. compresión ∥) y ↓ E | S02E03 p.65 |
| Estabilidad dimensional | Hinchazón (anisótropa); ↓CH → merma/contracción | S02E02 p.27-33 |

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S02E02 - Propiedades físicas (p.15-25 higroscopia y contenido de humedad de equilibrio; p.27 estabilidad dimensional, hinchazón/merma, PSF=30%, imagen verificada; p.31-32 coeficientes de contracción volumétrica/radial/tangencial); S02E03 - Propiedades mecánicas (p.65 efecto del CH<PSF en resistencia y E, sensibilidad diferenciada por propiedad, imagen verificada); S03E04 - Madera laminada encolada 2 (contexto del ensayo de delaminación como consecuencia de tensiones por gradiente de humedad, `RESUMEN_TEORICO.md` §24); `RESUMEN_TEORICO.md` §14 (contenido de humedad, métodos de medición, ya enriquecido con este examen).

---

### Pregunta 4 (9 puntos)

**Enunciado:** "¿Cómo se incorpora en el cálculo estructural el efecto del contenido de humedad en los aspectos estructurales mencionados?"

**Concepto:** el efecto del contenido de humedad (CH) se incorpora al cálculo de dos formas complementarias y en dos etapas distintas del proceso: (1) **normalizando** los valores característicos de tabla a una referencia fija (CH=12%, EN 384), de modo que la comparación entre especies/clases resistentes sea consistente; y (2) **corrigiendo** esos valores de tabla, mediante los coeficientes de la Clase de Servicio (Pregunta 1) — **k_mod** para resistencia (ELU) y **k_def** para deformación diferida (ELS) — a la condición higrotérmica real de la estructura en servicio, que en general no es CH=12%.

**Desarrollo:**

**1) Los valores característicos de tabla ya están referidos a CH=12% (EN 384, tema 14):**

Los ensayos normalizados que producen f_m,k, E_0, ρ_k, etc. (EN 408) se realizan a 20±2°C/65±5%HR → H.E.H.≈12% en coníferas — por lo que las tablas de clases resistentes (EN 338 madera aserrada, EN 14080 MLE, ver `TABLAS.md`) son directamente comparables entre sí porque **todas** están normalizadas a esa misma referencia. Este primer paso es una convención de caracterización del material, no todavía una corrección de cálculo.

**2) Corrección de resistencia — k_mod (S07E01 p.6, 9; Pregunta 1 de esta resolución):**

La fórmula general de valor de cálculo del EC5 (S07E01 p.6):

X_d = k_mod·(X_k·k_h/γ_M)·k_sys

incorpora **k_mod** ("factor de modificación que tiene en cuenta el efecto de la duración de la carga **y del contenido de humedad**") como reductor del valor característico X_k. El contenido de humedad entra a través de la **Clase de Servicio** (S07E01 p.9, Tabla 3.1 EC5, `TABLAS.md` §"EC5 — Tabla 3.1"): a mayor clase de servicio (mayor H.E.H. esperado en servicio, Pregunta 1), **menor k_mod** para una misma duración de carga — p.ej. para MLE en corta duración: k_mod=0.90 en CS1/CS2 mismo valor, pero **0.70 en CS3** (más penalizado); en instantánea: 1.10 en CS1/CS2 vs. **0.90 en CS3**. Es decir, el efecto de la humedad se traduce directamente en un **factor multiplicativo menor que 1** aplicado sobre f_k, reflejando la pérdida de resistencia observada en la Pregunta 3 (punto 1) para condiciones de servicio más húmedas que la referencia de ensayo (12%).

**3) Corrección de deformación — k_def (S08E01, Tabla 3.2 EC5, `TABLAS.md` §"EC5 — Tabla 3.2"):**

Para el estado límite de servicio (deflexiones, S08E01), la deformación **diferida** (fluencia, agravada por los ciclos de secado-humectación en servicio) se calcula como w_creep=w_inst·k_def, con **k_def función únicamente de la clase de servicio** (no de la duración de carga, a diferencia de k_mod): k_def=0.60 (CS1), 0.80 (CS2), **2.00 (CS3)** para MLE/madera maciza — en CS3 la deformación diferida llega a **duplicar** la instantánea, reflejo directo de que un ambiente con H.E.H. sistemáticamente alto (>20%, Pregunta 1) agrava mucho más el flujo plástico/viscoelástico de la madera que un ambiente estable y seco (CS1).

**4) La estabilidad dimensional (hinchazón/merma) NO se corrige con un coeficiente de cálculo estructural directo:**

A diferencia de la resistencia y la rigidez (puntos 2-3), el efecto dimensional (Pregunta 3, punto 2) **no entra en la ecuación de verificación de tensiones ni de deformaciones** — se gestiona en cambio mediante **especificación de producto y detalle constructivo**: exigencias de CH de fabricación/puesta en obra dentro de rangos acotados (p.ej. la exigencia de diferencia <5% entre láminas adyacentes en la fabricación de MLE, `RESUMEN_TEORICO.md` §23, precisamente para no generar tensiones internas por movimiento diferencial), tolerancias geométricas en uniones que absorban la merma esperada, y protección por diseño (S05E03) que reduzca la amplitud de los ciclos de humectación-secado en servicio. Es decir: el CH afecta la resistencia y la rigidez **dentro** del formato de cálculo (vía k_mod/k_def), mientras que su efecto dimensional se controla **fuera** del formato de cálculo, en la etapa de fabricación/diseño de detalle.

**Resumen — mecanismo de incorporación de cada aspecto:**

| Aspecto (Pregunta 3) | ¿Cómo se incorpora al cálculo? | Coeficiente/mecanismo |
|---|---|---|
| Resistencia y rigidez (ELU) | Corrección multiplicativa sobre X_k | **k_mod** (función de Clase de Servicio + duración de carga) |
| Deformación diferida (ELS) | Corrección multiplicativa sobre w_inst | **k_def** (función solo de Clase de Servicio) |
| Estabilidad dimensional | No hay coeficiente de verificación — se gestiona en fabricación/detalle constructivo | Límites de CH de fabricación, tolerancias de unión, protección por diseño |

Para la estructura de este examen (**Clase de Servicio 3**, Pregunta 1), esto implica que la Parte práctica deberá usar, en cada comprobación ELU, el **k_mod de CS3** (más desfavorable que CS1/CS2, `TABLAS.md`) y, en la Parte b (deflexión), **k_def=2.00** — el valor más alto de la tabla, reflejo directo de la exposición exterior de la estructura.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S07E01 - Flexión simple y tracción-compresión paralela a la fibra (p.6 fórmula general X_d=k_mod·(X_k·k_h/γ_M)·k_sys; p.9 Tabla 3.1 EC5, k_mod por clase de servicio y duración, imagen verificada); S08E01 - Estado límite de deflexiones (Tabla 3.2 EC5, k_def por clase de servicio); S03E03/S03E04 - Madera laminada encolada (exigencia de diferencia de CH<5% entre láminas adyacentes, control dimensional en fabricación); S05E03 - Protección por diseño; Preguntas 1 y 3 de esta misma resolución (Clase de Servicio 3 de la estructura; aspectos afectados por el CH); `TABLAS.md` §"EC5 — Tabla 3.1" y §"EC5 — Tabla 3.2".

---

## Parte práctica

### Parte a (25 puntos)

**Enunciado:** "Realizar la comprobación a flexocompresión con inestabilidad de la viga BC para la combinación accidental de incendio que considera el viento como acción principal y la sobrecarga de uso como acción concomitante. Para la verificación, tener en cuenta que: la viga está arriostrada ante pandeo lateral torsional en todo el largo; la viga está expuesta al fuego en ambas caras laterales y solo en el canto inferior; el tiempo de exposición a fuego es de 30 minutos."

**Comprobación que corresponde y por qué:** la viga BC, por ser parte del pórtico (no una barra biarticulada de esfuerzo axil puro), recibe simultáneamente **axil** (compresión, transmitida por el efecto pórtico desde el pilar AB, empujado por el viento) y **flexión propia** (las cargas gravitatorias actúan directamente sobre su longitud) → corresponde **flexo-compresión** (S07E06), en **situación accidental de incendio** (S07E08, método de la sección eficaz) — ambas comprobaciones se combinan porque el enunciado pide expresamente la flexo-compresión **para** la combinación de incendio, no dos verificaciones independientes. El enunciado indica que la viga está **arriostrada ante pandeo lateral torsional en todo su largo**: esto anula tanto el vuelco lateral (k_crit=1, S07E05) como el pandeo flexional fuera del plano (eje z, sin arriostramiento intermedio que lo sustente sería el que gobernaría, pero al estar impedido el desplazamiento lateral en toda la longitud tampoco hay pandeo en z) — solo queda por verificar el **pandeo flexional en el plano del pórtico (eje y, mismo eje que la flexión)**, con k_c,y.

**Desarrollo:**

**1) Combinación de acciones — accidental de incendio, viento principal (ψ₁), SCU concomitante (ψ₂) (S06E02, datos del enunciado general):**

Situación accidental → sin mayorar (γ=1). El viento actúa **solo sobre AB** (no hay término de viento en BC) y las cargas gravitatorias actúan **solo sobre BC** (no hay carga distribuida en AB en este examen — a diferencia de 2024-12/2025-02):

P_v,fi = ψ₁,viento·P_v,k = 0.5×20 = **10.0 kN** (horizontal, sobre AB, a 1.50 m de A)
q_BC,fi = q_CP + ψ₂,SCU·q_SCU,k = 1.5 + 0.3×1.0 = **1.80 kN/m** (sobre BC)

**2) Reacciones (A=(0,0) fijo, B=(0,3) rótula, C=(3,3) fijo — geometría en escuadra, Python para el álgebra):**

Equilibrio global (ΣF_x=ΣF_y=ΣM_A=0) + condición de rótula en B (ΣM_B=0 tomando el tramo B-C, que solo recibe la reacción en C y la carga distribuida propia — sin la carga de viento, que actúa en AB):

**A_x = −5.00 kN, A_y = 2.70 kN, C_x = −5.00 kN, C_y = 2.70 kN**

(verificado: A_y+C_y=5.40 kN=q_BC,fi·L ✓; ΣM_C=0 con las 4 fuerzas —A_x,A_y,P_v,fi,q_BC,fi— cierra en 0 ✓). Nótese la simetría numérica A_x=C_x y A_y=C_y — consecuencia de esta geometría y posición de cargas particular (viento a media altura exacta de AB, carga solo en BC), no una propiedad general del pórtico en escuadra.

**3) Esfuerzos de diseño en BC — la viga se comporta como una barra biarticulada con "apoyos" ficticios en B y C:**

Aislando el pilar AB (reacción A + viento, sin la reacción de la rótula en B) se obtiene la fuerza que el pilar transmite a la viga en B: **F_B→BC = (+5.00, +2.70) kN** (fuerza que el pilar ejerce sobre la viga en B). Esta fuerza, junto con la reacción C=(−5.00,+2.70) kN, hace que la viga BC quede cargada exactamente como una **viga biapoyada** con "reacciones" R_B=R_C=2.70 kN (verticales, iguales) y un empuje horizontal constante de compresión H=5.00 kN transmitido de extremo a extremo (sin carga horizontal distribuida en la propia viga) — bajo su carga uniforme q_BC,fi=1.80 kN/m:

**N_d = 5.00 kN (compresión, constante en toda la longitud de BC)**

M(x) = R_B·x − q_BC,fi·x²/2, máximo en x=R_B/q_BC,fi=2.70/1.80=**1.50 m** (=L/2, coincide con el centro por simetría de carga y reacciones):

**M_y,d = 2.025 kN·m** (en el punto medio de BC — el punto crítico, gobierna tanto el axil constante como el momento máximo simultáneamente)

**4) Sección eficaz de incendio (S07E08, t=30 min, GL24h conífera, ρ_g,k=385 kg/m³≥290 → β_n=0.70 mm/min):**

d_char,n = β_n·t = 0.70×30 = **21 mm** ; d_ef = d_char,n + k_0·d_0 = 21 + 1×7 = **28 mm** (k_0=1, t=30min≥20min)

La viga está expuesta **en ambas caras laterales** (las dos caras que reducen el ancho b, exponiéndose por ambos lados) **y solo en el canto inferior** (una única cara, que reduce el canto h desde abajo — el canto superior no está expuesto, protegido p.ej. por la cubierta/tablero que apoya sobre la viga):

**b_fi = b − 2·d_ef = 100 − 56 = 44 mm** ; **h_fi = h − 1·d_ef = 200 − 28 = 172 mm**

A_fi = b_fi·h_fi = 44×172 = **7568 mm²** ; W_fi = b_fi·h_fi²/6 = 44×172²/6 = **216 949 mm³**

**5) Resistencias de cálculo en incendio (S07E08, método de la sección eficaz, `TABLAS.md`):**

f_c,0,d,fi = k_mod,fi·k_fi·f_c,0,g,k/γ_M,fi = 1.00×1.15×24/1.00 = **27.60 N/mm²**
f_m,d,fi = k_mod,fi·k_fi·f_m,g,k/γ_M,fi = 1.00×1.15×24/1.00 = **27.60 N/mm²**

(k_fi=1.15 para MLE, Tabla 2.1 EC5; k_mod,fi=1.00 y γ_M,fi=1.00, fijos del método de la sección reducida — ambos valores de resistencia coinciden porque f_c,0,g,k=f_m,g,k=24 N/mm² en GL24h). **No se aplica k_h**: el método de la sección eficaz no incorpora el factor de altura (no documentado en `FORMULARIO.md` §"Comprobación a fuego" ni usado en la comprobación de fuego ya resuelta de `resueltos/Examen 2024-12/RESOLUCION.md`, Parte c).

**6) Pandeo flexional en el plano del pórtico — eje y, sobre la sección eficaz de incendio (S07E04):**

l_ef = L_BC = 3000 mm (biarticulada B-C, sin puntos intermedios en el plano del pórtico — el arriostramiento del enunciado es solo frente a pandeo lateral torsional, no en este plano); i_y = 0.289·h_fi = 0.289×172 = **49.71 mm**

λ_y = l_ef/i_y = 3000/49.71 = **60.35**

Se usan los valores **característicos sin reducir** (f_c,0,k, E_0,05) para la esbeltez relativa y el coeficiente de pandeo — el método de la sección eficaz supone que la madera no carbonizada conserva sus propiedades íntegras, solo cambia la geometría (`FORMULARIO.md` §"Comprobación a fuego"):

λ_rel,y = (λ_y/π)·√(f_c,0,k/E_0,05) = (60.35/π)×√(24/9600) = 19.21×0.0500 = **0.9605**

β_c = e·π·√(3·E_0,05/f_c,0,k)·(f_c,0,k/f_m,k), e=1/1000 (MLE) = 0.0031416×√(1200)×1 = **0.1088**

φ_c = 0.5·[1+β_c·(λ_rel,y−0.3)+λ_rel,y²] = 0.5×[1+0.1088×0.6605+0.9226] = **0.9973**

**k_c,y = 1/(φ_c+√(φ_c²−λ_rel,y²)) = 1/(0.9973+√(0.9946−0.9226)) = 1/(0.9973+0.2683) = 0.7903**

**7) Tensiones de cálculo sobre la sección eficaz:**

σ_c,0,d = N_d/A_fi = 5000/7568 = **0.661 N/mm²**
σ_m,y,d = M_y,d/W_fi = 2 025 000/216 949 = **9.334 N/mm²**

**8) Verificación — flexo-compresión con inestabilidad (S07E06, DIN 1052:2008, `FORMULARIO.md`), sin término M_z (no hay flexión fuera del plano, solo cargas verticales) y con k_crit=1 (arriostrada frente a vuelco lateral en todo el largo):**

η = σ_c,0,d/(k_c,y·f_c,0,d,fi) + σ_m,y,d/(k_crit·f_m,y,d,fi) = 0.661/(0.7903×27.60) + 9.334/(1×27.60)

η = 0.661/21.81 + 9.334/27.60 = 0.0303 + 0.3382 = **0.3685**

**Resultado final: coeficiente de verificación a flexo-compresión con inestabilidad en situación de incendio (t=30 min) ≈ 0.369 (36.8%) → CUMPLE**, con margen amplio — el término de flexión (0.338) domina ampliamente sobre el de compresión con pandeo (0.030): pese a la reducción de sección por carbonización (100×200→44×172 mm², −62% de área), la viga no está cerca de agotar su capacidad en esta combinación, porque tanto el axil de compresión (5.00 kN, moderado) como el momento (2.025 kN·m, bajo, con carga de incendio sin mayorar) resultan pequeños frente a la resistencia remanente.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación accidental, viento principal con ψ₁, SCU concomitante con ψ₂, sin mayorar); S07E04 - Inestabilidad en pilares comprimidos (procedimiento k_c, Ayrton-Perry, e=1/1000 MLE); S07E05 - Inestabilidad en vigas flexionadas (k_crit=1 si arriostrada, anula el vuelco lateral); S07E06 - Combinación de esfuerzos (p.9-11, formato de flexo-compresión con inestabilidad, DIN 1052:2008); S07E08 - Comprobación a fuego (p.44 Tabla 2.1 k_fi=1.15 MLE; velocidad de carbonización β_n=0.70mm/min MLE conífera; d_ef=d_char,n+k_0·d_0; sección eficaz descontando caras/cantos expuestos — mismo procedimiento que `resueltos/Examen 2024-12/RESOLUCION.md`, Parte c, aquí con exposición asimétrica de 3 caras en vez de 4); `TABLAS.md` (valores GL24h, β_n MLE conífera); Preguntas 1 y 4 de esta misma resolución (Clase de Servicio 3 — no interviene en esta parte porque la comprobación de incendio usa k_mod,fi=1 fijo, no el k_mod de clase de servicio, que sí se usará en la Parte b).

---

### Parte b (15 puntos)

**Enunciado:** "Calcular la deflexión total vertical cuasipermanente (flecha total de larga duración) del punto medio de la viga BC, según el CTE. Evaluar si la deflexión calculada cumple con el criterio de límite de flecha asociado a la apariencia de la obra según la normativa."

**Comprobación que corresponde y por qué:** Estado Límite de Servicio de deflexiones (S08E01) — flecha **final/a largo plazo** bajo la combinación **cuasi-permanente**, criterio de "apariencia de la obra" (límite L/300, ver `RESUMEN_TEORICO.md` tema 5). El pórtico es isostático (ver "Datos generales"), por lo que corresponde el **método de la carga unitaria** (tema 27), no el método de las fuerzas. A diferencia de la Parte a (que sí tenía viento), en la combinación cuasi-permanente **ψ₂,viento=0** (dato del enunciado general) → el viento **no aporta nada**, y el pilar AB queda **sin ninguna carga lateral** en esta combinación: se convierte en una barra de dos fuerzas (dos-fuerza = solo carga en sus extremos, A y B) que trabaja **exclusivamente a axil**, sin flexión — esto simplifica notablemente el cálculo frente al caso general.

**Desarrollo:**

**1) Carga cuasi-permanente (S06E02, S08E01 p.24-27):**

q_qp = ΣG_k + Σψ₂,i·Q_k,i → sobre BC: q_BC,qp = q_CP + ψ₂,SCU·q_SCU = 1.5 + 0.3×1.0 = **1.80 kN/m** ; sobre AB: **0** (ψ₂,viento=0, dato del enunciado — el viento no interviene en absoluto en esta combinación).

**2) Reacciones — sin ninguna carga horizontal, el pórtico no desarrolla empuje (Python para el álgebra):**

Con equilibrio global + condición de rótula en B (mismo procedimiento que la Parte a, ahora sin el término de viento):

**A_x = 0, A_y = 2.70 kN, C_x = 0, C_y = 2.70 kN**

A diferencia de la Parte a (donde el viento generaba un empuje horizontal A_x=C_x=−5.00 kN), aquí **no hay ninguna fuerza horizontal actuando ni transmitida**: el pórtico, bajo carga puramente vertical y simétrica sobre BC, con AB libre de carga directa, no desarrolla empuje. Verificando el equilibrio de AB de forma aislada (reacción en A + fuerza que le transmite la rótula en B, sin ninguna otra carga): A_x=0 y sin momento en ningún punto de AB (nada que lo genere) → **AB es una barra de dos fuerzas, trabajando a axil puro**: N_AB = A_y = **2.70 kN (compresión)**, constante en toda su longitud.

**3) La viga BC también resulta sin axil — se comporta como una viga biapoyada simple:**

Aislando la fuerza que el pilar transmite a la viga en B: (F_x,F_y)=(0, 2.70) kN — **sin componente horizontal**. La viga BC queda entonces cargada como una **viga simplemente apoyada** (reacciones verticales R_B=R_C=2.70 kN, sin ningún empuje axial: N_BC=0) bajo su carga uniforme q_BC,qp=1.80 kN/m — a diferencia de la Parte a, donde el viento sí inducía compresión en BC.

**4) Método de la carga unitaria — estado virtual (carga unitaria vertical P=1 en el punto medio de BC, tema 27):**

Por el mismo procedimiento (equilibrio global + rótula en B) aplicado a P=1 en el punto medio de BC (x=1.50 m desde B): **A_xv=0, A_yv=0.50 kN, C_xv=0, C_yv=0.50 kN** — de nuevo **sin componente horizontal** (el estado virtual, con una carga vertical puntual centrada en BC, resulta igual de "descargado" lateralmente que el estado real). En consecuencia, también en el estado virtual **AB es una barra de dos fuerzas** (n_AB=A_yv=0.50 kN) y **BC no tiene axil virtual** (n_BC=0) — la viga BC, aislada, se comporta exactamente como una viga biapoyada con una carga puntual unitaria en el centro.

**5) Componentes de la deflexión — por qué NO hay término de axil en BC ni de flexión en AB:**

Con N_BC=0 en ambos estados (real y virtual) y M_AB≡0 en ambos estados (AB sin flexión, barra de dos fuerzas), la integral de trabajo virtual (tema 27) se reduce a solo dos términos no nulos:

δ_inst = ∫_BC [M(x)·m(x)/(E·I_BC)] dx + ∫_AB [N·n/(E·A_AB)] dy

El primer término es exactamente la deflexión de flexión de una viga simplemente apoyada bajo carga uniforme, en su punto medio (fórmula estándar, consistente con el resultado de la integral de trabajo virtual para este caso — S08E01/mecánica de estructuras); el segundo es el acortamiento axial de AB (bajo compresión N_AB=2.70 kN real, con fuerza virtual n_AB=0.50 kN), que se traduce en un **descenso rígido del punto B** (y, por tanto, de toda la viga BC solidaria a él) — a diferencia de la Parte a de `resueltos/Examen 2024-12/RESOLUCION.md` (donde el punto de interés era la propia rótula, y el término de flexión se anulaba en cambio), aquí es el término de **flexión el que domina** y el axial el que resulta ser una corrección pequeña adicional.

**6) Propiedades de sección y material (GL24h, EN 14080, `TABLAS.md`; ELS → módulo medio, no E_0,05):**

- **E_0,g,mean = 11 500 N/mm²** (GL24h).
- Viga BC: I_BC = b·h³/12 = 100×200³/12 = **66 666 667 mm⁴** (b=100mm, h=200mm — mismos ejes que la Parte a).
- Pilar AB: sección doble, A_AB = 2×(60×100) = **12 000 mm²** (suma de las áreas de los dos cordones — no interviene el momento de inercia del compuesto, porque AB trabaja aquí a axil puro, sin pandeo ni flexión que verificar en un ELS de deflexiones).

**7) Cálculo numérico (Python):**

δ_bending = 5·q_BC,qp·L⁴/(384·E·I_BC) = 5×0.0018×3000⁴/(384×11.5×66 666 667) = **2.476 mm**

δ_axial = N_AB·n_AB·H/(E·A_AB) = 2.70×0.50×3000/(11.5×12 000) = **0.0293 mm** (contribución casi despreciable frente a la flexión — la rigidez axial de la sección compuesta de 12 000 mm² es muy alta comparada con la rigidez a flexión de la viga esbelta)

**δ_inst = δ_bending + δ_axial = 2.476 + 0.029 = 2.506 mm**

**8) Deformación diferida y total (S08E01, k_def de Clase de Servicio 3 — Pregunta 1 de esta resolución):**

MLE, **Clase de Servicio 3 → k_def=2.00** (`TABLAS.md` §"EC5 — Tabla 3.2" — el valor más alto de la tabla, coherente con la exposición exterior de la estructura ya establecida en la Pregunta 1):

**δ_total = (1+k_def)·δ_inst = 3.00×2.506 = 7.517 mm**

**9) Verificación frente al límite de apariencia (CTE, L/300, S08E01):**

Con L=L_BC=3.00 m (luz de la propia viga que se está verificando):

L/300 = 3000/300 = **10.0 mm**

δ_total = 7.517 mm < L/300 = 10.0 mm → **CUMPLE**

**Resultado final: δ_total ≈ 7.52 mm (< L/300 = 10.0 mm) → CUMPLE el criterio de apariencia de la obra.** El coeficiente de aprovechamiento de la deflexión es δ_total/(L/300) = 7.517/10.0 ≈ **0.752 (75.2%)** — cumple, aunque con menos margen que la Parte a, reflejo directo del k_def=2.00 de la Clase de Servicio 3 (el doble que en CS1, ver Pregunta 4): en un ambiente interior con CS1, la misma viga habría dado δ_total=(1.60)×2.506≈4.01 mm, muy por debajo del límite.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación cuasi-permanente, ψ₂); S08E01 - Estado límite de deflexiones (p.24-27 combinación cuasi-permanente; p.25 Tabla 3.2 EC5 k_def; p.33-38 criterio de apariencia, límite L/300); `RESUMEN_TEORICO.md` tema 27 (método de la carga unitaria en pórticos isostáticos, aplicado aquí a un punto que NO es la rótula, a diferencia de `resueltos/Examen 2024-12/RESOLUCION.md`, Parte a); Pregunta 1 de esta resolución (Clase de Servicio 3 → k_def=2.00); `TABLAS.md` (E_0,g,mean GL24h, Tabla 3.2 EC5).

---

### Parte c (25 puntos)

**Enunciado:** "Como se muestra en el alzado y la planta de la figura, el pilar doble y la viga están conectados mediante un perno de 12 mm de diámetro, fabricado de acero con una resistencia a tracción f_u,k=1000 MPa. Realizar la comprobación de la unión despreciando el efecto soga para la combinación que considera la sobrecarga de uso como acción principal y el viento como acción concomitante."

**Comprobación que corresponde y por qué:** el perno único en B conecta la viga (pieza central, encajada en el hueco de 100 mm entre los dos cordones del pilar — verificado en la figura "PLANTA UNIÓN": los dos cordones aparecen como rectángulos laterales y la viga como la franja central, con el perno atravesando las tres piezas) con los dos cordones del pilar (piezas laterales) → **unión tipo clavija a doble cortadura madera-madera-madera** (Ec. 8.7, S09E02), igual tipología que `resueltos/Examen 2025-02/RESOLUCION.md`, Parte c. El perno **es** la rótula B del pórtico: la fuerza que debe resistir es exactamente la fuerza interna transmitida entre pilar y viga en ese punto (ya calculada en las Partes a/b para otras combinaciones). Como el eje del perno es horizontal y **perpendicular al plano del pórtico** (según la "PLANTA UNIÓN"), la fuerza a resistir (contenida en el plano del pórtico) tiene, en general, componentes tanto **paralelas** como **perpendiculares** a la fibra de cada pieza — y como la fibra del cordón (vertical) es perpendicular a la fibra de la viga (horizontal), corresponde calcular f_h,α,k de cada pieza con el ángulo real de la resultante respecto a su propia fibra (Ec. 8.31, mismo procedimiento que 2025-02 Parte c, `FORMULARIO.md`).

**Desarrollo:**

**1) Combinación de acciones — persistente, SCU principal, viento concomitante (S06E02, mismos factores que la Parte b de `resueltos/Examen 2024-12/RESOLUCION.md`):**

F_d = γ_G·G_k + γ_Q·Q_SCU,k + γ_Q·ψ₀,viento·Q_viento,k, con γ_G=1.35 (permanente desfavorable — aumenta la carga en BC, mismo sentido que la SCU), γ_Q=1.5, ψ₀,viento=0.6 (dato del enunciado general):

q_BC,d = 1.35×1.5 + 1.5×1.0 = 2.025+1.5 = **3.525 kN/m** (sobre BC)
P_v,d = 1.5×0.6×20 = **18.0 kN** (sobre AB, a 1.50 m de A — viento como acción concomitante, con ψ₀)

**2) Reacciones (mismo procedimiento que la Parte a, Python para el álgebra):**

**A_x = −9.00 kN, A_y = 5.29 kN, C_x = −9.00 kN, C_y = 5.29 kN**

(A_y+C_y=10.575 kN=q_BC,d·L ✓; verificado ΣM_C=0). De nuevo A_x=C_x y A_y=C_y por la misma razón geométrica que en la Parte a (viento a media altura exacta de AB, carga solo en BC).

**3) Fuerza que el perno debe resistir — fuerza transmitida en la rótula B (mismo procedimiento que la Parte a, punto 3):**

Aislando el pilar AB: fuerza que el pilar ejerce sobre la viga en B (=fuerza que debe transmitir el perno):

**F_Ed = (F_x, F_y) = (9.00, 5.29) kN** ; **|F_Ed| = √(9.00²+5.29²) = 10.44 kN**

**4) Ángulo de F_Ed respecto a la fibra de cada pieza (fibra del cordón = vertical; fibra de la viga = horizontal; perpendiculares entre sí, `FORMULARIO.md` §"Uniones tipo clavija..." nota de piezas de fibras perpendiculares):**

α_viga = atan(F_y/F_x) = atan(5.29/9.00) = **30.43°** (ángulo entre F_Ed y la fibra horizontal de la viga — pieza central, t₂=100 mm)
α_cordón = 90°−30.43° = **59.57°** (ángulo entre F_Ed y la fibra vertical de cada cordón — piezas laterales, t₁=60 mm)

**5) Resistencia al aplastamiento de cada pieza (Ec. 8.31-8.33, S09E02 p.5) — mismo material (GL24h) en ambas piezas, ángulos distintos:**

f_h,0,k = 0.082·(1−0.01·d)·ρ_g,k, con d=12 mm, ρ_g,k=385 kg/m³ (GL24h, `TABLAS.md`, misma densidad para cordones y viga — a diferencia de 2025-02, donde el pilar era D18 frondosa):

f_h,0,k = 0.082×0.88×385 = **27.78 N/mm²**

k_90 = 1.35+0.015d = 1.35+0.18 = **1.53** (MLE de conífera, igual para ambas piezas — mismo k_90, a diferencia de 2025-02 donde el pilar era frondosa con k_90 distinto)

f_h,α,k = f_h,0,k/(k_90·sen²α+cos²α) (Ec. 8.31):

**f_h,2,k (viga, α=30.43°, pieza central)** = 27.78/(1.53×sen²30.43°+cos²30.43°) = 27.78/1.1362 = **24.46 N/mm²**
**f_h,1,k (cordón, α=59.57°, piezas laterales)** = 27.78/(1.53×sen²59.57°+cos²59.57°) = 27.78/1.3936 = **19.93 N/mm²**

β = f_h,2,k/f_h,1,k = 24.46/19.93 = **1.227**

**6) Momento de plastificación del perno (Ec. 8.30):**

M_y,Rk = 0.3·f_u,k·d^2.6 = 0.3×1000×12^2.6 = **191 864 N·mm**

**7) Modos de falla — doble cortadura madera-madera-madera (Ec. 8.7, S09E02 p.19-20), sin +F_ax,Rk/4 (efecto soga despreciado por enunciado), t₁=60 mm, t₂=100 mm, d=12 mm:**

- **Modo (g)** — aplastamiento puro de los cordones: F_v,Rk = f_h,1,k·t₁·d = 19.93×60×12 = **14 349 N**.
- **Modo (h)** — aplastamiento puro de la viga: F_v,Rk = 0.5·f_h,2,k·t₂·d = 0.5×24.46×100×12 = **14 673 N**.
- **Modo (j)** — una rótula plástica: F_v,Rk = 1.05·[f_h,1,k·t₁·d/(2+β)]·[√(2β(1+β)+4β(2+β)·M_y,Rk/(f_h,1,k·d·t₁²)) − β] = 1.05×(14 349/3.227)×(√6.719−1.227) = 1.05×4446×1.362 = **8274 N**.
- **Modo (k)** — dos rótulas plásticas: F_v,Rk = 1.15·√(2β/(1+β))·√(2·M_y,Rk·f_h,1,k·d) = 1.15×√1.102×√(917 632 000) = 1.15×1.050×30 293 = **11 565 N**.

**Gobierna el modo (j)** (una rótula plástica): **F_v,Rk = 8274 N = 8.27 kN** (por plano de cortadura).

**8) Resistencia de diseño (S09E02; k_mod de la acción de menor duración presente —el viento, corta duración— y **Clase de Servicio 3** (Pregunta 1 de esta resolución, a diferencia de 2025-02 que era CS1); γ_M=1.3, uniones, `TABLAS.md`):**

**k_mod = 0.70** (MLE, CS3, corta duración — `TABLAS.md` §"EC5 — Tabla 3.1", valor bastante menor que el 0.90 de CS1/CS2 para la misma duración, reflejo directo de la exposición exterior de esta estructura, ver Pregunta 4)

F_v,Rd (por plano) = k_mod·F_v,Rk/γ_M = 0.70×8274/1.3 = **4455 N**

F_v,Rd (por perno, doble cortadura → 2 planos de cortadura) = 2×4455 = **8910 N = 8.91 kN**

**9) Verificación:**

**η = F_Ed/F_v,Rd = 10.44/8.91 = 1.172 (117.2%) → NO CUMPLE**

**Resultado final: el perno único de 12 mm resulta insuficiente (excede su capacidad en un 17.2%) para la combinación con SCU como acción principal.** A diferencia de las Partes a y b (que cumplían con margen amplio), la unión es el punto más ajustado de este examen — coherente con el patrón ya observado en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte c (un único perno, sin efecto soga, resulta el elemento más exigido de la estructura). El factor determinante aquí es doble: (a) la **Clase de Servicio 3** de esta estructura (Pregunta 1) penaliza fuertemente k_mod (0.70 vs. 0.90 que tendría en CS1/CS2, un 22% menos de resistencia de cálculo) y (b) el modo de falla gobernante (j, con una rótula plástica) es notablemente más restrictivo que el aplastamiento puro (modos g/h) — un diseño real requeriría un perno de mayor diámetro, un segundo perno, o reconsiderar la Clase de Servicio de la estructura (p.ej. mediante mejor protección por diseño de la unión misma, un punto especialmente vulnerable a la humedad por concentrar madera y metal).

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación persistente, SCU principal, viento concomitante con ψ₀); S09E02 - Cálculo de uniones tipo clavija (p.5 Ec. 8.31-8.33 f_h,α,k; p.6 Ec. 8.30 M_y,Rk; p.19-20 Ec. 8.7 modos g/h/j/k doble cortadura madera-madera-madera; `FORMULARIO.md` nota de piezas de fibras perpendiculares); `TABLAS.md` (ρ_g,k GL24h; k_mod CS3 corta duración; γ_M uniones); Preguntas 1 y 4 de esta misma resolución (Clase de Servicio 3, determinante en el k_mod de esta unión); Partes a y b de esta misma resolución (geometría, método de reacciones); `resueltos/Examen 2025-02/RESOLUCION.md`, Parte c (mismo procedimiento con fuerza resultante y piezas de fibras perpendiculares, precedente directo).

---

**ESTADO: COMPLETO**
