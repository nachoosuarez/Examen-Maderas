# Plantilla — Cortante (ELU), a temperatura ambiente y en incendio

**Cuándo usar:** cualquier elemento flectado (viga, correa) al que se pide verificar el esfuerzo cortante. Si además hay entalladura en el apoyo, no usar esta plantilla directamente — ver `FORMULARIO.md` §"Cortante en piezas con entalladuras en los apoyos".

**Referencias:** S07E02 (fórmula base), S07E08 (sección eficaz si es incendio), S06E02 (combinación de acciones).

## Secuencia de pasos

1. **Identificar la combinación de acciones** que corresponde según el enunciado (fundamental, o accidental de incendio).
2. **Obtener V_d** (cortante de diseño) del diagrama de esfuerzos de la estructura, en el punto crítico (habitualmente el apoyo; en piezas biapoyadas con carga uniforme y momento M(0)=M(L)=0, el cortante en ambos apoyos tiene igual magnitud por antisimetría de V(s) respecto del punto medio — no hace falta decidir cuál extremo es más desfavorable).
3. **Sección resistente:**
   - A temperatura ambiente: b, h de la sección bruta (o neta si hay taladros no compensados en el plano de corte).
   - En incendio: sección eficaz reducida (ver `Plantilla_Fuego.md` para el cálculo de b_ef,fi, h_ef,fi según caras expuestas).
4. **Tensión de cálculo (distribución parabólica en sección rectangular):**
   - Temperatura ambiente: τ_d = 1.5·V_d/(b_ef·h), con **b_ef=k_cr·b**, k_cr=0.67 (madera maciza y MLE) — el factor de fisuras reduce el ancho eficaz.
   - Incendio: τ_d = 1.5·V_d/(b_ef,fi·h_ef,fi) — **sin** aplicar además k_cr=0.67 (la sección eficaz de incendio ya es la sección de verificación completa, no se le superpone el factor de fisuras).
5. **Resistencia de cálculo:**
   - Temperatura ambiente: f_v,d = k_mod·f_v,k/γ_M (k_mod según clase de servicio y duración de la acción principal).
   - Incendio: f_v,d,fi = k_mod,fi·k_fi·f_v,k/γ_M,fi, con k_mod,fi=1, γ_M,fi=1, k_fi=1.15 (MLE) ó 1.25 (madera aserrada).
6. **Verificación:** τ_d ≤ f_v,d → coeficiente de verificación = τ_d/f_v,d.

## Mini-ejemplo de referencia — incendio, viga hiperestática con apoyo elástico (verificado — Examen 2025-02, Parte a)

Datos: viga GL24h, sección bruta 120×400 mm², t_fi=30 min, 3 caras expuestas (ambas laterales + canto inferior), V_d=30.69 kN (obtenido resolviendo primero la estructura hiperestática —apoyo elástico en C— con la sección **íntegra**, y solo aplicando la sección reducida al verificar la resistencia, no al calcular los esfuerzos).

- b_ef=120−2×28=**64 mm** ; h_ef=**372 mm** (3 caras expuestas)
- τ_d = 1.5×30 693.1/(64×372) = **1.934 MPa**
- f_v,d,fi = k_mod,fi·k_fi·f_v,k/γ_M,fi = 1×1.15×3.5/1 = **4.025 MPa**
- Verificación: η=1.934/4.025 = **0.480 (48.0%). CUMPLE.**

(Ver desarrollo completo, incluida la resolución de la hiperestática con apoyo elástico, en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte a.)

## Mini-ejemplo de referencia — incendio puro (verificado — Examen 2024-12, Parte c)

Datos: barra AB, GL32h, sección 100×350 mm², expuesta en las 4 caras (ambas caras y ambos cantos), t_fi=30 min, combinación accidental (viento principal ψ₁, SCU concomitante ψ₂), V_d=6.00 kN.

- d_char,n=0.70×30=21 mm; d_ef=21+7=28 mm (k_0=1)
- b_fi=100−2×28=44 mm; h_fi=350−2×28=294 mm
- τ_d = 1.5×6000/(44×294) = **0.696 MPa**
- f_20=k_fi·f_v,k=1.15×3.5=4.025 MPa; f_v,d,fi=1.00×(4.025/1.00)=**4.025 MPa**
- Verificación: η=0.696/4.025 = **0.173 (17.3%). CUMPLE** holgadamente.

(Ver desarrollo completo, con la obtención de V_d desde el pórtico y la justificación de por qué |V(A)|=|V(B)|, en `resueltos/Examen 2024-12/RESOLUCION.md`, Parte c.)
