# Resumen Teórico — Estructuras de Madera (norma vigente 2025)

Documento vivo, construido a partir de la resolución incremental de exámenes. Cada tema cita la sesión del Teórico-2025 (S##E##) y la norma correspondiente. No se duplican temas: si un tema ya preguntado reaparece en otro examen, se enriquece y se suma a la frecuencia.

## Índice de temas | veces preguntado | exámenes

| Tema | Veces preguntado | Exámenes |
|---|---|---|
| Proceso de obtención de madera aserrada y clasificación visual UNIT 1261 | 1 | EM 2026-03 (P1) |
| Clasificación visual vs. clasificación mecánica | 1 | EM 2026-03 (P2) |
| Ensayo de flexión en 4 puntos (EN 408): E₀ local/global y f_m | 1 | EM 2026-03 (P3) |

---

## 1. Proceso de obtención de madera aserrada y clasificación visual UNIT 1261

**Referencias:** S01E03 (contexto nacional), S03E01 (madera aserrada 1), UNIT 1261:2018.

### Contexto forestal nacional
Uruguay depende casi exclusivamente de plantaciones forestales de especies de rápido crecimiento (pino y eucalipto) para su producción de madera estructural, al amparo de la **Ley Forestal N.º 15.939 (1987)**. Más del 70% de las plantaciones tiene certificación FSC/ISO 14001. Especies principales: *E. globulus* (38%), *E. grandis* (24%), *Pinus taeda* (20%), *Pinus elliottii* (5%). Las coníferas (pino taeda/elliottii) son la base de UNIT 1261; el eucalipto grandis tiene su propia norma, UNIT 1262.

### Cadena de producción (tala → pieza clasificada)
1. Silvicultura y tala del rodal (apeo, desrame, trozado).
2. Transporte y recepción / clasificación preliminar de rollizos (*Intake & rough sorting*).
3. Descortezado (*Debarking*).
4. Aserrado longitudinal (*Sawing*), con generación de subproductos (chips, aserrín).
5. Clasificación dimensional y apilado en verde (*Sorting & stacking*).
6. Secado (natural o en cámara) hasta el contenido de humedad objetivo.
7. Escuadrado/cepillado y reclasificación dimensional (*Adjustment & sorting*).
8. **Clasificación estructural visual pieza a pieza según UNIT 1261:2018** (Tabla 1) → asigna calidad **EC1** o **EC0**.
9. Marcado, embalaje, almacenamiento y despacho.

### UNIT 1261:2018 — Tabla 1 (criterios de calidad visual, pino taeda/elliottii)
Ver tabla completa de valores en `RESUMEN EXAMEN/Formulario/TABLAS.md`. Resumen de criterios: diámetro de nudos (cara y canto), presencia de médula (permitida en ambas calidades), desviación de la dirección de fibras, ancho de anillo (sin limitación), fisuras de secado (pasantes/no pasantes), bolsa de resina, madera de reacción, alteraciones biológicas (azulado permitido; hongos de pudrición no permitidos; galerías de insectos <2 mm), deformaciones (curvatura de cara/canto, torcedura, abarquillado), arista faltante.

- **EC1**: calidad superior (límites más estrictos). Vía asignación EN 1912/correlación UNIT, EC1 con f_m,k=15.52 MPa se asigna a la clase resistente **C14** de EN 338:2010 (f_m,k=14 MPa exigido).
- **EC0**: calidad inferior (límites más laxos, p.ej. d≤(2/3)h en nudos de cara vs. d≤(1/4)h en EC1); f_m,k=11.01 MPa.

### Clasificación visual vs. clasificación mecánica
Ver desarrollo completo en el tema 2 (§2 más abajo).

**Formulario asociado:** fórmula general de verificación de resistencia — ver `FORMULARIO.md` §"Comprobación de resistencia (formato general)".

---

## 2. Clasificación visual vs. clasificación mecánica de la madera estructural

**Referencias:** S03E01 (madera aserrada 1, p.41-49), S03E02 (madera aserrada 2, p.20-27), EN 14081-1, EN 14081-2:2010+A1:2013, EN 408, EN 384.

Ambos procedimientos son formas de **clasificación estructural**: el paso posterior a la caracterización del material (ensayo inicial de tipo) en el que cada pieza de aserradero se asigna a una clase resistente en control de calidad de producción. La diferencia de fondo está en qué variable se mide y cómo se correlaciona con la resistencia.

### Clasificación visual
- **Norma marco:** EN 14081-1 + norma nacional de clasificación visual (en Uruguay, **UNIT 1261:2018** para pino taeda/elliottii; equivalentes: UNE 56544 España, DIN 4074 Alemania, NLGA Canadá, ASTM D245 EEUU, NCh 1207 Chile, IRAM 9670 Argentina).
- **Procedimiento:** inspección pieza a pieza de singularidades (nudos, desviación de fibra, fisuras, deformaciones, alteraciones biológicas) comparadas contra límites tabulados.
- **Correlación:** indirecta y conservadora — el defecto observado se correlaciona estadísticamente con la resistencia, pero no la mide.
- **Rendimiento (aprovechamiento):** menor, porque no discrimina la resistencia real dentro de una misma calidad visual.
- **Ventajas:** simple, económica, sin inversión en equipos.

### Clasificación mecánica
- **Norma marco:** **EN 14081-2:2010+A1:2013** (requisitos complementarios de ensayo inicial de tipo para clasificación mecánica).
- **Procedimiento:** medición no destructiva y en continuo de un parámetro físico correlacionado con la resistencia, típicamente el **módulo de elasticidad**, mediante:
  - **Flexión continua bajo rodillo de carga** (*load roller*): mide fuerza/deflexión a lo largo de toda la pieza (fundamento análogo al ensayo estático de EN 408, S03E02 p.20-27 — método local "de la percha", E₀,l, o método general, E₀,g).
  - **Velocidad de propagación de onda** (vibración/ultrasonido): E_din = ρ·v².
- **Calibración obligatoria:** ensayo inicial de tipo por combinación **máquina + especie + procedencia**, contra ensayos destructivos (EN 408/EN 384), más control de producción continuo (cartas de control).
- **Correlación:** más directa que la visual (mide una propiedad mecánica real de la pieza), aunque también corregida estadísticamente (percentil 5%, EN 384/EN 14358).
- **Rendimiento:** mayor, porque discrimina mejor la resistencia real pieza a pieza — permite asignar a clases resistentes más altas piezas que la visual relegaría a calidad inferior.
- **Desventajas:** requiere inversión en equipos, calibración estadística inicial (destructiva) y control de producción continuo.

### Tabla comparativa
| Aspecto | Visual | Mecánica |
|---|---|---|
| Parámetro medido | Defectos observables | Parámetro físico no destructivo (típ. MOE) |
| Correlación con resistencia | Indirecta, estadística | Más directa (propiedad mecánica real) |
| Norma marco | EN 14081-1 + norma visual nacional | EN 14081-2 |
| Calibración | Fijada una vez por especie/procedencia | Por combinación máquina+especie+procedencia + control continuo |
| Rendimiento/aprovechamiento | Menor | Mayor |
| Costo/inversión | Bajo | Alto |
| Automatización | Manual | En línea de producción |

**Formulario asociado:** ninguna fórmula de verificación específica; ver `FORMULARIO.md` §"Comprobación de resistencia (formato general)" para el uso posterior de la clase resistente asignada (f_k) en el cálculo.

---

## 3. Ensayo de flexión en 4 puntos (EN 408) — determinación de E₀ y f_m

**Referencias:** S03E02 (madera aserrada 2, p.7-9, 15-28), EN 408, EN 384/EN 14358.

Ensayo normalizado (EN 408) para obtener, sobre la misma probeta, la **rigidez** (E₀, módulo de elasticidad longitudinal en flexión) y la **resistencia a flexión** (f_m) — dos de las tres propiedades básicas del ensayo inicial de tipo (junto con la densidad) que alimentan el cálculo de valores característicos (EN 384/EN 14358) y la asignación de clase resistente (EN 338).

### Esquema de carga
Probeta apoyada sobre dos apoyos separados una luz **l = 18h±3h**, con dos cargas puntuales F/2 simétricas a **a = 6h±1.5h** de cada apoyo, dejando un tramo central de **6h**. En ese tramo central el cortante es nulo (V=0) y el momento es constante y máximo → zona de **flexión pura**, clave del ensayo de 4 puntos (a diferencia del de 3 puntos) porque permite medir deformación sin la contaminación de la deformación por cortante.

### Variantes
1. **E_m,l (módulo local, "método de la percha"):** deformación medida solo en el tramo central de flexión pura, base de medición l₁=5h:
   `E_m,l = a·l₁²·(F₂−F₁) / (16·I·(w₂−w₁))`, con I=b·h³/12.
2. **E_m,g (módulo global, "método general"):** deformación medida en el centro de la luz total, incluye corrección por cortante vía G (G medido, o G=650 N/mm² coníferas → converge a local, o G=∞ → global sin corregir, o G=E/16):
   `E_m,g = (3al²−4a³) / [2bh³·(2(w₂−w₁)/(F₂−F₁) − 6a/(5Gbh))]`.
3. **f_m (resistencia a flexión, destructivo):** carga hasta rotura, con carga máxima F:
   `f_m = 3·F·a / (b·h²)`.
4. Orientación de carga: de canto (*edgewise*, la habitual estructural) vs. de plano (*flatwise*).
5. Secuencia combinada: primero ciclos elásticos no destructivos (E₀), luego carga hasta rotura (f_m) sobre la misma probeta.

**Formulario asociado:** ver `FORMULARIO.md` §"Ensayo de flexión en 4 puntos (EN 408)".
