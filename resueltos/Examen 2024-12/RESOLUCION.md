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

**Pendiente para próximas corridas:** Parte a (requiere método de las fuerzas/trabajo virtual en pórtico triarticulado con H variable — geometría, esfuerzos axil+flector en cada barra, e integración para el desplazamiento vertical en B), Parte b, Parte c, y Preguntas 4-5 (interpretación de la figura 3D de la página 1 — estructura reticulada de varios pórticos paralelos con apoyos, requiere proponer configuración de cruces de San Andrés).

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
