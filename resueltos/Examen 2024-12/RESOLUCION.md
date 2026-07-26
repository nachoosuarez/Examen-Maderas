# Examen 2024-12 — Resolución

Fuente: `Examenes/Examen-2024-12-Letra.pdf` (3 páginas, con 2 figuras: página 1, estructura 3D reticulada para las Preguntas 4-5; página 2, pórtico triarticulado de la Parte práctica). No hay solución oficial en el repo para este examen (no existe archivo "Solución" asociado) — no se dispone de contraste directo para ninguna parte.

## Datos generales del examen

**Parte teórica** (40 puntos): contexto de una planta de fabricación de MLE con madera aserrada de pino nacional.
1. Definición de madera laminada encolada; ventajas/desventajas vs. madera aserrada (4 pts)
2. Requisitos de la madera aserrada para fabricar MLE; variación según impregnación, clase de servicio o directriz curva (7 pts)
3. Ensayo de delaminación: en qué consiste, objetivo, cuándo debe realizarse (9 pts)
4. Estabilidad de una estructura reticulada 3D mediante cruces de San Andrés: configuración estable con mínima cantidad de tensores (12 pts)
5. Requisitos generales de los arriostramientos; determinación del diámetro de los tensores de acero (8 pts)

**Parte práctica** (60 puntos): pórtico plano **triarticulado** (arco de dos aguas con tres rótulas: A, B —cumbrera— y C), de madera de conífera, dos barras iguales de MLE **GL32h**, sección rectangular **100×350 mm²**. Estructura cubierta, protegida de la intemperie, ambiente climatizado de humedad controlada → **Clase de Servicio 1**.

### Esquema estructural (figura, pág. 2 de la letra)

- **A** (izquierda): apoyo **fijo/articulado** sobre el terreno.
- **B** (cumbrera, centro): **rótula** (articulación) que conecta las barras AB y BC — la tercera articulación que hace al pórtico **isostático** (dos barras + 3 rótulas: 2 reacciones en A + 2 en C = 4 incógnitas; 3 ecuaciones de equilibrio global + 1 condición de rótula interna en B = 4 ecuaciones → determinado).
- **C** (derecha): apoyo **fijo/articulado** sobre el terreno, al mismo nivel que A.
- **L = 8.00 m**: luz horizontal entre A y C.
- **H**: altura de la cumbrera B por encima de la línea A-C (variable en la Parte a; **H=4.00 m** dato para las Partes b y c).
- Por la figura, A y C están al mismo nivel (línea horizontal de base) y H se mide verticalmente desde esa línea hasta B — el pórtico es simétrico en geometría (dos tramos AB y BC de igual longitud e inclinación, ya que B está en el punto medio de L).

### Cargas

| Carga | Valor | Aplicación | Tipo/duración | Factores de combinación |
|---|---|---|---|---|
| Permanente (q_PP) | 2.4 kN/m | Distribuida sobre AB y BC (todo el pórtico) | Permanente | — |
| Sobrecarga de uso (q_SCU) | 0.8 kN/m | Distribuida sobre AB y BC | Media duración | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento (q_w) | 1.2 kN/m en AB; 0.6 kN/m en BC | Distribuida, **distinta en cada barra** (asimetría barlovento/sotavento) | Corta duración | ψ₀=0.6, ψ₁=0.3, ψ₂=0 |

Nota: en la figura, las cargas permanente+SCU y viento se dibujan todas actuando hacia abajo/perpendicular a la cubierta (flechas hacia el interior del pórtico) — a confirmar el signo/dirección exacta de cada una al resolver cada parte (la permanente y SCU son gravitatorias, verticales; el viento en cubiertas puede ser presión o succión según la pendiente y cara, pero el enunciado/figura las representa con flechas en la misma dirección que las gravitatorias, hacia la cubierta — se toma tal como está dibujado).

**Partes prácticas:**
- **Parte a** (18 pts): deflexión vertical total cuasipermanente (flecha de larga duración, CTE) del nodo B, en función de H; hallar H<1.00 m tal que esa flecha valga L/300.
- **Parte b** (24 pts): con H=4.00 m, flexo-compresión con inestabilidad de la barra AB, combinación persistente (SCU principal, viento concomitante), punto crítico en el centro de AB.
- **Parte c** (18 pts): con H=4.00 m (se entiende, aunque no se repite explícitamente — ver nota), cortante de AB, combinación accidental de incendio (viento principal, SCU concomitante), expuesta en ambas caras y ambos cantos, t=30 min.

*(Examen resuelto en su totalidad: 5/5 preguntas teóricas + Parte a + Parte b + Parte c. Ver "ESTADO: COMPLETO" al final del documento.)*

---

## Parte teórica

### Pregunta 1 (4 puntos)

**Enunciado:** "¿Qué es la madera laminada encolada? ¿Cuáles son las ventajas y las desventajas en comparación con la madera aserrada?"

**Concepto:** la madera laminada encolada (MLE / *glued laminated timber*, GLULAM) es un producto de ingeniería de madera estructural, y su comparación con la madera aserrada responde a un mismo principio: al reemplazar una pieza maciza única por varias láminas más delgadas encoladas entre sí, se **redistribuye y promedia la variabilidad natural de la madera** entre láminas, lo que habilita ventajas geométricas (tamaño, curvado, homogeneidad) a cambio de un proceso más industrializado y costoso (S03E04 p.3).

**Desarrollo:**

**1) Definición (S03E03 p.3):**

La MLE es una pieza estructural de **sección rectangular** (dimensiones b×h en la sección transversal), constituida por **láminas de madera aserrada** (de espesor e cada una) **con la dirección de la fibra paralela** entre sí y al eje de la pieza, **encoladas entre sí según la cara** (la cara de mayor superficie de cada lámina) con **adhesivos durables y resistentes desde el punto de vista estructural y ambiental**. Es decir: no es un simple pegado de piezas de madera, sino un producto normalizado (EN 14080) donde tanto la calidad de las láminas como el adhesivo y el proceso de encolado están controlados para garantizar un comportamiento estructural predecible.

**2) Ventajas de la MLE frente a la madera aserrada (S03E03 p.4):**

- **Grandes longitudes:** al encolar láminas por sus extremos (uniones dentadas/*finger joints*, ver S03E04) además de por sus caras, la MLE no está limitada a la longitud del tronco/aserrado de una pieza maciza — permite luces mucho mayores que la madera aserrada.
- **Secciones variables y canto elevado:** al ser un proceso de fabricación (no una limitación del tronco disponible), se pueden fabricar piezas de canto (altura) mucho mayor que el disponible en madera aserrada, e incluso de sección **variable** en longitud (p.ej. vigas a dos aguas con canto variable).
- **Curvado:** las láminas, al ser delgadas, pueden curvarse antes de encolar y fijarse en esa forma (dentro de un radio de curvatura mínimo, función del espesor de lámina) — permite fabricar elementos de **directriz curva**, imposible en una pieza maciza aserrada de gran sección.
- **Homogénea:** al promediar la resistencia de varias láminas (cada una con sus propias singularidades — nudos, fibra torcida, etc. — distribuidas aleatoriamente a lo largo de la pieza), la MLE tiene un comportamiento mecánico más homogéneo y predecible que una pieza maciza, donde una única singularidad local puede gobernar la resistencia de toda la sección.
- **Definición de calidades:** el proceso de fabricación permite clasificar y ubicar deliberadamente láminas de distinta calidad según su posición en la sección (p.ej. láminas de mayor calidad en las fibras extremas, más solicitadas en flexión) — ver clases resistentes homogéneas (GLxxh) vs. combinadas (GLxxc), S03E04.

**3) Desventajas de la MLE frente a la madera aserrada (S03E03 p.4):**

- **Proceso más industrializado:** requiere instalaciones de fabricación (secado controlado de láminas, cepillado, encolado bajo presión y control de curado) que la madera aserrada, de proceso más simple/artesanal, no necesita.
- **Menos ecológico — colas:** el adhesivo estructural (colas) introduce un componente no natural/de síntesis química en el producto, a diferencia de la madera aserrada, que es prácticamente 100% material natural.
- **Mayor costo:** consecuencia directa del proceso más industrializado y del material adicional (adhesivo, control de calidad) — la MLE es más cara que la madera aserrada equivalente.

**4) Contraste — ventajas/desventajas de la madera aserrada frente a la MLE (S03E03 p.4, para completar la comparación pedida):**

- **Ventajas madera aserrada:** más natural (sin adhesivos), menos procesos de transformación, más barata, y con valor estético propio (singularidades visibles: nudos, veta).
- **Desventajas madera aserrada:** **heterogénea** (las singularidades de una pieza única no se promedian con otras, gobiernan la sección crítica), limitaciones en longitud y sección (dadas por el diámetro/largo del tronco), dificultad de secado en piezas de gran escuadría (el secado de una pieza maciza gruesa es lento y propenso a fisuras, mientras que secar láminas delgadas por separado —antes de encolar— es más rápido y controlado), y piezas necesariamente **rectas** (no admite curvado).

**Tabla resumen:**

| | Madera aserrada | Madera laminada encolada (MLE) |
|---|---|---|
| Ventajas | Más natural; menos procesos; más barata; estética de singularidades visibles | Grandes longitudes; secciones variables y canto elevado; curvado; homogénea; definición de calidades |
| Desventajas | Heterogénea (singularidades); limitada en longitud/sección; dificultad de secado; piezas rectas | Proceso más industrializado; menos ecológica (colas); mayor costo |

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S03E03 - Madera laminada encolada 1 (p.3 definición e imagen de la sección b×h con láminas de espesor e; p.4 tabla comparativa madera aserrada vs. MLE, ventajas e inconvenientes de cada una, imagen verificada); S03E04 - Madera laminada encolada 2 (fabricación, uniones dentadas, clases resistentes homogéneas/combinadas, mencionado como contexto de por qué la MLE logra grandes longitudes y definición de calidades).

---

### Pregunta 2 (7 puntos)

**Enunciado:** "¿Qué requisitos debe cumplir la madera aserrada para ser utilizada en la fabricación de madera laminada encolada? ¿Alguno de estos requisitos varía según la impregnación de la madera, la clase de servicio de la estructura, o si el elemento a fabricar tiene una directriz curva?"

**Concepto:** las láminas de madera aserrada que ingresan al proceso de fabricación de MLE (S03E03 p.20-23, 36-37: 1. secado al aire, 2. secado en cámara, 3. clasificación estructural, 4. empalme por unión dentada, 5. cepillado, 6. encolado, 7. prensado —y curvado, si corresponde, antes del prensado—) deben cumplir requisitos de **contenido de humedad**, **clasificación estructural** y, cuando aplica, límites de **espesor** y de **tensión admisible en el curvado** — de estos, tres varían exactamente según los tres supuestos que pregunta el enunciado (impregnación, clase de servicio, directriz curva).

**Desarrollo:**

**1) Requisitos generales (aplican siempre, EN 14080, S03E03 p.20-23):**

- **Secado controlado** (al aire y luego en cámara) hasta un **contenido de humedad (CH)** dentro de los rangos normativos (ver punto 2 — varía según impregnación).
- **Diferencia de CH entre 2 láminas adyacentes < 5%**: independientemente del rango absoluto, dos láminas contiguas no pueden encolarse con una diferencia de humedad mayor a 5 puntos porcentuales — de lo contrario, al secarse/hincharse de forma distintas tras el encolado, se generan tensiones internas de origen higroscópico en la línea de cola que pueden provocar delaminación (ver Pregunta 3).
- **Clasificación estructural** (visual o mecánica, EN 14081-2 — el esquema del teórico muestra el método mecánico por flexión continua con rodillos de carga, *load roller*, y medición de la deflexión): cada lámina debe clasificarse en una clase resistente antes de incorporarse a la pieza, para poder definir calidades (láminas de mayor calidad en las posiciones más solicitadas de la sección, S03E04) y garantizar la clase resistente característica de la MLE resultante (GLxxh/GLxxc).
- **Aptitud para el empalme por unión dentada** (*finger joint*) y el encolado: la madera debe admitir el mecanizado de la unión dentada en sus extremos y presentar una superficie apta para la adherencia del adhesivo estructural (cepillado previo de las caras a encolar).

**2) ¿Varía según la impregnación de la madera? SÍ — contenido de humedad admisible (EN 14080, S03E03 p.21, imagen verificada):**

- **Madera no tratada (sin impregnar):** CH entre **6% y 15%**.
- **Madera tratada (impregnada):** CH entre **11% y 18%** — rango más alto y más estrecho, porque el proceso de impregnación (tratamiento protector, S05E04) introduce humedad adicional en la madera que no conviene secar por debajo de cierto umbral (para no comprometer la penetración/retención del producto ya aplicado) antes de encolar.
- (Se mantiene en ambos casos la exigencia de diferencia <5% entre láminas adyacentes.)

**3) ¿Varía según la clase de servicio de la estructura? SÍ — espesor máximo de lámina (EN 14080:2013, Anexo I, Tabla I.2, S03E03 p.22, imagen verificada):**

| | CS 1 o 2 | CS 3 |
|---|---|---|
| Madera laminada encolada | 6≤t≤45 mm | 6≤t≤35 mm¹ |
| Madera maciza encolada | 45<t≤85 mm | — |

¹Para MLE que no vaya a integrar madera laminada encolada en bloque y que tenga sección ≤60 000 mm², este valor puede aumentarse por acuerdo cliente-fabricante.

En **CS3** (mayor humedad de servicio esperada, mayor riesgo de tensiones internas por gradientes de humedad en piezas gruesas) se exige un espesor de lámina **menor** (máx. 35 mm) que en CS1/CS2 (máx. 45 mm) — láminas más delgadas secan y equilibran su humedad de forma más uniforme y rápida, reduciendo el riesgo de tensiones internas y delaminación en el ambiente más exigente.

**4) ¿Varía según si el elemento tiene directriz curva? SÍ — limitación de espesor por la tensión de curvado (S03E03 p.36-37, imagen y fórmula verificadas):**

Al curvar una lámina a un radio r, se induce en ella una tensión de flexión adicional (antes de que la pieza reciba ninguna carga en servicio):

σ = E·t/(2·r)

con E=módulo de elasticidad longitudinal de la lámina, t=espesor de la lámina, r=radio de curvatura. Esta tensión de curvado **se resta de la capacidad disponible** para las cargas de servicio, y **no debe superar f_m,k** (ejemplo del teórico: lámina D24, f_m,k=24 N/mm², E_0,mean=10 000 N/mm², r=6600mm, t=33mm → σ=25 N/mm²>f_m,k=24 N/mm², **caso que NO cumple** — el espesor de 33mm es excesivo para ese radio y esa clase resistente). En consecuencia, **cuanto menor el radio de curvatura del elemento, menor debe ser el espesor de lámina admisible** (a igual clase resistente/E) para no exceder f_m,k solo con la tensión de fabricación — un requisito que **no existe** para elementos de directriz recta (t solo limitado por la Tabla I.2 del punto 3).

**Tabla resumen — requisito y qué lo hace variar:**

| Requisito | Valor/condición | Varía según... |
|---|---|---|
| Contenido de humedad (CH) | 6-15% (no tratada) / 11-18% (tratada) | **Impregnación** |
| Diferencia de CH entre láminas adyacentes | <5% | (fijo, no varía) |
| Espesor máximo de lámina | 45mm (CS1/2) / 35mm (CS3) | **Clase de servicio** |
| Tensión de curvado admisible | σ=E·t/(2r)≤f_m,k → limita t según r | **Directriz curva** (no aplica a piezas rectas) |
| Clasificación estructural | EN 14081 (visual o mecánica) | (fijo, no varía) |

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S03E03 - Madera laminada encolada 1 (p.20-23 esquema del proceso: secado, contenido de humedad EN 14080, clasificación estructural EN 14081-2; p.22 Tabla I.2 EN 14080:2013 Anexo I, espesor de lámina según clase de servicio, imagen verificada; p.36-37 fabricación —unión dentada, cepillado, encolado, prensado— y fórmula de tensión de curvado σ=Et/2r con ejemplo numérico, imagen verificada); S05E04 - Tratamientos protectores (impregnación, contexto de por qué la madera tratada retiene más humedad).

---

### Pregunta 3 (9 puntos)

**Enunciado:** "¿En qué consiste el ensayo de delaminación y con qué objetivo se realiza? ¿Cuándo debe realizarse este ensayo según la normativa tratada en el curso?"

**Concepto:** el ensayo de delaminación (EN 14080, Anexo C) es uno de los **ensayos iniciales tipo (EIT)** exigidos para la resistencia en los planos de encolado de la MLE — su objetivo es verificar, de forma acelerada, que la línea de cola (el adhesivo entre láminas) es lo bastante durable como para resistir, sin separarse, los gradientes de humedad que la pieza experimentará en servicio a lo largo de su vida útil; y se exige, como todo EIT, siempre que se inicie o modifique sustancialmente un producto/proceso de fabricación de MLE — no es un control de cada pieza fabricada, sino una calificación del producto/proceso.

**Desarrollo:**

**1) ¿En qué consiste? — Fundamento del ensayo (S03E04 p.14-15, Anexo C.1, imagen verificada):**

El ensayo de delaminación (EN 14080, Anexo C, "Método de ensayo de delaminación") es, junto con el ensayo de esfuerzo cortante en línea de cola, una de las dos alternativas para evaluar la **resistencia en los planos de encolado** dentro de los Ensayos Iniciales Tipo (EIT) — **se realiza únicamente uno de los dos**, no ambos.

**Fundamento (C.1):** "el principio es originar tensiones internas en la madera mediante un gradiente de humedad. Este dará lugar a tensiones de tracción perpendiculares a los planos de encolado entre las láminas [...]. Los encolados defectuosos sufrirán delaminaciones en los planos de encolado." Es decir: el ensayo no aplica una carga mecánica externa a la probeta, sino que **fuerza artificialmente** (mediante ciclos de humectación y secado en autoclave) el mismo tipo de tensión perpendicular a la línea de cola que, en servicio, generarían los cambios de humedad ambiente a lo largo de los años — de forma acelerada, en horas, en vez de años.

**2) Procedimiento (C.2-C.4, S03E04 p.16-18, imágenes verificadas):**

- **Equipo:** un autoclave capaz de vacío (≤85 kPa) y presión (≥600 kPa), y una cámara de secado con circulación forzada de aire (2-3 m/s).
- **Tres métodos alternativos (A, B o C), cada uno con condiciones de secado distintas (Tabla C.1):**

| | Vacío | Presión | Secado |
|---|---|---|---|
| Método A (2 ciclos) | 70-85 kPa, 5 min | 500-600 kPa, 1 h | 60-70°C, 21-22 h |
| Método B (1 ciclo) | 70-85 kPa, 30 min | 500-600 kPa, 2 h | 65-75°C, 10-15 h |
| Método C (2 ciclos) | 70-85 kPa, 30 min | 500-600 kPa, 2 h | 25-30°C, 90 h |

Cada probeta (sección de la pieza de MLE) se somete a los ciclos de vacío-presión (sumergida en agua, forzando la penetración de agua en las fendas y planos de encolado) seguidos del secado a la temperatura y duración indicadas — el ciclo completo se repite (1, 2 o 3 veces según el método y la exigencia).

**3) Medición y criterio de aceptación (C.5, Tabla 9, S03E04 p.19-20, imágenes verificadas):**

Tras los ciclos, se mide la longitud de línea de cola efectivamente separada (delaminada) en las caras de testa de cada probeta, y se calculan:

- **Delaminación total:** Delam_tot = l_tot,delam/l_tot,plano encolado (%) — proporción del total de planos de encolado de la probeta que delaminó.
- **Delaminación máxima:** Delam_máx = 100·l_máx,delam/(2·l_plano encolado) (%) — la peor línea de cola individual de la probeta.

**Valores máximos admisibles (Tabla 9, EN 14080):**

| Método | 1 ciclo | 2 ciclos | 3 ciclos |
|---|---|---|---|
| A | — | 5% | 10% |
| B | 4% | 8% | — |
| C | 10% | — | — |

Y, para **todos** los métodos: la delaminación de una línea de cola individual debe ser **≤30%**. El teórico señala explícitamente que el **Método A (2-3 ciclos) y el Método B (1-2 ciclos)** — condiciones de secado más agresivas (mayor temperatura, menor humedad relativa del aire) — son los exigidos para **Clase de Servicio 3** (mayor exposición a humedad en servicio, mayor severidad exigida al ensayo), mientras que el Método C (secado suave, 25-30°C) corresponde a las exigencias de clases de servicio menos severas.

**4) ¿Cuándo debe realizarse? (S03E04 p.11, Tabla 15 EN 14080, imagen verificada):**

El ensayo de delaminación (como cualquier EIT) **no se repite para cada pieza fabricada**: es **obligatorio realizar un Ensayo Inicial Tipo (EIT) siempre que**:
- se inicie la fabricación de un **nuevo producto**, o
- se **modifique uno existente**, o
- se modifique el **método de fabricación**, o
- se produzcan **cambios de diseño** de los productos, de las materias primas, etc.

El informe resultante del EIT debe ser **conservado por el fabricante durante 10 años** y suministrado al comprador siempre que este lo requiera. Es decir: el ensayo de delaminación califica un **producto/proceso** de fabricación (una combinación dada de especie, adhesivo, geometría de lámina y método), no una pieza individual — una vez calificado, el control de cada lote de producción se hace mediante otros ensayos de control de producción en fábrica (FPC), no repitiendo el EIT completo, salvo que cambie alguno de los factores listados arriba.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S03E04 - Madera laminada encolada 2 (p.11 Tabla 15 EN 14080 "Ensayo de tipo inicial de los productos laminados encolados" y exigencias de cuándo realizar el EIT, imagen verificada; p.14 listado de EIT —resistencia en planos de encolado, delaminación o cortante, solo uno de los dos—; p.15 Anexo C.1 fundamento del ensayo, imagen verificada; p.16-18 Anexo C.2-C.4 equipos y métodos A/B/C, tabla C.1, imágenes verificadas; p.19 Anexo C.5.2/C.5.3 fórmulas Delam_tot/Delam_máx, imagen verificada; p.20 Tabla 9 valores máximos de delaminación por método/ciclos y asociación con CS3, imagen verificada).

---

### Pregunta 4 (12 puntos)

**Enunciado:** "Asumiendo que la estabilidad de la estructura se garantiza mediante tensores metálicos en forma de cruces de San Andrés, represente una configuración estable con la mínima cantidad de tensores. Fundamente la respuesta." (se refiere a la estructura de la figura de la página 1: extraída y verificada con Python/PyMuPDF — ver nota de imagen al pie).

**Concepto:** en madera, los nudos rígidos son difícis de lograr y no se recomiendan (S07E03 p.8) — por eso, la estabilidad de un entramado de piezas principales (columnas y vigas) frente a esfuerzos horizontales se confía a **arriostramientos diagonales** (cruces de San Andrés, que trabajan solo a tracción — S07E03 p.10), no a la rigidez de los nudos ni de las piezas por flexión. La figura muestra una planta reticulada de **20 columnas** dispuestas en una grilla rectangular de **4×5 líneas** (es decir, **3×4 crujías** — 12 celdas rectangulares en planta), cada columna con base articulada, unidas por una grilla de vigas de MLE a nivel de cubierta; ningún nudo (ni base de columna, ni encuentro viga-columna, ni cruce de vigas) es rígido. Un entramado así, sin arriostrar, es un **mecanismo**: tanto la cubierta (grilla de vigas articuladas, que puede "acartonarse"/deformarse en paralelogramo en cada celda) como cada línea de columnas (que puede volcar como un conjunto de bielas articuladas) carecen de rigidez lateral propia. La cantidad mínima de tensores surge de imponer, con el menor número de diagonales, que **no quede ningún mecanismo posible** — ni de traslación horizontal en ninguna dirección, ni de rotación (torsión en planta), ni de "corte" (deformación en paralelogramo) de ninguna celda de la grilla de cubierta.

**Desarrollo:**

**1) Función de los tensores (S07E03 p.5):** los arriostramientos deben cumplir 3 funciones — (a) dar estabilidad a los pórticos frente a esfuerzos horizontales, (b) resistir y transmitir al suelo las acciones horizontales, y (c) fijar puntos de las piezas comprimidas para reducir luces de pandeo. La Pregunta 4 se concentra en (a) y (b): lograrlas con el **mínimo** de cruces.

**2) Regla general de estabilidad tridimensional (S07E03 p.12, imagen verificada):**

- (a) *Si existe un diafragma rígido de cubierta*: basta arriostrar **al menos 3 planos verticales, no concurrentes (para que no quede un eje de rotación libre) ni paralelos entre sí (para que no quede una dirección de traslación libre)** — el diafragma reparte cualquier fuerza horizontal, actúe donde actúe sobre la cubierta, a esos 3 puntos.
- (b) *Si no existe diafragma*: se necesitan **al menos 4** planos verticales arriostrados — solución "no recomendable" según el propio teórico.

**3) ¿Hay diafragma de cubierta en este caso? No, hay que construirlo:** a diferencia del caso típico de la diapositiva 12 (una nave de un solo tramo, donde se asume un diafragma ya existente — chapa o tablero clavado), acá la cubierta ES la propia grilla de vigas de MLE, sin ningún panel ni tablero mencionado en el enunciado. Una grilla de vigas articuladas de R×C celdas (acá R=3, C=4) **no es rígida en su plano**: cada celda no arriostrada puede deformarse en paralelogramo de forma independiente salvo que comparta lados con celdas ya arriostradas. Razonando la conectividad mínima (análogo a un árbol que conecta las 3 filas y las 4 columnas de la grilla en un único sistema rígido): se necesita arriostrar como mínimo **R+C−1 = 3+4−1 = 6 celdas** de cubierta, elegidas de forma que **cada una de las 3 filas y cada una de las 4 columnas de la grilla contenga al menos una celda arriostrada, y que el patrón sea conexo** (p.ej.: las 4 celdas de una fila completa + 2 celdas más, una en cada una de las otras 2 filas, compartiendo columna con la fila ya arriostrada — un patrón en "escalera" o en "L"). Con esas 6 celdas en cruz de San Andrés, la cubierta completa queda **cinemáticamente rígida** en su plano (diafragma logrado con el mínimo de diagonales).

**4) Arriostramiento vertical (una vez logrado el diafragma):** con la cubierta ya rígida, se aplica directamente la regla (a) del punto 2: **3 crujías verticales arriostradas, no paralelas y no concurrentes**, alcanzan para estabilizar TODA la planta (independientemente de que tenga 20 columnas) — porque el diafragma reparte la carga horizontal, actúe donde actúe, a esos 3 puntos. Se eligen, por ejemplo: una crujía perimetral en la dirección corta (3 crujías posibles), otra crujía perimetral en la dirección larga (4 crujías posibles) en una esquina distinta, y una tercera crujía (en cualquier dirección) ubicada de modo que su plano vertical, extendido, no pase por la intersección de los dos primeros (para garantizar la no concurrencia) — p.ej.: esquinas opuestas de la planta más un tercer punto medio no alineado.

**5) Configuración propuesta (mínima):**

| Ubicación | Nº de crujías arriostradas | Función |
|---|---|---|
| Cubierta: 1 fila completa (4 celdas) + 1 celda en cada una de las otras 2 filas, compartiendo una misma columna de la grilla | 6 celdas | Diafragma rígido de cubierta (ítem 3) |
| Fachada/interior, dirección corta, esquina 1 | 1 crujía | 1er plano vertical no concurrente/no paralelo |
| Fachada/interior, dirección larga, esquina 2 (opuesta) | 1 crujía | 2do plano vertical |
| Fachada/interior, dirección corta o larga, 3er punto no alineado con los 2 anteriores | 1 crujía | 3er plano vertical (evita concurrencia/paralelismo) |
| **Total** | **9 crujías arriostradas = 9 cruces de San Andrés = 18 tensores individuales** (cada cruz son 2 diagonales) | Estabilidad 3D completa con el mínimo de tensores |

Nótese que de las 20 columnas y 12 celdas de cubierta disponibles, **solo 9 de las 32 crujías totales (12 de cubierta + 20 de fachada/interior, contando todas las posibles) necesitan tensores** — el resto de la estructura queda estabilizada por la rigidez que aportan esas 9, transmitida a través de las vigas y columnas (que solo trabajan a axil/flexión, sin necesidad de rigidez lateral propia).

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen. *Nota sobre la figura:* la imagen embebida en el PDF tenía una máscara de transparencia (smask) que, al extraerla ingenuamente con PyMuPDF, se veía en negativo; se recompuso correctamente sobre fondo blanco con `Image.composite()` antes de analizarla. El conteo de 20 columnas (grilla 4×5, patrón de filas 1-2-3-4-4-3-2-1 nodos por antidiagonal, típico de la proyección isométrica de una grilla rectangular) se verificó con detección de líneas (Hough) y conteo manual sobre la imagen recompuesta.

**Referencias:** S07E03 - Arriostramientos (p.5 funciones a/b/c del arriostramiento, imagen verificada; p.8 tipos de arriostramiento de pórticos —diagonales/muros de corte/nudos rígidos, "difícil de lograr en madera... no se recomienda"—, imagen verificada; p.10 tipos de arriostramiento de cubiertas, cruz de San Andrés "solo tracción" vs. Pratt/Warren "compresión y tracción", imagen verificada; p.12 estabilidad tridimensional, regla de 3 diafragmas no concurrentes/no paralelos con diafragma vs. 4 sin diafragma, imagen verificada).

---

### Pregunta 5 (8 puntos)

**Enunciado:** "¿Qué requisitos deben cumplir en general los arriostramientos? En base a la respuesta anterior, y suponiendo que los tensores son de acero de una cierta calidad, ¿cómo se determina su diámetro?"

**Concepto:** además de estabilizar y transmitir esfuerzos (funciones a y b de la Pregunta 4), un arriostramiento que además cumple la función (c) —fijar puntos de una pieza comprimida para acortar su luz de pandeo— debe satisfacer simultáneamente dos requisitos cuantificables (S07E03 p.27-38, EC5): **rigidez mínima** (para que el punto arriostrado se comporte efectivamente como un apoyo, no como un resorte flexible que permite pandear con una luz mayor) y **resistencia mínima** (para que el tensor no rompa bajo la fuerza que debe absorber, asociada a las imperfecciones geométricas de la pieza que arriostra). Con esas dos exigencias fijadas, el diámetro del tensor de acero se obtiene con un simple dimensionado a tracción (el tensor —cruz de San Andrés— solo trabaja a tracción, S07E03 p.10), una vez conocida la fuerza de cálculo acumulada que la configuración de la Pregunta 4 le exige transmitir.

**Desarrollo:**

**1) Requisito de RIGIDEZ (S07E03 p.27-28, imagen verificada):**

C = k_s·N_d/a

donde N_d es el axil de cálculo medio de compresión en la pieza arriostrada y a la distancia entre apoyos elásticos consecutivos. k_s = 2(1+cos(π/m)), con m el número de vanos de pandeo que introduce el arriostramiento (k_s varía de 4, para m→∞, es decir muchos puntos de arriostramiento, hasta 1 para m=1 — Eurocódigo 5). El arriostramiento debe aportar, como mínimo, esta rigidez C para que la pieza pandee efectivamente con luz "a" (entre puntos fijos) y no con su luz total.

**2) Requisito de RESISTENCIA (S07E03 p.33, imagen verificada):**

F_d = N_d/k_f,1 (madera maciza, k_f,1 = 50 a 80) o F_d = N_d/k_f,2 (madera laminada encolada o LVL, k_f,2 = 80 a 100)

F_d es la fuerza estabilizadora mínima que el arriostramiento debe poder resistir (asociada a la imperfección geométrica inicial de la pieza comprimida). Nótese que k_f,2 > k_f,1: al ser la MLE más homogénea (menor variabilidad, láminas clasificadas — Pregunta 1), su imperfección de partida es menor, y por eso exige una F_d menor que la madera maciza para el mismo N_d.

**3) Acumulación de fuerzas cuando el arriostramiento estabiliza varias piezas a la vez (S07E03 p.35-38):** en nuestra configuración (Pregunta 4), cada crujía arriostrada estabiliza más de una columna/tramo de viga a la vez (todas las que se apoyan, a lo largo de esa línea, en el diafragma de cubierta o en esa fachada). La fuerza de cálculo que debe resistir el tensor de esa crujía es la **suma** de las F_d individuales de todas las piezas que arriostra:

F_d = F_d1 + F_d2 + F_d3 + ... (p.35)

o, si se trata de un conjunto de vigas/correas continuas, el equivalente distribuido q_d = k_l·(n·N_d)/(k_f,3·l), con n=3 y k_l=mín(1; 15/l) (p.37-38, sistemas de vigas o cerchas) — no aplica directamente a este caso de columnas discretas, pero es la generalización que corresponde si el arriostramiento estabiliza un cordón continuo (p.ej. el cordón comprimido de una cercha).

**4) Determinación del diámetro del tensor de acero:** una vez obtenida (por acumulación, punto 3, sumando las contribuciones de todas las columnas que esa crujía particular estabiliza según la configuración de la Pregunta 4) la fuerza de cálculo N_Ed que debe resistir **una única diagonal** de la cruz (la otra, al no poder trabajar a compresión, se supone descargada para esa dirección de la acción horizontal — S07E03 p.10, "solo tracción"), el tensor se dimensiona con una comprobación de **tracción simple en acero** (no es una comprobación de madera — el tensor es de acero de una calidad dada, resistencia de fluencia f_y,k):

N_Ed ≤ N_t,Rd = A·f_y,k/γ_M0

Despejando el área necesaria, A_req = N_Ed·γ_M0/f_y,k, y con A=π·d²/4:

**d_req = √(4·N_Ed·γ_M0/(π·f_y,k))**

redondeando hacia arriba al diámetro comercial de barra/varilla roscada disponible inmediatamente superior (y, si el tensor es una varilla roscada, debería verificarse con el área resistente en el fondo de rosca, A_s, en vez del área bruta, por analogía con el cálculo de pernos — fuera del alcance de EC5 madera, pertenece al diseño de la pieza de acero según Eurocódigo 3).

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S07E03 - Arriostramientos (p.27-28 rigidez mínima C=k_s·N_d/a y tabla de k_s, imagen verificada; p.33 resistencia mínima F_d=N_d/k_f,1 o k_f,2 y tabla de rangos, imagen verificada; p.35 acumulación F_d=F_d1+F_d2+F_d3 para varias piezas, imagen verificada; p.37-38 q_d para sistemas de vigas/cerchas, imagen verificada; p.10 tensores "solo tracción", imagen verificada); Pregunta 4 de esta misma resolución (configuración de referencia y fuerzas a acumular).

---

## Parte práctica

### Parte a (18 puntos)

**Enunciado:** "Calcular la deflexión total vertical cuasipermanente (flecha total de larga duración) según el CTE del nodo B en función de H. Hallar H<1.00 m para que esta flecha valga L/300."

**Comprobación que corresponde y por qué:** es un **Estado Límite de Servicio de deflexiones** (S08E01), concretamente la **flecha neta final / a largo plazo** de la Tabla del CTE (criterio de "apariencia de la obra", límite L/300, comb. cuasi-permanente — ver tema 5 de `RESUMEN_TEORICO.md`), aunque aquí no hay contraflecha (w_c=0, no mencionada) y se pide la flecha **total** (no la neta descontando w_c) — es decir, w_fin evaluado bajo la combinación cuasi-permanente. El pórtico es **isostático** (2 apoyos fijos A, C + 1 rótula interna en B: 4 reacciones incógnitas, 3 ecuaciones globales + 1 condición de momento nulo en B = 4 ecuaciones → determinado), así que **no** corresponde el método de las fuerzas (no hay redundante que liberar, a diferencia de `resueltos/Examen 2025-02/RESOLUCION.md` Parte a) sino el **método de la carga unitaria / principio de las fuerzas virtuales** (ver `FORMULARIO.md` §"Deflexión de pórticos isostáticos").

**Desarrollo:**

**1) Geometría y carga cuasi-permanente equivalente (S06E02, S08E01):**

A=(0,0), C=(L,0)=(8,0), B=(L/2,H)=(4,H) — ambas barras AB y BC tienen la misma longitud L_b(H)=√((L/2)²+H²)=√(16+H²).

La combinación cuasi-permanente es ΣG_k+Σψ_2,i·Q_k,i (S08E01 p.27). Con ψ_2,SCU=0.3 y **ψ_2,viento=0** (dato del enunciado):

q_qp = q_PP + ψ_2,SCU·q_SCU + ψ_2,viento·q_viento = 2.4 + 0.3·0.8 + 0·q_viento = **2.64 kN/m**

Como ψ_2,viento=0, el viento **no aporta nada** a la carga cuasi-permanente — pese a que el viento es distinto en cada barra (1.2 vs. 0.6 kN/m), la carga cuasi-permanente resulta **igual en AB y en BC** (2.64 kN/m), y el problema queda simétrico. Por linealidad (ver tema 5, "atajo por linealidad"), la flecha total buscada es (1+k_def) veces la flecha **instantánea** bajo esta única carga q_qp aplicada en ambas barras — no hace falta tratar G, SCU y viento por separado.

**2) Reacciones bajo la carga real q_qp (equilibrio global + M_B=0 en la rótula):**

Por simetría, ΣF_y=0 y ΣM_A=0 dan A_y=C_y=q_qp·L_b (mitad de la carga total 2·q_qp·L_b repartida en dos apoyos iguales). El empuje horizontal se obtiene con ΣM_B=0 tomando la sub-estructura C→B (el momento en la rótula B es nulo):

**A_x = C_x(en valor absoluto) = q_qp·L·L_b /(4·H)** ; **A_y = C_y = q_qp·L_b**

(el empuje crece como 1/H: cuanto más "achatado" el pórtico, mayor el axil de compresión en las barras — comportamiento típico de arco/pórtico de dos aguas).

**3) Esfuerzos internos M(s), N(s) en AB real (s medido desde A, 0≤s≤L_b), dirección del eje e_t=((L/2)/L_b, H/L_b):**

N(s) = −[A_x·e_t,x + (A_y−q_qp·s)·e_t,y]  (compresión, N<0)
M(s) = s·(A_x·e_t,y − A_y·e_t,x) + (q_qp·s²/2)·e_t,x

(se verifica M(0)=0 en A y M(L_b)=0 en B — ambas rótulas, condición de consistencia de las reacciones).

**4) Estado virtual — carga unitaria vertical P=1 en B:** por el mismo procedimiento (sin carga distribuida), A_yv=C_yv=0.5, A_xv=L/(4H).

**Resultado clave:** al aplicarse la carga unitaria **exactamente en la rótula B**, y no haber ninguna otra carga sobre las barras en el estado virtual, cada barra queda cargada solo en sus dos extremos → es una **barra de dos fuerzas** → **m(s)≡0 en toda la barra** (ver `FORMULARIO.md` §"Deflexión de pórticos isostáticos", "caso particular notable"). Solo queda el axil virtual, constante a lo largo de la barra:

n(s) = n_v = −[A_xv·e_t,x + A_yv·e_t,y] = −L_b/(2H)  (compresión)

**5) Trabajo virtual — la flexión NO aporta (m≡0), solo el axil:**

δ_inst(H) = 2·∫₀^Lb [M(s)·m(s)/(EI) + N(s)·n(s)/(EA)] ds = 2·∫₀^Lb N(s)·n_v/(EA) ds

(el factor 2 es por las dos barras AB y BC, que por simetría de geometría y de carga aportan lo mismo). Resolviendo la integral (M(s) no interviene: su producto con m(s)≡0 es idénticamente nulo, cualquiera sea la distribución real de M):

**δ_inst(H) = q_qp·L_b(H)⁴ / (2·E·A·H²)**, con L_b(H)=√((L/2)²+H²)

Con A=0.100×0.350=0.0350 m² (sección de la barra) y **E=E_0,g,mean(GL32h)=14 200 N/mm²=14 200 000 kN/m²** (Tabla EN 14080, se usa el valor medio, no el E_0,05, por tratarse de una comprobación de ELS — S08E01 p.7 "valores medios del módulo de elasticidad"). Nótese que **el momento de inercia I no interviene en el resultado** — consecuencia directa de m(s)≡0 (punto 4): la rigidez a flexión de las barras no influye en el descenso vertical de la cumbrera bajo carga vertical aplicada en ella misma, solo su rigidez axial (EA).

**6) Deformación diferida y total (S08E01, k_def):** clase de servicio 1 (ambiente climatizado de humedad controlada), MLE → **k_def=0.60** (Tabla 3.2 EC5, ver `TABLAS.md`):

**δ_total(H) = (1+k_def)·δ_inst(H) = 1.6·q_qp·L_b(H)⁴/(2·E·A·H²) = 0.8·q_qp·L_b(H)⁴/(E·A·H²)**

**7) Igualando a L/300 y despejando H:** con L_b(H)⁴=(H²+16)² (ya que L_b²=H²+16), la ecuación δ_total(H)=L/300 se reduce a una cuadrática en x=H²:

0.8·q_qp·(x+16)² = (L/300)·E·A·x  ⟹  x² + (32−k)·x + 256 = 0,  k = L·E·A/(300·0.8·q_qp)

Sustituyendo valores (q_qp=2.64 kN/m, E=14 200 000 kN/m², A=0.035 m², L=8 m):

k = 8·14 200 000·0.035/(300·0.8·2.64) = 3 976 000/633.6 ≈ **6275.25**

x² − 6243.25·x + 256 = 0  ⟹  x = [6243.25 ± √(6243.25²−4·256)]/2

**x₁ ≈ 0.04100 m² → H₁ ≈ 0.2025 m** ; x₂ ≈ 6243.21 m² → H₂ ≈ 79.01 m (nótese x₁·x₂=256, es decir H₁·H₂=16=L/2 exacto — propiedad de la cuadrática).

La segunda raíz (H≈79 m) es físicamente absurda para un pórtico de 8 m de luz (una cumbrera 10 veces más alta que la luz) y además el enunciado exige H<1.00 m, por lo que se descarta sin ambigüedad.

**Verificación numérica (H=0.2025 m):** L_b=4.0051 m; A_x=104.43 kN, A_y=10.57 kN (empuje casi 10 veces la reacción vertical — pórtico muy achatado); δ_inst=16.667 mm (=L/480); δ_creep=δ_inst·k_def=10.00 mm; **δ_total=26.667 mm = L/300 = 8000/300 mm ✓** (coincide exactamente con el objetivo, por construcción de la ecuación).

**Resultado final:**

**δ_total(H) = 0.8·q_qp·(H²+16)² / (E·A·H²) [m, con H en m]**

**H ≈ 0.2025 m ≈ 202 mm** (única raíz físicamente válida, H<1.00 m, tal que la flecha vertical cuasi-permanente de larga duración en B alcanza L/300=26.67 mm).

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S08E01 - Estado límite de deflexiones (p.24-27 combinación cuasi-permanente y componentes w_inst/w_creep/w_fin, imagen verificada; p.25 Tabla 3.2 EC5 k_def, imagen verificada, k_def=0.60 para MLE en CS1; p.33-38 flecha neta final/CTE, criterio de apariencia L/300, imagen verificada); S06E02 - Acciones y combinaciones de acciones (definición de la combinación cuasi-permanente, ψ_2); Tabla EN 14080 (`TABLAS.md`, E_0,g,mean=14200 N/mm² para GL32h); análisis estructural clásico (principio de las fuerzas virtuales / método de la carga unitaria en estructuras isostáticas — no es contenido específico de EM, ver `FORMULARIO.md` §"Deflexión de pórticos isostáticos" y `RESUMEN_TEORICO.md` tema 27).

---

### Parte b (24 puntos)

**Enunciado:** "Suponiendo ahora que H=4.00 m, realizar la comprobación a flexocompresión con inestabilidad de la barra AB para la combinación persistente que considera la sobrecarga de uso como acción principal y el viento como acción concomitante. Para la verificación, asumir que el punto crítico del elemento es el central entre los nodos A y B."

**Comprobación que corresponde y por qué:** la barra AB recibe simultáneamente **axil de compresión** (por el efecto arco/pórtico, empuje horizontal transmitido entre A y B) y **flexión propia** (la carga distribuida actúa directamente sobre su longitud, no es una barra biarticulada de esfuerzo axil puro) → corresponde **flexo-compresión** (S07E06). Con H=4.00 m=L/2, la barra AB queda a **45°** respecto a la horizontal, mucho más esbelta que en la Parte a (H pequeño); no hay ningún dato de arriostramiento intermedio ni de correas/tablero sobre el pórtico (a diferencia de otros exámenes donde el enunciado indica explícitamente el arriostramiento, p.ej. `resueltos/Examen 2025-02/RESOLUCION.md` Parte b), por lo que corresponde considerar **ambos efectos de inestabilidad**: pandeo flexional (S07E04, k_c) en las dos direcciones principales de la sección, y vuelco lateral (S07E05, k_crit) del borde comprimido por la flexión — fórmula combinada DIN 1052:2008 de S07E06.

**Desarrollo:**

**1) Combinación de acciones — persistente, SCU principal, viento concomitante (S06E02):**

F_d = γ_G·G_k + γ_Q,SCU·Q_SCU,k + γ_Q,viento·ψ_0,viento·Q_viento,k

Con γ_G=**1.35** (permanente desfavorable: aumenta axil y momento, igual sentido que las demás cargas — no hay ningún término donde la permanente alivie el esfuerzo buscado), γ_Q=1.5, ψ_0,viento=0.6 (dato del enunciado general):

q_AB,d = 1.35×2.4 + 1.5×0.8 + 1.5×0.6×1.2 = 3.24+1.20+1.08 = **5.52 kN/m** (sobre AB)
q_BC,d = 1.35×2.4 + 1.5×0.8 + 1.5×0.6×0.6 = 3.24+1.20+0.54 = **4.98 kN/m** (sobre BC)

A diferencia de la Parte a (donde ψ_2,viento=0 igualaba la carga en ambas barras), aquí el viento **sí** participa (ψ_0,viento=0.6≠0) y con distinto valor en cada barra → la carga ya **no es simétrica**.

**2) Reacciones (H=4.00 m, geometría ya no simbólica):** A=(0,0), B=(4,4), C=(8,0) → **L_b=√(4²+4²)=5.657 m** (AB y BC, 45° respecto a la horizontal). Por equilibrio global (ΣF_x=ΣF_y=ΣM_A=0) y momento nulo en la rótula B (ΣM_B=0 en la sub-estructura C→B):

**A_x=14.85 kN, A_y=30.46 kN, C_x=−14.85 kN, C_y=28.93 kN**

(A_y≠C_y ahora, por la asimetría de carga entre AB y BC; se verifica A_y+C_y=59.40 kN=q_AB,d·L_b+q_BC,d·L_b, y el momento en B es nulo desde ambas sub-estructuras, confirmando las reacciones).

**3) Esfuerzos de diseño en el punto medio de AB — por qué el punto medio es exactamente el crítico:** para cualquier barra biarticulada en sus dos extremos (M=0 en A y en B) bajo una carga uniformemente repartida a lo largo de toda ella, el momento flector M(s) es una parábola de la forma M(s)=c·s·(s−L_b) (se anula en s=0 y s=L_b por construcción) — el vértice de esa parábola cae **siempre exactamente en s=L_b/2**, independientemente del valor de las reacciones o de la carga en la otra barra. Por eso el enunciado puede indicar el punto medio como el crítico sin ambigüedad; se verifica numéricamente resolviendo M(s) a lo largo de AB (coeficiente de s²: 69√2/50; de s: −276/25) que el máximo cae en s=2√2=2.828 m=L_b/2 exactamente.

N(s), M(s) por el mismo procedimiento de corte que en la Parte a (ahora con la carga real q_AB,d=5.52 kN/m, sin la simplificación simétrica):

**N(A)=−32.04 kN, N(L_b/2)=−21.00 kN, N(B)=−9.96 kN** (compresión decreciente hacia B, N(s) lineal — el punto medio es exactamente el promedio de los extremos)

**M(L_b/2)=−15.61 kN·m** (máximo, con M(A)=M(B)=0)

Se toman los valores de diseño en s=L_b/2: **N_d=21.00 kN (compresión), M_y,d=15.61 kN·m.**

**4) Propiedades de material y sección (GL32h, 100×350 mm², EN 14080, CS1):**

- f_c,0,k=32 N/mm², f_m,k=32 N/mm², E_0,05=11 800 N/mm² (verificado en `TABLAS.md`).
- **k_mod=0.90**: combinación con SCU (media duración) y viento (corta duración) simultáneos → se usa el k_mod de la acción de **menor duración presente**, corta duración, MLE, CS1 (`TABLAS.md`, Tabla 3.1 EC5).
- **γ_M=1.25** (MLE, Tabla 2.3 EC5).
- **k_h**=mín[(600/h)^0.1;1.1]=mín[(600/350)^0.1;1.1]=**1.055** (h=350<600mm).
- A=100×350=35 000 mm²; W_y=b·h²/6=100×350²/6=2 041 667 mm³.

f_c,0,d = k_mod·f_c,0,k/γ_M = 0.90×32/1.25 = **23.04 N/mm²**
f_m,d = k_mod·f_m,k·k_h/γ_M = 0.90×32×1.055/1.25 = **24.32 N/mm²**

**5) Pandeo flexional — ambas direcciones principales (S07E04):** sin dato de arriostramiento intermedio ni en el sentido perpendicular al plano del pórtico, se asume **l_ef=L_b=5657 mm en ambos ejes** (barra biarticulada, sin puntos fijos intermedios — la misma hipótesis por defecto que en pilares sin arriostramiento explícito). i_y=0.289h=101.04 mm (pandeo **en el plano** del pórtico, mismo plano que la flexión); i_z=0.289b=28.87 mm (pandeo **fuera del plano**, dirección débil).

λ_y=L_b/i_y=55.99 ; λ_z=L_b/i_z=195.96

λ_rel,y=(λ_y/π)·√(f_c,0,k/E_0,05)=**0.928** ; λ_rel,z=(λ_z/π)·√(f_c,0,k/E_0,05)=**3.248**

β_c=e·π·√(3E_0,05/f_c,0,k)·(f_c,0,k/f_m,k), e=1/1000 (MLE) = (1/1000)×π×√(3×11800/32)×1 = **0.1045**

φ_c,y=0.5·[1+β_c·(λ_rel,y−0.3)+λ_rel,y²]=**0.963** → **k_c,y=1/(φ_c,y+√(φ_c,y²−λ_rel,y²))=0.818**

φ_c,z=0.5·[1+β_c·(λ_rel,z−0.3)+λ_rel,z²]=**5.930** → **k_c,z=1/(φ_c,z+√(φ_c,z²−λ_rel,z²))=0.0918**

k_c,z resulta muy bajo — consecuencia directa de que la barra (350×100 mm², **100 mm** de ancho fuera del plano) no tiene ningún punto arriostrado en sus 5.66 m de longitud según el enunciado; en una estructura real esta dirección se fijaría con correas/tirantes (ver Preguntas 4-5 de este mismo examen, sobre arriostramientos, aunque referidas a otra estructura) — se deja constancia de la hipótesis de "sin arriostramiento intermedio" y su consecuencia.

**6) Vuelco lateral — flexión según el eje y (S07E05):** l_ef=L_b/(k_1·k_ecc), con **k_1=1.13** (viga biapoyada fork-supported, carga uniformemente repartida — Tabla B.3(g) EC5, coincide con la forma parabólica de M(s) del punto 3) y **k_ecc=1** (carga centrada en el eje de la pieza, sin excentricidad):

l_ef=5657/1.13=5006 mm

σ_m,crit=[π·b²/(4·h·l_ef)]·√(1−0.63·b/h)·E_0,05 = [π×100²/(4×350×5006)]×√(1−0.63×100/350)×11800 = **47.90 N/mm²**

λ_rel,m=√(f_m,k/σ_m,crit)=√(32/47.90)=**0.817**

θ_twist=L_b/(1500h)=5657/(1500×350)=0.01077 ; β_θ=θ_twist·(h/b)=0.01077×3.5=**0.0377**

β_m=e·(h/b)·(π/2)·√(E_0,05/G_0,05), con **G_0,05=540 N/mm²** (GL32h, tabulado directamente en EN 14080, `TABLAS.md`) = (1/1000)×3.5×(π/2)×√(11800/540)=**0.0257**

φ_m=0.5·[1+β_θ+β_m·(λ_rel,m−0.55)+λ_rel,m²]=0.5×[1+0.0377+0.0257×0.267+0.667]=**0.856**

**k_crit=1/(φ_m+√(φ_m²−λ_rel,m²))=1/(0.856+√(0.733−0.667))=0.900**

**7) Verificación combinada — flexo-compresión con pandeo y vuelco lateral (S07E06, fórmula DIN 1052:2008, con M_z=0):**

σ_c,0,d=N_d/A=21 000/35 000=**0.600 N/mm²** ; σ_m,y,d=M_y,d/W_y=15 612 918/2 041 667=**7.647 N/mm²**

**Verificación 1 (pandeo en el plano del pórtico, eje y, con vuelco lateral):**

σ_c,0,d/(k_c,y·f_c,0,d) + σ_m,y,d/(k_crit·f_m,d) = 0.600/(0.818×23.04) + 7.647/(0.900×24.32) = 0.0318+0.3496 = **0.381**

**Verificación 2 (pandeo fuera del plano, eje z, sin vuelco lateral — se aplica k_m=0.7 al término de flexión por el acoplamiento biaxial de la fórmula DIN):**

σ_c,0,d/(k_c,z·f_c,0,d) + k_m·σ_m,y,d/f_m,d = 0.600/(0.0918×23.04) + 0.7×7.647/24.32 = 0.2836+0.2201 = **0.504**

**Gobierna la Verificación 2** (pandeo fuera del plano, por la baja rigidez lateral de la sección de 100 mm de ancho sin arriostrar) — pero **ambas cumplen**.

**Resultado final:**

**Coeficiente de verificación a flexo-compresión con inestabilidad = máx(0.381; 0.504) = 0.504 → 50.4% < 100% → CUMPLE.**

(De no existir la limitación de espacio del enunciado, en la práctica correspondería además verificar que el pandeo fuera del plano —k_c,z=0.092, muy penalizado— no gobierne en otras combinaciones más desfavorables, o bien disponer arriostramiento intermedio para acortar la luz de pandeo en esa dirección.)

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación persistente/fundamental, elección de γ_G desfavorable); S07E01 - Flexión simple y tracción-compresión paralela a la fibra (p.8 Tabla 2.3 γ_M, p.9 Tabla 3.1 k_mod, p.12 k_h); S07E04 - Inestabilidad en pilares comprimidos (p.13 e=1/1000 MLE, procedimiento Ayrton-Perry k_c, imagen verificada); S07E05 - Inestabilidad en vigas flexionadas (p.7-8 σ_m,crit sección rectangular, imagen verificada; p.10 l_ef=L/(k1·kecc), imagen verificada; p.12 Tabla B.3 caso (g) k1=1.13 viga biapoyada UDL, imagen verificada; p.15 β_m, β_θ, Tabla 8.2, imagen verificada); S07E06 - Combinación de esfuerzos (p.15 fórmula DIN 1052:2008 flexo-compresión con pandeo y vuelco lateral, imagen verificada); Tabla EN 14080 (`TABLAS.md`, f_c,0,g,k, f_m,g,k, E_0,g,05=11800, G_g,05=540 N/mm² para GL32h); Parte a de esta misma resolución (geometría y método de corte de N(s), M(s) en la barra AB).

---

### Parte c (18 puntos)

**Enunciado:** "Realizar la comprobación a cortante de la barra AB para la combinación accidental de incendio que considera el viento como acción principal y la sobrecarga de uso como acción concomitante. Para la verificación, tener en cuenta que: la barra está expuesta al fuego en ambas caras y en ambos cantos; el tiempo de exposición a fuego es de 30 minutos."

**Comprobación que corresponde y por qué:** se pide explícitamente **cortante** (S07E02) en una **situación accidental de incendio** (S06E02), por lo que además de plantear la combinación de acciones sin mayorar (característica de las situaciones accidentales) corresponde la **comprobación a fuego por el método de la sección reducida** (S07E08): se calcula la sección remanente tras la carbonización (aquí, en las 4 caras — "ambas caras y ambos cantos" — porque no hay ninguna cara protegida/en contacto con otro elemento) y se verifica el cortante sobre esa sección eficaz, con resistencias de cálculo específicas de incendio (no las de temperatura ambiente). No corresponde k_cr=0.67 (factor de fisuras de la comprobación a temperatura ambiente): la comprobación a fuego usa directamente la sección eficaz de incendio, sin superponer ese factor adicional (ver `FORMULARIO.md` §"Cortante (ELU)", nota de fuego, verificado contra el ejemplo del teórico).

**Desarrollo:**

**1) Combinación de acciones — accidental de incendio, viento principal, SCU concomitante (S06E02):**

F_d = Σ G_k,j + ψ_1,viento·Q_viento,k + ψ_2,SCU·Q_SCU,k (sin mayorar, γ=1 en situación accidental; el viento entra como principal con su **valor frecuente** ψ_1,viento=0.3, la SCU como concomitante con su **valor cuasi-permanente** ψ_2,SCU=0.3 — datos del enunciado general)

q_AB,fi = q_PP + ψ_1,viento·q_viento,AB + ψ_2,SCU·q_SCU = 2.4 + 0.3×1.2 + 0.3×0.8 = 2.4+0.36+0.24 = **3.00 kN/m** (sobre AB)
q_BC,fi = 2.4 + 0.3×0.6 + 0.3×0.8 = 2.4+0.18+0.24 = **2.82 kN/m** (sobre BC)

**2) Reacciones (H=4.00 m, mismo esquema que la Parte b, con la carga de incendio):**

**A_x=8.231 kN, A_y=16.716 kN, C_x=−8.231 kN, C_y=16.207 kN** (A_y+C_y=32.923 kN=(q_AB,fi+q_BC,fi)·L_b, verificado).

**3) Esfuerzo cortante de diseño — por qué el valor es el mismo en A que en B:** en la Parte b se mostró que M(s) es una parábola que se anula en ambos extremos de la barra (M(0)=M(L_b)=0, para cualquier barra biarticulada con carga uniforme). Como el cortante es la derivada del momento a lo largo de la barra (dM/ds=V(s)), y M(s) es simétrica respecto de su punto medio, **V(s) resulta antisimétrica respecto del punto medio: V(0)=−V(L_b)**, cruzando por cero exactamente en el centro — el cortante en el apoyo tiene la **misma magnitud** en A que en B, así que no hace falta decidir cuál de los dos extremos es "el crítico": ambos dan el mismo |V_d|. Cortando en s=0 (apoyo A) y proyectando la reacción sobre la dirección perpendicular al eje de la barra:

**V_d = |V(A)| = 6.00 kN** (=|V(B)|, verificado)

**4) Sección eficaz de incendio (S07E08, t=30 min, GL32h conífera, ρ_k=440 kg/m³≥290 → β_n=0.70 mm/min, expuesta en las 4 caras):**

d_char,n = β_n·t = 0.70×30 = **21 mm**
d_ef = d_char,n + k_0·d_0 = 21 + 1×7 = **28 mm** (k_0=1 porque t=30min≥20min)

Al estar expuesta **en ambas caras (b) y ambos cantos (h)** — sin ninguna cara protegida o en contacto — la sección pierde 2·d_ef en cada dimensión:

**b_fi = b−2·d_ef = 100−56 = 44 mm** ; **h_fi = h−2·d_ef = 350−56 = 294 mm**

**5) Tensión de cálculo a cortante sobre la sección reducida:**

τ_d = 1.5·V_d/(b_fi·h_fi) = 1.5×6000/(44×294) = 9000/12 936 = **0.696 N/mm²**

**6) Resistencia de cálculo a cortante en situación de incendio (S07E08, método de la sección eficaz):**

f_20 = k_fi·f_v,k, con **k_fi=1.15** (MLE, Tabla 2.1 EC5, `TABLAS.md`) y **f_v,k=3.5 N/mm²** (f_v,g,k, GL32h, EN 14080, todas las clases — `TABLAS.md`):

f_20 = 1.15×3.5 = **4.025 N/mm²**

f_v,d,fi = k_mod,fi·(f_20/γ_M,fi) = 1.00×(4.025/1.00) = **4.025 N/mm²** (k_mod,fi=1.00 y γ_M,fi=1.00, ambos fijos del método de la sección reducida — `TABLAS.md`)

**7) Verificación:**

η = τ_d/f_v,d,fi = 0.696/4.025 = **0.173 → 17.3% < 100% → CUMPLE** (con amplio margen).

**Resultado final: coeficiente de verificación a cortante en situación de incendio (t=30 min) ≈ 0.173 (17.3%). CUMPLE holgadamente** — la reducción de sección por carbonización (100×350→44×294 mm², −60% de área) no llega a comprometer la capacidad a cortante porque el esfuerzo cortante de diseño de la combinación de incendio (sin mayorar, con el viento a su valor frecuente) es bajo en comparación con la resistencia remanente.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (combinación accidental, viento principal con ψ_1, SCU concomitante con ψ_2, sin mayorar); S07E02 - Cortante, torsión y tracción-compresión perpendicular a la fibra (p.5-6 τ_d=1.5V_d/(b_ef·h), imagen verificada); S07E08 - Comprobación a fuego (p.44 Tabla 2.1 k_fi=1.15 MLE, imagen verificada; velocidad de carbonización β_n=0.70mm/min MLE conífera, `TABLAS.md`; p.47-48 d_ef=d_char,n+k_0·d_0, imagen verificada; p.49-52 cortante sobre sección eficaz de incendio sin k_cr adicional, imagen verificada — mismo procedimiento verificado en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte b); Partes a y b de esta misma resolución (geometría, método de corte y la propiedad M(0)=M(L_b)=0 usada aquí para justificar la antisimetría de V(s)).

---

**ESTADO: COMPLETO**
