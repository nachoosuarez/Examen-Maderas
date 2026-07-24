# Examen 2025-02 — Resolución

Fuente: `Examenes/Examen-2025-02-Letra.pdf` (3 páginas). No hay solución oficial en el repo para este examen (no existe archivo "Solución" asociado) — no se dispone de contraste directo para ninguna parte.

## Datos generales del examen

**Parte teórica** (35 puntos):
1. Diferencias visibles conífera/frondosa: en el árbol, a nivel macroscópico y microscópico (7 pts)
2. Evaluación de la durabilidad natural y tratamientos protectores para clases de uso 3.1+ (12 pts)
3. Parámetros de las ecuaciones de Johansen y el efecto soga (8 pts)
4. Modos de falla de una unión a corte doble madera-madera-madera con un perno (8 pts)

**Parte práctica** (65 puntos): pórtico plano formado por una viga AB (madera laminada encolada de conífera, GL24h, sección 120×400 mm²) y un pilar doble CD (madera aserrada de frondosa, D18, sección compuesta 2×(60×200) mm², cordones separados 120 mm, separadores con pernos cada 625 mm — sección total inscripta en un rectángulo de 240×200 mm²).

### Esquema estructural (de la figura, pág. 3 de la letra)

- **A** (extremo izquierdo de la viga): apoyo **fijo/articulado** (restringe horizontal y vertical).
- **B** (extremo derecho de la viga): apoyo **móvil/rodillo** (restringe solo vertical).
- **C**: punto sobre la viga AB, a 1.50 m de A (y, por simetría de la figura, a 1.50 m de B — luz total A–B = 3.00 m), donde la cabeza del pilar doble CD se conecta a la viga mediante un **único perno de 16 mm de diámetro** (f_u,k=800 MPa) mostrado en el detalle "ALZADO UNIÓN / PLANTA UNIÓN". Esta unión presenta una **holgura vertical de 0.5 mm**: la viga puede descender hasta 0.5 mm en C sin transmitir esfuerzo al pilar (el pilar no colabora, la viga se comporta como biapoyada A-B); superada esa holgura, el perno empieza a tomar esfuerzo y la estructura pasa a comportarse como **hiperestática** (viga apoyada en A, B y, adicionalmente, sobre el pilar en C).
- **D** (pie del pilar CD): apoyo fijo/articulado en el terreno.
- Altura del pilar C–D: **2.50 m**.

### Cargas

| Carga | Valor | Aplicación | Tipo/duración | Factores de combinación |
|---|---|---|---|---|
| Permanente (q_PP) | 40 kN/m | Distribuida sobre toda la viga AB | Permanente, **γ_inf=0.8** | — |
| Sobrecarga de uso (P_SCU) | 20 kN | Puntual sobre la viga, en C | Media duración | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento (q_v) | 8 kN/m | Distribuida sobre el pilar CD, horizontal | Corta duración | ψ₀=0.6, ψ₁=0.2, ψ₂=0 |

Se desprecia el peso propio de la estructura. Estructura protegida al interior (**Clase de Servicio 1**).

**Nota sobre la holgura y las combinaciones pedidas:** las tres partes prácticas (a, b, c) piden combinaciones cuya acción variable principal es, en dos casos, la sobrecarga de uso (Partes a y b) — que actúa precisamente en el punto C, sobre la viga, en el sentido de cerrar la holgura — y en un caso (Parte c) el viento como principal minimizando las cargas gravitatorias. Corresponde, en cada parte, determinar si la carga vertical neta en C (permanente + sobrecarga, con sus coeficientes de la combinación en cuestión) supera el umbral que cierra la holgura de 0.5 mm y activa el comportamiento hiperestático del pilar, o si —como en la Parte c, que minimiza las cargas gravitatorias— el pilar permanece descargado y la viga se comporta como biapoyada simple A-B. Este análisis se retoma en el desarrollo de cada parte práctica.

---

## Parte práctica

### Parte a (20 puntos)

**Enunciado:** calcular el coeficiente de verificación de cortante de la viga AB para la combinación **accidental de incendio** que considera la sobrecarga de uso como acción principal y el viento como acción concomitante. La resolución de la estructura debe hacerse **antes** de aplicar el método de la sección reducida (con la sección íntegra); la viga está expuesta al fuego en ambas caras y en el canto inferior; tiempo de exposición t=30 min.

**Concepto — por qué esta comprobación y con qué combinación:** el enunciado exige explícitamente "cortante" y "combinación accidental de incendio", por lo que corresponde: (1) construir la combinación de acciones de la situación accidental (S06E02 p.21, Ec. `Σ G_k,j + A_d + ψ_1,1·Q_k,1 + Σψ_2,i·Q_k,i`, γ=1 en todos los términos — a diferencia de la combinación fundamental persistente/transitoria, que sí mayora con γ_G/γ_Q); (2) resolver la estructura (hiperestática, ver más abajo) con esas cargas y la sección **íntegra** (sin reducir, por indicación expresa del enunciado — la sección reducida se aplica recién al verificar la resistencia, no al calcular los esfuerzos); (3) obtener el cortante de diseño V_d en la sección crítica; (4) aplicar el método de la sección reducida (S07E08) para obtener la sección eficaz de la viga carbonizada; (5) verificar τ_d≤f_v,d,fi (S07E02 + S07E08).

**Desarrollo:**

**1) Combinación de acciones (accidental de incendio, SCU principal, viento concomitante):**

`F_d = Σ G_k,j + ψ_1,SCU·P_SCU + ψ_2,viento·q_v` (S06E02 p.21; A_d no aporta una acción mecánica adicional — el "accidente" es el propio incendio, cuyo efecto estructural se captura en el punto 4-5 vía la sección reducida, no como una carga extra).

- Permanente: entra **sin mayorar** (coeficiente 1, no el γ_inf=0.8 del enunciado, que solo aplica a la combinación fundamental persistente/transitoria cuando el efecto de la permanente es favorable — en situación accidental el formato de S06E02 usa G_k,j directamente): q_PP=**40 kN/m** sobre toda la viga AB.
- SCU (principal, Q_k,1): entra con su **valor frecuente** ψ_1=0.5 → P_SCU,d = 0.5×20 = **10 kN** en C.
- Viento (concomitante, Q_k,i): entra con su **valor cuasi-permanente** ψ_2. El enunciado da **ψ_2,viento=0** → **q_v,d = 0** — el viento **desaparece por completo** de esta combinación (no es un error de simplificación: es la consecuencia directa de que la combinación pedida usa el valor cuasi-permanente del viento, y ese valor es nulo). En consecuencia, en esta Parte el pilar CD no recibe ninguna carga lateral y solo puede intervenir a través de su rigidez **axial**.

**2) Modelo estructural — verificación de que la holgura se cierra y grado de hiperestaticidad:**

Con q_PP=40 kN/m (íntegro) y P_SCU,d=10 kN en C actuando sobre la viga AB (L=3.00 m) tratada como biapoyada simple A-B (ignorando el pilar), con E_0,g,mean=11500 N/mm² (GL24h, verificado en `TABLAS.md`) e I=b·h³/12=120×400³/12=6.40×10⁸ mm⁴ (EI≈7.36×10¹² N·mm²):

w_C0 = 5·q·L⁴/(384EI) + P·L³/(48EI) = 5.732 mm + 0.764 mm = **6.496 mm** ≫ 0.5 mm de holgura.

La holgura se cierra ampliamente → la estructura es **hiperestática de grado 1**: viga AB apoyada en A (fijo) y B (móvil), **propada adicionalmente en C** por el pilar, que —al no recibir carga lateral en esta combinación (punto 1) y estar articulado en ambos extremos (perno único en C, apoyo fijo en D)— se comporta como un **resorte axial puro** en la dirección vertical (biela/puntal biarticulado, sin flexión), de rigidez k_C=E_pilar·A_pilar/L_pilar. **No corresponde tratar C como apoyo rígido**: la rigidez axial del pilar, aunque grande, es finita, y su valor (que depende de los datos de sección/especie del pilar dados en el enunciado) forma parte necesaria de la resolución — un apoyo perfectamente rígido sobreestimaría la reacción en C (ver punto 3).

**3) Redundante en C — método de las fuerzas (resorte axial, con la holgura como "recorrido libre"):**

Se libera el apoyo en C (estructura primaria: viga AB biapoyada) y se plantea la ecuación de compatibilidad. **La holgura de 0.5 mm no debe omitirse en esta ecuación**: es un recorrido libre que la viga recorre sin que el pilar oponga resistencia, y solo a partir de ahí el pilar empieza a comprimirse — el descenso total de la viga en C (bajo las cargas y la redundante R_C hacia arriba) se reparte entre ese recorrido libre (0.5 mm) y el acortamiento elástico del resorte más allá del primer contacto:

w_C0 − R_C·f_C = 0.5 + R_C/k_C ⟹ **R_C = (w_C0 − 0.5) / (f_C + 1/k_C)**

- f_C = L³/(48EI) = 7.643×10⁻⁵ mm/N (flexibilidad de la viga en C ante carga unitaria en C, mismo punto de aplicación por ser C el centro de la luz A-B).
- Rigidez axial del pilar (D18, doble sección 2×60×200mm² → A_pilar=24 000 mm²; E_0,mean=9500 N/mm², **verificado en `TABLAS.md`**; L_pilar=2500 mm): k_C = 9500×24000/2500 = **91 200 N/mm**.
- R_C = (6.496 − 0.5) / (7.643×10⁻⁵ + 1.096×10⁻⁵) = 5.996/8.740×10⁻⁵ = **68.61 kN**.
- Verificación de compatibilidad: acortamiento del pilar = R_C/k_C ≈ 0.752 mm; descenso neto de la viga en C con R_C aplicada = w_C0−R_C·f_C ≈ 1.252 mm = 0.5+0.752 ✓ coherente.

**4) Reacciones y diagrama de cortante:**

Fuerza neta concentrada en C (P_SCU hacia abajo, R_C del pilar hacia arriba): P_net = 10 − 68.61 = **−58.61 kN** (neta hacia arriba). Por simetría de la luz (C es el punto medio de A-B):

R_A = R_B = q·L/2 + P_net/2 = 60 + (−58.61)/2 = **30.69 kN**

(Verificación global: R_A+R_B+R_C = 30.69+30.69+68.61 = 130.0 kN = q·L+P_SCU = 120+10 = 130 kN ✓.)

Cortante por tramos (x medido desde A):
- V(0⁺) = R_A = **30.69 kN**
- V(1500⁻) = R_A − q·1500 = 30.69−60 = **−29.31 kN**
- V(1500⁺) = V(1500⁻) − P_net = −29.31−(−58.61) = **+29.31 kN**
- V(3000⁻) = −R_B = **−30.69 kN**

Con la R_C correctamente calculada (incluyendo el recorrido libre de la holgura), el cortante en los apoyos (30.69 kN) resulta ligeramente **mayor** que el salto en C (29.31 kN) — la sección crítica es la habitual, en los apoyos A/B, aunque por un margen pequeño (≈5%) respecto a C: la rigidez del pilar, aunque grande, ya no domina tan ampliamente la distribución de cargas una vez descontado el recorrido libre de 0.5 mm que reduce la reacción efectiva del puntal. **V_d = 30.69 kN** (valor de diseño para la verificación, en los apoyos).

**5) Sección reducida por incendio (método de la sección eficaz, S07E08):**

Viga GL24h 120×400mm², expuesta en ambas caras laterales + canto inferior (3 caras expuestas, canto superior protegido), t=30 min:

- β_n = 0.70 mm/min (MLE/glulam de conífera, ρ_k≥290 kg/m³, EC5 Tabla 3.1a — **verificado por imagen**, `TABLAS.md`).
- d_char,n = β_n·t = 0.70×30 = **21 mm**.
- k_0=1 (t=30min≥20min); d_0=7mm → d_ef = d_char,n+k_0·d_0 = 21+7 = **28 mm**.
- b_ef = b−2·d_ef = 120−56 = **64 mm** (ambas caras laterales expuestas).
- h_ef = h−d_ef = 400−28 = **372 mm** (solo el canto inferior expuesto; el superior no reduce).

**6) Verificación de cortante sobre la sección reducida:**

Tensión de cálculo (S07E02 p.6, distribución parabólica en sección rectangular, aplicada directamente sobre la sección eficaz —sin superponer además el factor k_cr=0.67 de fisuras, que en el método de la sección reducida no se aplica por separado; verificado contra el ejemplo numérico de vigueta de S07E08 p.49-52, donde τ_d=1.5V_d/(b_ef·h_ef) reproduce exactamente el valor publicado):

τ_d = 1.5·V_d/(b_ef·h_ef) = 1.5×30 693.1/(64×372) = 1.5×30693.1/23 808 = **1.934 N/mm²**

Resistencia de cálculo en incendio (S07E08 p.43-44, método de la sección reducida): f_v,d,fi = k_mod,fi·k_fi·(f_v,g,k/γ_M,fi), con k_mod,fi=1.00, γ_M,fi=1.00 (siempre, cualquier material), k_fi=1.15 (MLE, Tabla 2.1 EC5, **verificado por imagen**, `TABLAS.md`), f_v,g,k=3.5 N/mm² (GL24h, "todas las clases", EN 14080, **verificado**, `TABLAS.md`):

f_v,d,fi = 1.00×1.15×(3.5/1.00) = **4.025 N/mm²**

**Coeficiente de verificación:**

**η = τ_d/f_v,d,fi = 1.934/4.025 = 0.480 (48.0%) — CUMPLE**

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (p.21, combinación accidental); S07E01 - Flexión simple (p.9, Tabla 3.1 k_mod — no usada aquí por ser situación de incendio, ver S07E08); S07E02 - Cortante (p.5-6, τ_max=1.5V_d/(b_ef·h), distribución parabólica en sección rectangular); S07E08 - Comprobación a fuego (p.25-32 carbonización ficticia y sección eficaz de 3 caras expuestas, ejemplo numérico p.33-36/49-52 usado para verificar el formato de τ_d en incendio; p.38-44 combinación de acciones en incendio y f_d,fi); `TABLAS.md` (E_0,g,mean GL24h; E_0,mean D18; β_n MLE conífera; k_fi MLE; f_v,g,k GL24h); método de las fuerzas para la redundante en C (análisis estructural clásico, compatibilidad de desplazamientos con apoyo elástico) — ver también la nota de la corrida anterior de este mismo documento (verificación preliminar de cierre de holgura, íntegramente reutilizada aquí con la misma combinación de cargas).

---

### Parte b (25 puntos)

**Enunciado:** realizar la verificación a flexo-compresión con inestabilidad del pilar para la combinación **persistente** que considera la sobrecarga de uso como acción principal y el viento como acción concomitante. Asumir que el pilar está arriostrado ante inestabilidad por compresión en los dos sentidos en ambos extremos (sin arriostramiento intermedio) y ante inestabilidad por flexión en toda la longitud (despreciar vuelco lateral).

**Concepto — por qué esta comprobación y con qué combinación:** el pilar CD recibe simultáneamente **axil** (transmitido desde C, vía el mismo mecanismo de propeo de la Parte a) y **flexión propia** (por el viento, que ahora sí actúa: a diferencia de la Parte a, en la combinación persistente el viento entra con su valor de combinación γ_Q·ψ_0, no nulo) → corresponde **flexo-compresión** (S07E06); y al ser un pilar esbelto de sección doble, corresponde considerar **inestabilidad** en ambas verificaciones del axil (pandeo, S07E04) y, en principio, del vuelco lateral de la flexión (S07E05) — este último se **descarta explícitamente** por indicación del enunciado (arriostrado en toda la longitud → k_crit=1). Al tratarse de un **pilar compuesto** (2 cordones con separadores empernados), el pandeo por compresión debe verificarse con el procedimiento específico de **pilares compuestos** (S07E04 p.31-41, Anexo F EC5) en vez del procedimiento simple de pilar macizo.

**Desarrollo:**

**1) Combinación de acciones (persistente, SCU principal, viento concomitante):**

F_d = γ_G·G_k + γ_Q,SCU·P_SCU + γ_Q,viento·ψ_0,viento·q_v (S06E02 p.20)

- Permanente: γ_G=**1.35** (γ_G,sup — la permanente es desfavorable para la compresión del pilar, aumenta la reacción R_C; no corresponde el γ_inf=0.8 del enunciado, reservado al caso en que la permanente sea favorable): q_PP,d = 1.35×40 = **54 kN/m**.
- SCU (principal): γ_Q=1.5 → P_SCU,d = 1.5×20 = **30 kN** en C.
- Viento (concomitante): γ_Q·ψ_0 = 1.5×0.6 = 0.9 → q_v,d = 0.9×8 = **7.2 kN/m**, sobre el pilar CD (a diferencia de la Parte a, aquí **sí** actúa).

**2) Axil de diseño N_Ed — mismo modelo de la Parte a (resorte axial en C), con las cargas nuevas:**

El viento no participa de la compatibilidad vertical en C (actúa perpendicular al eje del pilar, no produce acortamiento axial de 1er orden) → se reutiliza íntegramente el método de las fuerzas de la Parte a (incluyendo el recorrido libre de 0.5 mm de la holgura en la ecuación de compatibilidad, ver Parte a punto 3) con q_PP,d=54 kN/m y P_SCU,d=30 kN sobre la viga:

w_C0 = 5·q_PP,d·L⁴/(384EI) + P_SCU,d·L³/(48EI) = 10.031 mm

**N_Ed = R_C = (w_C0−0.5)/(f_C+1/k_C) = (10.031−0.5)/8.740×10⁻⁵ = 109.06 kN** (compresión constante en toda la altura del pilar, ya que no hay otras cargas verticales aplicadas sobre él).

**3) Momento flector de diseño M_Ed — flexión propia del pilar bajo el viento:**

El pilar CD, articulado en ambos extremos (perno único en C; apoyo fijo en D) y sin arriostramiento intermedio, se comporta —para su propia flexión bajo q_v,d, horizontal— como una viga biapoyada de luz L_pilar=2.50 m (ver nota de la corrida anterior de este documento):

**M_Ed = q_v,d·L_pilar²/8 = 7.2×2500²/8 = 5 625 000 N·mm = 5.625 kN·m** (a media altura, z=1.25 m desde C o D).

**4) Sección compuesta — dos modos de pandeo (S07E04 p.31-41, pilares compuestos con separadores, Anexo F EC5):**

El pilar (2 cordones 60×200mm² separados a=120mm, inscriptos en 240×200mm²; separadores empernados cada l₁=625 mm, 4 tramos ≥3 exigidos por la norma) tiene un comportamiento distinto según el eje de pandeo:

- **Modo individual** (pandeo con deflexión en el plano de la estructura, misma dirección que la flexión del viento — eje "y" de EC5 Anexo F, donde ambos cordones comparten el mismo rango de la dimensión de 200mm, sin desfase entre ellos): **no hay ganancia de inercia por composición** → se verifica **cada cordón individualmente**, sumando sus capacidades (S07E04 p.33: "capacidad de carga dada por la suma de las capacidades individuales de los cordones"). Es también la dirección en la que actúa la flexión del viento (mismo eje).
- **Modo compuesto** (pandeo con deflexión perpendicular al plano de la estructura, en el sentido de la separación entre cordones — eje "z" de EC5 Anexo F): los cordones sí ganan inercia compuesta por su separación (a=120mm), pero conectados solo por separadores discretos (no un alma continua) → se usa una **esbeltez efectiva λ_ef** (Ec. F.11) que penaliza esa conexión imperfecta. En esta dirección la flexión del viento es nula (M_z=0) → verificación de **compresión pura**.

**5) Modo individual — verificación por cordón (flexo-compresión con inestabilidad):**

Datos D18 (**verificados en `TABLAS.md`**): f_c,0,k=18 N/mm², f_m,k=18 N/mm², E_0,05=8000 N/mm². k_mod=0.90 (corta duración —la de menor duración presente, el viento—, madera aserrada, CS1; **verificado en `TABLAS.md`**). γ_M=1.3 (madera aserrada). k_h=1 (canto de flexión del cordón=200mm≥150mm). e=1/400 (madera aserrada).

f_c,0,d = f_m,d = 0.90×18/1.3 = **12.462 N/mm²**

Esbeltez del cordón individual (i=b_cordón/√12, con b_cordón=200mm la dimensión en el plano de flexión, l_ef=L_pilar=2500mm por estar arriostrado solo en los extremos):

i = 200/√12 = 57.74 mm → λ = 2500/57.74 = **43.30**

λ_rel = (λ/π)·√(f_c,0,k/E_0,05) = (43.30/π)·√(18/8000) = **0.654**

β_c = e·π·√(3·E_0,05/f_c,0,k)·(f_c,0,k/f_m,k) = (1/400)·π·√(3×8000/18)·(18/18) = **0.287**

φ_c = 0.5·[1+β_c·(λ_rel−0.3)+λ_rel²] = 0.5·[1+0.287×0.354+0.427] = **0.765**

k_c = 1/(φ_c+√(φ_c²−λ_rel²)) = 1/(0.765+√(0.585−0.427)) = **0.862**

Tensiones por cordón (N_Ed y M_Ed se reparten igual entre los dos cordones, por simetría: ambos ocupan el mismo rango de la dimensión de 200mm, sin desfase, y el perno de C está centrado):

N_Ed,cordón=54.53 kN; A_cordón=60×200=12 000 mm² → σ_c,0,d=54 530/12 000=**4.544 N/mm²**

M_Ed,cordón=2.8125 kN·m; W_cordón=60×200²/6=400 000 mm³ → σ_m,d=2 812 500/400 000=**7.031 N/mm²**

**Verificación (flexo-compresión con inestabilidad, k_crit=1 por estar arriostrado, S07E06):**

η_individual = σ_c,0,d/(k_c·f_c,0,d) + σ_m,d/f_m,d = 4.544/(0.862×12.462) + 7.031/12.462 = 0.423+0.564 = **0.988**

**6) Modo compuesto — verificación de compresión pura (pilar completo):**

A_tot=2×60×200=24 000 mm²; I_tot=b·[(2h+a)³−a³]/12=200×[(2×60+120)³−120³]/12 = 200×(240³−120³)/12 = **201 600 000 mm⁴** (b=200mm dimensión no afectada por la separación; h=60mm espesor de cada cordón; a=120mm separación).

i_comp=√(I_tot/A_tot)=√(201 600 000/24 000)=**91.65 mm** → λ=2500/91.65=**27.28**

λ₁ = máx(l₁·√12/h ; 30) = máx(625×3.464/60 ; 30) = máx(36.08;30) = **36.08** (esbeltez de un tramo de cordón entre conectores, l₁=625mm)

λ_ef = √(λ²+η·λ₁²) (Ec. F.11 EC5 Anexo F), con **η=2.5** (separadores de madera empernados — **verificado reproduciendo el ejemplo numérico de S07E04 p.36-41**, mismo tipo de conector que en este examen): λ_ef=√(27.28²+2.5×36.08²)=**63.24**

λ_rel = (63.24/π)·√(18/8000) = **0.955**

φ_c = 0.5·[1+0.287×(0.955−0.3)+0.955²] = **1.050**

k_c = 1/(1.050+√(1.050²−0.955²)) = **0.673**

σ_c,0,d = N_Ed/A_tot = 109 061/24 000 = **4.544 N/mm²** (igual que por cordón, ya que A_tot=2·A_cordón y la carga se reparte igual)

**η_compuesto = σ_c,0,d/(k_c·f_c,0,d) = 4.544/(0.673×12.462) = 0.542**

**7) Resultado — gobierna el modo individual:**

η_individual (0.988) > η_compuesto (0.542) → **gobierna el modo individual** (en el plano de la estructura, el mismo eje en el que actúa la flexión del viento).

**η = 0.988 (98.8%) — CUMPLE**, por un margen muy ajustado (~1%), en el cordón solicitado simultáneamente por axil y por la flexión del viento; el modo de pandeo fuera del plano, reforzado por la separación entre cordones, cumple con más holgura (54%).

**Nota sobre la hipótesis de separación de conectores:** el Anexo F de EC5 exige, para separadores, una relación entre la separación de los conectores a lo largo de la longitud (l₁) y el espesor del cordón (h) —S07E04 p.32, hipótesis 4—; con l₁=625 mm y h=60 mm, esa relación resulta muy por encima de lo habitual para separadores (más propia de presillas). No se dispone en el repo del texto completo del Anexo F para confirmar si esto invalida el procedimiento en este caso puntual; se resuelve igualmente con los datos del enunciado, siguiendo el mismo procedimiento verificado contra el ejemplo numérico del teórico, y se deja esta nota como observación.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 (p.20, combinación persistente/transitoria); S07E04 - Inestabilidad en pilares comprimidos (p.26-29, procedimiento k_c pilar simple, formato Ayrton-Perry; p.31-41, pilares compuestos con separadores, Anexo F EC5 — Ec. F.11/F.12 λ_ef, tabla F.1 η, verificado numéricamente reproduciendo el ejemplo de p.36-41: λ_composite=81.45≈81.44 del teórico, λ_ef=130.05≈130 del teórico); S07E06 - Combinación de esfuerzos (p.16-17, flexo-compresión con inestabilidad, formato DIN 1052/EC5); `TABLAS.md` (D18: f_c,0,k, f_m,k, E_0,05; k_mod corta duración); método de las fuerzas de la Parte a de esta misma resolución (redundante R_C, reutilizado con las cargas de esta combinación).

---

### Parte c (20 puntos)

**Enunciado:** "Realizar la comprobación de la unión despreciando el efecto soga para la combinación persistente que minimiza las cargas gravitatorias de peso propio y sobrecarga de uso y que considera al viento como acción principal."

**Concepto — por qué esta comprobación y con qué combinación:** el enunciado pide verificar el **perno único de 16 mm en C** (unión a doble cortadura madera-madera-madera, Preguntas 3-4) bajo la combinación que **minimiza** las acciones gravitatorias (permanente y SCU) y toma el **viento como principal**: (1) esto exige γ_G,inf=0.8 (favorable) en vez de γ_G,sup=1.35 usado en la Parte b, y SCU **ausente** (no contribuye a minimizar); (2) con esas cargas se resuelve el mismo modelo hiperestático de las Partes a/b (resorte axial en C, con la holgura de 0.5 mm) para obtener el axil que el perno transmite al pilar; (3) el viento, actuando ahora sobre el pilar como principal (γ_Q=1.5, sin ψ), flexiona el pilar biapoyado C-D y genera una reacción horizontal adicional en C, que el mismo perno debe transmitir; (4) como el perno recibe simultáneamente una componente vertical (paralela a la fibra del pilar, perpendicular a la de la viga) y una horizontal (paralela a la fibra de la viga, perpendicular a la del pilar), corresponde verificar la unión frente a la **fuerza resultante**, calculando f_h,α,k de cada pieza con el ángulo real que esa resultante forma con la fibra de esa pieza (Ec. 8.31-8.33, S09E02); (5) se aplica Ec. 8.7 (doble cortadura madera-madera-madera) **sin el término +F_ax,Rk/4** del efecto soga, por indicación expresa del enunciado.

**Desarrollo:**

**1) Combinación de acciones (persistente que minimiza cargas gravitatorias, viento principal):**

F_d = γ_G,inf·G_k + γ_Q,viento·q_v (S06E02 p.20; SCU ausente por no ser favorable a este objetivo)

- Permanente: γ_G,inf=**0.8** (dado en el enunciado; aquí sí corresponde usarlo —a diferencia de las Partes a/b, donde la permanente era desfavorable— porque en esta combinación se busca **minimizar** su efecto): q_PP,d = 0.8×40 = **32 kN/m**.
- SCU: **ausente** (P_SCU,d=0), pues incluirla —con cualquier signo favorable a la estructura— no ayuda a minimizar las cargas gravitatorias, que es lo que pide expresamente el enunciado.
- Viento (principal): γ_Q=**1.5**, sin ψ (entra con su valor de cálculo completo al ser la acción principal): q_v,d = 1.5×8 = **12 kN/m**, sobre el pilar CD.

**2) Verificación de la holgura y modelo estructural (viga A-B biapoyada simple, ignorando el pilar, solo con q_PP,d=32 kN/m, sin SCU):**

w_C0 = 5·q_PP,d·L⁴/(384EI) = 5×32×3000⁴/(384×7.36×10¹²) = **4.586 mm** ≫ 0.5 mm de holgura

→ **la holgura se cierra** también en esta combinación minimizada: la estructura es hiperestática igual que en las Partes a y b (el pilar sigue actuando como resorte axial puro en C, pues el viento —perpendicular al eje del pilar— no aporta acortamiento axial de 1er orden a la ecuación de compatibilidad vertical).

**3) Axil de diseño transmitido por el perno (redundante R_C, método de las fuerzas de la Parte a, con el recorrido libre de 0.5 mm):**

N_Ed = R_C = (w_C0−0.5)/(f_C+1/k_C) = (4.586−0.5)/(7.643×10⁻⁵+1.096×10⁻⁵) = 4.086/8.740×10⁻⁵ = **46.75 kN** (vertical, comprime el pilar; **paralela a la fibra del pilar**, perpendicular a la fibra de la viga).

**4) Componente horizontal transmitida por el perno (flexión propia del pilar bajo el viento, biapoyado C-D, mismo esquema que la Parte b):**

H_C = q_v,d·L_pilar/2 = 12×2.5/2 = **15.00 kN** (reacción de apoyo del pilar biapoyado bajo carga uniforme; **paralela a la fibra de la viga**, perpendicular a la fibra del pilar — el viento empuja el pilar en el plano de la estructura, misma dirección horizontal que el eje A-B de la viga).

**5) Fuerza resultante sobre el perno y ángulo respecto a la fibra de cada pieza:**

F_Ed = √(N_Ed²+H_C²) = √(46.75²+15.00²) = **49.10 kN**

Ángulo de la resultante respecto a la horizontal (fibra de la viga): θ = atan(N_Ed/H_C) = atan(46.75/15.00) = **72.21°**

- **α_viga = 72.21°** (ángulo entre F_Ed y la fibra de la viga —horizontal—; pieza central, t₂=120 mm, GL24h).
- **α_pilar = 90°−72.21° = 17.79°** (ángulo entre F_Ed y la fibra de cada cordón del pilar —vertical—, pues la fibra de la viga y la del pilar son perpendiculares entre sí; piezas laterales, t₁=60 mm cada una, D18).

**6) Resistencia al aplastamiento de cada pieza, a su ángulo real (Ec. 8.31-8.33, S09E02 p.5, imagen verificada — ver Nota más abajo):**

f_h,0,k = 0.082·(1−0.01·d)·ρ_k (Ec. 8.32), con d=16 mm:

- Viga GL24h: ρ_k=385 kg/m³ (**verificado en `TABLAS.md`**, EN 14080) → f_h,0,k,viga = 0.082×0.84×385 = **26.52 N/mm²**.
- Cordón D18: ρ_k=475 kg/m³ (**verificado en `TABLAS.md`**, EN 338) → f_h,0,k,pilar = 0.082×0.84×475 = **32.72 N/mm²**.

k_90 (Ec. 8.33): **1.35+0.015d=1.59** para la viga (MLE de conífera, misma familia que "coníferas" — no es LVL/microlaminada); **0.90+0.015d=1.14** para el cordón (frondosa).

f_h,α,k = f_h,0,k/(k_90·sen²α+cos²α) (Ec. 8.31):

- **f_h,2,k (viga, α=72.21°)** = 26.52/(1.59×sen²72.21°+cos²72.21°) = 26.52/1.535 = **17.28 N/mm²**.
- **f_h,1,k (cordón, α=17.79°)** = 32.72/(1.14×sen²17.79°+cos²17.79°) = 32.72/1.013 = **32.30 N/mm²** (poco reducido respecto a f_h,0,k, coherente con que la resultante es casi paralela a la fibra del pilar).

β = f_h,2,k/f_h,1,k = 17.28/32.30 = **0.535**

**7) Momento de plastificación del perno (Ec. 8.30):**

M_y,Rk = 0.3·f_u,k·d^2.6 = 0.3×800×16^2.6 = **324 282 N·mm**

**8) Modos de falla — doble cortadura madera-madera-madera (Ec. 8.7, S09E02 p.20), sin el término +F_ax,Rk/4 (efecto soga despreciado por enunciado), con t₁=60 mm, t₂=120 mm, d=16 mm:**

- **Modo (g)** — aplastamiento puro de los cordones: F_v,Rk = f_h,1,k·t₁·d = 32.30×60×16 = **31 004 N**.
- **Modo (h)** — aplastamiento puro de la viga: F_v,Rk = 0.5·f_h,2,k·t₂·d = 0.5×17.28×120×16 = **16 586 N**.
- **Modo (j)** — una rótula plástica: F_v,Rk = 1.05·[f_h,1,k·t₁·d/(2+β)]·[√(2β(1+β)+4β(2+β)·M_y,Rk/(f_h,1,k·d·t₁²)) − β] = 1.05×(31 004/2.535)×(√2.588−0.535) = 1.05×12 232×1.074 = **13 789 N**.
- **Modo (k)** — dos rótulas plásticas: F_v,Rk = 1.15·√(2β/(1+β))·√(2·M_y,Rk·f_h,1,k·d) = 1.15×√0.697×√(332 129 000) = 1.15×0.835×18 224 = **17 577 N**.

**Gobierna el modo (j)** (una rótula plástica, el más restrictivo): **F_v,Rk = 13 789 N = 13.79 kN** (por plano de cortadura).

**9) Resistencia de diseño (S09E02 p.5; k_mod de la acción de menor duración presente en esta combinación —el viento, corta duración—, igual para madera aserrada y MLE en CS1, **verificado en `TABLAS.md`**: k_mod=0.90; γ_M=1.3, uniones, **verificado en `TABLAS.md`**):**

F_v,Rd (por plano) = k_mod·F_v,Rk/γ_M = 0.90×13 789/1.3 = **9546 N**

F_v,Rd (por perno, doble cortadura → 2 planos de cortadura) = 2×9546 = **19 092 N = 19.09 kN**

**Coeficiente de verificación:**

**η = F_Ed/F_v,Rd = 49.10/19.09 = 2.57 (257%) — NO CUMPLE**

El perno único de 16 mm resulta **muy insuficiente** frente a la fuerza resultante que le transmite esta combinación (excede su capacidad en un 157%): la componente vertical N_Ed≈46.75 kN, transmitida casi íntegramente por el modo de falla más desfavorable de los cordones del pilar (una rótula plástica, F_v,Rk=13.79 kN/plano), domina el resultado. Esto contrasta con el margen ajustado pero suficiente de las Partes a (48%) y b (98.8%): a diferencia de la viga y el pilar (dimensionados con secciones robustas), el perno de la unión —con un único medio de fijación— queda muy subdimensionado para el axil que la propia rigidez del pilar le exige transmitir en esta combinación. Un diseño real requeriría más de un perno (o un diámetro mayor) en esta unión.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S06E02 - Acciones y combinaciones de acciones (p.20, combinación persistente/transitoria minimizando el efecto de la permanente, γ_G,inf=0.8); S09E02 - Cálculo de uniones tipo clavija (p.5 imagen verificada Ec. 8.31/8.32/8.33 f_h,α,k con k_90 por familia de madera; p.6 Ec. 8.30 M_y,Rk; p.19-20 Ec. 8.7 modos g/h/j/k doble cortadura madera-madera-madera); `TABLAS.md` (ρ_k GL24h y D18; k_mod corta duración CS1; γ_M uniones); Parte a de esta misma resolución (rigidez del resorte axial k_C, flexibilidad f_C de la viga en C, reutilizadas); Preguntas 3-4 de esta misma resolución (parámetros de Johansen, modos de falla, efecto soga).

*(Parte c completa. Examen resuelto en su totalidad: 4/4 preguntas teóricas + Parte a + Parte b + Parte c.)*

---

## Parte teórica

### Pregunta 1 (7 puntos)

**Enunciado:** "Antes de que un experto identifique la especie, se desea determinar si se trata de una conífera o una frondosa. ¿Cuáles son las principales diferencias visibles en el árbol? ¿Y a nivel macroscópico y microscópico?"

**Concepto:** coníferas (gimnospermas, *softwood*) y frondosas (angiospermas, *hardwood*) son los dos grandes grupos botánicos de especies madereras (de ~16 000 especies madereras conocidas, ~2000 comerciales: ~500 coníferas y ~1500 frondosas — boreales, australes y tropicales, S02E01 p.4). La distinción puede hacerse en tres niveles de observación crecientes en detalle, sin necesidad de identificar la especie: en el árbol en pie, en la sección de madera a simple vista/lupa (macroscópico), y al microscopio (microscópico).

**Desarrollo:**

**1) Diferencias visibles en el árbol (en pie, sin cortar)** (S02E01 p.5-8):
- **Hojas:** coníferas presentan hojas **aciculares** (acículas, lineales, tipo "aguja"), generalmente perennes; frondosas presentan **hojas anchas** (laminares), típicamente caducas (se pierden estacionalmente) — de ahí el nombre inglés *deciduous* para frondosas.
- **Órganos reproductivos/semillas:** coníferas son gimnospermas, con semillas desnudas agrupadas en **piñas o conos**; frondosas son angiospermas, con **flores, frutos y semillas** (semilla protegida dentro del fruto).
- **Presencia de resina:** muchas coníferas (p.ej. género *Pinus*) presentan **madera con resina** (canales resiníferos, detectable incluso en el árbol en pie por exudación); las frondosas, en general, son **sin resina** (S02E01 p.8).

**2) Diferencias a nivel macroscópico (sección de madera, a simple vista o lupa)** (S02E01 p.42-47):
- **Anillos de crecimiento — presencia/ausencia de poros (vasos) visibles:** las coníferas no poseen vasos (su tejido es más homogéneo, ver estructura microscópica abajo), por lo que el anillo de crecimiento se percibe solo por el contraste de densidad entre madera de primavera (más clara) y madera de verano (más oscura), con transición **gradual**. Las frondosas sí poseen vasos, visibles a simple vista como poros — según su distribución dentro del anillo se clasifican en:
  - **Anillo poroso:** concentración de vasos de gran diámetro en la madera de primavera (transición abrupta primavera→verano); a mayor anchura del anillo, **mayor** densidad (más proporción de madera de verano, de espesor de pared variable pero mayor densidad relativa).
  - **Anillo difuso:** vasos distribuidos de forma más uniforme en todo el anillo, sin concentración marcada (p.ej. *Eucalyptus globulus*), transición menos marcada entre primavera y verano.
  
  En contraste, en **coníferas** a mayor anchura del anillo de crecimiento, **menor** densidad (mayor proporción relativa de madera de primavera, de pared delgada) — relación de densidad-anchura de anillo **opuesta** a la de las frondosas de anillo poroso.
- **Canales resiníferos:** visibles macroscópicamente en coníferas resinosas (*Pinus*), longitudinales y radiales; ausentes en frondosas.
- **Radios leñosos:** presentes en ambos grupos, pero relativamente más conspicuos en el corte radial de muchas frondosas (p.ej. *Quercus*, robles, con radios anchos característicos) que en la mayoría de las coníferas.

**3) Diferencias a nivel microscópico** (S02E01 p.64-69; ver tema 12 de `RESUMEN_TEORICO.md` para el desarrollo completo de coníferas):
- **Coníferas:** estructura celular **homogénea y simple** — un único tipo celular, la **traqueida** (90-95% del volumen), cumple **ambas** funciones estructurales, sostén **y** conducción de savia, orientada longitudinalmente; se diferencia en traqueidas de madera de primavera (pared delgada, lumen amplio, función conductora) y de madera de verano (pared gruesa, lumen reducido, función de sostén) dentro de cada anillo. El 5-10% restante son **radios leñosos** (traqueidas/parénquima orientado radialmente, función de almacenamiento y de trabazón entre traqueidas longitudinales), y en el género *Pinus* existen además **canales resiníferos** (longitudinales y radiales).
- **Frondosas:** estructura celular **heterogénea y compleja** — a diferencia de las coníferas, las funciones de sostén y conducción están **separadas en dos tipos celulares distintos**: **fibras** (paredes gruesas, lumen reducido, función de sostén mecánico) y **vasos o tráqueas** (elementos de gran diámetro, dispuestos longitudinalmente y comunicados entre sí en toda la altura del árbol, función exclusiva de conducción de savia — son los poros visibles macroscópicamente). También poseen radios leñosos (más desarrollados que en coníferas) y parénquima axial de almacenamiento.
- **Consecuencia para la anisotropía:** en ambos casos, la orientación predominantemente longitudinal de los elementos celulares (traqueidas en coníferas, fibras+vasos en frondosas) es la causa microscópica de que E_L≫E_R>E_T en la madera (comportamiento ortótropo, ver tema 12/13 de `RESUMEN_TEORICO.md`), pero la mayor complejidad/heterogeneidad celular de las frondosas explica por qué su estructura microscópica es más variable entre especies que la de las coníferas.

**Tabla resumen:**

| Nivel | Conífera (gimnosperma, *softwood*) | Frondosa (angiosperma, *hardwood*) |
|---|---|---|
| En el árbol — hojas | Acículas (lineales) | Hojas anchas (laminares) |
| En el árbol — semillas | Piñas/conos (semilla desnuda) | Flores, frutos y semillas |
| En el árbol — resina | Con resina (frecuente, p.ej. *Pinus*) | Sin resina (en general) |
| Macroscópico — vasos/poros | Ausentes (sin vasos) | Presentes (poros visibles), anillo poroso o difuso |
| Macroscópico — densidad vs. anchura de anillo | A mayor anchura, menor densidad | A mayor anchura, mayor densidad (anillo poroso) |
| Macroscópico — canales resiníferos | Presentes en especies resinosas | Ausentes |
| Microscópico — función longitudinal | Traqueidas (90-95%): sostén **y** conducción | Fibras (sostén) y vasos (conducción) **separados** |
| Microscópico — heterogeneidad | Estructura homogénea y simple | Estructura heterogénea y compleja |

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S02E01 - Anatomía y especies (p.4-8 especies y diferencias visibles en el árbol; p.42-47 anillos de crecimiento y estructura macroscópica; p.64-69 estructura microscópica); S01E03 - Contexto nacional (especies principales explotadas en Uruguay); `RESUMEN_TEORICO.md` §12 (estructura microscópica/sub-microscópica y constantes elásticas ortótropas, desarrollo previo centrado en coníferas).

---

### Pregunta 2 (12 puntos)

**Enunciado:** "Una vez identificada la especie, ¿cómo se evalúa su durabilidad? Si su durabilidad natural no es suficiente para su uso al exterior, ¿qué tratamientos podrían aplicarse para permitir su uso en clases de uso 3.1 y superiores? ¿Qué aspectos deben considerarse para aplicar estos tratamientos?"

**Concepto:** la evaluación de durabilidad y la eventual necesidad de tratamiento protector se resuelven mediante un procedimiento en cadena (S05E02 p.28): (1) se determina la **clase de uso** exigida por el destino de la pieza (función del riesgo de humectación, independiente de la especie, EN 335); (2) se compara contra la **durabilidad natural** de la especie (EN 350-2, propiedad intrínseca del material); (3) si la durabilidad natural no alcanza, se evalúa la **impregnabilidad** de la especie (EN 350-2, capacidad de penetración de un tratamiento); (4) según el resultado, se aplica un **tratamiento protector** con el nivel de penetración exigido por la clase de uso (CTE-SE-M).

**Desarrollo:**

**1) Evaluación de la durabilidad — ¿cómo se mide y contra qué se compara?**

- **Clase de uso** (EN 335:2013, S05E02 p.6-13): clasifica el **destino/exposición** de la pieza en servicio (no la especie), en función del grado de humedad que puede alcanzar y del riesgo de ataque biótico asociado: **CU1** (interior, sin exposición, CH<20%, ataque de hongos insignificante), **CU2** (bajo cubierta, humectación ocasional posible, CH puede superar 20% localmente), **CU3.1** (exterior, sin contacto con el suelo, la madera no permanece húmeda tiempos prolongados y el agua no se acumula — protección por diseño/orientación adecuada para evacuar o secar rápido), **CU3.2** (exterior, sin contacto con el suelo, pero la madera SÍ permanece húmeda tiempos prolongados y el agua se acumula — sin diseño que evacúe el agua), **CU4** (contacto con el suelo o agua dulce), **CU5** (contacto con agua salada, incluye ataque de xilófagos marinos: *Limnoria*, *Teredo*, *Pholads*).
- **Durabilidad natural** (EN 350-2, S05E02 p.30-38): resistencia intrínseca de la madera de **duramen** a hongos, insectos y xilófagos marinos, clasificada en 5 clases (1=muy durable a 5=no durable) frente a hongos, y en escalas de sensibilidad frente a insectos/termitas y xilófagos marinos. **La madera de albura de cualquier especie se considera siempre Clase 5 (no durable) frente a hongos y siempre atacable frente a insectos/termitas/xilófagos marinos** — la durabilidad natural favorable, cuando existe, es una propiedad exclusiva del duramen.
- **Caso de las especies uruguayas (S05E02 p.37, 39):** no existen datos de durabilidad natural de *P. taeda*/*P. elliottii* de procedencia uruguaya; por asignación desde EN 350-2 (procedencia Centro/Norteamérica), estas coníferas **no presentan durabilidad natural frente a hongos y son sensibles a insectos**. Además, la madera utilizada en Uruguay proviene de ejemplares **jóvenes que no llegan a formar duramen** → debe considerarse en la práctica como si fuera toda **albura**: no durable frente a hongos, sensible a insectos. (*E. grandis* tiene algo más de dato local — Böthig et al. 2008 — con madera adulta/de transición "durable" frente a *G. trabeum* pero madera juvenil solo "moderadamente durable", y "moderada a seriamente atacable" por termitas en ambos casos.)
- **Conclusión práctica:** dado que ninguna de las especies estructurales uruguayas tiene durabilidad natural garantizada, **en la práctica siempre debe evaluarse la necesidad de tratamiento** para cualquier uso con exposición a humedad (CU≥2, y en particular CU3.1 en adelante), salvo que se emplee exclusivamente en interior seco (CU1).

**2) Si la durabilidad natural no alcanza — ¿la especie admite tratamiento? (impregnabilidad, EN 350-2, S05E02 p.42-44)**

La **impregnabilidad** es la capacidad de una especie/pieza a la penetración de un líquido protector, clasificada en escala (1=impregnable a 4=no impregnable, escala típica de duramen). **La albura es, en general, impregnable** en la mayoría de las especies (incluidas las uruguayas: al no formar duramen, su madera —toda ella equivalente a albura— es impregnable), lo que hace viable el tratamiento en profundidad como solución para compensar la durabilidad natural insuficiente.

**3) Tratamientos aplicables para permitir el uso en CU3.1 y superiores (S05E04)**

El CTE-SE-M exige, según la clase de uso, un **nivel de penetración (NP)** creciente del tratamiento (S05E02 p.51-57): NP1 (superficial, CU1-CU2) → **NP2 (penetración media, profundidad≥3mm, CU3.1)** → NP3 (media, ≥6mm, CU3.2) → NP5 (profunda, total en albura, CU4) → NP6 (profunda, total en albura + 6mm en duramen, CU5). Es decir, **a partir de CU3.1 ya no alcanza con protección superficial** (NP1): se exige penetración en profundidad. Opciones (S05E04 p.3-29):

- **Protección superficial (recubrimientos — pinturas, barnices, lasures, aceites):** solo logra NP1 (penetración superficial). **Insuficiente por sí sola desde CU3.1 en adelante** (aunque puede combinarse como capa final decorativa/complementaria sobre una pieza ya impregnada en profundidad). El barniz a poro abierto (más adecuado en clases de servicio 2-3, admite tratamientos insecticida/fungicida asociados, se adapta a los movimientos higroscópicos de la madera) se distingue del barniz a poro cerrado (superficie lisa, sin tratamiento protector propio) y del lasur (acabado semi-transparente).
- **Protección en profundidad — impregnación** (la opción que sí logra NP2 y superiores, necesaria para CU3.1+): introducción a presión de un producto biocida formulado según el destino final: interior (boratos, insecticidas — nivel de exigencia menor), **exterior expuesta —el caso típico de CU3.1/3.2— (amonio cuaternario de cobre ACQ; cromo-cobre-boro CCB; bis-(N-ciclohexildiazeniumdioxil)-cobre Cu-HDO)**, contacto con el suelo (creosota; cromo-cobre-arsénico CCA, CU4), contacto con agua marina (creosota; CCA, CU5).
- **Modificación de la madera (alternativa sin biocidas, actúa a nivel celular sobre celulosa/hemicelulosa/lignina):**
  - **Modificación térmica** (ThermoWood® 100-230°C vapor+agua; PlatoWood® 160-190°C vapor; RetiWood® 200-240°C nitrógeno; Bois Perdure® 200-240°C vapor; OHT® 180-200°C aceite vegetal): mejora durabilidad, reduce higroscopia y mejora estabilidad dimensional, proceso relativamente simple — pero **disminuye las propiedades mecánicas**, oscurece la madera, reduce resistencia a la abrasión y aumenta tendencia a fendas/rajaduras (desventaja relevante para uso **estructural**, no solo decorativo).
  - **Modificación química — acetilación:** satura la pared celular con anhídrido acético, reemplazando grupos hidroxilo libres de celulosa/hemicelulosa; los hongos xilófagos "mueren de hambre" (no reconocen el sustrato modificado) → mejora durabilidad y estabilidad dimensional, sin ser en sí un biocida.
  - **Modificación química — furfurilación:** tratamiento con alcohol furfurílico (derivado no biocida de subproductos agrícolas); confiere resistencia a hongos e insectos, reduce la higroscopia, mejora estabilidad dimensional y aumenta la dureza (además oscurece la madera).

**4) Aspectos a considerar al aplicar estos tratamientos**

- **Impregnabilidad real de la pieza:** el tratamiento en profundidad exige que la especie/parte de la pieza (duramen vs. albura) sea impregnable; en especies de duramen poco impregnable puede no lograrse la penetración NP exigida sin medidas adicionales (p.ej. incisión), mientras que las especies uruguayas (esencialmente todo albura por su juventud) son favorables a este respecto.
- **Nivel de penetración y retención exigidos según la clase de uso de destino** (NP2 mínimo para CU3.1, creciente para 3.2/4/5) — el tratamiento debe verificarse (penetración en mm/%, retención en kg/m³) y no solo aplicarse.
- **Compatibilidad con el proceso constructivo, en particular en madera laminada encolada (S05E02 p.59-61):** el momento de aplicación del tratamiento varía según la clase de uso — en CU2 se protege la pieza terminada (después de cepillado, mecanizado de aristas y taladros, para no dejar puntos sin proteger); en **CU3.1 se puede proteger la pieza terminada o las láminas antes de encolar**; en CU3.2/CU4 debe protegerse **sobre las láminas antes de encolar**, y el producto debe ser **compatible con el proceso de encolado** (no interferir con la adhesión).
- **Restricciones normativas/ambientales de los biocidas:** varias formulaciones históricamente usadas (pentaclorofenato de sodio, creosota, CCA/cromo, quinolato y naftenato de cobre, ácido/óxido bórico) están **restringidas o prohibidas** en distintas jurisdicciones y fechas (Directivas Europeas 1998/8/CE y 2003/2/CE, REACH 2006/12, restricciones similares en EEUU/Japón) — debe verificarse qué formulación está permitida en el país/uso previsto.
- **Compromiso con las propiedades mecánicas:** en particular la modificación térmica mejora durabilidad y estabilidad dimensional pero **reduce resistencia mecánica** — debe evaluarse si el elemento es estructural (donde ese compromiso puede ser inaceptable) o de uso no estructural/decorativo.
- **Complementariedad con la protección por diseño (S05E03):** el tratamiento químico/térmico no sustituye al buen diseño constructivo — se recomienda, en paralelo, evitar la retención de agua en uniones expuestas al exterior, separar los pilares del suelo (≥20 cm, con barrera anti-humedad) y las vigas de los muros (≥15 mm, con ventilación), y elegir revestimientos/aceros en uniones según la clase de servicio (CTE-SE-M/EC5) — la durabilidad en servicio depende de la combinación de tratamiento **y** diseño, no de uno solo.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S05E01 - Agentes que degradan la madera (contexto de agentes bióticos: hongos, insectos, xilófagos marinos); S05E02 - Clases de uso, durabilidad e impregnabilidad (p.6-13 clases de uso EN 335; p.28 diagrama de decisión; p.30-38 durabilidad natural EN 350-2 y casos uruguayos; p.42-44 impregnabilidad EN 350-2; p.51-57 niveles de penetración NP1-NP6 CTE-SE-M; p.59-61 protección de MLE según etapa del proceso); S05E03 - Protección por diseño (uniones exteriores evitando retención de agua; apoyos de pilares ≥20cm del suelo con barrera anti-humedad; encuentros viga-muro ≥15mm con ventilación); S05E04 - Tratamientos protectores (protección superficial, en profundidad, modificación térmica y química).

---

### Pregunta 3 (8 puntos)

**Enunciado:** "Ahora, considere una unión a corte doble madera-madera-madera mediante un único perno, tal cual se representa en el dibujo de la parte práctica. ¿Qué parámetros geométricos y materiales intervienen en las ecuaciones de Johansen? ¿Qué es el efecto soga y cómo afecta las ecuaciones? ¿Cuándo puede considerarse y cuándo no es correcto incluir este efecto?"

**Concepto:** las ecuaciones de Johansen (1949, S09E02 p.3) determinan la capacidad de carga por plano de cortadura de un medio de fijación tipo clavija, bajo dos hipótesis: (1) rozamiento entre piezas mínimo/despreciable, y (2) **sin fuerzas axiles en el medio de unión** (válidas para uniones que trabajan solo a cortante). El **efecto soga** es, precisamente, la contribución adicional que aparece cuando esa segunda hipótesis se relaja — de ahí que se sume como término aparte, no derivado de la teoría de Johansen propiamente dicha.

La unión de la parte práctica (perno único, doble cortadura, tres piezas de madera: dos laterales de espesor t₁ —los cordones del pilar doble— y una central de espesor t₂ —el extremo de la viga, engastado entre los cordones— EC5 Ec. 8.7, S09E02 p.20) es exactamente el caso de referencia para esta pregunta.

**Desarrollo:**

**1) Parámetros geométricos y materiales de las ecuaciones de Johansen (Ec. 8.6 cortadura simple / Ec. 8.7 doble cortadura, S09E02 p.9, 20):**

- **Geométricos:**
  - **d**: diámetro del perno (interviene en todos los términos: en el aplastamiento linealmente, en M_y,Rk con exponente 2.6, y dentro de las raíces).
  - **t₁, t₂**: espesores de las piezas de madera (lateral y central respectivamente); en doble cortadura t₁ es el espesor de **cada** pieza lateral (ambas iguales por simetría) y t₂ el de la pieza central.
- **Materiales — madera:**
  - **f_h,1,k, f_h,2,k**: valores característicos de la resistencia al aplastamiento de cada pieza de madera (dependen de ρ_k de cada especie/pieza, de d, y del ángulo de la carga respecto a la fibra, Ec. 8.31/8.32 — en esta unión, con el perno horizontal atravesando el extremo de la viga (carga paralela a su fibra) y los cordones del pilar (carga perpendicular a la fibra del pilar, pues el eje del perno es horizontal y el pilar es vertical), corresponde evaluar f_h,k de cada pieza con el ángulo α real entre la dirección del perno y la fibra de esa pieza).
  - **β = f_h,2,k/f_h,1,k** (Ec. 8.8): relación entre las resistencias al aplastamiento de la pieza central y las laterales — parámetro adimensional que gobierna cuál modo de falla resulta más desfavorable.
- **Materiales — acero del perno:**
  - **M_y,Rk**: momento de plastificación característico del perno (Ec. 8.30, M_y,Rk=0.3·f_u,k·d^2.6), función de f_u,k (resistencia a tracción del acero) y d.
  - **F_ax,Rk**: valor característico de la capacidad de carga al arranque del medio de fijación (necesario únicamente para el término de efecto soga, ver punto 2).
- El **1.05** y **1,15** que multiplican los términos con hinca de rótula(s) (modos j, k) no son propiedades de material sino **coeficientes empíricos de ajuste** de la teoría de Johansen frente a ensayos — el teórico identifica el factor **1.15** del modo de dos rótulas como asociado al **rozamiento** entre piezas que restringe parcialmente el giro en la rótula (aumentando la capacidad más allá de la teoría de plastificación pura), pese a que la hipótesis de partida lo desprecie — es decir, un ajuste empírico que compensa una simplificación del propio modelo (S09E02 p.18).

**2) ¿Qué es el efecto soga y cómo afecta las ecuaciones?**

El efecto soga (*rope effect*) es la contribución **adicional** a la capacidad de carga por cortante que aparece cuando el medio de fijación, al deformarse (formar una o más rótulas plásticas y girar/flectar apreciablemente), queda **anclado axialmente en sus extremos** (por la cabeza/tuerca+arandela del perno, o el roscado de un tirafondo, o la cabeza de un clavo con suficiente penetración) — de modo que, igual que una **soga o cuerda tendida** que al recibir una carga transversal desarrolla tensión a lo largo de su eje (efecto catenaria/membrana), el perno deformado desarrolla una **tracción según su propio eje** que se traduce en una componente adicional de resistencia transversal (de ahí el nombre). Esta contribución se cuantifica mediante el término **F_ax,Rk/4** que se **suma** a cada modo de falla en el que interviene (Ec. 8.6 c-f y Ec. 8.7 j-k) — es decir, **no reemplaza** ni modifica el término de Johansen (aplastamiento+plastificación), sino que se **agrega** aparte, precisamente porque no se deduce de la teoría de Johansen (que excluye explícitamente fuerzas axiles) sino que representa un mecanismo resistente distinto y complementario.

**3) ¿Cuándo puede considerarse y cuándo NO es correcto incluirlo?**

- **Solo puede considerarse en los modos de falla donde se forma al menos una rótula plástica en el perno** (con giro/flexión apreciable del medio de fijación) — es decir, en los modos (c), (d), (e), (f) de cortadura simple y (j), (k) de doble cortadura (ver Pregunta 4). **No corresponde** en los modos de aplastamiento puro sin rótula —(a), (b) cortadura simple; (g), (h) doble cortadura— porque, sin deformación/giro del perno, no existe el mecanismo geométrico (deflexión lateral con extremos anclados) que genera la tracción axial tipo "soga".
- Requiere además que el medio de fijación tenga **capacidad de anclaje axial real en sus extremos** (F_ax,Rk>0): un perno con tuerca y arandela de dimensión suficiente (que no se punzone/aplaste contra la madera bajo la tracción desarrollada) sí la tiene; un medio de fijación sin anclaje efectivo en la punta o cabeza (p.ej. que pudiera simplemente deslizar o arrancarse a una carga axial baja) no aporta efecto soga real, aunque geométricamente se forme una rótula.
- **No es correcto incluirlo** cuando el enunciado/norma lo excluye explícitamente por simplificación de cálculo (como en la Parte práctica de este mismo examen — "despreciando el efecto soga" — y como en el examen EM 2026-03, Parte c), o cuando no se ha verificado/calculado F_ax,Rk para ese medio de fijación en esa unión específica (usarlo sin ese dato sería una capacidad de carga no sustentada). Tampoco corresponde asumirlo en fijaciones explícitamente diseñadas o clasificadas para trabajar solo a cortante puro (coherente con la 2ª hipótesis base de Johansen).

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S09E02 - Cálculo de uniones tipo clavija (p.3 hipótesis de Johansen; p.9 Ec. 8.6 cortadura simple, modos a-f; p.18 deducción del modo f, con el factor 1.15 asociado al rozamiento y el término F_ax,Rk/4 al efecto soga; p.20 Ec. 8.7/8.8 doble cortadura, modos g,h,j,k); `FORMULARIO.md` §"Uniones tipo clavija con pernos — ecuaciones de Johansen (EC5, cap. 8)".

---

### Pregunta 4 (8 puntos)

**Enunciado:** "Dibuje todos los modos de falla de la unión, indicando en cada caso la formación de rótulas plásticas y las zonas de aplastamiento de la madera. ¿En qué modos de falla podría tenerse en cuenta el efecto soga?"

**Concepto:** para la unión de la parte práctica (perno único, **doble cortadura madera-madera-madera**: dos piezas laterales de espesor t₁ —cordones del pilar— y una pieza central de espesor t₂ —extremo de la viga—), la teoría de Johansen define **4 modos de falla posibles** (EC5 Ec. 8.7, S09E02 p.19-20, modos g/h/j/k), agrupados en dos familias: **aplastamiento puro de la madera** (perno recto, sin rótulas) y **aplastamiento + plastificación del perno** (con una o dos rótulas plásticas).

**Desarrollo — los 4 modos de falla (S09E02 p.19-20):**

**Familia A — Aplastamiento puro de la madera (perno recto, sin formación de rótulas plásticas):**

- **Modo (g):** F_v,Rk = f_h,1,k·t₁·d — **aplastamiento uniforme de las DOS piezas laterales** (t₁, los cordones del pilar) a lo largo de todo su espesor; el perno permanece recto (línea horizontal sin quiebres en el esquema), girando como cuerpo rígido si acaso, pero sin flectar. Zona de aplastamiento: franja completa de espesor t₁ en cada pieza lateral, del mismo lado (coherente con la dirección de F_v,Rk). Sin rótulas.
- **Modo (h):** F_v,Rk = 0.5·f_h,2,k·t₂·d — **aplastamiento uniforme de la pieza central** (t₂, el extremo de la viga) a lo largo de todo su espesor; perno recto, sin rótulas. El factor **0.5** refleja que, en doble cortadura, la reacción total sobre la pieza central (que recibe la carga axial N transmitida por la viga) se reparte entre **dos** planos de cortadura simétricos (uno a cada lado), de modo que cada plano de cortadura moviliza la mitad de la capacidad de aplastamiento de la pieza central. Zona de aplastamiento: franja completa de espesor t₂, en el sentido opuesto a las piezas laterales (equilibrio).

Cuál de (g) o (h) gobierna depende de β=f_h,2,k/f_h,1,k y de la relación t₂/t₁ — no hay rótulas en ninguno de los dos, por lo que en ambos el perno se comporta como un elemento rígido que solo aplasta la madera.

**Familia B — Aplastamiento + plastificación del perno (con formación de rótula(s) plásticas):**

- **Modo (j):** una **única rótula plástica**, formada en el perno **en el/los plano(s) de corte, en la interfaz pieza central/piezas laterales** — el esquema muestra el perno quebrándose (línea en "V", vértice hacia dentro de la pieza central) simétricamente hacia ambos lados: el tramo de perno dentro de cada pieza lateral (t₁) rota como cuerpo rígido aplastando esa pieza en el extremo más alejado del plano de corte, mientras la rótula (una sola, por simetría de la doble cortadura) permite que el tramo central se plastifique localmente. Zonas de aplastamiento: en cada pieza lateral, concentrada hacia el extremo alejado de la interfaz (aplastamiento no uniforme, mayor en el borde); en la pieza central, concentrada cerca de la interfaz con cada lateral. Análogo, por simetría, al modo (d) de cortadura simple (una rótula, aplastamiento no uniforme de la pieza gruesa t₁).
- **Modo (k):** **dos rótulas plásticas**, una en cada plano de corte (perno esbelto respecto a la resistencia al aplastamiento de la madera) — el esquema muestra el perno quebrado en dos puntos, formando una "V" invertida completa dentro de la pieza central: cada tramo lateral del perno rota y se plastifica cerca de cada interfaz, con aplastamiento concentrado de la madera muy cerca de cada plano de corte (en las piezas laterales, cerca de la cara interior; en la pieza central, cerca de ambas caras). Es el modo más dúctil (mayor capacidad de deformación antes del colapso) y, por eso, el más favorable para activar el efecto soga (ver abajo). Análogo, por simetría, al modo (f) de cortadura simple (dos rótulas).

**¿En qué modos podría tenerse en cuenta el efecto soga?**

**Únicamente en los modos con formación de rótula plástica: (j) y (k)** — ambos incluyen expresamente el término +F_ax,Rk/4 en la fórmula de Johansen (Ec. 8.7). **No corresponde considerarlo en los modos (g) y (h)** (aplastamiento puro, perno recto): al no haber giro/flexión del perno, no se genera el mecanismo de deflexión lateral con extremos anclados que da lugar a la tracción axial tipo "soga" — coherente con la hipótesis base de Johansen (sin fuerzas axiles), que solo se relaja cuando el propio mecanismo de falla exige y permite la deformación del perno.

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen (no se incluyen aquí los dibujos, ya que este documento es de texto — se describe la geometría de cada modo en palabras, siguiendo el esquema del teórico S09E02 p.19).

**Referencias:** S09E02 - Cálculo de uniones tipo clavija (p.19 esquemas de los 4 modos de falla en doble cortadura g/h/j/k; p.20 Ec. 8.7 con el término F_ax,Rk/4 presente solo en j y k); Pregunta 3 de esta misma resolución (parámetros y definición del efecto soga).

---

**ESTADO: COMPLETO**
