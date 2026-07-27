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

*(Examen en curso. Ver "ESTADO: COMPLETO" al final del documento cuando se termine.)*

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

**ESTADO: EN CURSO** (Preguntas 1-2/4 de la parte teórica resueltas; faltan Preguntas 3-4 y toda la Parte práctica a/b/c.)
