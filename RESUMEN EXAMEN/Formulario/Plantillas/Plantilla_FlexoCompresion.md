# Plantilla — Flexo-compresión (combinación de esfuerzos, con y sin inestabilidad)

**Cuándo usar:** pieza sometida **simultáneamente** a compresión axil y flexión (p.ej. cordón de cercha que recibe carga transversal directa además de la compresión de la triangulación; pilar con excentricidad de carga; barra de pórtico que recibe axil por efecto pórtico y flexión propia por carga transversal).

**Referencias:** S07E06 (fórmula), S06E02 (combinación de acciones), S07E04 (k_c), S07E05 (k_crit).

## Caso SIN inestabilidad (enunciado indica explícitamente no considerar pandeo/vuelco)

1. **Identificar la combinación de acciones** que corresponde según el enunciado (fundamental, o accidental si es una comprobación a fuego — en ese caso, ver primero `Plantilla_Fuego.md` para la sección/resistencias reducidas).
2. **Obtener N_d (axil) y M_d (momento)** de los diagramas de solicitaciones de la estructura para esa combinación. Si el enunciado indica tomar el máximo de cada uno aunque no coincidan en el mismo punto (verificación conservadora), hacerlo así.
3. **Tensiones de cálculo:** σ_c,0,d = |N_d|/A ; σ_m,d = M_d/W (W=b·h²/6 en sección rectangular, eje fuerte).
4. **Resistencias de cálculo:** f_c,0,d y f_m,d con la fórmula general (k_mod de la duración de la acción principal; γ_M según el material; k_h en f_m,d si aplica). Si es situación de incendio: usar f_c,0,d,fi=k_mod,fi·k_fi·f_c,0,k/γ_M,fi y f_m,d,fi=k_mod,fi·k_fi·f_m,k/γ_M,fi (ver `Plantilla_Fuego.md`), y A, W de la **sección eficaz** reducida.
5. **Verificación:** (σ_c,0,d/f_c,0,d)^p + σ_m,d/f_m,d ≤ 1, con **p=2 para sección rectangular** (p=1 para otras formas, p.ej. circular). Si hay dos planos de flexión (M_y y M_z), agregar el término cruzado con k_red=0.7 (sección rectangular) — ver fórmula completa en `FORMULARIO.md`.
6. El **coeficiente de verificación final** es directamente el valor de la suma (≤1 → cumple).

## Caso CON inestabilidad (pandeo flexional y/o vuelco lateral — el más habitual si el enunciado no dice lo contrario)

1. Pasos 1-2 iguales al caso sin inestabilidad (combinación de acciones, N_d y M_y,d).
2. **Comprobar el arriostramiento del enunciado** para decidir qué inestabilidades verificar:
   - Si está arriostrada **frente a pandeo lateral torsional en todo el largo** → k_crit=1 (no hay vuelco) y tampoco pandeo flexional fuera del plano (eje z, la misma restricción lateral lo impide) → **solo falta k_c,y** (pandeo en el plano de la flexión).
   - Si NO está arriostrada → verificar además k_c,z (`Plantilla_Pandeo_Pilar.md`) y k_crit (`Plantilla_Pandeo_Lateral_Viga.md`), y usar el menor de los k_c en cada eje.
3. **k_c,y** — mismo procedimiento que `Plantilla_Pandeo_Pilar.md` (λ_y=l_ef/i_y, i_y=0.289h, λ_rel,y, β_c, φ_c, k_c,y), con l_ef=longitud entre puntos fijos **en el plano de la flexión** (no necesariamente arriostrada aunque sí lo esté frente a vuelco lateral — son inestabilidades distintas).
4. Si es situación de incendio: k_c,y y k_crit se calculan con el radio de giro de la **sección eficaz** (i_ef=0.289·h_ef) pero con los valores **característicos sin reducir** (f_c,0,k, E_0,05 — el método de sección eficaz asume que la madera no carbonizada conserva sus propiedades íntegras); l_ef no cambia por el incendio.
5. **Tensiones y resistencias de cálculo:** igual que el caso sin inestabilidad (paso 3-4 arriba), sobre A_ef/W_ef si es incendio.
6. **Verificación (S07E06, DIN 1052:2008):**

   σ_c,0,d/(k_c,y·f_c,0,d) + σ_m,y,d/(k_crit·f_m,y,d) + k_m·(σ_m,z,d/f_m,z,d) ≤ 1

   (el tercer término se omite si no hay M_z, caso habitual de flexión en un solo plano).

## Mini-ejemplo de referencia — SIN inestabilidad (verificado — Examen EM 2026-03, Parte b, cordón superior, situación de incendio)

Datos: cordón superior GL24h, sección 140×300 mm², combinación accidental de incendio (SCU principal, t_fi=30 min, 4 caras expuestas), N_d=−101.25 kN, M_d=16.49 kN·m.

- Sección eficaz (ver `Plantilla_Fuego.md`): b_ef=84 mm, h_ef=244 mm, A_ef=20 496 mm², W_ef=833 504 mm³.
- σ_c,0,d = 101.25e3/20496 = 4.94 MPa ; σ_m,d = 16.49e6/833504 = 19.78 MPa
- f_c,0,d,fi = f_m,d,fi = 1·1.15·24/1 = 27.60 MPa (k_fi=1.15 GL, k_mod,fi=1, γ_M,fi=1)
- Verificación: (4.94/27.60)² + 19.78/27.60 = 0.179 + 0.717 = **0.749 (75%). CUMPLE.**

(Ver desarrollo completo, con la obtención de N_d/M_d y la sección eficaz, en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte b.)

## Mini-ejemplo de referencia — CON inestabilidad + incendio combinados (verificado — Examen 2024-07, Parte a, viga BC de pórtico)

Datos: viga BC (pórtico), GL24h, sección 100×200 mm², arriostrada frente a pandeo lateral torsional en todo el largo (→ k_crit=1, sin k_c,z), combinación accidental de incendio (viento principal ψ₁, SCU concomitante ψ₂, t_fi=30 min, 3 caras expuestas —ambas laterales + canto inferior—), N_d=5.00 kN (compresión), M_y,d=2.025 kN·m, l_ef=3000 mm (biarticulada, sin arriostramiento en el plano de la flexión).

- Sección eficaz: d_ef=28 mm → b_ef=44 mm (2 caras), h_ef=172 mm (1 cara) → A_ef=7568 mm², W_ef=216 949 mm³.
- f_c,0,d,fi = f_m,d,fi = 1·1.15·24/1 = 27.60 MPa (mismo k_fi=1.15, GL)
- i_y=0.289×172=49.71 mm ; λ_y=3000/49.71=60.35 ; λ_rel,y=(60.35/π)·√(24/9600)=0.9605 (con f_c,0,k, E_0,05 **sin reducir**, GL24h)
- e=1/1000 (MLE); β_c=0.1088; φ_c=0.9973; **k_c,y=0.7903**
- σ_c,0,d=5000/7568=0.661 MPa ; σ_m,y,d=2 025 000/216 949=9.334 MPa
- Verificación (k_crit=1, sin M_z): 0.661/(0.7903×27.60) + 9.334/(1×27.60) = 0.030+0.338 = **0.369 (37%). CUMPLE.**

(Ver desarrollo completo, con la obtención de N_d/M_y,d desde el pórtico, en `resueltos/Examen 2024-07/RESOLUCION.md`, Parte a.)

## Mini-ejemplo de referencia (verificado — Examen EM 2026-03, Parte b, cordón superior, situación de incendio)

Datos: cordón superior GL24h, sección 140×300 mm², combinación accidental de incendio (SCU principal, t_fi=30 min, 4 caras expuestas), N_d=−101.25 kN, M_d=16.49 kN·m.

- Sección eficaz (ver `Plantilla_Fuego.md`): b_ef=84 mm, h_ef=244 mm, A_ef=20 496 mm², W_ef=833 504 mm³.
- σ_c,0,d = 101.25e3/20496 = 4.94 MPa ; σ_m,d = 16.49e6/833504 = 19.78 MPa
- f_c,0,d,fi = f_m,d,fi = 1·1.15·24/1 = 27.60 MPa (k_fi=1.15 GL, k_mod,fi=1, γ_M,fi=1)
- Verificación: (4.94/27.60)² + 19.78/27.60 = 0.179 + 0.717 = **0.749 (75%). CUMPLE.**

(Ver desarrollo completo, con la obtención de N_d/M_d y la sección eficaz, en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte b.)
