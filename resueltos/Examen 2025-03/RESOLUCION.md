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

**Nudos del cordón superior** (recta A–Apex–B, pendiente constante en cada mitad, **6 paneles de igual longitud real**, no 4 como en una primera lectura menos cuidadosa de la figura): A=(0,0) — R1=(3, 1.50) — Q1=(6, 3.00) — Apex=(9, 4.50) — Q2=(12, 3.00) — R2=(15, 1.50) — B=(18,0). Los 7 puntos son colineales por mitad (A,R1,Q1,Apex por un lado; Apex,Q2,R2,B por el otro): el cordón superior es una única recta por faldón, con nudos intermedios en R1/Q1/Q2/R2 donde concurren diagonales o montantes, no quiebres geométricos. *(Nota de corrección: una primera reconstrucción de la geometría, a partir de imágenes de menor resolución, omitió los nudos R1 y R2 —ocultos entre las marcas de correas— y asumía solo 4 nudos de cordón superior (A,Q1,Apex,Q2,B). Un reexamen a resolución ultra-alta del PDF vectorial de la letra reveló los nudos adicionales R1/R2, cada uno con su propia diagonal descendente; esta corrección afecta la tributaria de correas de la Parte a y la fuerza axil del montante de la Parte b, ya corregidas más abajo.)*

- Ángulo del cordón superior con la horizontal: α = atan(4.5/9.0) = **26.565°** (cos α=0.8944, sin α=0.4472), constante en toda la longitud de cada faldón.
- Longitud de cada uno de los 6 paneles del cordón superior (A–R1, R1–Q1, Q1–Apex, Apex–Q2, Q2–R2, R2–B): **3.354 m** (=√(3²+1.5²), igual que el paso horizontal de 3.00 m del cordón inferior).
- Otras longitudes: P1–R1 = **1.50 m** (vertical, =altura de R1 sobre el cordón inferior); R1–P2 (diagonal) = **3.354 m**; P2–Q1 (montante) = **3.00 m** (vertical); Q1–C (diagonal) = **4.243 m**; C–Apex (pendolón) = **4.50 m** (vertical).

**Barras y patrón de triangulación (tipo Fink/"W"), todos los nudos articulados — 21 barras, 12 nudos, 3 reacciones (2·12=21+3=24, isostática):**
- Cordón inferior: A–P1–P2–C–P4–P5–B (6 tramos de 3.00 m).
- Cordón superior: A–R1–Q1–Apex–Q2–R2–B (6 tramos de 3.354 m, recta por mitad).
- Verticales: P1–R1, **P2–Q1 (montante, el señalado "montante" en la figura)**, C–Apex (pendolón central), P4–Q2 (montante simétrico), P5–R2.
- Diagonales: R1–P2, Q1–C, Q2–C, R2–P4 (cada nudo intermedio del cordón superior conecta diagonalmente con el siguiente nudo del cordón inferior, patrón "en W" característico de la cercha Fink).
- Nudo P1 (y simétricamente P5): solo 3 barras concurren (cordón inferior izquierdo, cordón inferior derecho —colineales— y la vertical a R1/R2) sin carga externa aplicada → por equilibrio, **P1–R1 y P5–R2 son barras de fuerza nula** para cualquier combinación de cargas aplicadas solo sobre el cordón superior (teorema de barra de fuerza nula: 2 barras colineales + 1 no colineal, sin carga en el nudo).
- **Correas:** apoyadas sobre el cordón superior en puntos intermedios entre nudos (marcas perpendiculares en la figura), con espaciamiento uniforme dentro de cada uno de los 6 paneles de 3.354 m: **3 correas equiespaciadas a 1.118 m** en los paneles exteriores A–R1 y R2–B, y **2 correas equiespaciadas a 1.677 m** en los 4 paneles interiores (R1–Q1, Q1–Apex, Apex–Q2, Q2–R2). La correa señalada en la figura ("correa") es la que está en el punto medio del panel Q2–R2 (a 1.677 m tanto de Q2 como de R2) — usada en la Parte a.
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

*(Parte teórica completa: 6/6 preguntas resueltas.)*

---

## Parte práctica

### Parte a (23 puntos)

**Enunciado:** "Realizar la comprobación a flexión esviada con inestabilidad de la correa indicada en la figura para la combinación persistente que considera a la sobrecarga de uso como acción principal y que no considera al viento como acción concomitante. Para la verificación, considerar un coeficiente de carga compartida k_sys=1.1."

**Comprobación que corresponde y por qué:** la correa es una viga biapoyada (apoyo en cada cercha, luz=separación entre cerchas=4.00 m) que recibe la carga de la cubierta **inclinada** (aplicada verticalmente por gravedad, pero la correa está orientada según la pendiente del faldón). Al descomponer la carga vertical según los ejes locales de la sección inclinada, aparecen **dos componentes de flexión simultáneas**: una perpendicular a la cubierta (que flecta a la correa según su eje fuerte y, con h=200 mm) y otra paralela a la cubierta, en la dirección de la pendiente (que flecta según su eje débil z, con b=60 mm) — esto es exactamente la **flexión esviada** (S07E06, "4. FLEXIÓN ESVIADA: ejemplo cálculo correa", el mismo caso de estudio que este ejercicio). No hay esfuerzo axil en la correa (no forma parte de la triangulación de la cercha, solo se apoya sobre el cordón superior), por lo que no corresponde flexo-compresión ni flexo-tracción. El enunciado exige explícitamente considerar los **efectos de inestabilidad**: dado que el eje fuerte de flexión (y, la dirección con mayor momento y mayor rigidez) puede sufrir **vuelco lateral** (pandeo lateral-torsional, S07E05) si el borde comprimido no está impedido lateralmente en toda su longitud — dato no garantizado en el enunciado para la correa (a diferencia de la Parte b, donde sí se indica explícitamente el arriostramiento de los nudos de la cercha) —, corresponde calcular el coeficiente k_crit correspondiente y no asumirlo igual a 1.

#### 1. Geometría de la correa y tributaria de carga

La correa señalada en la figura se ubica en el **punto medio del panel Q2–R2** del cordón superior (ver geometría corregida en "Datos generales" — nudos R1/R2 intermedios, cada panel de 3.354 m de longitud real). Con la geometría reconstruida de la figura:

- Ángulo del faldón: **α = atan(4.5/9.0) = 26.565°** (cos α=0.8944, sin α=0.4472).
- El panel Q2–R2 (longitud real 3.354 m) tiene **una única correa intermedia** en su punto medio (verificado con zoom ultra alta resolución sobre el PDF vectorial de la letra) → **espaciamiento entre correas = 3.354/2 = 1.677 m**, medido a lo largo de la pendiente real del faldón (no en proyección horizontal).
- **Luz de la correa:** 4.00 m (separación entre cerchas — las correas apoyan de cercha a cercha, en la dirección de la cumbrera, perpendicular al plano de la cercha).
- **Ancho tributario de carga:** 1.677 m (espaciamiento entre correas a ambos lados de la marcada, ya que la carga se reparte "equitativamente" según el enunciado — para una correa interior con vecinas equiespaciadas a ambos lados, el ancho tributario iguala el espaciamiento).

*(Nota de verificación: el cordón superior tiene 6 paneles de igual longitud real (3.354 m cada uno): A–R1, R1–Q1, Q1–Apex, Apex–Q2, Q2–R2, R2–B. Los paneles exteriores (A–R1, R2–B) tienen 3 correas equiespaciadas a 1.118 m; los 4 paneles interiores tienen 2 correas equiespaciadas a 1.677 m cada uno. La correa marcada con la etiqueta "correa" en la figura es la del panel Q2–R2, con tributaria 1.677 m.)*

#### 2. Combinación de acciones (S06E02) y carga de diseño sobre la correa

Combinación persistente/transitoria (fundamental ELU) con la sobrecarga de uso como acción principal y **sin viento** (excluido explícitamente por el enunciado, ni siquiera como concomitante):

q_d = γ_G·q_PP + γ_Q·q_SCU = 1.35·q_PP + 1.5·q_SCU

q_d = 1.35·0.60 + 1.5·0.40 = 0.81 + 0.60 = **1.41 kN/m²**

Multiplicando por el ancho tributario (1.677 m) se obtiene la carga lineal vertical sobre la correa:

**q_d = 1.41 × 1.677 ≈ 2.365 kN/m** (vertical, por gravedad)

#### 3. Descomposición en ejes locales de la correa (flexión esviada)

La correa está orientada con su mayor rigidez (h=200 mm) en el plano perpendicular a la cubierta (dato del enunciado). La carga vertical q_d, actuando sobre una correa inclinada un ángulo α respecto a la horizontal, se descompone en:

- **Componente perpendicular a la cubierta** (flecta según el eje fuerte y): q_⊥ = q_d·cos α = 2.365×0.8944 ≈ **2.115 kN/m**
- **Componente paralela a la cubierta, en la dirección de la pendiente** (flecta según el eje débil z): q_∥ = q_d·sin α = 2.365×0.4472 ≈ **1.058 kN/m**

Momentos de diseño (correa biapoyada, luz L=4.00 m, carga uniforme):

M_y,d = q_⊥·L²/8 = 2.115×4.00²/8 ≈ **4.230 kN·m**
M_z,d = q_∥·L²/8 = 1.058×4.00²/8 ≈ **2.115 kN·m**

#### 4. Tensiones de diseño (sección 60×200 mm²)

W_y = b·h²/6 = 60×200²/6 = 400 000 mm³ ; W_z = h·b²/6 = 200×60²/6 = 120 000 mm³

σ_m,y,d = M_y,d/W_y = 4.230×10⁶/400 000 ≈ **10.58 MPa**
σ_m,z,d = M_z,d/W_z = 2.115×10⁶/120 000 ≈ **17.63 MPa**

(Nótese que, pese a que M_z,d es la mitad de M_y,d, σ_m,z,d resulta **mayor** que σ_m,y,d: es la esencia de la flexión esviada en correas de sección esbelta — el módulo resistente del eje débil, W_z, es 3.33 veces menor que W_y, penalizando la componente paralela a la pendiente pese a ser la de menor momento.)

#### 5. Resistencias de diseño (S07E01 + S03E01, C24 aserrada, ver `TABLAS.md`)

- **f_m,k = 24.0 MPa** (C24, EN 338:2010).
- **k_mod = 0.80** — Tabla 3.1 EC5: madera aserrada, clase de servicio 1 (nave con HR 40-60%, coherente con CS1), duración **media** — la única acción variable presente en esta combinación es la sobrecarga de uso (el viento está excluido por el enunciado), y su duración es media (dato del enunciado general).
- **γ_M = 1.3** (madera aserrada, EC5 Table 2.3).
- **k_sys = 1.1** — impuesto explícitamente por el enunciado (correas de cubierta con reparto transversal vía el sistema de cubierta, S07E01 p.13).
- **k_h** (S07E01 p.12, madera aserrada): k_h,y = 1.0 (h=200 mm ≥150 mm, no aplica); k_h,z = mín{(150/60)^0.2 ; 1.3} ≈ **1.201** (b=60 mm<150 mm). *(Metodología verificada contra el ejemplo del propio teórico S07E06 "FLEXIÓN ESVIADA: ejemplo cálculo correa", que aplica exactamente el mismo criterio con b=80 mm → k_h,z=1.13.)*

f_m,y,d = k_mod·k_sys·(f_m,k·k_h,y/γ_M) = 0.80×1.1×(24.0×1.0/1.3) ≈ **16.25 MPa**
f_m,z,d = k_mod·k_sys·(f_m,k·k_h,z/γ_M) = 0.80×1.1×(24.0×1.201/1.3) ≈ **19.51 MPa**

#### 6. Coeficiente de inestabilidad por vuelco lateral k_crit (S07E05)

El eje fuerte (y) de la correa puede pandear lateral-torsionalmente si su borde comprimido no está arriostrado en toda su longitud (no garantizado por el enunciado para la correa). Metodología de la "nueva versión de EC5" (formato Ayrton-Perry, análogo al k_c de pilares — S07E05 p.11-16):

**Esbeltez relativa en flexión:**

λ_rel,m = √(f_m,k / σ_m,crit)

σ_m,crit = [π·b² / (4·h·l_ef)] · √(1−0.63·b/h) · E_0,05

con **l_ef = L/(k₁·k_ecc)**: para viga biapoyada con apoyos en horquilla (fork-supported) bajo carga uniformemente repartida, **k₁=1.13** (Tabla B.3, caso (g), S07E05 p.13); se asume carga aplicada en el centro de gravedad de la sección (hipótesis base del modelo de Flint 1950, S07E05 p.4), por lo que **k_ecc=1** (excentricidad a_z=0).

l_ef = 4000/(1.13×1) ≈ **3540 mm**

Con **E_0,05 = 7400 N/mm²** (C24) y **G_0,05 ≈ E_0,05/16 ≈ 462.5 N/mm²** (aproximación de la simplificación estructural E/G≈16, S02E03 — EN 338 no tabula G_0,05 para madera aserrada, solo G_mean, ver nota de verificación en `TABLAS.md`):

σ_m,crit = [π×60²/(4×200×3540)] × √(1−0.63×60/200) × 7400 ≈ **26.61 MPa**

λ_rel,m = √(24.0/26.61) ≈ **0.950** (>0.75, por lo que el vuelco lateral gobierna y k_crit<1: no puede tomarse k_crit=1 directamente).

**Factores de imperfección** (Tabla 8.2 EC5 "nueva versión", S07E05 p.16 — madera **aserrada**, e=1/400):

θ_twist = L/(1500·h) = 4000/(1500×200) ≈ 0.01333
β_θ = θ_twist·(h/b) = 0.01333×(200/60) ≈ **0.0444**
β_m = e·(h/b)·(π/2)·√(E_0,k/G_0,k) = (1/400)×(200/60)×(π/2)×√(7400/462.5) = (1/400)×3.333×1.571×4.0 ≈ **0.0524**

φ_m = 0.5·[1+β_θ+β_m·(λ_rel,m−0.55)+λ_rel,m²] = 0.5×[1+0.0444+0.0524×(0.950−0.55)+0.950²] ≈ **0.984**

**k_crit = 1/(φ_m+√(φ_m²−λ_rel,m²)) ≈ 1/(0.984+√(0.968−0.902)) ≈ 0.807**

*(Nota de verificación de notación: el propio teórico S07E05 llama a este coeficiente "k_m" en sus fórmulas de derivación (p.11-16) pero "k_crit" en su resumen final (p.33) y en la fórmula combinada de S07E06 (DIN 1052:2008, p.16-17); en esa misma fórmula combinada de S07E06 el símbolo "k_m" se reutiliza con un significado **distinto**: el factor de reducción por flexión esviada (0.7 para secciones rectangulares, el mismo rol que "k_red" en la verificación sin inestabilidad). Para evitar la ambigüedad, en esta resolución se llama **k_crit** al coeficiente de vuelco lateral (función de λ_rel,m) y **k_m=0.7** al coeficiente de flexión esviada, siguiendo la notación EC5 estándar.)*

#### 7. Verificación a flexión esviada con inestabilidad (S07E06, fórmula DIN 1052:2008 con N_d=0)

Con esfuerzo axil nulo (σ_c,0,d=0), la fórmula general de flexo-compresión con pandeo y vuelco lateral simultáneos (S07E06 p.16-17) se reduce a las dos comprobaciones de interacción biaxial con inestabilidad en el eje y:

σ_m,y,d/(k_crit·f_m,y,d) + k_m·(σ_m,z,d/f_m,z,d) ≤ 1
k_m·(σ_m,y,d/f_m,y,d) + (σ_m,z,d/f_m,z,d) ≤ 1

con **k_m = 0.7** (secciones rectangulares en madera aserrada, MLE o microlaminada, S07E06 p.7,11).

**Verificación 1:** 10.58/(0.807×16.25) + 0.7×(17.63/19.51) = 10.58/13.11 + 0.7×0.904 = 0.807 + 0.633 = **1.439**

**Verificación 2:** 0.7×(10.58/16.25) + 17.63/19.51 = 0.7×0.651 + 0.904 = 0.456 + 0.904 = **1.359**

**Gobierna la Verificación 1: coeficiente de verificación a flexión esviada con inestabilidad ≈ 1.44 → 144 %. NO CUMPLE.**

*(Para contexto: incluso sin considerar los efectos de inestabilidad —es decir, con k_crit=1 en la Verificación 1—, los coeficientes resultan 1.28 y 1.36 respectivamente: la sección **ya incumple por flexión esviada simple**, dominado principalmente por el término del eje débil z (σ_m,z,d/f_m,z,d≈0.90 por sí solo). La inestabilidad por vuelco lateral empeora adicionalmente el término del eje y —de 0.651 a 0.807—, pero no es la causa principal del incumplimiento: la correa de 60×200 mm² en C24 resulta insuficiente frente a la componente de carga paralela a la pendiente (flexión según el eje débil).)*

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen (ver nota al inicio del documento).

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación fundamental ELU, sin concomitancia del viento por indicación expresa del enunciado); S07E01 - Flexión simple y tracción-compresión paralela a la fibra (p.9 Tabla 3.1 k_mod, p.8 Table 2.3 γ_M, p.12-13 k_h y k_sys); S07E05 - Inestabilidad en vigas flexionadas (p.4-9 M_crit/σ_m,crit de Flint 1950 y simplificación EC5 para sección rectangular; p.11-13 λ_rel,m, l_m,ef=L/(k1·kecc), Tabla B.3 caso (g) k1=1.13 para viga biapoyada con carga uniforme; p.15-16 φ_m, β_θ, β_m, k_crit, Tabla 8.2 factores de imperfección, e=1/400 aserrada); S07E06 - Combinación de esfuerzos (p.3-5 flexión esviada sin inestabilidad, k_red=0.7, ejemplo numérico de correa; p.16-17 fórmula combinada DIN 1052:2008 con k_crit y k_m, resumen de notación EC5 vs. DIN); S02E03 - Propiedades mecánicas (p.32, aproximación G≈E_0/16 usada para estimar G_0,05, no tabulado en EN 338 para madera aserrada); EN 338:2010 (valores característicos C24).

*(Parte a completa.)*

---

### Parte b (23 puntos)

**Enunciado:** "Calcular el coeficiente de verificación de tracción o compresión con inestabilidad del montante indicado en la figura para la combinación accidental de incendio que considera al viento como acción principal y a la sobrecarga de uso como acción concomitante. Para la verificación, tener en cuenta los siguientes puntos: todos los nudos de la cercha tienen impedido el desplazamiento perpendicular al plano de la cercha y restringen el giro torsional de los elementos; el montante está expuesto en ambas caras y en ambos cantos; el tiempo de exposición a fuego es de 30 minutos."

**Comprobación que corresponde y por qué:** el montante (barra vertical P2–Q1, articulada en ambos extremos) trabaja únicamente a **esfuerzo axil** (tracción o compresión, sin flexión, por ser una barra de cercha de nudos articulados sin carga aplicada directamente sobre ella). El enunciado pide explícitamente considerar los **efectos de inestabilidad**, lo cual solo es relevante **si el resultado es compresión** (una barra traccionada no pandea) — por eso primero hay que **determinar el signo del esfuerzo** para esta combinación específica mediante el análisis de la cercha, y solo si resulta compresión corresponde además calcular k_c (S07E04). El dato "todos los nudos... restringen el giro torsional" fija la longitud de pandeo torsional (si aplicara) igual a la longitud real de la barra (sin reducción ni amplificación). Al ser una situación accidental de incendio, corresponde además la **comprobación a fuego por sección reducida** (S07E08), con las **cuatro caras expuestas** (ambas caras y ambos cantos, dato del enunciado) dado que el montante, a diferencia de los cordones, no tiene ninguna cara protegida por contacto con otro elemento.

#### 1. Combinación de acciones accidental de incendio (S06E02)

Situación accidental, con el **viento como acción principal** (entra con su valor **frecuente**, ψ_1,W=0.2) y la **sobrecarga de uso como concomitante** (entra con su valor **cuasi-permanente**, ψ_2,SCU=0.3); la carga permanente entra con su valor característico completo (sin mayorar, situación accidental):

q_grav = q_PP + ψ_2,SCU·q_SCU = 0.60 + 0.3×0.40 = **0.72 kN/m²** (gravitatoria, vertical, hacia abajo)
q_wind = ψ_1,W·q_W = 0.2×0.80 = **0.16 kN/m²** (perpendicular a la cubierta, dato de la figura: el viento actúa como **succión**, hacia afuera de la cubierta — sentido **opuesto** al de las cargas gravitatorias, a diferencia de considerarlo como presión)

#### 2. Geometría corregida de la cercha y cargas nodales

*(Ver "Datos generales" arriba para la reconstrucción geométrica completa, corregida tras un reexamen a resolución ultra-alta del PDF vectorial: el cordón superior tiene 6 paneles iguales de 3.354 m, con nudos A–R1–Q1–Apex–Q2–R2–B, y diagonales R1–P2, Q1–C, Q2–C, R2–P4.)*

Convirtiendo a carga por metro de cordón superior (multiplicando por la separación entre cerchas, 4.00 m):

q_grav = 0.72×4.00 = **2.88 kN/m** (vertical) ; q_wind = 0.16×4.00 = **0.64 kN/m** (perpendicular, succión)

Vector de carga por metro sobre el faldón izquierdo (dirección perpendicular "hacia afuera" = (−sin α, cos α), succión):

**q_izq = (0, −2.88) + 0.64·(−sin α, cos α) = (−0.286, −2.308) kN/m**

Cargas nodales (lumping por mitad de panel adyacente, paneles de 3.354 m):

F_A = q_izq×(3.354/2) = **(−0.48, −3.870) kN** ; F_R1 = q_izq×3.354 = **(−0.96, −7.740) kN**

#### 3. Miembros de fuerza nula (por inspección, S07E01/geometría de cercha)

En el nudo P1 concurren solo 3 barras: cordón inferior A–P1 y P1–P2 (colineales, horizontales) y la vertical P1–R1 — sin carga externa aplicada en P1. Por equilibrio perpendicular a las barras colineales: **N(P1–R1) = 0** (y, por simetría, N(P5–R2)=0 en el semipórtico derecho).

#### 4. Método de los nudos: A → P1 → R1 → P2 (para hallar el montante)

**Nudo A** (reacción Ay=23.219 kN —de la simetría de la cercha bajo esta carga simétrica—, Ax=0, carga local F_A): equilibrio de las 2 incógnitas N(A–P1) [horizontal] y N(A–R1) [según α]:

N(A–P1) ≈ **+39.18 kN** (tracción) ; N(A–R1) ≈ **−43.27 kN** (compresión)

**Nudo P1:** al ser N(P1–R1)=0 y no haber carga en P1, el cordón inferior no cambia de esfuerzo a través de este nudo: **N(P1–P2) = N(A–P1) ≈ +39.18 kN** (tracción).

**Nudo R1** (carga local F_R1, entra N(A–R1) conocido, N(P1–R1)=0 conocido; incógnitas N(R1–Q1) [cordón superior] y N(R1–P2) [diagonal]):

N(R1–Q1) ≈ **−34.08 kN** (compresión) ; N(R1–P2) ≈ **−8.12 kN** (compresión)

**Nudo P2** (entra N(P1–P2) conocido y N(R1–P2) conocido, diagonal; incógnitas N(P2–C) [cordón inferior] y **N(P2–Q1) = N_montante** [vertical], sin carga externa en P2):

N(P2–C) ≈ **+31.92 kN** (tracción)

**N_montante = N(P2–Q1) ≈ +3.63 kN (TRACCIÓN)**

*(Verificado con Python mediante el método de los nudos secuencial descrito arriba, y contrastado con una resolución completa e independiente de toda la cercha —12 nudos, 21 barras, isostática— por equilibrio matricial: coincide exactamente, N_montante=3.6299 kN. Nótese que, por separado, la gravedad por sí sola traccionaría el montante y el viento (succión) por sí solo lo comprimiría —de magnitudes 1.677·q_grav y 1.875·q_wind respectivamente, por unidad de carga—; en esta combinación, al ser la componente gravitatoria muy superior a la de viento (ψ_1,W=0.2 reduce mucho el peso del viento frente al ψ_2,SCU=0.3 y el 100% de la permanente), termina gobernando la gravedad y el montante resulta traccionado.)*

Al resultar **tracción**, no corresponde verificar pandeo (una barra traccionada no pandea) — la comprobación se reduce a tracción simple sobre la sección reducida por fuego.

#### 5. Comprobación a fuego — sección eficaz (S07E08), montante GL24h 120×120 mm², 4 caras expuestas

**Velocidad de carbonización nominal:** montante de MLE de conífera, mismo criterio que en el cordón del examen EM 2026-03 (ρ_k≥290 kg/m³ para GL24h, ver `TABLAS.md`) → **β_n = 0.70 mm/min**.

d_char,n = β_n·t = 0.70×30 = **21 mm**

d_ef = d_char,n + k_0·d_0 = 21 + 1×7 = **28 mm** (k_0=1, t=30 min≥20 min)

**Sección eficaz** (montante 120×120 mm, **4 caras expuestas** — "ambas caras y ambos cantos", dato del enunciado — se descuenta d_ef de las 2 dimensiones):

b_ef = 120 − 2×28 = **64 mm** ; h_ef = 120 − 2×28 = **64 mm**
A_ef = 64×64 = **4096 mm²**

#### 6. Tensión y resistencia de diseño en situación de incendio

σ_t,0,d = N_Ed/A_ef = 3.63×10³/4096 ≈ **0.886 MPa**

f_t,0,d,fi = k_mod,fi·k_fi·f_t,0,k/γ_M,fi = 1×1.15×19.2/1 ≈ **22.08 MPa**

(con **f_t,0,k=19.2 MPa** para GL24h, EN 14080, ver `TABLAS.md`; **k_fi=1.15** para madera laminada encolada, **γ_M,fi=1.00**, **k_mod,fi=1.00** para el método de la sección reducida — mismos valores y justificación que en el examen EM 2026-03, Parte b.)

#### 7. Verificación

σ_t,0,d/f_t,0,d,fi = 0.886/22.08 ≈ **0.040**

**Coeficiente de verificación a tracción con sección reducida por fuego (situación de incendio, t=30 min) ≈ 0.040 → 4.0 %. CUMPLE**, con un margen de reserva muy amplio: el montante, aunque reducido a solo el 28% de su sección original (4096/14400 mm²) tras la carbonización de las 4 caras, resulta muy poco solicitado (N_Ed≈3.63 kN) frente a la resistencia a tracción de la madera laminada en situación de incendio (f_t,0,d,fi≈22.08 MPa aplicada sobre un área ya reducida).

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen (ver nota al inicio del documento).

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación accidental, viento como principal con ψ_1, SCU concomitante con ψ_2); S07E01 - Flexión simple y tracción-compresión paralela a la fibra (equilibrio de barras de cercha, miembros de fuerza nula); S07E04 - Inestabilidad en pilares comprimidos (no aplica aquí al resultar tracción, se documenta el criterio de decisión); S07E08 - Comprobación a fuego (β_n=0.70mm/min MLE conífera ρ≥290, d_ef=d_char,n+k_0·d_0, k_fi=1.15 MLE, f_d,fi=k_mod,fi·k_fi·f_k/γ_M,fi); EN 14080 (f_t,0,k GL24h).

*(Parte b completa.)*

---

### Parte c (14 puntos)

**Enunciado:** "Dimensionar la longitud mínima del cogote (a) y el ancho mínimo del apoyo (l) para la combinación persistente que considera a la sobrecarga de uso como acción principal y al viento como acción concomitante. En ambos casos expresar las dimensiones en mm, sin necesidad de incluir valores después de la coma."

**Corrección de una nota de la corrida anterior:** un examen preliminar de la figura de la pág. 3 de la letra (detalle del apoyo A, cordón superior encontrando al cordón inferior) había quedado sin resolver sobre cuál de los dos cordones lleva la entalladura, con una hipótesis (equivocada) de aplicar el modelo de **viga con entalladura en el apoyo** (S07E02, Fig. 6.11, k_v). Un reexamen a resolución ultra-alta de esa figura muestra que **no es ese el caso**: el corte no es la entalladura de una viga continua, sino la unión tradicional a compresión llamada **"ensamble en barbilla simple" ("embarbillado")**, cubierta en **S09E01 - Tipos de uniones, p.14** ("UNIONES TRADICIONALES: Ensambles — 1.2. En barbilla simple"), con el mismo par de dimensiones **a** y **l** (allí llamada ℓ) que pide el enunciado — coincidencia que confirma que ésta es la referencia correcta y no S07E02/Fig.6.11.

**Comprobación que corresponde y por qué (S09E01 p.14):** el "cogote" es el punto donde el cordón superior (el **"par"**, en compresión) apoya sobre el cordón inferior (el **"tirante"**, en tracción) tallando en este último un rebaje ("barbilla") que recibe la punta del par. La fuerza de compresión de diseño en el par, F_d, se descompone en el nudo en dos efectos que hay que verificar por separado en el tirante:

- **Componente horizontal (F_x = F_d·cos β):** se transmite al tirante como un empuje que tiende a hacer deslizar/cortar la cuña de madera situada por delante del corte (entre el frente de la barbilla y el extremo del tirante) — de ahí que la comprobación relevante sea de **cortante paralelo a la fibra** sobre el plano horizontal de longitud **a** (el "cogote"): τ_d = F_x/(a·b) ≤ f_v,d.
- **Componente vertical (F_z, que coincide con la reacción de apoyo R_d):** se transmite del tirante al apoyo (muro/columna) a través de la superficie de contacto de ancho **l**, en la dirección perpendicular a la fibra del tirante — de ahí la comprobación de **compresión perpendicular a la fibra (aplastamiento)**: σ_c,90,d = R_d/(l·b) ≤ f_c,90,d.

No corresponde el modelo de "viga entallada en el apoyo" (S07E02 Fig. 6.11, factor k_v) porque ese modelo aplica a una **viga continua** que atraviesa el apoyo con una reducción de canto local (p.ej. el ala de un forjado que se apoya rebajada sobre una viga), mientras que aquí el cordón inferior **termina** en el apoyo (es el extremo de la cercha) y lo que se apoya sobre él, en ángulo, es **otra barra distinta** (el cordón superior) — es exactamente la configuración de la Fig. de S09E01 p.14 (ensamble en barbilla entre "par" y "tirante"), con β=ángulo entre ambos cordones = α = 26.565° (el ángulo del faldón, dato ya establecido en "Datos generales").

*(Nota geométrica, sólo a título de verificación de la razonabilidad del corte: para β=26.565°<50°, el criterio constructivo de la barbilla simple —S09E01 p.14, tabla "Embarbillado simple"— exige t≤h/4=200/4=**50 mm** para la profundidad del rebaje; no se pide dimensionar t en este enunciado, pero confirma que la geometría de la figura, con un rebaje pequeño frente al canto total de 200 mm del cordón inferior, es consistente con este tipo de unión.)*

#### 1. Combinación de acciones (S06E02) — persistente, SCU principal, viento concomitante

Combinación fundamental ELU con la sobrecarga de uso como acción variable principal (entra con γ_Q completo) y el viento como acción concomitante (entra con γ_Q·ψ_0,W):

q_d,grav = γ_G·q_PP + γ_Q·q_SCU = 1.35×0.60 + 1.5×0.40 = **1.41 kN/m²** (igual que en la Parte a, pues son los mismos términos gravitatorios)

q_d,viento = γ_Q·ψ_0,W·q_W = 1.5×0.6×0.80 = **0.72 kN/m²** (perpendicular a la cubierta, succión — mismo sentido que en la Parte b)

Multiplicando por la separación entre cerchas (4.00 m):

q_d,grav,lin = 1.41×4.00 = **5.64 kN/m** ; q_d,viento,lin = 0.72×4.00 = **2.88 kN/m**

#### 2. Reacción de apoyo (R_A = R_B, carga simétrica)

La carga (permanente + SCU, verticales, y viento en succión con igual magnitud y sentido "hacia afuera" en ambos faldones, por simetría del enunciado y de la figura) es **simétrica** respecto del eje de la cercha: la componente horizontal neta del viento se anula al sumar ambos faldones, y las reacciones resultan iguales en A y B, sin reacción horizontal en A (aunque sea el apoyo fijo).

Vector de carga por metro sobre el faldón izquierdo (dirección perpendicular "hacia afuera" = (−sin α, cos α), succión, mismo criterio que en la Parte b):

q_izq = (0, −5.64) + 2.88·(−sin α, cos α) = (0,−5.64) + (−1.288, 2.576) = **(−1.288, −3.064) kN/m**

La componente vertical neta (3.064 kN/m, hacia abajo) es constante a lo largo de todo el faldón (longitud real A–Apex = 3×3.354 = 10.062 m, = √(9²+4.5²)). Por simetría:

**R_A = R_B = 3.064 × 10.062 ≈ 30.83 kN** (verificado también por equilibrio global: carga vertical neta total ≈ 61.66 kN sobre toda la cubierta, repartida en partes iguales entre A y B)

#### 3. Fuerzas en las barras del primer panel (método de los nudos en A)

Carga nodal en A (lumping de la mitad del primer panel, 3.354/2=1.677 m):

F_A = q_izq × 1.677 = **(−2.160, −5.138) kN**

Equilibrio en el nudo A (R_A vertical, A_x=0 por simetría, F_A externa, incógnitas N(A–R1) [cordón superior, dirección (cos α, sin α)] y N(A–P1) [cordón inferior, horizontal]):

N(A–R1) = −(R_A + F_A,y)/sin α = −(30.83 − 5.138)/0.4472 ≈ **−57.45 kN (compresión)**

N(A–P1) = −F_A,x − N(A–R1)·cos α = 2.160 + 57.45×0.8944 ≈ **+53.54 kN (tracción)**

Es decir, en la notación de la figura del "ensamble en barbilla" (S09E01 p.14): **F_d = 57.45 kN** (compresión en el par, cordón superior), **F_x = N(A–P1) = 53.54 kN** (tracción/empuje horizontal transmitido al tirante, cordón inferior — algo mayor que F_d·cos α=51.38 kN por la contribución de la carga nodal horizontal F_A,x propia del viento), **F_z = R_A = 30.83 kN** (reacción vertical de apoyo).

*(Verificado con Python: el mismo método de los nudos empleado en la Parte b, con los nuevos coeficientes de esta combinación.)*

#### 4. Resistencias de diseño (cordón inferior, GL24h, S09E01/EN 14080)

**k_mod:** la combinación incluye el viento (duración **corta**) como acción concomitante — aunque la SCU (duración media) es la acción principal, rige el k_mod de la acción de **menor duración presente** en la combinación (criterio general EC5, ya registrado en `TABLAS.md`): **k_mod=0.90** (MLE, Clase de Servicio 1, duración corta).

**γ_M = 1.25** (madera laminada encolada, EC5 Tabla 2.3, ver `TABLAS.md`).

f_v,d = k_mod·f_v,g,k/γ_M = 0.90×3.5/1.25 = **2.52 MPa** (f_v,g,k=3.5 MPa, GL24h, EN 14080, todas las clases — ver `TABLAS.md`)

f_c,90,d = k_mod·f_c,90,g,k/γ_M = 0.90×2.5/1.25 = **1.80 MPa** (f_c,90,g,k=2.5 MPa, GL24h, EN 14080, todas las clases)

#### 5. Dimensionado de "a" (cortante en el cogote) y "l" (aplastamiento en el apoyo)

Ancho de las piezas (cordones, 120×200 mm²): **b = 120 mm** (igual para el par y el tirante).

**a** (longitud mínima del cogote, cortante paralelo a la fibra en el tirante bajo el empuje horizontal F_x):

a ≥ F_x/(b·f_v,d) = 53 540/(120×2.52) ≈ **177.1 mm** → **a = 178 mm** (redondeado hacia arriba, lado seguro)

**l** (ancho mínimo del apoyo, aplastamiento/compresión perpendicular bajo la reacción F_z):

l ≥ F_z/(b·f_c,90,d) = 30 830/(120×1.80) ≈ **142.7 mm** → **l = 143 mm** (redondeado hacia arriba, lado seguro)

#### 6. Resultado

**Longitud mínima del cogote: a = 178 mm.**
**Ancho mínimo del apoyo: l = 143 mm.**

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen (ver nota al inicio del documento).

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación fundamental persistente, SCU principal con γ_Q completo, viento concomitante con γ_Q·ψ_0; criterio de k_mod de la acción de menor duración presente en la combinación); S07E01 - Flexión simple y tracción-compresión paralela a la fibra (equilibrio de barras de cercha, método de los nudos, γ_M Tabla 2.3); S09E01 - Tipos de uniones (p.14, "Ensambles a compresión — En barbilla simple": F_d compresión en el par, F_x=F_d·cos β empuje horizontal sobre el tirante con a≥F_x/(b·f_v,d), F_z=F_d·sin β=R_d reacción vertical con l≥R_d/(b·f_c,90,d), criterio geométrico t≤h/4 para β≤50°); EN 14080 (f_v,g,k, f_c,90,g,k, γ_M de GL24h).

*(Parte c completa. Examen resuelto en su totalidad: 6/6 preguntas teóricas + Parte a + Parte b + Parte c.)*

---

**ESTADO: COMPLETO**
