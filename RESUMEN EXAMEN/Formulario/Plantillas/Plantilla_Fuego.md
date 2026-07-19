# Plantilla — Comprobación a fuego (método de la sección eficaz/reducida)

**Cuándo usar:** verificación en situación accidental de incendio, con un tiempo de exposición al fuego exigido t_fi (min). Da la sección remanente y las resistencias de cálculo a usar en cualquier comprobación posterior (flexión, compresión, flexo-compresión...) bajo esa situación accidental.

**Referencias:** S07E08 - Comprobación a fuego (p.25-32, 43-49).

## Secuencia de pasos

1. **Combinación de acciones accidental** (S06E02): Σ G_k,j + A_d + ψ_1,1·Q_k,1 + Σψ_2,i·Q_k,i (sin mayorar acciones). Si el enunciado indica cuál variable es la principal, esa entra con ψ_1 (valor frecuente); las demás con ψ_2 (valor cuasi-permanente).
2. **Resolver la estructura** bajo esa combinación → obtener N_d, M_d, V_d... según lo que haya que verificar.
3. **Velocidad de carbonización nominal β_n** (mm/min): según especie/densidad/producto (tabla EC5 — p.ej. MLE conífera ρ_k≥290 kg/m³ → β_n=0.70 mm/min; ver `TABLAS.md`, completar con más valores a medida que aparezcan en otros exámenes).
4. **Profundidad de carbonización ficticia:** d_char,n = β_n·t_fi.
5. **Profundidad eficaz de carbonización:** d_ef = d_char,n + k_0·d_0, con d_0=7 mm y k_0=1 si t_fi≥20 min (k_0=t_fi/20 si t_fi<20 min).
6. **Sección eficaz:** descontar d_ef de cada cara **expuesta** al fuego (revisar cuántas caras expone el enunciado — 1, 2, 3 o 4 según protección/posición del elemento):
   - b_ef = b − (n.º caras expuestas en el ancho)·d_ef
   - h_ef = h − (n.º caras expuestas en el canto)·d_ef
   - A_ef = b_ef·h_ef ; W_ef = b_ef·h_ef²/6
7. **Resistencias de cálculo en incendio:** f_d,fi = k_mod,fi·k_fi·f_k/γ_M,fi, con:
   - γ_M,fi = 1.00 (siempre)
   - k_mod,fi = 1.00 (método de la sección reducida — el que se está aplicando aquí)
   - k_fi (tabla EC5, en `TABLAS.md`): madera aserrada=1.25, MLE=1.15, tableros=1.15, LVL=1.10.
8. **Tensiones de cálculo** con A_ef/W_ef en vez de A/W: σ_c,0,d=N_d/A_ef, σ_m,d=M_d/W_ef, etc.
9. **Verificación** con la comprobación que corresponda (flexión simple, compresión, flexo-compresión...), comparando σ contra f_d,fi.

## Mini-ejemplo de referencia (verificado — Examen EM 2026-03, Parte b)

Datos: cordón superior GL24h (ρ_k=380 kg/m³), sección 140×300 mm², t_fi=30 min, 4 caras expuestas.

- β_n=0.70 mm/min (MLE conífera, ρ_k>290)
- d_char,n = 0.70·30 = 21 mm
- d_ef = 21 + 1·7 = 28 mm (k_0=1 porque t_fi=30≥20 min)
- b_ef = 140−2·28 = 84 mm ; h_ef = 300−2·28 = 244 mm
- A_ef = 84·244 = 20 496 mm² ; W_ef = 84·244²/6 = 833 504 mm³
- f_c,0,d,fi = f_m,d,fi = 1·1.15·24/1 = 27.60 MPa (GL24h, k_fi=1.15)

(Continúa con la verificación a flexo-compresión en `Plantilla_FlexoCompresion.md` y el desarrollo completo en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte b.)
