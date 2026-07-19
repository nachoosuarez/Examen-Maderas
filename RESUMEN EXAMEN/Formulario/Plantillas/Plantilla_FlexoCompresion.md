# Plantilla — Flexo-compresión (combinación de esfuerzos, sin inestabilidad)

**Cuándo usar:** pieza sometida **simultáneamente** a compresión axil y flexión (p.ej. cordón de cercha que recibe carga transversal directa además de la compresión de la triangulación; pilar con excentricidad de carga). Usar esta plantilla cuando el enunciado indica **no considerar** los efectos de inestabilidad (pandeo/vuelco lateral); si hay que considerarlos, sustituir f_c,0,d → k_c·f_c,0,d y f_m,y,d → k_crit·f_m,y,d (ver `FORMULARIO.md`).

**Referencias:** S07E06 (fórmula), S06E02 (combinación de acciones).

## Secuencia de pasos

1. **Identificar la combinación de acciones** que corresponde según el enunciado (fundamental, o accidental si es una comprobación a fuego — en ese caso, ver primero `Plantilla_Fuego.md` para la sección/resistencias reducidas).
2. **Obtener N_d (axil) y M_d (momento)** de los diagramas de solicitaciones de la estructura para esa combinación. Si el enunciado indica tomar el máximo de cada uno aunque no coincidan en el mismo punto (verificación conservadora), hacerlo así.
3. **Tensiones de cálculo:** σ_c,0,d = |N_d|/A ; σ_m,d = M_d/W (W=b·h²/6 en sección rectangular, eje fuerte).
4. **Resistencias de cálculo:** f_c,0,d y f_m,d con la fórmula general (k_mod de la duración de la acción principal; γ_M según el material; k_h en f_m,d si aplica). Si es situación de incendio: usar f_c,0,d,fi=k_mod,fi·k_fi·f_c,0,k/γ_M,fi y f_m,d,fi=k_mod,fi·k_fi·f_m,k/γ_M,fi (ver `Plantilla_Fuego.md`), y A, W de la **sección eficaz** reducida.
5. **Verificación:** (σ_c,0,d/f_c,0,d)^p + σ_m,d/f_m,d ≤ 1, con **p=2 para sección rectangular** (p=1 para otras formas, p.ej. circular). Si hay dos planos de flexión (M_y y M_z), agregar el término cruzado con k_red=0.7 (sección rectangular) — ver fórmula completa en `FORMULARIO.md`.
6. El **coeficiente de verificación final** es directamente el valor de la suma (≤1 → cumple).

## Mini-ejemplo de referencia (verificado — Examen EM 2026-03, Parte b, cordón superior, situación de incendio)

Datos: cordón superior GL24h, sección 140×300 mm², combinación accidental de incendio (SCU principal, t_fi=30 min, 4 caras expuestas), N_d=−101.25 kN, M_d=16.49 kN·m.

- Sección eficaz (ver `Plantilla_Fuego.md`): b_ef=84 mm, h_ef=244 mm, A_ef=20 496 mm², W_ef=833 504 mm³.
- σ_c,0,d = 101.25e3/20496 = 4.94 MPa ; σ_m,d = 16.49e6/833504 = 19.78 MPa
- f_c,0,d,fi = f_m,d,fi = 1·1.15·24/1 = 27.60 MPa (k_fi=1.15 GL, k_mod,fi=1, γ_M,fi=1)
- Verificación: (4.94/27.60)² + 19.78/27.60 = 0.179 + 0.717 = **0.749 (75%). CUMPLE.**

(Ver desarrollo completo, con la obtención de N_d/M_d y la sección eficaz, en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte b.)
