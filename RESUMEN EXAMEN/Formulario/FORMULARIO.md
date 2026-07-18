# Formulario — Estructuras de Madera (norma vigente 2025)

Cada entrada indica fórmula, coeficientes, cuándo aplica y referencia a sesión/norma. Se agrega/enriquece sin duplicar.

## Comprobación de resistencia (formato general)

**Referencia:** S03E01 - Madera aserrada 1, p.54.

Toda comprobación de resistencia en madera compara la tensión de cálculo actuante σ_d con la resistencia de cálculo f_d:

σ_d ≤ f_d

con:

**f_d = k_mod · (f_k · k_h / γ_M) · k_sys**

donde:
- **f_k**: valor característico de la propiedad resistente (percentil 5%, de la tabla de clase resistente, p.ej. EN 338 para madera aserrada, o la norma de GL para laminada encolada).
- **γ_M**: coeficiente parcial de seguridad del material (a verificar valor exacto vigente por tipo de material en la sesión correspondiente — pendiente de confirmar en próximas partes prácticas).
- **k_mod**: factor de modificación por efecto combinado de la duración de la carga y la clase de servicio (humedad). Se determina con la duración de carga de **la acción variable predominante de la combinación** considerada y la clase de servicio del ambiente.
- **k_h**: coeficiente de altura/canto (efecto de tamaño), aplica a f_m,k y f_t,0,k para piezas de canto/sección menor a la de referencia.
- **k_sys**: coeficiente de carga compartida (sistema), >1 cuando varios elementos paralelos comparten y redistribuyen carga (p.ej. viguetas de entrepiso). En el examen EM 2026-03 se indica explícitamente despreciarlo (k_sys=1) para el montante y las diagonales de la cercha.

*(Los valores numéricos exactos de γ_M, k_mod por duración/clase de servicio, k_h y k_sys se completarán y verificarán contra S06E02, S07E01 y S07E04 a medida que se resuelvan las partes prácticas que los requieran.)*

## Combinación de acciones (ELU / accidental) — pendiente de detallar

**Referencia:** S06E02 - Acciones y combinaciones de acciones (a revisar en detalle al resolver la Parte a/b del examen EM 2026-03).

Estructura general esperada (a confirmar coeficientes exactos contra S06E02):
- Combinación fundamental (persistente/transitoria): γ_G·G + γ_Q1·Q1 + Σ γ_Qi·ψ0,i·Qi (con Q1 la variable dominante).
- Combinación accidental (p.ej. incendio): G + ψ1,1·Q1 (o ψ2,1 según el caso) + acción accidental, sin mayorar acciones (coeficientes parciales = 1).

*(Pendiente confirmar exactamente qué ψ corresponde a la acción variable principal en combinación accidental de incendio, y los valores de γ_G, γ_Q usados en la combinación fundamental, contra S06E02.)*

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
