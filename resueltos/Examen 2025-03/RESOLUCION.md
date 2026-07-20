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

*(Preguntas 1-3 de la parte teórica completas. Continúa en una próxima corrida: Preguntas 4-6 de la parte teórica y Partes a/b/c de la parte práctica.)*
