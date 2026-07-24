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
