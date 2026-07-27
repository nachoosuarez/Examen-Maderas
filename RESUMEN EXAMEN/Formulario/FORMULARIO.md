# Formulario — Estructuras de Madera (norma vigente 2025)

Cada entrada indica fórmula, coeficientes, cuándo aplica y referencia a sesión/norma. Se agrega/enriquece sin duplicar.

## Comprobación de resistencia (formato general)

**Referencia:** S03E01 - Madera aserrada 1, p.54.

Toda comprobación de resistencia en madera compara la tensión de cálculo actuante σ_d con la resistencia de cálculo f_d:

σ_d ≤ f_d

con:

**f_d = k_mod · (f_k · k_h / γ_M) · k_sys**

donde:
- **f_k**: valor característico de la propiedad resistente (percentil 5%, de la tabla de clase resistente, p.ej. EN 338 para madera aserrada, o EN 14080 para laminada encolada GL).
- **γ_M**: coeficiente parcial de seguridad del material (EC5 Table 2.3, verificado por imagen, S07E01 p.8): **madera aserrada (solid timber) = 1.30**; **madera laminada encolada (glued laminated timber) = 1.25**; conexiones/uniones = 1.30; placas metálicas dentadas = 1.25; **combinaciones accidentales = 1.00** (para todos los materiales).
- **k_mod**: factor de modificación por efecto combinado de la duración de la carga y la clase de servicio (humedad). Se determina con la duración de carga de **la acción variable predominante de la combinación** considerada (S07E01: "en una combinación aplica el k_mod de la carga de MENOR duración") y la clase de servicio del ambiente. Ver tabla completa (EC5 Tabla 3.1) en `TABLAS.md`.
- **k_h**: coeficiente de altura/canto (efecto de tamaño), aplica a f_m,k y f_t,0,k (S07E01 p.12):
  - Madera aserrada: h<150 mm → k_h=mín{(150/h)^0.2 ; 1.3}; h≥150 mm → k_h=1.
  - Madera laminada encolada: h<600 mm → k_h=mín{(600/h)^0.1 ; 1.1}; h≥600 mm → k_h=1.
- **k_sys**: coeficiente de carga compartida (sistema). Carga no compartida: k_sys=1. Carga compartida (S07E01 p.13): k_sys=1.1, para viguetas de forjado (luz<6 m), correas en cubiertas planas (luz<6 m), cerchas de cubierta (luz<12 m y separación entre ejes<1.2 m), montantes de muros entramados (altura<4 m) — siempre que el sistema de reparto (entablonado/tablero) cumpla los requisitos de continuidad de la norma. En el examen EM 2026-03 se indica explícitamente despreciarlo (k_sys=1) para el montante y las diagonales de la cercha (Parte a).

## Combinación de acciones (S06E02)

**Referencia:** S06E02 - Acciones y combinaciones de acciones.

**ELU, situación persistente o transitoria** (combinación fundamental):

F_d = Σ_j γ_G,j·G_k,j + γ_Q,1·Q_k,1 + Σ_i≥2 γ_Q,i·ψ_0,i·Q_k,i

con γ_G,sup=1.35 (si el efecto total de las permanentes es desfavorable) o γ_G,inf=1.00 (si es favorable); γ_Q,1=γ_Q,i=1.50 (o 0 si la acción variable es favorable). **En principio cualquier acción variable puede ser la principal — se debe analizar caso a caso** (probar la combinación con cada variable como principal y quedarse con la más desfavorable para el efecto buscado; ver ejemplo aplicado en `resueltos/Examen EM 2026-03/RESOLUCION.md` Parte a, donde se comparan SCU-principal/viento-concomitante vs. viento-principal/SCU-concomitante).

**ELU, situación accidental** (p.ej. incendio):

F_d = Σ_j G_k,j + A_d + ψ_1,1·Q_k,1 + Σ_i≥2 ψ_2,i·Q_k,i

Sin mayorar ninguna acción (coeficientes parciales=1, γ_M para el material también =1 en el caso de γ_M, o el factor específico k_fi en fuego — ver `FORMULARIO.md` §Comprobación a fuego). La acción variable principal (Q_k,1) entra con su **valor frecuente** (ψ_1,1), y las concomitantes con su **valor cuasi-permanente** (ψ_2,i). Igual que en ELU fundamental, cualquier variable puede ser la principal — se analiza caso a caso cuál combinación es la exigida por el enunciado (p.ej. "combinación accidental de incendio que considera a la sobrecarga de uso como acción principal" → usa ψ_1,SCU, y el resto de variables con ψ_2).

**ELS:**
- Combinación característica: Σγ_G,j·G_k,j + Q_k,1 + Σψ_0,i·Q_k,i (γ=1 en ELS)
- Combinación frecuente: ΣG_k,j + ψ_1,1·Q_k,1 + Σψ_2,i·Q_k,i
- Combinación cuasi-permanente: ΣG_k,j + Σψ_2,i·Q_k,i

## Vigas hiperestáticas con apoyo elástico (puntal/pilar como resorte axial) — método de las fuerzas

**Referencia:** análisis estructural clásico (método de las fuerzas / compatibilidad de desplazamientos) — no es contenido específico de esta materia, pero es necesario para obtener los esfuerzos internos en estructuras de madera con configuraciones hiperestáticas (p.ej. una viga propada por un pilar/puntal con holgura, `resueltos/Examen 2025-02/RESOLUCION.md`, Parte a).

**Cuándo aplica:** una viga biapoyada (A, B) recibe un apoyo adicional intermedio (C) aportado por un elemento axialmente deformable —típicamente un pilar/puntal biarticulado (sin flexión, dos fuerzas) cuya rigidez axial NO es infinita—, de modo que **no corresponde tratar C como un apoyo rígido**: la reacción real es menor que la de un apoyo indeformable, porque parte del "descenso" en C se debe al propio acortamiento elástico del puntal.

**1. Estructura primaria:** se libera la redundante (reacción R_C del puntal) y se calcula, en la viga biapoyada A-B con las cargas reales aplicadas, la deflexión en C: **w_C0** (superposición de las fórmulas de flecha habituales, p.ej. 5qL⁴/(384EI) para carga uniforme, PL³/(48EI) para carga puntual, ambas si C está a media luz).

**2. Flexibilidad de la viga en C:** **f_C** = deflexión en C debida a una carga unitaria aplicada en C sobre la viga primaria (misma fórmula de flecha puntual, con P=1; si C es el punto medio de A-B, f_C=L³/(48EI)).

**3. Rigidez axial del puntal/pilar (resorte):** **k_C = E·A/L** (E, A, L del puntal — módulo de elasticidad, área de la sección, longitud). Para un pilar compuesto (varios cordones conectados, p.ej. con separadores), A=suma de las áreas de los cordones, siempre que trabajen en paralelo compartiendo la misma deformación axial (caso de compresión pura, sin flexión).

**4. Ecuación de compatibilidad y redundante:** el descenso neto de la viga en C (bajo las cargas y la reacción R_C, hacia arriba) debe igualar el acortamiento del resorte bajo esa misma R_C:

w_C0 − R_C·f_C = R_C/k_C ⟹ **R_C = w_C0 / (f_C + 1/k_C)**

- Si k_C→∞ (apoyo rígido), R_C→w_C0/f_C (resultado de la viga continua clásica sobre 3 apoyos indeformables) — **mayor** que el valor con resorte finito: un apoyo rígido sobreestima la reacción intermedia.
- Verificación de compatibilidad: el acortamiento del resorte R_C/k_C debe coincidir con el descenso neto de la viga w_C0−R_C·f_C.

**4.bis Si el apoyo tiene una holgura inicial (juego, "gap") antes de entrar en contacto** (p.ej. una unión con orificio sobredimensionado que permite un desplazamiento libre δ_gap antes de que el puntal empiece a tomar carga): **la holgura NO debe omitirse** en la ecuación de compatibilidad — es un recorrido libre sin resistencia, que se resta del descenso disponible para comprimir el resorte, no una simplificación despreciable aunque sea pequeña frente a las deformaciones totales:

w_C0 − R_C·f_C = δ_gap + R_C/k_C ⟹ **R_C = (w_C0 − δ_gap) / (f_C + 1/k_C)**

Omitir δ_gap (asumir la fórmula del punto 4 sin más) **sobreestima R_C** — el error relativo es mayor cuanto más rígido es el resorte frente a la viga (f_C pequeño), porque entonces una fracción mayor de w_C0 "debería" corresponder a δ_gap en vez de a compresión del resorte. Ver el efecto numérico de esta corrección (R_C pasa de 74.34 a 68.61 kN con δ_gap=0.5mm, un 7.7% de diferencia — nada despreciable) en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte a.

**5. Reacciones en los apoyos originales y diagrama de esfuerzos:** una vez conocida R_C, se aplican las cargas reales **más** R_C (como fuerza conocida, en sentido opuesto a como actúa sobre el puntal) sobre la viga biapoyada A-B, y se obtienen R_A, R_B y los diagramas de corte/momento por estática simple (superposición o equilibrio directo).

**Nota:** si el apoyo intermedio es mucho más rígido que la propia viga a flexión (k_C≫1/f_C), la reacción R_C puede resultar grande en relación a las reacciones de los apoyos extremos, produciendo un salto de cortante en C **mayor** que el cortante en los apoyos — la sección crítica a cortante puede estar en el apoyo intermedio y no en los extremos (contraintuitivo, pero resultado directo del equilibrio; ver aplicación numérica en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte a).

## Deflexión de pórticos isostáticos — método de la carga unitaria (trabajo virtual)

**Referencia:** análisis estructural clásico (principio de las fuerzas virtuales / método de la carga unitaria) — no es contenido específico de esta materia, pero es necesario para obtener la deflexión en estructuras de madera **isostáticas** más complejas que una viga simple (p.ej. un pórtico triarticulado, `resueltos/Examen 2024-12/RESOLUCION.md`, Parte a). La parte específica de EM es la combinación de acciones a usar (S06E02/S08E01) y los valores de E, A, I de la sección de madera.

**Cuándo aplica:** estructura **isostática** (determinada) — con 3 rótulas (2 apoyos fijos + 1 rótula interna, como un pórtico/arco triarticulado) NO hay redundante que liberar ni compatibilidad que resolver (a diferencia del método de las fuerzas de la sección anterior, que es para estructuras hiperestáticas): las reacciones y esfuerzos internos M(s), N(s) se obtienen directamente por equilibrio.

**1. Reacciones bajo las cargas reales:** por equilibrio global (ΣF_x=ΣF_y=ΣM_A=0) y la condición de rótula interna (ΣM_B=0 tomando UNA de las dos sub-estructuras, p.ej. de la rótula B a un extremo — el momento en una rótula interna es siempre nulo). 4 ecuaciones, 4 incógnitas (reacciones en los 2 apoyos fijos).

**2. Esfuerzos internos M(s), N(s) a lo largo de cada barra**, cortando a una distancia s del apoyo y planteando equilibrio del tramo entre el apoyo y el corte (signo: N>0 tracción, definido como la proyección sobre el eje de la barra de la fuerza que el tramo "lejano" ejerce sobre el tramo "cercano").

**3. Estado virtual:** se aplica una carga **unitaria** (P=1) en la dirección y el punto donde se busca el desplazamiento, sobre la MISMA estructura primaria (aquí, sin ninguna otra carga), y se repiten los pasos 1-2 para obtener m(s), n(s).

**4. Desplazamiento buscado (principio de las fuerzas virtuales):**

**δ = Σ_barras ∫[0,L_barra] [M(s)·m(s)/(E·I) + N(s)·n(s)/(E·A)] ds**

(se puede sumar un tercer término ∫κ·V(s)·v(s)/(G·A) ds por deformación de cortante — en madera, dado el bajo G, no siempre despreciable en vigas rectas cortas, pero en piezas esbeltas de pórtico su aporte es normalmente muy inferior al de M y N y se omite salvo que el enunciado lo pida explícitamente).

**Caso particular notable — carga unitaria aplicada exactamente en una rótula sin otras cargas sobre las barras que concurren en ella:** cada barra queda cargada **solo en sus dos extremos** (reacción en el apoyo + fuerza transmitida en la rótula) → por definición es una **barra biarticulada de dos fuerzas** (*two-force member*), que solo puede transmitir esfuerzo **axil puro**: **m(s)≡0 en toda la barra**. Consecuencia práctica: en la integral de trabajo virtual, el término de flexión M(s)·m(s) se anula IDÉNTICAMENTE para esa barra (sin importar cuán grande o compleja sea la distribución real M(s) bajo las cargas reales) — el desplazamiento en ese punto queda gobernado **únicamente por la deformación axial** de las barras. Ver aplicación completa (pórtico triarticulado, carga unitaria vertical en la cumbrera B) en `resueltos/Examen 2024-12/RESOLUCION.md`, Parte a.

## Compresión paralela a la fibra sin/con inestabilidad (pandeo flexional)

**Referencia:** S07E01 (fórmula base) + S07E04 (coeficiente k_c).

**Sin inestabilidad** (solo válida para piezas poco esbeltas o verificaciones muy localizadas, S07E01 p.19): σ_c,0,d ≤ f_c,0,d = k_mod·(f_c,0,k/γ_M)·k_sys (no lleva k_h).

**Con inestabilidad — pandeo flexional (S07E04, Ec. 8.41/8.42):** σ_c,0,d ≤ k_c·f_c,0,d, verificando en ambas direcciones principales (y, z) con el menor k_c gobernando:

1. Esbeltez mecánica: λ = l_ef/i, con l_ef=long. de pandeo (=long. real si biarticulada sin arriostrar intermedio) e i=radio de giro (i_y=0.289h, i_z=0.289b en sección rectangular b×h).
2. Esbeltez relativa: λ_rel = (λ/π)·√(f_c,0,k/E_0,05)
3. Factor de imperfección: **β_c = e·π·√(3·E_0,05/f_c,0,k)·(f_c,0,k/f_m,k)** — ⚠️ la razón f_c,0,k/f_m,k NO lleva raíz cuadrada (a diferencia del primer factor, que sí); verificado reproduciendo el ejemplo numérico de S07E04 p.26-29 (C14, e=1/400 → β_c≈0.27) antes de aplicar la fórmula a un caso nuevo.
   - **e = 1/400 para madera aserrada (maciza)**; **e = 1/1000 para madera laminada encolada (MLE/GL) y LVL** (S07E04 p.13, versión EC5 2025).
4. Factor auxiliar: φ_c = 0.5·[1+β_c·(λ_rel−0.3)+λ_rel²]
5. Coeficiente de inestabilidad: k_c = 1/(φ_c+√(φ_c²−λ_rel²))

**Si λ_rel≤0.3, k_c=1** (no hace falta calcular la curva de pandeo — la pieza no es lo bastante esbelta para que el pandeo gobierne sobre la resistencia de sección).

### Pilares compuestos (2/3/4 cordones con separadores o presillas) — Anexo F EC5

**Referencia:** S07E04 - Inestabilidad en pilares comprimidos, p.31-41 (imágenes verificadas, Figure F.1 "Spaced columns"). **Verificado numéricamente reproduciendo el ejemplo del teórico** (p.36-41: dos cordones 45×180mm, a=75mm, l₁=833mm → λ_composite=81.45≈81.44 del teórico, λ_1=64.12≈64.3, λ_ef=√(λ²+η·λ₁²)=130.05≈130 del teórico, λ_rel=2.20, k_c,y=0.17).

**Hipótesis de partida (EC5 Anexo F, S07E04 p.32):** sección compuesta por 2, 3 ó 4 cordones iguales, simétrica respecto a ambos ejes; al menos 3 vanos entre conectores (conectados en extremos y en los tercios de la longitud); separación entre conectores a lo largo de la longitud ≤3h (separadores) o ≤6h (presillas); mínimo 4 clavos o 2 pernos con conectores en cada plano de cortadura; cargas axiales centradas.

**Geometría (notación EC5 Anexo F, sección con n=2 cordones):** cada cordón de dimensiones h (espesor, en la dirección de la separación entre cordones) × b (canto, perpendicular a esa separación); separación entre cordones = a; A_tot=n·h·b.

**Dos modos de pandeo, según el eje:**

1. **Modo "suma de capacidades individuales"** (pandeo en el plano que contiene la dimensión b de los cordones, sin desfase entre ellos — no hay ganancia de inercia por composición): se verifica **cada cordón individualmente** como una columna simple de sección h×b, con **i=b/√12** (radio de giro de un cordón usando su propia dimensión b) y λ=l_ef/i, aplicando el procedimiento estándar de k_c (Ayrton-Perry, ver arriba) a cada cordón por separado. La capacidad total del pilar en este modo es la suma de las capacidades individuales de los cordones.

2. **Modo "compuesto"** (pandeo perpendicular a la dimensión b, en el sentido de la separación entre cordones — aquí SÍ hay ganancia de inercia por la separación a, pero los cordones están unidos solo por conectores discretos, no un alma continua): se usa una **esbeltez efectiva λ_ef** que penaliza esa conexión imperfecta.

   - Momento de inercia total (n=2 cordones): **I_tot = b·[(2h+a)³−a³]/12** (b=dimensión no afectada por la separación, constante).
   - Esbeltez mecánica de la columna compuesta, tratada como una única sección de área A_tot e inercia I_tot: **λ = l·√(A_tot/I_tot) = l/i_comp**, con i_comp=√(I_tot/A_tot).
   - Esbeltez de un tramo de cordón entre conectores: **λ₁ = máx(l₁·√12/h ; 30)**, con l₁=separación entre conectores a lo largo de la longitud.
   - **Esbeltez efectiva (Ec. F.11 EC5 Anexo F): λ_ef = √(λ²+η·λ₁²)**, con **η** un factor de Tabla F.1 EC5 que depende del tipo de conector (**η=2.5 para separadores de madera empernados**, valor verificado reproduciendo el ejemplo del teórico — otros valores de la Tabla F.1 no verificados aún por no haberse usado en un examen resuelto).
   - Con λ_ef se calcula λ_rel=(λ_ef/π)·√(f_c,0,k/E_0,05) y k_c mediante el mismo formato Ayrton-Perry (φ_c, β_c) que un pilar simple (ver arriba) — verificación de **compresión pura** (σ_c,0,d=N_Ed/A_tot ≤ k_c·f_c,0,d) si no hay flexión en este eje, o de flexo-compresión si la hubiera.

**Cuál modo gobierna:** ambos deben verificarse; gobierna el de menor coeficiente de aprovechamiento (mayor η=σ/resistencia). Si además hay flexión externa (p.ej. viento sobre un pilar que también es puntal de una viga), esta suele actuar en el plano del **modo individual** (sin desfase entre cordones) cuando la separación entre cordones está orientada perpendicular al plano de flexión — en ese caso el modo individual combina axil+flexión (flexo-compresión con inestabilidad, k_c del modo individual) mientras el modo compuesto queda como verificación de compresión pura en la dirección perpendicular. Ver aplicación numérica completa (pilar D18 doble, flexo-compresión con el viento, modo individual gobernante al 99%, al límite) en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte b.

## Flexo-compresión / flexo-tracción (combinación de esfuerzos)

**Referencia:** S07E06 - Combinación de esfuerzos, p.9-11 (flexocompresión), p.7-9 (flexotracción).

**Cuándo aplica:** piezas sometidas simultáneamente a esfuerzo axil (compresión o tracción) y a uno o dos momentos flectores (M_y, M_z) — p.ej. cordones de cercha que reciben carga transversal directamente sobre su longitud (no solo axil de la triangulación), pilares con excentricidad de carga, etc.

**Sin efectos de inestabilidad** (pandeo/vuelco lateral no gobiernan, o se indica explícitamente no considerarlos):

- Flexo-**compresión**: (σ_c,0,d/f_c,0,d)^p + σ_m,y,d/f_m,y,d + k_red·(σ_m,z,d/f_m,z,d) ≤ 1, y la combinación con k_red intercambiado: k_red·(σ_m,y,d/f_m,y,d) + σ_m,z,d/f_m,z,d + (σ_c,0,d/f_c,0,d)^p ≤ 1 — deben verificarse ambas.
- Flexo-**tracción**: (σ_t,0,d/f_t,0,d) + σ_m,y,d/f_m,y,d + k_red·(σ_m,z,d/f_m,z,d) ≤ 1 (y la combinación análoga con k_red intercambiado).
- **p** = exponente de compresión: **p=2 para secciones rectangulares, p=1 para otras formas** (p.ej. circular). Físicamente, p<1 en el exponente refleja que el fallo por compresión en piezas poco esbeltas se produce tras la plastificación de las fibras comprimidas (mecanismo dúctil), a diferencia de la flexión.
- **k_red** = 0.7 en secciones rectangulares (madera maciza, MLE, madera microlaminada); k_red=1.0 en otras formas de sección.
- σ_m,y,d=M_y,d/W_y, σ_m,z,d=M_z,d/W_z, σ_c,0,d=N_d/A (o σ_t,0,d=N_d/A), con W_y=b·h²/6, W_z=h·b²/6 en sección rectangular.

**Con efectos de inestabilidad** (pandeo del eje comprimido y/o vuelco lateral, norma DIN 1052:2008/EC5): se sustituye f_c,0,d por k_c,y·f_c,0,d (o k_c,z·f_c,0,d según el eje de pandeo que gobierne) y f_m,y,d por k_crit·f_m,y,d (k_crit: coeficiente de vuelco lateral, análogo al k_m de S07E05), y se aplica k_m (no k_red) al término de M_z:

(σ_c,0,d/(k_c,y·f_c,0,d)) + σ_m,y,d/(k_crit·f_m,y,d) + k_m·(σ_m,z,d/f_m,z,d) ≤ 1

## Comprobación a fuego — método de la sección eficaz (reducida)

**Referencia:** S07E08 - Comprobación a fuego, p.25-32 (carbonización), p.43-49 (valores de cálculo y sección eficaz).

**Cuándo aplica:** verificación en situación accidental de incendio, con un tiempo de exposición al fuego exigido t_fi (resistencia al fuego requerida R, en minutos: 10/15/20/30/45/60/90/120/180/240/360). Se calcula la capacidad portante de la sección remanente tras la carbonización superficial, manteniendo inalteradas las propiedades de resistencia/rigidez de la madera no carbonizada (a diferencia del método de las propiedades reducidas o el método general, que sí las degradan).

**1. Profundidad de carbonización ficticia** (sin considerar el redondeo de aristas): d_char,n = β_n·t, con β_n=velocidad de carbonización nominal (mm/min), constante, función de la especie/densidad/producto (p.ej. **MLE conífera con ρ_k≥290 kg/m³: β_n=0.70 mm/min**, valor usado en el examen EM 2026-03).

**2. Profundidad eficaz de carbonización** (añade el efecto de la pérdida de resistencia por temperatura en la zona próxima a la carbonizada, no capturado por d_char,n): 

**d_ef = d_char,n + k_0·d_0**, con **d_0=7 mm** y **k_0=1 si t≥20 min; k_0=t/20 si t<20 min** (la pérdida de resistencia por temperatura se hace constante recién a partir de los 20 minutos de exposición).

**3. Sección eficaz:** se descuenta d_ef de cada cara expuesta al fuego (1, 2, 3 ó 4 caras según el elemento y su protección):

b_ef = b − n_caras,b·d_ef ; h_ef = h − n_caras,h·d_ef (n_caras,i=número de caras expuestas en esa dirección, típicamente 2 si ambas caras opuestas están expuestas, como en una pieza exenta con las 4 caras expuestas)

A_ef = b_ef·h_ef ; W_ef = b_ef·h_ef²/6 (flexión respecto al eje fuerte)

**4. Resistencias de cálculo en incendio:** f_d,fi = k_mod,fi·(f_20/γ_M,fi) = k_mod,fi·k_fi·f_k/γ_M,fi, con:
- **γ_M,fi = 1.00** (siempre, cualquier material — coherente con S06E02, situaciones accidentales γ_M=1.0).
- **k_mod,fi**: depende del método; **=1.00 para el método de la sección reducida** (el usado arriba).
- **k_fi** (Table 2.1 EC5, coeficiente que transforma el valor característico f_k en un valor cercano a la media f_20, percentil 20%): **madera aserrada (solid timber) = 1.25**; **madera laminada encolada (glued-laminated timber) = 1.15**; tableros derivados de la madera = 1.15; LVL = 1.10; uniones con elementos metálicos laterales de madera = 1.15; uniones con elementos metálicos laterales de acero = 1.05; uniones con conectores cargados axialmente = 1.05.

**5. Verificación:** con las tensiones de cálculo (σ_c,0,d=N_d/A_ef, σ_m,d=M_d/W_ef, etc.) sobre la sección eficaz, se aplican las mismas comprobaciones de resistencia (flexión, compresión, flexo-compresión...) que a temperatura ambiente, pero comparando contra f_d,fi en vez de f_d, y usando A_ef/W_ef en vez de A/W. **No se aplica k_h** (no documentado para el método de la sección reducida).

**6. Combinación con inestabilidad (pandeo/vuelco) en situación de incendio:** si la pieza además requiere verificación de pandeo flexional o vuelco lateral bajo la combinación de incendio (p.ej. flexo-compresión con inestabilidad, `resueltos/Examen 2024-07/RESOLUCION.md`, Parte a), la esbeltez λ y la esbeltez relativa λ_rel se calculan con el radio de giro **de la sección eficaz** (i_ef=0.289·h_ef o 0.289·b_ef) pero con los valores **característicos de resistencia y rigidez sin reducir** (f_c,0,k, E_0,05) — el método de la sección eficaz supone que la madera no carbonizada conserva íntegras sus propiedades, solo cambia la geometría de la sección. La longitud de pandeo l_ef no cambia por el incendio (depende solo de las condiciones de apoyo/arriostramiento). Los coeficientes k_c, k_crit resultantes se aplican multiplicando f_c,0,d,fi / f_m,d,fi (ya calculadas con k_fi, k_mod,fi=1, γ_M,fi=1) en la verificación combinada de flexo-compresión.

## Uniones tipo clavija con pernos — ecuaciones de Johansen (EC5, cap. 8)

**Referencia:** S09E01 - Tipos de uniones (generalidades); S09E02 - Cálculo de uniones tipo clavija, p.3-39.

**Cuándo aplica:** uniones mecánicas con medios de fijación tipo clavija (pernos, clavos, tirafondos, pasadores) sometidos a esfuerzo cortante (perpendicular a su eje), entre piezas de madera-madera o madera-acero. Las ecuaciones de Johansen (1949) dan la capacidad de carga por plano de cortadura y por medio de fijación, considerando los posibles modos de fallo (aplastamiento de la madera únicamente, o aplastamiento + formación de una o dos rótulas plásticas en el medio de fijación), asumiendo comportamiento rígido-plástico tanto de la madera aplastada como del acero del conector. No considera fricción entre piezas ni fuerzas axiles en el conector (solo cortante puro).

### 1. Resistencia al aplastamiento de la madera (f_h,k)

**Simplificación EC5** (válida para pernos de hasta d≤30 mm), a partir de la densidad característica ρ_k y el diámetro d (Ec. 8.32):

f_h,0,k = 0.082·(1−0.01·d)·ρ_k [N/mm², con ρ_k en kg/m³, d en mm] — resistencia al aplastamiento **paralelo** a la fibra.

Para un ángulo α entre la carga y la fibra (Ec. 8.31): f_h,α,k = f_h,0,k / (k_90·sen²α + cos²α), con k_90 = 1.35+0.015d (coníferas), 1.30+0.015d (LVL), 0.90+0.015d (frondosas) (Ec. 8.33) — verificado por imagen (S09E02 p.5).

**Conector entre piezas de fibras perpendiculares, cargado por una fuerza resultante (p.ej. unión viga-pilar con axil + reacción de flexión, examen 2025-02 Parte c):** se calcula la resultante F_Ed=√(F₁²+F₂²) y su ángulo θ respecto a una dirección de referencia; como las fibras de ambas piezas son perpendiculares entre sí, los ángulos de la resultante respecto a cada una son complementarios (α_pieza1+α_pieza2=90°) — se aplica Ec. 8.31 a **cada** pieza con su propio ángulo y su propio k_90 (según su familia de madera), y se verifica la unión frente a F_Ed (la resultante, no las componentes por separado). Ver `RESUMEN_TEORICO.md` §11 y el desarrollo numérico en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte c.

### 2. Momento de plastificación característico del perno (Ec. 8.30)

M_y,Rk = 0.3·f_u,k·d^2.6 [N·mm, con f_u,k en N/mm² (resistencia a tracción característica del acero del perno), d en mm]

### 2.bis Modos de falla y efecto soga — uniones madera-madera (Ec. 8.6 cortadura simple, Ec. 8.7 doble cortadura, S09E02 p.9, 19-20)

**Cortadura simple** (piezas t₁, t₂; β=f_h,2,k/f_h,1,k, Ec. 8.8):

F_v,Rk = mín{ f_h,1,k·t₁·d (a) ; f_h,2,k·t₂·d (b) ; [f_h,1,k·t₁·d/(1+β)]·[√(β+2β²(1+t₂/t₁+(t₂/t₁)²)+β³(t₂/t₁)²) − β(1+t₂/t₁)] + F_ax,Rk/4 (c) ; 1.05·[f_h,1,k·t₁·d/(2+β)]·[√(2β(1+β)+4β(2+β)M_y,Rk/(f_h,1,k·d·t₁²)) − β] + F_ax,Rk/4 (d) ; 1.05·[f_h,1,k·t₂·d/(1+2β)]·[√(2β²(1+β)+4β(1+2β)M_y,Rk/(f_h,1,k·d·t₂²)) − β] + F_ax,Rk/4 (e) ; 1.15·√(2β/(1+β))·√(2·M_y,Rk·f_h,1,k·d) + F_ax,Rk/4 (f) }

**Doble cortadura madera-madera-madera** (dos piezas laterales t₁ + una central t₂ — caso de la unión de la Parte práctica del examen 2025-02):

F_v,Rk = mín{ f_h,1,k·t₁·d (g) ; 0.5·f_h,2,k·t₂·d (h) ; 1.05·[f_h,1,k·t₁·d/(2+β)]·[√(2β(1+β)+4β(2+β)M_y,Rk/(f_h,1,k·d·t₁²)) − β] + F_ax,Rk/4 (j) ; 1.15·√(2β/(1+β))·√(2·M_y,Rk·f_h,1,k·d) + F_ax,Rk/4 (k) }

**Descripción de los modos** (S09E02 p.9, 19 — ver dibujos descritos en `resueltos/Examen 2025-02/RESOLUCION.md`, Pregunta 4):
- **Sin rótula plástica (perno recto):** (a),(b) cortadura simple — aplastamiento puro de la pieza 1 o 2; (g),(h) doble cortadura — aplastamiento puro de las piezas laterales o de la central (factor 0.5 en (h) porque la pieza central reparte su reacción entre los dos planos de cortadura).
- **Con rótula(s) plástica(s):** (c) cortadura simple, aplastamiento combinado con rotación rígida del perno (caso límite, sin plastificar pero con el término de efecto soga); (d),(e) una rótula (en pieza 1 o 2); (f) dos rótulas; (j) una rótula (por simetría, doble cortadura); (k) dos rótulas (doble cortadura, modo más dúctil).
- El factor **1.05** (modos d,e,j) y **1.15** (modos f,k) son ajustes empíricos frente a la teoría de plastificación pura — el **1.15** de los modos de dos rótulas se asocia en el teórico al **rozamiento** entre piezas que restringe parcialmente el giro (S09E02 p.18), pese a que la 1ª hipótesis de Johansen lo desprecie.

**Efecto soga (*rope effect*, S09E02 p.13-18):** contribución adicional **+F_ax,Rk/4**, presente **solo** en los modos con formación de rótula plástica — (c)-(f) cortadura simple, (j)-(k) doble cortadura — porque requiere que el conector se deforme (gire/flecte) Y esté anclado axialmente en sus extremos (tuerca+arandela, cabeza, rosca) para desarrollar tracción según su propio eje (efecto "cuerda/catenaria" bajo carga transversal). **No aplica** a los modos de aplastamiento puro sin rótula (a,b/g,h): sin deformación del perno no hay mecanismo que genere esa tracción axial. Se desprecia si el enunciado lo indica (p.ej. Parte c del examen EM 2026-03 y del examen 2025-02) o si no se ha determinado F_ax,Rk para ese conector.

### 3. Capacidad de carga por plano de cortadura — uniones madera-acero, doble cortadura, placas de acero laterales (madera central), S09E02 p.39

**Clasificación de la placa** (según su espesor t_placa relativo al diámetro d del perno, S09E02 p.36):
- **Placa delgada:** t_placa ≤ 0.5·d — impide el giro libre del perno (funciona como empotramiento parcial), puede formarse una rótula plástica en el perno.
- **Placa gruesa:** t_placa ≥ d — permite el giro libre del perno.
- (Para 0.5d<t_placa<d se interpola entre ambos casos, EC5.)

Con f_h,k=f_h,2,k (resistencia al aplastamiento de la pieza de madera **central**, de espesor t=t_2) y F_ax,Rk=capacidad de carga al arranque (efecto soga, se desprecia si el enunciado lo indica):

**Placa delgada** (Ec. 8.12): F_v,Rk = mín{ 0.5·f_h,2,k·t_2·d ; 1.15·√(2·M_y,Rk·f_h,2,k·d) + F_ax,Rk/4 }

**Placa gruesa** (Ec. 8.13): F_v,Rk = mín{ 0.5·f_h,2,k·t_2·d ; 2.3·√(M_y,Rk·f_h,2,k·d) + F_ax,Rk/4 }

El primer término de cada mínimo (0.5·f_h,2,k·t_2·d) corresponde al fallo por **aplastamiento puro** de la madera (sin plastificación del perno); el segundo, a la teoría de plastificación de Johansen con formación de rótula(s) plásticas — gobierna el menor de los dos (modo de fallo más desfavorable).

### 4. Resistencia y verificación de diseño

F_v,Rd = k_mod·F_v,Rk/γ_M (γ_M=1.3, uniones — ver `TABLAS.md`)

N_Rd (por perno) = n_planos_cortadura·F_v,Rd (n_planos=2 en doble cortadura)

**Número de conectores necesario:** n = techo(N_Ed/N_Rd) (redondeo hacia arriba), salvo que se pida considerar el **número efectivo de conectores** (n_ef<n, por reparto no uniforme de carga entre conectores alineados en la dirección de la fuerza — no usado si el enunciado indica despreciarlo, como en el examen EM 2026-03).

### 5. Geometría de la unión (S09E02 p.41)

- Holgura perno-agujero: hasta 1 mm.
- Arandelas: lado/diámetro ≥3d; espesor ≥0.3d.
- Espesor mínimo de piezas de madera: ≥30 mm (piezas laterales), ≥40 mm (pieza central).
- Distancias mínimas a bordes/testas (a_1, a_2, a_3,t, a_4,c, a_4,t): dependen del ángulo de la fuerza respecto a la fibra y del diámetro d — ver ejemplo numérico S09E02 p.34.

### 6. Deslizamiento de la unión (ELS, no usado aún en un examen resuelto)

k_ser = ρ_mean^1.5·d/23 (N/mm, madera-madera/madera-tablero, EC5); deslizamiento instantáneo u_inst=F/k_ser por hipótesis de carga; deslizamiento diferido u_creep=u_inst,G·(1+k_def)+u_inst,Q1·(1+ψ_2·k_def)+... (análogo al esquema de w_fin de deflexiones).

## Ensayo de flexión en 4 puntos (EN 408)

**Referencia:** S03E02 - Madera aserrada 2, p.15-28.

**Cuándo aplica:** determinación experimental (caracterización, ensayo inicial de tipo) del módulo de elasticidad en flexión (E₀, local o global) y de la resistencia a flexión (f_m) de una probeta de madera aserrada o laminada encolada, previos a la asignación de clase resistente (EN 338) o a la calibración de máquinas de clasificación mecánica (EN 14081-2).

**Geometría del ensayo:** luz total l=18h±3h; cargas F/2 aplicadas a a=6h±1.5h de cada apoyo; tramo central de 6h en flexión pura (cortante V=0).

- **Módulo de elasticidad local ("método de la percha"), base de medición l₁=5h dentro del tramo central:**

  E_m,l = a·l₁²·(F₂−F₁) / (16·I·(w₂−w₁)), con I = b·h³/12

- **Módulo de elasticidad global ("método general"), deformación medida en el centro de la luz total, corregida por cortante mediante G:**

  E_m,g = (3·a·l² − 4·a³) / [2·b·h³·(2·(w₂−w₁)/(F₂−F₁) − 6a/(5·G·b·h))]

  G: del ensayo de luz única/torsión, o G=650 N/mm² (coníferas, converge a E_m,l), o G=∞ (sin corregir, E_m,g puro), o G=E/16.

- **Resistencia a flexión (destructivo, carga máxima F hasta rotura):**

  f_m = 3·F·a / (b·h²)

  (equivalente a f_m = M_max/W con M_max=(F/2)·a y W=b·h²/6)

## Flexión simple (ELU)

**Referencia:** S07E01 - Flexión simple y tracción-compresión paralela a la fibra.

**Cuándo aplica:** todo elemento sometido a momento flector (vigas, viguetas, cordones de cerchas, etc.), sin efectos de inestabilidad por vuelco lateral (ver más abajo si corresponde comprobarlos aparte).

σ_m,d ≤ f_m,d, con σ_m,d = M_d/W (W = módulo resistente elástico de la sección) y f_m,d según la fórmula general de resistencia (f_k=f_m,k, con k_h si aplica).

Para vigueta biapoyada con carga uniformemente distribuida q: M_max = q·l²/8 (a media luz).

## Cortante (ELU)

**Referencia:** S07E02 - Cortante, torsión y tracción-compresión perpendicular a la fibra, p.5-6.

**Cuándo aplica:** todo elemento flectado con esfuerzo cortante; en piezas con cargas próximas al apoyo su efecto puede despreciarse (p.13-14), y en piezas con entalladura en el apoyo se usa la comprobación específica (ver más abajo) en vez de la de sección plena.

**Tensión de cálculo (distribución parabólica en sección rectangular):**

τ_d = 1.5·V_d/(b_ef·h), con **b_ef=k_cr·b** (anchura eficaz que tiene en cuenta la presencia de fendas, EC5 EN1995-1-1:2006/A1:2008): **k_cr=0.67 para madera maciza y MLE**; k_cr=1 para otros productos derivados de la madera (EN 13986, EN 14374). k_cr puede tomar valores distintos según el país (anejo nacional).

**Resistencia de cálculo:** τ_d ≤ f_v,d = k_mod·(f_v,k/γ_M)

**Condición específica — piezas con entalladura en los apoyos:** la resistencia a cortante se reduce con un factor k_v<1 (función de la geometría de la entalladura); no usar la comprobación de sección plena en ese caso — ver §"Cortante en piezas con entalladuras en los apoyos" más abajo.

**Cortante bajo comprobación a fuego (sección reducida, S07E08 p.49-52):** se aplica la misma fórmula de tensión parabólica pero sustituyendo b y h por la sección eficaz de incendio (**b_ef,fi, h_ef,fi**, ver §"Comprobación a fuego" más abajo) **directamente**, sin superponer además el factor k_cr=0.67 de fisuras (verificado reproduciendo el ejemplo numérico de S07E08 p.49-52: τ_d=1.5·V_d/(b_ef,fi·h_ef,fi) reproduce exactamente el valor publicado en el teórico): τ_d=1.5·V_d/(b_ef,fi·h_ef,fi) ≤ f_v,d,fi.

## Aplastamiento (compresión perpendicular a la fibra en apoyos, ELU)

**Referencia:** S07E02, p.~35-49.

**Cuándo aplica:** en la zona de apoyo de cualquier viga/vigueta, donde la reacción se transmite por una superficie de contacto reducida.

σ_c,90,d ≤ k_mat·k_c,90·f_c,90,d, con k_c,90·f_c,90,d = k_c,90·k_mod·(f_c,90,k/γ_M)

- **k_c,90:** factor de difusión de tensiones de compresión perpendicular (tiene en cuenta cómo se distribuye la tensión de compresión bajo la superficie de apoyo, mayor que 1 en ciertas condiciones geométricas).
- **k_mat:** factor adicional según el material (a confirmar valor exacto cuando se resuelva una parte práctica que lo requiera).

## Cortante en piezas con entalladuras en los apoyos (ELU)

**Referencia:** S07E02 - Cortante, torsión y tracción-compresión perpendicular a la fibra, p.16-18 (EC5 ec. 6.61-6.63, imágenes verificadas).

**Cuándo aplica:** una **única pieza continua** que atraviesa el apoyo con una reducción local de canto (p.ej. el ala de una vigueta que se apoya rebajada sobre una jácena). **No aplica** al "cogote"/embarbillado de una cercha (dos piezas distintas —par y tirante— que se encuentran en ángulo y ambas terminan en el apoyo): ese caso es una unión tradicional a compresión, ver §"Ensamble en barbilla simple (cogote)" más abajo.

τ_d ≤ k_v·f_v,d

- **Entalladura en el lado OPUESTO al apoyo** (fig. 6.11b): **k_v=1.0** (no penaliza).
- **Entalladura en el MISMO lado que el apoyo** (fig. 6.11a): k_v = mín{ 1 ; k_n·(1+1.1·i^1.5/√h) / [√h·(√(α(1−α)) + 0.8·(x/h)·√(1/α−α²))] }, con:
  - **i**: inclinación de la entalladura (pendiente del corte).
  - **h**: canto total de la pieza sin entalladura (mm).
  - **x**: distancia desde la línea de acción de la reacción en el apoyo hasta el arranque de la entalladura (mm).
  - **α = h_ef/h** (h_ef: canto remanente en la sección entallada).
  - **k_n**: 5 (madera maciza), 6.5 (madera laminada encolada), 4.5 (LVL/microlaminada).

## Ensamble en barbilla simple (cogote) — uniones tradicionales (ELU)

**Referencia:** S09E01 - Tipos de uniones, p.14 ("Uniones tradicionales: Ensambles — 1.2. En barbilla simple", CTE-SE-M 2009, Argüelles y Arriaga 2000).

**Cuándo aplica:** el **par** (p.ej. cordón superior de una cercha, en compresión) apoya en ángulo β sobre el **tirante** (p.ej. cordón inferior, en tracción) mediante un rebaje ("barbilla") tallado en este último — el "cogote" de una cercha tradicional en su apoyo. F_d = compresión de diseño en el par; se descompone en F_x=F_d·cos β (empuje horizontal sobre el tirante) y F_z=F_d·sin β (componente vertical, = reacción de apoyo R_d en un nudo de apoyo).

- **a (longitud del cogote) — cortante paralelo a la fibra en el tirante:** τ_d = F_x/(a·b) ≤ f_v,d → **a ≥ F_x/(b·f_v,d)**.
- **l (ancho del apoyo) — aplastamiento/compresión perpendicular bajo la reacción:** σ_c,90,d = R_d/(l·b) ≤ f_c,90,d → **l ≥ R_d/(b·f_c,90,d)** (fórmula simplificada de la unión tradicional, sin el factor k_c,90 de difusión de tensiones que sí se usa en el aplastamiento general de vigas continuas, ver §"Aplastamiento" arriba).
- **t (profundidad del rebaje, si se pide) — compresión paralela sobre la cara tallada:** σ_c,0,d = N_t,d/(t·b) ≤ f_c,0,d → t ≥ N_t,d/(b·f_c,0,d); sujeto además al límite constructivo **t≤h/4 para β≤50°** y **t≤h/6 para β≥60°** (interpolar linealmente), h=canto total del tirante.
- **b:** ancho de la pieza (común a las tres comprobaciones).
- k_mod de la combinación: se usa el de la acción de **menor duración presente** en la combinación (no necesariamente la principal) — ver `TABLAS.md`.

Ver aplicación numérica completa (cordones GL24h 120×200mm², β=26.565°, F_x≈53.54 kN, R_d≈30.83 kN → a=178mm, l=143mm) en `resueltos/Examen 2025-03/RESOLUCION.md`, Parte c.

## Vuelco lateral en vigas flexionadas (inestabilidad, ELU)

**Referencia:** S07E05 - Inestabilidad en vigas flexionadas, p.4-16.

**Cuándo aplica:** vigas/viguetas/correas sometidas a flexión según su eje fuerte, cuyo borde comprimido pueda desplazarse lateralmente (pandeo lateral-torsional).

**Nota de notación (ambigüedad del propio teórico):** el coeficiente de vuelco lateral se llama **k_m** en las fórmulas de derivación de S07E05 (p.11-16) pero **k_crit** en su resumen final (p.33) y en la fórmula combinada de flexo-compresión con inestabilidad de S07E06 (DIN 1052:2008, p.16-17) — donde, además, el símbolo **k_m** se reutiliza allí con un significado **distinto** (factor de reducción por flexión esviada, 0.7 para secciones rectangulares, el mismo rol que k_red). En este formulario se usa **k_crit** para el coeficiente de vuelco lateral (función de λ_rel,m) y **k_m=0.7** solo para el término de flexión esviada, para evitar la confusión.

σ_m,y,d ≤ k_crit·f_m,d

- **k_crit = 1.0** si el desplazamiento lateral del borde comprimido está impedido a lo largo de toda la longitud del elemento (p.ej. entablonado de piso clavado al borde superior de viguetas de entrepiso), o si λ_rel,m≤0.75 → la verificación queda automáticamente satisfecha (o casi, ver criterio de umbral abajo).
- En caso contrario, calcular la esbeltez relativa a flexión λ_rel,m y obtener k_crit<1 mediante el mismo formato Ayrton-Perry usado para k_c en pilares (S07E04):

  **1. Esbeltez relativa:** λ_rel,m = √(f_m,k/σ_m,crit)

  σ_m,crit = [π·b²/(4·h·l_ef)] · √(1−0.63·b/h) · E_0,05  (sección rectangular; fórmula derivada de M_crit=(π/l)·√(E_0,05·I_z·G_0,05·I_T), Flint 1950, con I_z=hb³/12, I_T=(hb³/3)(1−0.63b/h))

  con **l_ef = L/(k₁·k_ecc)** (L=luz o distancia entre puntos arriostrados lateralmente; apoyos en horquilla —fork-supported— que impiden el giro torsional en los extremos):
  - **k₁** (coef. según distribución de momento flector, Tabla B.3 EC5 — viga biapoyada fork-supported): momento constante M, k₁=1.00; carga puntual centrada P, k₁=1.35; **carga uniformemente repartida q, k₁=1.13** (caso habitual de correas/viguetas); ver tabla completa en `TABLAS.md`.
  - **k_ecc** (excentricidad de la carga respecto al centro de gravedad): k_ecc=η+√(η²+1), con η=k₂·(a_z/l)·√(E_0,05·I_z/(G_0,05·I_T)); **k_ecc=1** si la carga se aplica en el centro de gravedad de la sección (a_z=0, hipótesis base del modelo).

  **2. Coeficiente de inestabilidad:**

  k_crit = 1/(φ_m+√(φ_m²−λ_rel,m²)), con φ_m=0.5·[1+β_θ+β_m·(λ_rel,m−0.55)+λ_rel,m²]

  **Factores de imperfección (Tabla 8.2 EC5, "nueva versión"):**
  - β_m (bow imperfection) = e·(h/b)·(π/2)·√(E_0,k/G_0,k), con **e=1/400 madera aserrada, e=1/1000 MLE**.
  - β_θ (twist imperfection) = θ_twist·(h/b), con θ_twist=L/(1500·h).
  - Nota: EN 338 no tabula G_0,05 para madera aserrada (solo G_mean) — se aproxima **G_0,05≈E_0,05/16** (simplificación E/G≈16, S02E03) en ausencia de valor tabulado; para MLE (EN 14080) sí hay G_g,05 tabulado directamente (ver `TABLAS.md`).

- La verificación de pandeo lateral-torsional solo debe realizarse si λ_c,z,rel²+λ_m,rel⁴ > 0.3 (con λ_c,z,rel=0 si no hay compresión simultánea → equivale a λ_rel,m>0.3^0.25≈0.740, práctica ≈0.75); por debajo, k_crit=1 y no gobierna.

Ver desarrollo numérico completo (correa 60×200mm C24, L=4.00m) en `resueltos/Examen 2025-03/RESOLUCION.md`, Parte a.

## Flexión esviada (biaxial, sin/con inestabilidad)

**Referencia:** S07E06 - Combinación de esfuerzos, p.3-5 (sin inestabilidad), p.16-17 (con inestabilidad).

**Cuándo aplica:** elemento sometido a flexión simultánea según sus dos ejes principales (y, z) sin esfuerzo axil — típicamente correas de cubierta inclinadas, donde la carga de gravedad se descompone en una componente perpendicular a la cubierta (flexión según el eje fuerte y) y otra paralela a la pendiente (flexión según el eje débil z).

**Sin efectos de inestabilidad:**

σ_m,y,d/f_m,y,d + k_red·(σ_m,z,d/f_m,z,d) ≤ 1
k_red·(σ_m,y,d/f_m,y,d) + (σ_m,z,d/f_m,z,d) ≤ 1

con **k_red=0.7** (secciones rectangulares, madera aserrada/MLE/microlaminada) o 1.0 (otras secciones); σ_m,y,d=M_y,d/W_y (W_y=b·h²/6), σ_m,z,d=M_z,d/W_z (W_z=h·b²/6); f_m,y,d=k_mod·(f_m,k·k_h,y/γ_M)·k_sys, f_m,z,d=k_mod·(f_m,k·k_h,z/γ_M)·k_sys (k_h evaluado con la dimensión correspondiente a cada eje).

**Con inestabilidad** (vuelco lateral en el eje y — fórmula DIN 1052:2008, S07E06 p.16-17, aquí con N_d=0 respecto a la fórmula general de flexo-compresión):

σ_m,y,d/(k_crit·f_m,y,d) + k_m·(σ_m,z,d/f_m,z,d) ≤ 1
k_m·(σ_m,y,d/f_m,y,d) + (σ_m,z,d/f_m,z,d) ≤ 1

con **k_crit** el coeficiente de vuelco lateral (función de λ_rel,m, ver §"Vuelco lateral en vigas flexionadas") y **k_m=0.7** (mismo valor y rol que k_red, ver nota de notación en esa misma sección).

Ver desarrollo numérico completo en `resueltos/Examen 2025-03/RESOLUCION.md`, Parte a.

## Estado límite de deflexiones

**Referencia:** S08E01 - Estado límite de deflexiones (EC5 cap.7, Tabla 7.2; CTE 4.3.3.1).

**Componentes (EC5):**
- w_inst (combinación característica: ΣG_k,j + Q_k,1 + Σψ₀,i·Q_k,i)
- w_creep,G = w_inst,G·k_def
- w_creep,Q1 = w_inst,Q1·ψ₂·k_def
- w_creep,Qi = w_inst,Qi·(ψ₀,i·k_def "efecto de simultaneidad" — ver desarrollo detallado en S08E01 al aplicarlo)
- w_fin,G = w_inst,G·(1+k_def)
- w_fin,Q1 = w_inst,Q1·(1+ψ₂·k_def)
- w_fin,Qi = w_inst,Qi·(ψ₀,i+ψ₂·k_def)
- w_fin = w_fin,G + w_fin,Q1 + Σw_fin,Qi
- w_net,fin = w_fin − w_c (w_c: contraflecha de fabricación, si existe, típ. 1.35-1.45·w_inst,G)

**Deformación instantánea de viga biapoyada** (incluye corrección por cortante, relevante en madera por E/G≈16):
- Carga puntual P a media luz: w_inst = (P·l³)/(48·E·I)·[1+(6/5)·(E/G)·(h/l)²]
- Carga uniforme q: w_inst = (5·q·l⁴)/(384·E·I)·[1+(24/25)·(E/G)·(h/l)²]

**Valores límite (EC5, Tabla 7.2, vigas sobre dos apoyos, rango recomendado — el anexo nacional fija el valor exacto):**
| | w_inst | w_net,fin | w_fin |
|---|---|---|---|
| Vigas sobre dos apoyos | l/300 a l/500 | l/250 a l/350 | l/150 a l/300 |
| Voladizos | l/150 a l/250 | l/125 a l/175 | l/75 a l/150 |

**Valores límite (CTE / anexo nacional, criterios independientes):**
- Integridad: flecha activa (tras puesta en obra, comb. característica) < 1/500 (tabiques frágiles), 1/400 (tabiques ordinarios), 1/300 (resto).
- Confort: flecha (solo corta duración, comb. característica) < 1/350.
- Apariencia: flecha (comb. cuasi-permanente) < 1/300.

**Fórmulas CTE (S08E01 p.37, notación w_Q1=deformación instantánea bajo Q1 característico, w_Qi=deformación instantánea bajo Qi característico, w_G=deformación instantánea bajo G):**

1. **Flecha activa (w_activa)** → limita la **integridad de elementos constructivos** (tabiques frágiles/rígidos, acabados) construidos/instalados DESPUÉS de la puesta en obra del elemento estructural, sensibles a la deformación producida a partir de ese momento:

   w_activa = k_def·w_G + w_Q1 + k_def·ψ_2,1·w_Q1 + Σψ_0,i·w_Qi + Σk_def·ψ_2,i·w_Qi

2. **Flecha instantánea de las cargas variables (w_instantánea)** → limita el **confort de los usuarios** (percepción de la deformación bajo cargas variables de corta duración; relevante en elementos transitables por personas, típicamente entrepisos):

   w_instantánea = w_Q1 + Σψ_0,i·w_Qi

3. **Flecha neta final o flecha a largo plazo (w_neta,final)** → limita la **apariencia en obra** (deformación visible/estética a largo plazo, también relevante para evitar acumulación de agua —empozamiento— en cubiertas de poca pendiente): flecha instantánea+diferida de permanentes y variables (con su valor cuasi-permanente ψ₂), descontando la contraflecha si existe:

   w_net,f = (1+k_def)·w_G + Σψ_2,i·(1+k_def)·w_Qi − w_c

**Cuándo aplica cada una a un elemento dado:** depende de si existen, apoyados sobre o colgados de ese elemento, componentes sensibles a cada tipo de daño (tabiques/acabados frágiles → activa; uso transitable por personas → instantánea; percepción visual/drenaje → neta final) — no las tres aplican necesariamente a todo elemento estructural (ver aplicación a una cubierta de nave industrial, sin cielorraso ni tránsito de personas, en `resueltos/Examen 2025-03/RESOLUCION.md`, Preguntas 4-5).

## Estado límite de vibraciones en entrepisos

**Referencia:** S08E02 - Estado límite de vibraciones (Eurocódigo 5 - Parte 1.1, ecs. 9.12, 9.13, 9.17, 9.18, 9.30, Tabla 9.1).

**Cuándo aplica:** entrepisos de madera (no cubiertas), verificación de confort ante excitación por pasos.

1. **Frecuencia fundamental:** f₁ = k_e,1·k_e,2·(π/2l²)·√((EI)_L/m) ≥ 4.5 Hz (todos los niveles de desempeño)
   - k_e,2 = √(1+(l/b)⁴·(EI)_T/(EI)_L) (=1.0 si es entrepiso de un solo sentido de trabajo)
   - k_e,1 = 1.0 si es un único vano (valor de tabla si es doble vano sobre apoyos rígidos)

2. **Rigidez:** w_1kN = F·l³/(48·(EI)_L·b_ef) ≤ w_lim, con F=1 kN y b_ef=mín{0.95·l·((EI)_T/(EI)_L)^0.25 ; b}
   - w_lim: según ec. 9.30 y Tabla 9.1 (w_lim=w_lim,max si w_lim,max≤0.5 mm; si no, w_lim=máx(150·R/l, w_lim,max))

3. **Aceleración** (solo si f₁<f_1,lim=máx(4·f_w; 8 Hz niveles I-V; 7 Hz nivel VI)): a_rms ≤ 0.005·R m/s²
   - f_w: frecuencia de pasos — 1.5 Hz residencial; 2.0 Hz otros usos <10 m libres; 2.5 Hz otros usos >10 m libres

4. **Velocidad** (todos los entrepisos): v_rms ≤ 0.0001·R m/s

**Tabla 9.1 — criterios por nivel de desempeño (I a VI):**
| Nivel de desempeño | I | II | III | IV | V | VI |
|---|---|---|---|---|---|---|
| Factor de respuesta R | 4 | 8 | 12 | 24 | 36 | 48 |
| w_lim,max (mm) | 0.25 | 0.5 | 1.0 | 1.5 | 2.0 | (ídem col. IV-V, ver tabla) |

Ver tabla completa (incluye f₁,lim=7 Hz para nivel VI vs. 8 Hz para I-V) en `TABLAS.md`.

## Constantes elásticas del comportamiento ortótropo y su simplificación estructural

**Referencia:** S02E01 - Anatomía y especies (p.64-71); S02E03 - Propiedades mecánicas (p.4-32).

**Comportamiento ortótropo completo (3 direcciones L, R, T — 3 planos de simetría elástica):**
- Módulos de elasticidad longitudinal: E_L, E_R, E_T (E_L≫E_R>E_T).
- Módulos de elasticidad transversal (cortante): G_LR, G_LT, G_RT (G_LR, G_LT ≫ G_RT).
- Coeficientes de Poisson: ν_LR, ν_LT, ν_RL, ν_RT, ν_TL, ν_TR, ligados por reciprocidad: ν_TL/E_T=ν_LT/E_L; ν_RL/E_R=ν_LR/E_L; ν_RT/E_R=ν_TR/E_T.
- G = E/(2·(1+ν)) — relación isótropa clásica, NO aplica directamente entre direcciones distintas de la madera ortótropa (se usa solo dentro de cada par consistente de constantes).

**Simplificación estructural a 2 direcciones (paralela / perpendicular a la fibra), S02E03 p.29-32:**
- **E_0 = E_L** (se mantiene la dirección longitudinal, identificable con precisión en cualquier pieza).
- **E_90** ≈ valor intermedio entre E_R y E_T: **E_90≈E_0/30 en coníferas**, **E_90≈E_0/15 en frondosas**.
- **G ≈ E_0/16** (valor intermedio entre G_TL y G_LR) — usado también en el cálculo de la deformación por cortante en vigas de madera (ver §Estado límite de deflexiones).
- **Por qué se simplifica:** una pieza aserrada/laminada de tamaño estructural no puede obtenerse con un único plano de corte (radial o tangencial puro) en toda su sección — el corte es necesariamente mixto según la posición respecto a la médula —, por lo que distinguir R de T dentro de la misma pieza es inviable en la práctica; en cambio, la dirección longitudinal (paralela al eje de la pieza) sí es identificable y controlable con precisión.

**Valores numéricos de referencia (Argüelles y Arriaga, 1996 — coníferas / frondosas):**
| Relación | Coníferas | Frondosas |
|---|---|---|
| E_L/E_R | 13 | 8 |
| E_R/E_T | 1.6 | 1.7 |
| E_L/E_T | 21 | 13.5 |
| G_LR/G_RT | 10.3 | 3.4 |
| G_TL/G_RT | 8.9 | 2.6 |

Ver tabla completa de coeficientes de Poisson aproximados en `TABLAS.md`.

## Contenido de humedad — métodos de medición (caracterización)

**Referencia:** S02E02 - Propiedades físicas (p.9-13, 36).

**Método gravimétrico (secado en estufa, método de referencia):**

CH (%) = (m₁ − m₀) / m₀ × 100

con m₁=masa de la muestra húmeda (recién extraída) y m₀=masa de la muestra tras secado en estufa a **103±2°C** hasta masa constante (diferencia entre pesadas sucesivas, en intervalo de 2 h, <0.1%). Método destructivo/lento pero de referencia.

**Método eléctrico (xilohigrómetro):** medición no destructiva y rápida de un parámetro eléctrico (resistencia) correlacionado con el CH. **Válido solo para CH<30%** (por debajo del punto de saturación de las fibras, PSF).

**Cuándo/por qué controlar el CH:** la resistencia y rigidez de la madera son muy sensibles al CH por debajo del PSF≈30% (relevante para clase de servicio y k_mod); los ensayos normalizados de caracterización se realizan a 20±2°C y 65±5% HR (H.E.H.≈12% en coníferas). La densidad se referencia siempre a CH=12% (S02E02 p.36).

## Arriostramientos — estabilidad, rigidez y resistencia mínima (Eurocódigo 5)

**Referencia:** S07E03 - Arriostramientos (p.5, 8, 10, 12, 27-38).

**Cuándo aplica:** siempre que la estabilidad lateral de un entramado de madera (pórticos, columnas, cubiertas) se confíe a diagonales/tensores en vez de a nudos rígidos (lo habitual en madera, ya que los nudos rígidos son difíciles de lograr — S07E03 p.8) — típicamente arriostramiento en cruz de San Andrés (tensores de acero, solo tracción).

**1) Estabilidad tridimensional — nº mínimo de planos verticales arriostrados (no concurrentes ni paralelos entre sí):**
- Con diafragma rígido de piso/cubierta: **≥3**.
- Sin diafragma: **≥4** (no recomendable).
- Si la cubierta es una grilla de R×C celdas de vigas articuladas (sin panel/tablero rígido), no es diafragma por sí sola: arriostrar como mínimo **R+C−1 celdas** (una fila completa + una celda en cada fila restante, compartiendo columna) para lograrlo antes de aplicar la regla de los 3 planos verticales.

**2) Rigidez mínima que debe aportar el arriostramiento a una pieza comprimida:**

C = k_s·N_d/a

k_s = 2(1+cos(π/m)) — rango 1 (m=1) a 4 (m→∞); N_d = axil de cálculo medio de compresión en la pieza; a = distancia entre apoyos elásticos.

**3) Resistencia mínima (fuerza estabilizadora F_d) que debe poder resistir el arriostramiento:**

F_d = N_d/k_f,1 (madera maciza) ; F_d = N_d/k_f,2 (MLE o LVL) — con k_f,2 > k_f,1 (MLE más homogénea, menor imperfección de partida ⇒ exige menor F_d).

**4) Acumulación cuando un mismo arriostramiento estabiliza varias piezas:**

F_d = F_d1 + F_d2 + F_d3 + ... (piezas discretas) ; o q_d = k_l·(n·N_d)/(k_f,3·l), n=3, k_l=mín(1; 15/l) (cordón continuo de vigas/cerchas).

**5) Dimensionado del diámetro del tensor de acero** (comprobación a tracción simple, Eurocódigo 3 — no EC5, porque el tensor es de acero):

N_Ed ≤ N_t,Rd = A·f_y,k/γ_M0 ⟹ **d_req = √(4·N_Ed·γ_M0/(π·f_y,k))**, redondeado al diámetro comercial superior.

Ver rangos de k_s, k_f,1, k_f,2 en `TABLAS.md`. Ver aplicación completa en `resueltos/Examen 2024-12/RESOLUCION.md`, Preguntas 4 y 5.
