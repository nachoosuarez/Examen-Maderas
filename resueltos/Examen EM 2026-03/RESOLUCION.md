# Examen EM 2026-03 — Resolución

Fuente: `Examenes/Examen EM 2026-03 - Letra.pdf` (3 páginas). Existe solución oficial en el repo: `Examenes/Examen EM 2026-03 - Solución.pdf` (se comparará en cada parte donde aplique).

## Datos generales del examen

**Parte teórica** (33 puntos):
1. Proceso de obtención de madera aserrada, desde la tala hasta piezas clasificadas visualmente según UNIT 1261 (7 pts)
2. Diferencias entre clasificación visual y clasificación mecánica (5 pts)
3. Ensayo de flexión en 4 puntos: descripción, objetivo y variantes (5 pts)
4. Verificaciones estructurales necesarias en viguetas de un entrepiso simplemente apoyado (8 pts)
5. Parámetros de la verificación de vibraciones de un entrepiso y medidas de corrección (8 pts)

**Parte práctica** (67 puntos): cubierta cerrada resuelta con pórticos principales tipo cercha, separados 4.00 m entre sí.

### Geometría de la cercha (de la figura, pág. 2 de la letra)

Cercha simétrica, apoyos simples en A (izquierda) y C (derecha), luz total 10.0 m, altura de cumbrera 2.0 m sobre la línea de apoyos:

- A = (0, 0) — apoyo fijo (articulado)
- C = (10.0, 0) — apoyo móvil
- B = (5.0, 0) — nudo central del cordón inferior (a media luz)
- E = (5.0, 2.0) — cumbrera (apex)
- D = (3.5, 1.4) — nudo sobre el cordón superior izquierdo (a 1.5 m horizontales de B)
- F = (6.5, 1.4) — nudo sobre el cordón superior derecho (simétrico de D)

Barras:
- Cordón inferior: A–B–C (horizontal)
- Cordón superior: A–D–E (rafter izquierdo) y E–F–C (rafter derecho), pendiente = 2.0/5.0 → ángulo α = atan(2/5) = 21.80°
- Montante central (pendolón): B–E, vertical, longitud 2.0 m
- Diagonales: D–B (long. 2.052 m) y F–B (simétrica)

Todos los nudos arriostrados lateralmente (Parte a). Separación entre pórticos: 4.00 m.

### Materiales

| Elemento | Material | Clase resistente | Sección |
|---|---|---|---|
| Cordón superior e inferior | Madera laminada encolada (GL), conífera | GL24h | 140×300 mm² |
| Montante central y diagonales | Madera aserrada, conífera | C14 | 140×140 mm² |

### Cargas (sobre la cubierta, en kN/m², según el enunciado se aplican simplificadamente sobre el cordón superior de forma uniformemente distribuida — Parte a)

| Carga | Valor | Tipo / duración | Factores de combinación |
|---|---|---|---|
| Permanente (q_CP) | 2.0 kN/m² | Permanente. **γ_inf = 0.8** (coef. parcial inferior, favorable) | — |
| Sobrecarga de uso (q_SCU) | 1.0 kN/m² | Sobrecarga, origen gravitatorio, **duración media** | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento, presión (q_W) | 0.9 kN/m² | **Duración corta** | ψ₀=0.4, ψ₁=0.2, ψ₂=0 |

Nota: el enunciado da γ_inf = 0.8 para la carga permanente (coeficiente parcial de seguridad inferior/favorable de S06E02); esto sugiere que la combinación crítica para las verificaciones de compresión en el montante y las diagonales requiere evaluar cuál acción variable es la principal, y que la permanente puede actuar con su valor inferior cuando sea favorable a la combinación considerada. Se retoma en la Parte a.

---

## Parte teórica

### Pregunta 1 (7 puntos)

**Enunciado:** "Describa el proceso de obtención de madera aserrada desde la tala de los árboles hasta la producción de piezas clasificadas visualmente conforme a UNIT 1261."

**Concepto:** la madera aserrada estructural uruguaya proviene casi exclusivamente de plantaciones forestales de rápido crecimiento (pino y eucalipto), consecuencia de la Ley Forestal N.º 15.939 de 1987, que impulsó forestación con especies de rápido crecimiento sobre suelos de prioridad forestal (S01E01 - Introducción; S01E03 - Contexto nacional, p.15-16). Más del 70% de esas plantaciones cuenta con certificación FSC/ISO 14001. Las especies principales para madera aserrada estructural son *Pinus taeda* y *Pinus elliottii* (coníferas de rápido crecimiento), que son justamente las especies cubiertas por la norma UNIT 1261.

**Desarrollo — Etapas del proceso** (S03E01 - Madera aserrada 1, p.3, diagrama de proceso industrial; S01E03 contexto nacional):

1. **Silvicultura y tala (cosecha forestal):** manejo del rodal (raleos, podas) durante el turno de crecimiento y corta final (tala) de los árboles en el monte. Los rollizos se apean, desraman y trozan a las longitudes comerciales requeridas por el aserradero.
2. **Transporte y recepción (*Intake & rough sorting*):** los rollizos se transportan al aserradero y se clasifican preliminarmente por diámetro y calidad (rectitud, presencia de nudos gruesos, curvatura) antes de ingresar a la línea de proceso.
3. **Descortezado (*Debarking*):** se retira la corteza del rollizo mediante descortezadoras rotativas o de cuchillas; la corteza retirada se reutiliza como biomasa/subproducto.
4. **Aserrado (*Sawing*):** el rollizo descortezado se sierra longitudinalmente (sierras principales, tipo sinfín o de cinta, y reaserradoras) obteniendo tablas/tablones según el patrón de corte del aserradero; se generan subproductos (chips, aserrín) que se valorizan (celulosa, tableros, energía).
5. **Clasificación y apilado (*Sorting & stacking*):** las piezas verdes (con alto contenido de humedad) se clasifican por dimensión y se apilan con separadores para permitir la circulación de aire.
6. **Secado (*Drying*):** secado natural (al aire) y/o artificial en cámaras (secaderos) hasta alcanzar el contenido de humedad objetivo (compatible con la clase de servicio de uso final), reduciendo el riesgo de deformaciones, fisuras de secado y ataques biológicos.
7. **Escuadrado y reclasificación dimensional (*Adjustment & sorting*):** cepillado/escuadrado de las piezas secas a las dimensiones finales (canteado, cepillado) y reclasificación por dimensiones.
8. **Clasificación estructural visual (UNIT 1261:2018):** sobre la pieza ya seca y escuadrada se realiza la clasificación resistente visual pieza por pieza, verificando los criterios de calidad de la Tabla 1 de UNIT 1261:2018 (diámetro de nudos en cara y canto, desviación de fibra, fisuras/rajaduras, deformaciones —curvatura, torcedura, alabeo—, arista faltante, alteraciones biológicas, bolsas de resina, etc.), asignando cada pieza a la calidad visual **EC1** (más exigente) o **EC0** (S03E01, p.9-24 y p.45-46). Mediante la norma de asignación EN 1912 (equivalente a la correlación aplicada en el marco UNIT/CETEMAS: S03E01 p.66-67), la calidad EC1 se corresponde con la clase resistente **C14** para pino taeda/elliotti de procedencia uruguaya (con f_m,k=15.52 MPa medido ≥ f_m,k=14 MPa exigido por EN 338 para C14), que es la clase usada, por ejemplo, en el montante y las diagonales de la cercha de la Parte práctica de este examen.
9. **Marcado, embalaje y despacho (*Wrapping & packaging, Storage, Loading for delivery*):** las piezas clasificadas se marcan con la clase resistente/calidad visual asignada (marcado CE o nacional según corresponda), se empaquetan, almacenan y se despachan (camión, tren o barco) al mercado.

**Criterios de calidad de UNIT 1261:2018 (Tabla 1)** aplicados en el paso 8 — se transcriben a `RESUMEN EXAMEN/Formulario/TABLAS.md` para referencia rápida en el examen; incluyen, entre otros: diámetro de nudos d≤(1/4)h en cara para EC1 y d≤(2/3)h para EC0; desviación de fibra ≤1:8 (12.5%) para EC1 y ≤1:6 (16.7%) para EC0; fisuras de secado pasantes ≤0.75 m o ≤(1/4)L; deformaciones (curvatura de cara/canto ≤8 mm para EC1 y ≤16 mm para EC0, torcedura ≤1 mm/25mm de h para EC1 y ≤2mm/25mm de h para EC0); alteraciones biológicas: hongos de pudrición no permitidos, galerías de insectos con diámetro de orificio <2 mm.

**Comparación con solución oficial:** la solución oficial en PDF (`Examen EM 2026-03 - Solución.pdf`) no incluye desarrollo de la parte teórica (contiene solo la resolución numérica de la parte práctica), por lo que no hay contraste directo disponible para esta pregunta.

**Referencias:** S01E01 - Introducción; S01E03 - Contexto nacional (p.15-16, Ley Forestal 15.939/1987); S03E01 - Madera aserrada 1 (p.3 proceso industrial, p.9-24 singularidades/criterios visuales, p.45-46 Tabla 1 UNIT 1261:2018, p.66-67 Tabla A.1 y asignación a clase resistente EN 338); UNIT 1261:2018 "Madera aserrada de uso estructural. Clasificación visual. Madera de pino taeda y pino elliottii".

---

### Pregunta 2 (5 puntos)

**Enunciado:** "Para maximizar el rendimiento y ampliar los criterios de aprovechamiento, el aserradero decide prescindir de la clasificación visual según UNIT 1261 y adoptar un procedimiento propio de clasificación estructural. Explique las diferencias entre la clasificación visual y la clasificación mecánica de la madera."

**Concepto:** ambos procedimientos son formas de *clasificación estructural* — el paso, posterior a la caracterización del material (ensayo inicial de tipo), en el que cada pieza de un aserradero se asigna a una clase resistente para su comercialización (control de calidad, S03E01 p.41). La diferencia de fondo está en **qué variable se mide y cómo se correlaciona con la resistencia**: la clasificación visual estima la resistencia de forma *indirecta*, a partir de defectos observables correlacionados estadísticamente con ella; la clasificación mecánica estima la resistencia a partir de un *parámetro físico no destructivo* (típicamente el módulo de elasticidad) medido pieza a pieza, con una correlación estadística más directa y potente (S03E01 p.42, esquema "3. Clasificación estructural: i. Visual / ii. Mecánica").

**Desarrollo — Clasificación visual:**

- **Norma marco:** EN 14081-1 (exigencias generales de clasificación resistente de madera estructural de sección rectangular) junto con la norma nacional de clasificación visual — en Uruguay, **UNIT 1261:2018** para pino taeda/elliottii (S03E01 p.42-45; existen equivalentes en otros países: UNE 56544 en España, DIN 4074 en Alemania, NLGA en Canadá, etc., S03E01 p.45).
- **Procedimiento:** un operario mide/observa a simple vista, pieza por pieza, las singularidades de la madera (diámetro de nudos en cara y canto, desviación de la dirección de fibra, fisuras/rajaduras, deformaciones —curvatura, torcedura, abarquillado—, arista faltante, alteraciones biológicas, bolsas de resina, ancho de anillo) y las compara contra los límites tabulados de la norma visual, asignando la pieza a una calidad visual (p.ej. EC1/EC0 de UNIT 1261).
- **Naturaleza de la correlación:** es **indirecta y conservadora** — los defectos visuales están correlacionados estadísticamente con la resistencia (un nudo grande reduce la sección resistente neta y genera concentración de tensiones y desviación de fibra alrededor de él), pero no la miden directamente; los límites se fijan de forma conservadora para cubrir la variabilidad dentro de cada calidad.
- **Rendimiento:** menor **aprovechamiento** (rendimiento en volumen clasificado a clases resistentes altas), porque no discrimina la resistencia real pieza a pieza dentro de una misma calidad visual — dos piezas con nudos de tamaño similar pero de rigidez real distinta reciben la misma calidad.
- **Ventajas:** procedimiento simple, económico, no requiere inversión en equipos ni calibración estadística previa (más allá del ensayo inicial de tipo con el que se fijó la norma de clasificación visual para la especie/procedencia).

**Desarrollo — Clasificación mecánica:**

- **Norma marco:** **EN 14081-2:2010+A1:2013** — "Estructuras de madera. Madera estructural con sección transversal rectangular clasificada por su resistencia. Parte 2: Clasificación mecánica. Requisitos complementarios para el ensayo inicial de tipo" (S03E01 p.49).
- **Procedimiento:** se mide de forma no destructiva, pieza por pieza y en continuo (en línea de producción), un parámetro físico correlacionado con la resistencia — típicamente el **módulo de elasticidad** (S03E01 p.49: "los límites, en este caso, incluyen parámetros no destructivos, como el módulo de elasticidad"). Los métodos habituales son:
  - **Flexión continua bajo carga (rodillo de carga / *load roller*):** la pieza avanza sobre rodillos y un rodillo de carga la flexiona transversalmente en continuo, midiendo la fuerza y la deflexión inducida a lo largo de toda la longitud de la pieza, de donde se obtiene un módulo de elasticidad "de clasificación" pieza a pieza (análogo, en el fundamento físico, al ensayo estático de flexión de EN 408 — S03E02 p.20-27, método de la "percha"/E0,l local y método general/E0,g global).
  - **Velocidad de propagación de onda (vibración o ultrasonido):** se mide la frecuencia natural de vibración o el tiempo de vuelo de un pulso ultrasónico a lo largo de la pieza, obteniéndose un módulo de elasticidad dinámico E_din = ρ·v², correlacionado con la resistencia y la rigidez estática.
- **Calibración obligatoria (ensayo inicial de tipo, EN 14081-2):** cada combinación **máquina + especie + procedencia** debe calibrarse estadísticamente contra ensayos destructivos de una muestra representativa (según EN 408/EN 384), estableciendo los ajustes de la máquina (*machine settings*) que garanticen los valores característicos exigidos para cada clase resistente asignada; además requiere control de producción en continuo (cartas de control) para verificar que la máquina se mantiene calibrada.
- **Naturaleza de la correlación:** más **directa y potente** que la visual, porque el parámetro medido (rigidez) está intrínsecamente ligado a la resistencia de cada pieza individual (no es un indicador indirecto de un defecto, sino una propiedad mecánica real de la pieza), aunque igual requiere corrección estadística (percentil 5%, EN 384/EN 14358) para obtener valores característicos.
- **Rendimiento:** mayor **aprovechamiento**, porque discrimina mejor la resistencia real pieza a pieza dentro de un mismo lote heterogéneo, permitiendo asignar a clases resistentes más altas piezas que la clasificación visual habría relegado a una calidad inferior (o rechazado) — esto es justamente lo que busca el aserradero del enunciado al "ampliar los criterios de aprovechamiento".
- **Desventajas:** requiere inversión en equipos de clasificación en línea y en el ensayo inicial de tipo/calibración estadística (destructivo, sobre muestra representativa) para cada combinación máquina-especie-procedencia, y control de producción continuo; no es económicamente viable para volúmenes pequeños o para un solo aserradero sin certificación de organismo de control (EN 14081-1 exige control de fábrica y auditoría externa periódica también para el caso visual, pero la mecánica añade el control de calibración de la máquina).

**Síntesis de las diferencias clave:**

| Aspecto | Clasificación visual | Clasificación mecánica |
|---|---|---|
| Parámetro medido | Defectos observables (nudos, fibra, fisuras, deformaciones) | Parámetro físico no destructivo (típ. módulo de elasticidad, por flexión continua o velocidad de onda) |
| Tipo de correlación con la resistencia | Indirecta, estadística, conservadora | Más directa (propiedad mecánica real de cada pieza), igualmente corregida estadísticamente |
| Norma marco | EN 14081-1 + norma visual nacional (UNIT 1261 en Uruguay) | EN 14081-2 |
| Calibración requerida | La de la norma visual (fijada una vez por especie/procedencia) | Ensayo inicial de tipo por combinación máquina+especie+procedencia, más control de producción continuo |
| Rendimiento/aprovechamiento | Menor | Mayor |
| Costo/inversión | Bajo | Alto (equipo + calibración + control) |
| Velocidad/automatización | Manual, pieza a pieza | Automatizable, en línea de producción |

**Comparación con solución oficial:** la solución oficial en PDF no desarrolla la parte teórica (solo resuelve la parte práctica), por lo que no hay contraste directo disponible.

**Referencias:** S03E01 - Madera aserrada 1 (p.41-42 esquema clasificación visual/mecánica, p.45 normas visuales por país, p.49 EN 14081-2 y parámetros no destructivos); S03E02 - Madera aserrada 2 (p.20-27, determinación del módulo de elasticidad por flexión, método local "de la percha" y método general); EN 14081-1, EN 14081-2:2010+A1:2013, EN 408, EN 384.

---

### Pregunta 3 (5 puntos)

**Enunciado:** "Como parte del proceso de caracterización estructural se realizan ensayos de flexión en cuatro puntos. Describa el ensayo, su objetivo y las principales variantes posibles."

**Concepto:** el ensayo de flexión en cuatro puntos es el ensayo normalizado (**EN 408**, "Estructuras de madera. Madera aserrada y madera laminada encolada para uso estructural. Determinación de algunas propiedades físicas y mecánicas y de la densidad") con el que se obtienen, sobre una misma probeta y en un mismo montaje, tanto la **rigidez** (módulo de elasticidad longitudinal en flexión, E₀) como la **resistencia a flexión** (f_m) de una pieza de madera aserrada o laminada encolada, dos de las tres propiedades mecánicas básicas exigidas por el ensayo inicial de tipo junto con la densidad (S03E02 p.9: "Ensayos mínimos para determinar las propiedades mecánicas básicas" → E₀,est, f_m, densidad). Es el ensayo base de la **caracterización estructural** (determinación de valores característicos, EN 384/EN 14358) que alimenta tanto la asignación de clases resistentes (EN 338) como la calibración de las máquinas de clasificación mecánica (EN 14081-2, ver Pregunta 2).

**Desarrollo — Esquema del ensayo (S03E02, p.16):**

La probeta, de sección b×h, se apoya sobre dos apoyos simples separados una luz total **l = 18h ± 3h**, y se le aplican dos cargas puntuales iguales F/2, simétricas respecto del centro de la luz, ubicadas a una distancia **a = 6h ± 1.5h** desde cada apoyo. Entre ambos puntos de carga queda un tramo central de longitud **6h**. Además, la probeta debe volar más de h/2 más allá de cada apoyo.

- En los dos tramos extremos (apoyo–carga), la pieza está sometida a **flexión + cortante** simultáneos (esfuerzo cortante V=F/2 constante, momento flector creciente linealmente).
- En el tramo central (entre las dos cargas), el cortante es **nulo** (V=0) y el momento flector es **constante** e igual al máximo, M = (F/2)·a: es una zona de **flexión pura**. Esta es la razón de ser del ensayo de 4 puntos frente a uno de 3 puntos (carga puntual centrada): permite medir la deformación en una zona libre del efecto del cortante, para obtener un módulo de elasticidad "puro" (sin la contaminación de la deformación por cortante).

**Objetivo:** determinar, sobre la misma probeta y sin necesidad de dos ensayos distintos, (i) el **módulo de elasticidad longitudinal en flexión E₀** (por vía no destructiva, dentro del rango elástico, midiendo deformaciones para niveles de carga bajos) y, a continuación, (ii) la **resistencia a flexión f_m** (llevando la misma probeta hasta rotura). Estos valores, junto con la densidad, constituyen los datos de entrada del cálculo estadístico de valores característicos (percentil 5%, EN 384/EN 14358) para asignar la clase resistente (EN 338) o para calibrar una máquina de clasificación mecánica (EN 14081-2).

**Principales variantes del ensayo (S03E02 p.20-27):**

1. **Determinación del módulo de elasticidad local — "método de la percha" (E_m,l):** se mide la deformación únicamente dentro del tramo central de flexión pura, con un dispositivo tipo "percha" apoyado en dos puntos separados **l₁ = 5h**, que aísla la medición del efecto de la deformación por cortante de los tramos extremos:

   E_m,l = a·l₁²·(F₂−F₁) / (16·I·(w₂−w₁))

   con I = b·h³/12 (momento de inercia de la sección), y (F₂−F₁)/(w₂−w₁) la pendiente de la recta fuerza-deformación en el tramo elástico (dos niveles de carga F₁, F₂ dentro del rango elástico, con sus deformaciones asociadas w₁, w₂).

2. **Determinación del módulo de elasticidad global — "método general" (E_m,g):** se mide la deformación en el centro de la luz total (flecha bajo la carga), incluyendo por tanto el aporte de la deformación por cortante de los tramos extremos, que se corrige mediante el módulo de elasticidad transversal G:

   E_m,g = (3·a·l² − 4·a³) / [2·b·h³·(2·(w₂−w₁)/(F₂−F₁) − 6a/(5·G·b·h))]

   El valor de G puede: (a) obtenerse de un ensayo específico (método de la luz única o ensayo de torsión); (b) tomarse G=650 N/mm² para coníferas (con lo que el resultado converge al E_m,l "local"); (c) tomarse G=∞ (despreciando la deformación por cortante, con lo que el resultado es el E_m,g "global" sin corregir); o (d) tomarse G=E/16 (relación aproximada habitual).

3. **Determinación de la resistencia a flexión (f_m), destructiva:** continuando el ensayo hasta la rotura de la probeta, se registra la carga máxima F alcanzada y se calcula:

   f_m = 3·F·a / (b·h²)

   (fórmula derivada de f_m = M_max/W, con M_max=(F/2)·a el momento en el tramo central y W=b·h²/6 el módulo resistente elástico de la sección).

4. **Orientación de la carga (canto/plano):** el ensayo se realiza habitualmente cargando la pieza de canto (*edgewise*), reproduciendo la disposición estructural real de vigas/viguetas; existe la variante de flexión de plano (*flatwise*) para otros usos (p.ej. tableros o piezas que trabajan apoyadas sobre su cara ancha).

5. **Secuencia no destructiva + destructiva combinada:** en la práctica de caracterización, la misma probeta se ensaya primero en el rango elástico (ciclos de carga-descarga por debajo del límite proporcional) para obtener E₀ de forma no destructiva, y luego se continúa cargando hasta rotura para obtener f_m — maximizando la información obtenida de cada probeta ensayada, dato relevante también para la calibración de máquinas de clasificación mecánica (Pregunta 2), que replican este mismo principio (medición no destructiva de un indicador de rigidez) de forma continua sobre piezas completas en producción.

**Comparación con solución oficial:** la solución oficial en PDF no desarrolla la parte teórica (solo resuelve la parte práctica), por lo que no hay contraste directo disponible.

**Referencias:** S03E02 - Madera aserrada 2 (p.7-9 ensayos mínimos de caracterización; p.15-27 ensayo de flexión en 4 puntos, esquema de carga, método local "de la percha" E_m,l, método general E_m,g y determinación de G; p.28 resistencia a flexión f_m=3Fa/bh²); EN 408 "Determinación de algunas propiedades físicas y mecánicas"; EN 384/EN 14358 (cálculo de valores característicos); EN 338 (clases resistentes).

---

*(Próximas preguntas y partes se agregarán en corridas sucesivas.)*
