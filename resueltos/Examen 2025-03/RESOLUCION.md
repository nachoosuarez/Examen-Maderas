# Examen EM 2025-03 (marzo 2025) — Resolución

Fuente: `Examenes/Examen-2025-03-Letra.pdf` (3 páginas). No hay solución oficial en el repo para este examen (a diferencia del EM 2026-03), por lo que no se incluye contraste con solución oficial en ninguna parte.

## Datos generales del examen

**Parte teórica** (40 puntos):
1. Estructura microscópica de una muestra libre de defectos y su relación con las constantes elásticas del comportamiento ortótropo (8 pts)
2. Simplificación del comportamiento ortótropo para el análisis/diseño estructural y sus razones (8 pts)
3. Formas de medir el contenido de humedad y otros parámetros mínimos a obtener en los ensayos de caracterización (6 pts)
4. Tipos de flechas a limitar según el CTE; cuáles aplican a la cubierta del ejercicio (8 pts)
5. Combinación de acciones (con efectos diferidos) para una de las flechas a limitar (5 pts)
6. Particularidades del cálculo de deflexiones en madera vs. acero/hormigón (5 pts)

**Parte práctica** (60 puntos): cubierta de nave industrial (almacén de papel, HR 40-60%) resuelta con cerchas tipo Fink, separadas 4.00 m entre sí.

### Geometría de la cercha (de la figura, pág. 2 de la letra — reconstruida a partir de las imágenes vectoriales del PDF)

Cercha simétrica, apoyos en A (izquierda, fijo) y B (derecha, móvil), luz total 18.00 m, altura de cumbrera 4.50 m sobre la línea de apoyos. Con A=(0,0):

**Nudos del cordón inferior** (y=0): A=(0,0) — P1=(3,0) — P2=(6,0) — C=(9,0), centro — P4=(12,0) — P5=(15,0) — B=(18,0). Panel constante de 3.00 m.

**Nudos del cordón superior** (recta A–Apex–B, pendiente constante en cada mitad): A=(0,0) — Q1=(6, 3.00) — Apex=(9, 4.50) — Q2=(12, 3.00) — B=(18,0). A, Q1 y Apex son colineales (igual que Apex, Q2, B): el cordón superior es una única recta por mitad, con nudos intermedios en Q1/Q2 donde concurren las diagonales, no un quiebre geométrico.

- Ángulo del cordón superior con la horizontal: α = atan(4.5/9.0) = **26.565°** (cos α=0.8944, sin α=0.4472), constante en toda la longitud de cada faldón.
- Longitudes: A–Q1 = Q2–B = 6.708 m; Q1–Apex = Apex–Q2 = 3.354 m; P1–Q1 = C–Q1 = C–Q2 = P4–Q2 = 4.243 m (diagonales); P2–Q1 = P4–Q2 = 3.00 m (montantes, verticales); C–Apex = 4.50 m (pendolón/montante central).

**Barras y patrón de triangulación (tipo Fink/"W"), todos los nudos articulados:**
- Cordón inferior: A–P1–P2–C–P4–P5–B (6 tramos de 3.00 m).
- Cordón superior: A–Q1–Apex–Q2–B (recta por mitad).
- Diagonales/montantes del semipórtico izquierdo: P1–Q1 (diagonal), **P2–Q1 (montante, vertical, el señalado "montante" en la figura)**, C–Q1 (diagonal), C–Apex (pendolón vertical). Semipórtico derecho, simétrico: C–Q2, P4–Q2 (montante), P5–Q2.
- **Correas:** apoyadas sobre el cordón superior en puntos intermedios entre nudos (marcas perpendiculares en la figura), con espaciamiento uniforme dentro de cada tramo recto: 3 correas equiespaciadas a 2.236 m (=√5 m) en los tramos exteriores A–Q1 y Q2–B, y 2 correas equiespaciadas a 1.677 m en los tramos interiores Q1–Apex y Apex–Q2. La correa señalada en la figura ("correa") es la primera del tramo Q2–B contando desde Q2 (a 2.236 m de Q2, a 4.472 m de B) — usada en la Parte a.
- **Cogote/apoyo (Parte c):** detalle en pág. 3 de la letra, ángulo entre cordón superior e inferior en el apoyo A (o B), con dimensiones **a** (longitud del cogote, medida horizontal sobre el cordón inferior) y **l** (ancho del apoyo, medido bajo el cordón inferior) a determinar.

### Materiales

| Elemento | Material | Clase resistente | Sección |
|---|---|---|---|
| Cordones (superior e inferior) | Madera laminada encolada de conífera | GL24h | 120×200 mm² |
| Montantes y diagonales | Madera laminada encolada de conífera (misma madera que los cordones) | GL24h | 120×120 mm² |
| Correas | Madera aserrada de conífera | C24 | 60×200 mm² (h=200mm perpendicular a la cubierta — mayor rigidez a flexión en esa dirección) |

Nota: a diferencia del examen EM 2026-03 (donde diagonales/montante eran C14 aserrada), en este examen **todas las barras de la cercha (cordones, montantes y diagonales) son GL24h** — dato relevante para los coeficientes k_h (no aplica igual a MLE que a aserrada) y k_c (factor de imperfección e=1/1000 en MLE vs. 1/400 en aserrada).

**Clase de servicio:** nave industrial, almacén de papel, HR entre 40% y 60% — corresponde **Clase de Servicio 1** (S07E01/EC5: CS1 = temperatura 20°C, HR>65% solo unas pocas semanas al año, H.E.H≈12%; aquí HR≤60% todo el año, consistente con CS1, no CS2 que exige HR>85% unas semanas al año).

### Cargas (sobre la cubierta, en kN/m², aplicadas uniformemente sobre el cordón superior)

| Carga | Valor | Tipo / duración | Factores de combinación |
|---|---|---|---|
| Permanente (q_PP) | 0.60 kN/m² | Permanente. **γ_inf=0.8** (coef. parcial inferior/favorable) | — |
| Sobrecarga de uso (q_SCU) | 0.40 kN/m² | Sobrecarga, **duración media** | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento, presión (q_W) | 0.80 kN/m² | **Duración corta** | ψ₀=0.6, ψ₁=0.2, ψ₂=0 |

Separación entre cerchas: 4.00 m (= luz de las correas, simplemente apoyadas de cercha a cercha).

---

## Parte teórica

### Pregunta 1 (8 puntos)

**Enunciado:** "Considere una pieza de madera aserrada de Pinus radiata preparada para su ensayo en el marco de una campaña de caracterización. De uno de sus extremos se extrae una muestra libre de defectos, la cual se envía al laboratorio para su análisis. Describa la estructura microscópica de la muestra libre de defectos. ¿Cómo se relaciona esta estructura interna con las constantes elásticas que definen el comportamiento ortótropo de la madera?"

**Concepto:** *Pinus radiata* es una conífera; su estructura microscópica es mucho más simple y regular que la de una frondosa, lo que explica por qué las coníferas se modelan bien como material **ortótropo** (tres planos de simetría elástica mutuamente perpendiculares: longitudinal L, radial R, tangencial T — S02E03 p.4) con solo dos tipos celulares dominantes. La anisotropía macroscópica (E_L≫E_R>E_T) es consecuencia directa de cómo estos tipos celulares se disponen y de la orientación interna de las microfibrillas de celulosa en la pared de cada célula (S02E01 p.64-71).

**Desarrollo — Estructura microscópica de una conífera (S02E01, p.64-70):**

En una conífera, el 90-95% del volumen de la madera está compuesto por un único tipo celular, la **traqueida**, con doble función estructural: sostén y conducción de savia simultáneamente (a diferencia de las frondosas, que separan ambas funciones en dos tipos celulares distintos —fibras para sostén, vasos para conducción—, lo que da a las frondosas una estructura microscópica más compleja). Las traqueidas son células alargadas (longitud ≈100 veces su diámetro) **orientadas longitudinalmente** (dirección axial del tronco), comunicadas entre sí por punteaduras (poros valvulares, "punteadura tipo pinoide") en sus paredes que permiten el paso de savia de una traqueida a la siguiente. Dentro del anillo de crecimiento anual se distinguen:
- **Traqueidas de madera de primavera** (earlywood): pared celular delgada, lumen (cavidad interior) amplio — función predominantemente conductora, menor densidad y resistencia.
- **Traqueidas de madera de verano** (latewood): pared celular gruesa, lumen reducido — función predominantemente de sostén, mayor densidad y resistencia. La proporción de madera de verano dentro del anillo determina en gran medida la densidad (y por tanto la resistencia) de la madera de conífera.

El segundo tipo celular, minoritario (5-10% del volumen), son las **traqueidas de los radios leñosos**: células dispuestas perpendicularmente a las traqueidas longitudinales, **orientadas en la dirección radial** del tronco, con función de almacenamiento (parénquima de reserva) y transporte horizontal, y que además sirven de **trabazón** entre las traqueidas longitudinales adyacentes (S02E01 p.55: "sirven de trabazón a las fibras longitudinales", "aumentan la resistencia en compresión radial", "menor resistencia a la hienda y a la rajadura" en el plano que atraviesan). Adicionalmente, en el pino (género *Pinus*) existen **canales resiníferos** longitudinales y radiales (conductos intercelulares que almacenan resina), singularidad anatómica típica del género que no está presente en todas las coníferas.

**Relación estructura microscópica → constantes elásticas del comportamiento ortótropo (S02E01 p.64-71; S02E03 p.4-24):**

1. **Orientación celular dominante → jerarquía E_L≫E_R>E_T.** Como el 90-95% del volumen (las traqueidas) está orientado longitudinalmente, y dentro de la pared de cada traqueida las microfibrillas de celulosa (el componente de mayor rigidez de la pared celular, ver desarrollo sub-microscópico más abajo) están mayoritariamente alineadas con el eje longitudinal de la célula, la rigidez en la dirección **L** (paralela a la fibra) resulta muy superior a la de las direcciones perpendiculares: **E_L/E_R≈13 y E_L/E_T≈21 en coníferas** (S02E03 p.23, valores de Argüelles y Arriaga 1996). En cambio, en la dirección **R** existe cierto refuerzo adicional aportado por los radios leñosos (orientados radialmente, "atando" las traqueidas longitudinales entre sí), mientras que en la dirección **T** no hay ningún tipo celular que aporte rigidez estructural directa (los radios son perpendiculares a T, no a favor de ella) — de ahí que **E_R>E_T** (relación E_R/E_T≈1.6 en coníferas), y que sea justamente el plano/dirección tangencial el más débil y el de mayor variación dimensional con la humedad (S02E02 p.28: la contracción tangencial es la mayor de las tres, ≈50-60% mayor que la radial, precisamente porque no hay radios leñosos reforzando esa dirección).
2. **Misma jerarquía en los módulos de elasticidad transversal (cortante):** G_LR y G_LT (planos que contienen la dirección longitudinal, la de mayor rigidez) son varias veces mayores que G_RT (plano perpendicular a la fibra, "el más débil de los tres" — S02E03 p.21,24: G_LR/G_RT≈10.3, G_TL/G_RT≈8.9 en coníferas), consistente con que cualquier plano que involucre la dirección longitudinal hereda parte de la rigidez que aportan las traqueidas alineadas en esa dirección.
3. **Coeficientes de Poisson:** también reflejan la anisotropía — los mayores (ν_RT≈0.51, ν_LT≈0.43, ν_LR≈0.39 en coníferas, S02E03 p.25) están asociados a deformaciones que involucran las direcciones R/T (más "blandas", se deforman más lateralmente ante un esfuerzo dado), mientras que los menores (ν_RL≈0.03, ν_TL≈0.02) corresponden a la deformación transversal (R o T) inducida por una tensión longitudinal — al ser E_L tan alta, la deformación unitaria longitudinal ε_L bajo una tensión dada es pequeña, y por tanto también lo es la deformación transversal acoplada vía Poisson.
4. **Densidad de la madera de verano vs. primavera dentro del anillo** también se refleja en la resistencia global: a mayor proporción de madera de verano (traqueidas de pared gruesa), mayor densidad y mayor resistencia mecánica de la pieza — de ahí que en coníferas **"a mayor anchura del anillo de crecimiento, menor densidad"** (S02E01 p.43: anillos anchos = mayor proporción relativa de madera de primavera de pared delgada), a diferencia de las frondosas de anillo poroso, donde ocurre lo contrario.

**Estructura sub-microscópica (pared celular) — origen último de la ortotropía (S02E01 p.71):** cada traqueida tiene una pared celular estratificada, formada (de afuera hacia adentro) por: **laminilla media** (lignina, comportamiento isótropo, actúa como "cemento" entre células adyacentes), **pared primaria** (celulosa y lignina sin orden definido, comportamiento anisótropo incipiente) y **pared secundaria**, la capa dominante en espesor y en aporte a la rigidez, subdividida en tres capas con distinto **ángulo de inclinación de las microfibrillas de celulosa** respecto al eje de la célula: **S1** (capa exterior, ángulo 50-70°, ayuda a soportar la compresión), **S2** (capa intermedia, la de mayor espesor relativo, ángulo bajo 5-20° —casi paralelo al eje longitudinal de la célula— y la que **resiste bien la tracción**: es esta capa, por su espesor y su alineación casi longitudinal de microfibrillas de altísima rigidez axial, la que gobierna en la práctica el módulo de elasticidad longitudinal E_L de la pieza), y **S3** (capa interior, sin orden definido, ayuda a soportar la compresión). El bajo ángulo de microfibrillas de la capa S2 es, en síntesis, la razón sub-microscópica última de por qué E_L es tan superior a E_R y E_T.

**Referencias:** S02E01 - Anatomía y especies (p.64-70, estructura microscópica de coníferas: traqueidas 90-95%, radios leñosos, canales resiníferos, madera de primavera/verano; p.71, estructura sub-microscópica, capas S1/S2/S3 de la pared celular); S02E02 - Propiedades físicas (p.28, contracción anisótropa L/R/T); S02E03 - Propiedades mecánicas (p.4-24, ortotropía, constantes elásticas E_L/E_R/E_T, G_LR/G_LT/G_RT, coeficientes de Poisson, relaciones numéricas para coníferas y frondosas).

---

### Pregunta 2 (8 puntos)

**Enunciado:** "¿Cómo se simplifica el comportamiento ortótropo de la madera para el análisis y diseño de piezas de tamaño estructural? ¿Cuáles son las razones que justifican esta simplificación?"

**Concepto:** para el diseño estructural se abandona la descripción ortótropa completa (3 direcciones L, R, T con 9 constantes elásticas independientes: E_L, E_R, E_T, G_LR, G_LT, G_RT y 3 de los 6 coeficientes de Poisson, ligados por las relaciones de reciprocidad ν_ij/E_i=ν_ji/E_j) y se **simplifica a solo dos direcciones**: **paralela a la fibra** (0°, longitudinal) y **perpendicular a la fibra** (90°, que agrupa R y T sin distinguirlas) — S02E03 p.29-32.

**Desarrollo — en qué consiste la simplificación:**

1. **De 3 a 2 direcciones de referencia:** se pasa de (L, R, T) a (paralelo=0°, perpendicular=90°). El comportamiento en la dirección perpendicular se representa con **un único valor intermedio entre E_R y E_T** (no se distingue si el esfuerzo actúa según R o según T dentro de la pieza).
2. **Módulo de elasticidad longitudinal:** **E_0 = E_L** (se mantiene, es la dirección dominante y mejor definida).
3. **Módulo de elasticidad perpendicular:** **E_90**, valor intermedio entre E_R y E_T, tomado empíricamente como **E_90≈E_0/30 en coníferas** y **E_90≈E_0/15 en frondosas** (S02E03 p.31) — nótese que la relación es distinta según el grupo taxonómico, coherente con que en frondosas E_L/E_T≈13.5 y en coníferas E_L/E_T≈21 (p.23), es decir la anisotropía L-T es relativamente menor en frondosas.
4. **Módulo de elasticidad transversal (cortante):** un único **G**, valor intermedio entre G_TL y G_LR, tomado como **G≈E_0/16** (S02E03 p.32) — esta es precisamente la relación E/G≈16 usada en el cálculo de deflexiones por cortante en madera (Pregunta 6 y S08E01), muy superior a la relación E/G≈2.5-2.6 de materiales isótropos como el acero o el hormigón, y consecuencia directa de la baja rigidez relativa a cortante que aporta la estructura celular de la madera fuera del eje longitudinal.
5. **Resistencias:** de modo análogo, se definen resistencias solo para las direcciones paralela y perpendicular a la fibra —flexión (f_m), tracción paralela (f_t,0) y perpendicular (f_t,90), compresión paralela (f_c,0) y perpendicular (f_c,90), cortante (de cortadura f_v, de deslizamiento, de rodadura)— sin distinguir R de T dentro de la dirección perpendicular (S02E03 p.55-61).
6. **Módulo de elasticidad "aparente" en flexión:** adicionalmente, se simplifican en uno solo los módulos de elasticidad a tracción y a compresión (que en la curva tensión-deformación real de una pieza libre de defectos son distintos, ver Pregunta 6), calculado en el tramo elástico inicial de comportamiento (S02E03 p.52).

**Razones que justifican la simplificación (S02E03 p.29):**

1. **Dificultad práctica de obtener piezas de un único tipo de corte:** una tabla o tablón de madera aserrada de tamaño estructural, cortado de un rollizo cilíndrico, **no puede tener sus caras coincidiendo exactamente ni con el plano radial ni con el tangencial en toda su sección** — salvo en piezas muy pequeñas y específicamente seleccionadas ("madera de cuartos"), la sección transversal de una pieza comercial de tamaño estructural atraviesa el tronco con una orientación **mixta** (parte de la sección más próxima a un corte radial, parte más próxima a un corte tangencial, según su posición respecto a la médula) — de ahí el rótulo "TANGENCIAL / RADIAL / MIXTO" en el esquema del teórico (S02E03 p.29). Asignar valores distintos de E_R y E_T tendría que variar punto a punto dentro de la misma sección, lo cual es inviable para el cálculo estructural corriente.
2. **La dirección longitudinal (paralela a la fibra), en cambio, sí es identificable y controlable con precisión** en cualquier pieza aserrada o laminada (es la dirección del eje de la pieza), por lo que tiene sentido mantenerla como una dirección de referencia propia, mientras que R y T se funden en una sola "perpendicular".
3. **Simplicidad y practicidad normativa:** reducir de 9 constantes elásticas independientes a solo 3 (E_0, E_90, G) —y de 6 resistencias direccionales de plano a solo 2-3 por tipo de esfuerzo— permite tabular valores característicos por clase resistente (EN 338/EN 14080) de forma manejable y utilizable en el cálculo manual/normativo corriente, al costo de una pérdida de precisión que la normativa acepta a cambio de la practicidad (la diferencia entre R y T rara vez es determinante en el dimensionado ordinario de piezas estructurales, frente a otros factores mucho más influyentes como el contenido de humedad, la duración de la carga o el tamaño de la pieza — ver Pregunta 6 y S02E03 p.65-73).

**Referencias:** S02E03 - Propiedades mecánicas (p.4-24, descripción completa del comportamiento ortótropo con 3 direcciones L/R/T; p.29-32, simplificación a 2 direcciones —paralela/perpendicular—, E_0=E_L, E_90≈E_0/30 coníferas y E_0/15 frondosas, G≈E_0/16; p.52-61, módulo de elasticidad "aparente" y resistencias simplificadas).

---

### Pregunta 3 (6 puntos)

**Enunciado:** "En el contexto del ensayo de la pieza para la campaña de caracterización, describa las formas de medir el contenido de humedad vistas en el curso. Además, indique qué otros parámetros mínimos deben obtenerse en los ensayos."

**Concepto:** el contenido de humedad (CH) es una variable de control indispensable en cualquier ensayo de caracterización mecánica de la madera, porque —a diferencia de otros materiales estructurales— la resistencia y la rigidez de la madera son **muy sensibles al contenido de humedad** por debajo del punto de saturación de las fibras (PSF≈30%, S02E03 p.65); los ensayos normalizados de caracterización se realizan a **20±2°C y 65±5% HR** (condición que produce una humedad de equilibrio higroscópico ≈12% en coníferas, S02E03 p.65), por lo que debe verificarse/registrarse el CH real de cada probeta ensayada para poder corregir o descartar resultados fuera de rango.

**Desarrollo — formas de medir el contenido de humedad (S02E02, p.9-13):**

1. **Método gravimétrico (por secado en estufa) — método de referencia:**
   - Se pesa la muestra recién cortada/extraída, en su estado húmedo original: masa **m₁**.
   - Se seca la muestra en estufa a una temperatura de **103±2°C**, hasta que la diferencia entre pesadas sucesivas en un intervalo de 2 horas sea **menor al 0.1%** (criterio de masa constante, asegura que se alcanzó el estado anhidro).
   - Se pesa la muestra ya seca (anhidra): masa **m₀**.
   - Se calcula: **CH(%) = (m₁ − m₀)/m₀ × 100**.
   - Es un método **destructivo** (o al menos requiere secar la muestra) y de referencia, el más preciso, pero lento (requiere el ciclo completo de secado).

2. **Método eléctrico (xilohigrómetro):** dispositivos portátiles que miden un parámetro eléctrico de la madera (típicamente resistencia eléctrica entre dos electrodos clavados en la pieza, correlacionada empíricamente con el CH) para una estimación rápida y no destructiva. **Válido solo para CH<30%** (S02E02 p.13) — es decir, por debajo del punto de saturación de las fibras, porque por encima de él (agua libre en las cavidades celulares, sin unirse químicamamente a la pared celular) la correlación entre la propiedad eléctrica medida y el contenido de humedad deja de ser confiable/monotónica.

**Otros parámetros mínimos a obtener en los ensayos de caracterización (S03E02, p.7-9, "ensayos mínimos para determinar las propiedades mecánicas básicas"):**

Además del contenido de humedad (variable de control, no una propiedad mecánica en sí), los ensayos de caracterización estructural deben obtener, como mínimo, sobre cada pieza:
- **Densidad (ρ):** relación masa/volumen, medida (por convención) referida a un contenido de humedad de referencia del 12% (S02E02 p.36) — variable de entrada, junto con el diámetro del conector, de la resistencia al aplastamiento f_h,k en uniones (ver S09E02) y correlacionada con la resistencia mecánica global de la pieza.
- **Módulo de elasticidad en flexión (E₀,est o E_m):** obtenido de forma no destructiva mediante el ensayo de flexión en 4 puntos (ver Pregunta 3 del examen EM 2026-03 para el desarrollo completo del ensayo, S03E02 p.15-27), aplicando niveles de carga bajos dentro del rango elástico.
- **Resistencia a flexión (f_m):** obtenida llevando la misma probeta hasta rotura, en continuación del ensayo anterior (S03E02 p.28: f_m=3·F·a/(b·h²)).

Estas tres propiedades básicas (densidad, E₀, f_m) son las que, procesadas estadísticamente (percentil 5% para resistencia y densidad, valor medio para E — EN 384/EN 14358), alimentan tanto la asignación de clases resistentes por clasificación visual o mecánica (EN 338, ver Preguntas 1-2 del examen EM 2026-03) como la calibración de máquinas de clasificación mecánica (EN 14081-2).

**Referencias:** S02E02 - Propiedades físicas (p.9-10, método gravimétrico de determinación del CH: CH=(m₁−m₀)/m₀·100, secado a 103±2°C hasta masa constante; p.13, xilohigrómetros, válidos para CH<30%; p.36, densidad referida a CH=12%); S02E03 - Propiedades mecánicas (p.65, sensibilidad de la resistencia/rigidez al CH por debajo del PSF, condiciones normalizadas de ensayo 20±2°C y 65±5%HR); S03E02 - Madera aserrada 2 (p.7-9, ensayos mínimos: E₀,est, f_m, densidad; p.15-28, ensayo de flexión en 4 puntos).

---

### Pregunta 4 (8 puntos)

**Enunciado:** "Considere ahora la estructura representada en la figura del ejercicio práctico. Según el Código Técnico de la Edificación (CTE), ¿qué tipos de flechas deben limitarse en una estructura? ¿A qué corresponde cada una de ellas? Indique cuáles de estas limitaciones aplican a la cubierta del ejercicio y cuáles no, justificando su respuesta en cada caso."

**Concepto:** el CTE (a través del anexo nacional de EC5) define **tres** verificaciones de flecha, cada una asociada a un objetivo de servicio distinto y por tanto relevante solo cuando existe, sobre el elemento en cuestión, algo que proteger frente a ese modo de daño concreto — no las tres aplican automáticamente a todo elemento estructural (S08E01, p.37).

**Desarrollo — los tres tipos de flecha del CTE y a qué corresponden (S08E01, p.37):**

1. **Flecha activa (w_activa)** — protege la **integridad de los elementos constructivos** (tabiques, cerramientos o acabados frágiles/rígidos) que se construyen o instalan **después** de la puesta en obra del elemento estructural portante. Es "activa" porque solo cuenta la deformación que ocurre a partir de ese momento (no toda la flecha final, sino la que puede fisurar/dañar lo construido encima o debajo con posterioridad):

   w_activa = k_def·w_G + w_Q1 + k_def·ψ_2,1·w_Q1 + Σψ_0,i·w_Qi + Σk_def·ψ_2,i·w_Qi

2. **Flecha instantánea de las cargas variables (w_instantánea)** — protege el **confort de los usuarios**: la deformación que se percibe bajo la acción de corta duración de las cargas variables (p.ej. al caminar sobre un piso), sin incluir el efecto diferido ni la deformación bajo las cargas permanentes (que el usuario no percibe como "movimiento" porque ya está presente de forma estable):

   w_instantánea = w_Q1 + Σψ_0,i·w_Qi

3. **Flecha neta final o a largo plazo (w_neta,final)** — protege la **apariencia en obra**: la deformación visible acumulada a largo plazo (instantánea+diferida, con las variables en su valor cuasi-permanente ψ₂), descontando la contraflecha de fabricación si existe:

   w_net,f = (1+k_def)·w_G + Σψ_2,i·(1+k_def)·w_Qi − w_c

**Aplicación a la cubierta del ejercicio (nave industrial, almacén de papel, cercha tipo Fink con correas y cordones):**

- **Flecha activa (integridad): NO aplica.** El enunciado no menciona ningún elemento constructivo frágil o rígido apoyado sobre o colgado de la cercha/correas que deba protegerse frente a la deformación posterior a su puesta en obra (no hay cielorraso, tabiquería suspendida, ni acabados rígidos descritos para esta nave de almacenaje). Sin un elemento sensible que proteger, el criterio de integridad carece de objeto en este caso.
- **Flecha instantánea (confort de usuarios): NO aplica** (o aplica de forma marginal, sin ser gobernante). Este criterio está pensado para elementos **transitables por personas** en su uso normal (típicamente entrepisos), donde la deformación bajo cargas variables de corta duración se percibe físicamente al caminar. La cubierta de una nave industrial de almacenaje no es un elemento transitable por los usuarios del edificio en su uso normal (el tránsito ocasional de mantenimiento no constituye el "uso normal" que este criterio busca proteger), por lo que no hay usuarios expuestos a percibir esa deformación.
- **Flecha neta final (apariencia): SÍ aplica.** Es el criterio relevante para una estructura de cubierta: limita la deformación visible a largo plazo de la cercha y sus correas (relevante estéticamente si la cubierta queda vista desde el interior de la nave, como es habitual en construcciones industriales) y, adicionalmente —aunque el enunciado no lo pida explícitamente—, una deformación excesiva a largo plazo en una cubierta de poca pendiente puede favorecer la acumulación de agua de lluvia en las zonas más deformadas (riesgo de empozamiento), motivo adicional por el que este criterio es el que efectivamente gobierna en cubiertas.

**Referencias:** S08E01 - Estado límite de deflexiones (p.5, por qué limitar las deformaciones —integridad, confort, apariencia—; p.37, definición y fórmula CTE de flecha activa/instantánea/neta final y a qué protege cada una).

---

### Pregunta 5 (5 puntos)

**Enunciado:** "Escriba una combinación de acciones, incluyendo los efectos diferidos, para una de las flechas que deben limitarse en la cubierta del ejercicio. Explique la configuración de dicha combinación, justificando la selección de acciones, los factores de combinación aplicados y la consideración de los efectos a largo plazo en la deformación de la estructura."

**Concepto:** de las tres flechas del CTE (Pregunta 4), la que aplica a esta cubierta es la **flecha neta final (w_net,f)**, criterio de apariencia/deformación a largo plazo. Se desarrolla su combinación de acciones con las cargas específicas del ejercicio (permanente q_PP, sobrecarga de uso q_SCU con ψ₂=0.3, viento q_W con ψ₂=0).

**Desarrollo:**

w_net,f = (1+k_def)·w_G + Σψ_2,i·(1+k_def)·w_Qi − w_c

Con las acciones del ejercicio, G=q_PP (permanente) y dos variables, Q_1=q_SCU (ψ₂=0.3) y Q_2=q_W (ψ₂=0):

**w_net,f = (1+k_def)·w_PP + ψ_2,SCU·(1+k_def)·w_SCU + ψ_2,W·(1+k_def)·w_W − w_c**

**w_net,f = (1+k_def)·(w_PP + 0.3·w_SCU) − w_c** (el término del viento se anula porque ψ_2,W=0)

donde w_PP, w_SCU son las deformaciones **instantáneas** (elásticas) bajo el valor característico de cada acción por separado (calculadas con las propiedades de rigidez de cordones/correas —E_0,mean, G— y la carga distribuida correspondiente, análogo a las fórmulas w_inst=5ql⁴/(384EI)·[1+(24/25)(E/G)(h/l)²] de S08E01 p.8), y w_c es la contraflecha de fabricación (si se hubiera dado en el enunciado; se asume w_c=0 si no se indica explícitamente).

**Justificación de la configuración:**

1. **Selección de acciones — por qué se incluyen G y SCU pero el viento se anula:** las tres acciones del ejercicio (permanente, SCU, viento) actúan sobre la cubierta, pero la flecha neta final usa el valor **cuasi-permanente (ψ₂)** de cada variable — es decir, el valor que la acción supera durante gran parte de la vida útil de la estructura (S06E02/S08E01 p.4). El viento es, por naturaleza, una acción de corta duración cuya intensidad característica se da solo durante ráfagas puntuales; su valor cuasi-permanente es **ψ₂,W=0** (dato del enunciado), reflejando que el viento no contribuye de forma sostenida a la deformación a largo plazo de la estructura. La sobrecarga de uso, en cambio, sí tiene un valor cuasi-permanente no nulo (ψ₂,SCU=0.3), porque parte de ella (p.ej. equipos o materiales de mantenimiento sobre la cubierta) puede estar presente de forma más prolongada.
2. **Por qué se pondera con k_def y no con el efecto instantáneo puro:** el término (1+k_def) captura el hecho de que, bajo carga sostenida en el tiempo, la madera sigue deformándose por fluencia (deformación diferida, wcreep=winst·k_def) más allá de la deformación elástica instantánea inicial — este es el "efecto a largo plazo" que la pregunta pide considerar explícitamente. El coeficiente k_def depende de la clase de servicio del ambiente (aquí CS1, nave con HR 40-60%) y del material (distinto para madera aserrada/laminada que para tableros derivados de la madera — ver `TABLAS.md`).
3. **Por qué se aplica el mismo (1+k_def) tanto a G como a Q_SCU (ponderada por ψ₂):** ambas contribuyen a la deformación a largo plazo porque ambas tienen parte de su efecto presente de forma sostenida (la permanente, siempre; la SCU, en su fracción cuasi-permanente ψ₂·Q_SCU) — de ahí que la fórmula general trate a G con factor pleno (1+k_def) y a cada variable con su fracción cuasi-permanente multiplicada por el mismo factor de fluencia.
4. **Contraflecha w_c:** se resta al final porque, si la pieza se fabrica con una curvatura contraria a la deformación en servicio (típicamente entre 1.35 y 1.45 veces la flecha instantánea debida a las cargas permanentes, S08E01 p.21), la deformación neta observable respecto a la línea recta entre apoyos es menor que la flecha total calculada.

**Referencias:** S08E01 - Estado límite de deflexiones (p.20-25, componentes de la deformación EC5: w_inst, w_creep=w_inst·k_def, contraflecha w_c; p.28, combinación cuasi-permanente ΣG_k+Σψ₂,i·Q_k,i; p.37, fórmula CTE de w_net,f); S06E02 - Acciones y combinaciones de acciones (definición de ψ₂, valor cuasi-permanente).

---

### Pregunta 6 (5 puntos)

**Enunciado:** "¿Qué particularidades presenta el cálculo de deflexiones en estructuras de madera en comparación con otros materiales como el acero o el hormigón?"

**Concepto:** la madera presenta varias particularidades en el cálculo de deformaciones que no tienen equivalente directo (o tienen una magnitud muy distinta) en acero u hormigón, derivadas de sus propiedades intrínsecas: bajo módulo de elasticidad, baja rigidez a cortante relativa, comportamiento viscoelástico (fluencia) marcado, y sensibilidad higroscópica.

**Desarrollo — particularidades (S08E01 p.8-17; S02E03 p.62):**

1. **Mayor influencia de la deformación por cortante en la flecha instantánea.** En la madera, la relación E/G≈16 (simplificación estructural, ver Pregunta 2: G≈E₀/16) es mucho más alta que en acero (E/G≈2.6) u hormigón (E/G≈2.5) — es decir, la madera es **comparativamente mucho más flexible a cortante** respecto a su propia rigidez a flexión que los otros dos materiales. Por eso el cálculo de la flecha instantánea en vigas de madera **debe incluir explícitamente el término de corrección por cortante** (p.ej. w_inst=[5ql⁴/(384EI)]·[1+(24/25)(E/G)(h/l)²] para carga uniforme, S08E01 p.8), término que en vigas esbeltas de acero u hormigón habitualmente se desprecia sin pérdida relevante de precisión.
2. **Deformación diferida (fluencia, creep) significativa incluso a temperatura ambiente bajo carga sostenida.** La madera es un material marcadamente **viscoelástico**: bajo carga permanente, la deformación sigue aumentando con el tiempo (aunque con incrementos decrecientes) hasta estabilizarse en un valor final w_a, mucho mayor que la deformación elástica instantánea inicial (S08E01 p.10-13). Este efecto se modela con el coeficiente **k_def** (w_creep=w_inst·k_def), que depende de la **clase de servicio** (humedad del ambiente) — a mayor humedad, mayor k_def. El acero prácticamente no exhibe fluencia a temperatura ambiente (solo a alta temperatura), y si bien el hormigón también fluye, lo hace por un mecanismo físico distinto (migración de agua en la pasta de cemento) con una formulación y magnitud propias (no comparables directamente al k_def de la madera).
3. **Sensibilidad de la deformación al contenido de humedad, más allá del efecto en la rigidez.** Los cambios de humedad ambiental producen directamente **cambios dimensionales** en la pieza de madera (hinchazón/merma, anisótropos: la contracción tangencial es varias veces mayor que la radial, y la longitudinal es prácticamente despreciable salvo condiciones especiales) que pueden inducir **deformaciones adicionales no debidas a la carga**: gradientes de humedad entre caras opuestas de una pieza (p.ej. una cara más expuesta que otra) generan una curvatura adicional por contracción diferencial (S08E01 p.45-46, ejemplo numérico de una viga con gradiente de humedad entre caras), y en estructuras hiperestáticas los cambios de humedad pueden inducir tensiones adicionales al restringirse el movimiento libre (S08E01 p.47, ejemplo de pórtico triarticulado). Este mecanismo de deformación —de origen higroscópico, no mecánico— no tiene equivalente relevante en acero, y en hormigón se manifiesta de forma distinta (retracción de fraguado, un fenómeno químico de otra naturaleza).
4. **Menor módulo de elasticidad absoluto.** E_madera≈11 000 MPa, frente a E_hormigón≈25 000 MPa (∼2.3 veces mayor) y E_acero≈210 000 MPa (∼19 veces mayor) (S02E03 p.62) — para una misma solicitación y sección equivalente, la madera se deforma más, lo que hace que en muchos casos el dimensionado de piezas de madera esté gobernado por el **Estado Límite de Servicio (deformaciones)** antes que por el Estado Límite Último (resistencia) — situación menos frecuente en estructuras de acero u hormigón de proporciones habituales.

**Referencias:** S08E01 - Estado límite de deflexiones (p.8, relación E/G≈16 en madera vs. ≈2.6 acero / ≈2.5 hormigón; p.10-13, deformación diferida por fluencia bajo carga permanente, coeficiente k_def; p.44-47, influencia del contenido de humedad en la deformación —contracción anisótropa, gradientes de humedad, estructuras hiperestáticas—); S02E03 - Propiedades mecánicas (p.62, comparación de E, resistencias entre madera/hormigón/acero).

---

*(Parte teórica completa: 6/6 preguntas resueltas. Continúa en una próxima corrida: Partes a/b/c de la parte práctica.)*
