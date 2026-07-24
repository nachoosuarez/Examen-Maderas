# Plantilla — Unión tipo clavija con pernos (ecuaciones de Johansen)

**Cuándo usar:** unión mecánica con pernos entre madera-madera o madera-acero, pidiendo la cantidad de conectores necesaria o el coeficiente de verificación de una cantidad dada.

**Referencias:** S09E01 (generalidades), S09E02 - Cálculo de uniones tipo clavija (p.3-39).

## Secuencia de pasos

1. **Identificar la geometría de la unión:** ¿madera-madera o madera-acero? ¿simple o doble cortadura? ¿placas de acero centrales o laterales? Esto determina qué set de ecuaciones de Johansen usar (S09E02 tiene una fórmula distinta para cada combinación — ver `FORMULARIO.md` para el caso doble cortadura/placas laterales, el más frecuente en cerchas).
2. **Directa de diseño N_d** en el elemento, para la combinación que la maximiza (S06E02, igual criterio que en cualquier otra verificación).
3. **Clasificación de la placa** (si es madera-acero): t_placa≤0.5d → delgada; t_placa≥d → gruesa (interpolar en el rango intermedio).
4. **Resistencia al aplastamiento f_h,k** de cada pieza de madera conectada: f_h,0,k=0.082·(1−0.01·d)·ρ_k (d en mm, ρ_k en kg/m³; válido para d≤30mm). Si la carga no es paralela a la fibra, corregir con f_h,α,k=f_h,0,k/(k_90·sen²α+cos²α).
5. **Momento de plastificación del perno:** M_y,Rk=0.3·f_u,k·d^2.6 (f_u,k=resistencia a tracción característica del acero del perno).
6. **Resistencia característica por plano de cortadura F_v,Rk:** aplicar la fórmula de Johansen correspondiente a la geometría (paso 1), tomando el **mínimo** entre el término de aplastamiento puro (0.5·f_h,k·t·d) y el/los término(s) con plastificación del perno. Si el enunciado no dice despreciar el efecto soga, sumar +F_ax,Rk/4 al término de plastificación.
7. **Resistencia de diseño por perno:** N_Rd = n_planos_cortadura·k_mod·F_v,Rk/γ_M (γ_M=1.3 uniones; k_mod según duración de la acción principal de la combinación).
8. **Cantidad de conectores:** n=techo(N_d/N_Rd) — salvo que el enunciado pida considerar el número efectivo de conectores (n_ef<n, por reparto no uniforme entre conectores alineados con la fuerza), en cuyo caso hay que iterar.
9. **Verificar la geometría mínima** (distancias a bordes/testas, espesores mínimos de piezas — S09E02 p.41, `TABLAS.md`) si el enunciado la pide o si hay que proponer la disposición.

## Mini-ejemplo de referencia (verificado — Examen EM 2026-03, Parte c)

Datos: unión de doble cortadura acero-madera-acero (2 placas de acero laterales, madera central), perno d=20 mm, f_u,k=800 MPa, placas de 10 mm (→10/20=0.5, placa delgada), sin efecto soga, sin número efectivo de conectores. Dos elementos distintos conectados con el mismo tipo de perno:

| | Cordón inferior (GL24h, ρ_k=380) | Montante (C14, ρ_k=290) |
|---|---|---|
| N_d | 171.36 kN | 78.47 kN |
| f_h,k=0.082(1−0.2)ρ_k | 24.93 MPa | 19.02 MPa |
| M_y,Rk=0.3·800·20^2.6 | 579 281 N·mm (igual, mismo perno) | 579 281 N·mm |
| F_Rk,1=0.5·f_h,k·140·20 | 34.90 kN | 26.63 kN |
| F_Rk,2=1.15·√(2·M_y,Rk·f_h,k·20) | 27.64 kN | 24.14 kN |
| F_Rk=mín(F_Rk,1,F_Rk,2) | 27.64 kN | 24.14 kN |
| N_Rd=2·0.9·F_Rk/1.3 | 38.27 kN | 33.43 kN |
| n=techo(N_d/N_Rd) | **5 pernos** | **3 pernos** |

(Ver desarrollo completo, incluida una errata detectada en la solución oficial del examen, en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte c.)

## Variante: conector con fuerza resultante a ángulo genérico (unión viga-pilar, piezas de fibra perpendicular)

**Cuándo se presenta:** el conector no recibe una fuerza puramente paralela o perpendicular a la fibra de cada pieza, sino una **resultante** de dos componentes (p.ej. el axil vertical que un pilar transmite a través del conector, más una reacción horizontal que la viga le impone) — típico de una unión en la esquina de un pórtico, donde las piezas conectadas tienen fibras perpendiculares entre sí (viga horizontal, pilar vertical).

**Pasos adicionales/distintos respecto a la secuencia general (pasos 2 y 4 arriba):**
1. Calcular por separado **cada componente** de la fuerza sobre el conector, con el modelo estructural que corresponda (p.ej. método de las fuerzas para un apoyo elástico, S07E02/S20 `RESUMEN_TEORICO.md`).
2. Calcular la **resultante** F_Ed=√(F₁²+F₂²) y su ángulo θ respecto a una dirección de referencia (p.ej. horizontal).
3. Como las fibras de las dos piezas son perpendiculares, el ángulo de F_Ed respecto a la fibra de una pieza (α₁=θ) y respecto a la fibra de la otra (α₂=90°−θ) son **complementarios** — no hace falta recalcular geometría, solo restar de 90°.
4. Calcular f_h,α,k de **cada** pieza con su propio ángulo (Ec. 8.31) y su propio k_90 (Ec. 8.33 — distinto si las piezas son de familias de madera distintas, p.ej. conífera/MLE vs. frondosa).
5. Aplicar Johansen (doble cortadura madera-madera-madera, Ec. 8.7) con esos f_h,1,k/f_h,2,k, **sin** el término +F_ax,Rk/4 si el enunciado pide despreciar el efecto soga.
6. Verificar F_v,Rd (por perno, ×2 si es doble cortadura) ≥ F_Ed (la **resultante**, no cada componente por separado).

### Mini-ejemplo de referencia (verificado — Examen 2025-02, Parte c)

Unión doble cortadura madera-madera-madera: viga GL24h (pieza central, t₂=120mm) entre dos cordones D18 del pilar (piezas laterales, t₁=60mm c/u), perno único d=16mm, f_u,k=800 MPa, efecto soga despreciado (enunciado).

| | Viga (GL24h, ρ_k=385) — pieza central | Cordón pilar (D18, ρ_k=475) — piezas laterales |
|---|---|---|
| Componente de fuerza | H_C=15.00 kN (∥ a su fibra) | N_Ed=46.75 kN (∥ a su fibra) |
| F_Ed resultante | 49.10 kN (igual para ambas piezas, mismo conector) | 49.10 kN |
| Ángulo α respecto a su fibra | 72.21° | 17.79° (=90°−72.21°) |
| f_h,0,k=0.082(1−0.16)ρ_k | 26.52 MPa | 32.72 MPa |
| k_90 | 1.59 (MLE de conífera) | 1.14 (frondosa) |
| f_h,α,k=f_h,0,k/(k_90 sen²α+cos²α) | 17.28 MPa = f_h,2,k | 32.30 MPa = f_h,1,k |
| β=f_h,2,k/f_h,1,k | 0.535 | |
| M_y,Rk=0.3·800·16^2.6 | 324 282 N·mm (igual, mismo perno) | |
| F_v,Rk=mín(g,h,j,k) | **13.79 kN** (gobierna modo j, 1 rótula) | |
| F_v,Rd=2·0.90·F_v,Rk/1.3 (doble cortadura) | **19.09 kN** | |
| η=F_Ed/F_v,Rd | **2.57 (257%) — NO CUMPLE** | |

(Ver desarrollo completo en `resueltos/Examen 2025-02/RESOLUCION.md`, Parte c — incluye el planteo estructural previo para obtener N_Ed y H_C.)
