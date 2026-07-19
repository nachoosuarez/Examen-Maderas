# Plantilla — Compresión paralela a la fibra con inestabilidad (pandeo flexional, k_c)

**Cuándo usar:** pieza sometida a esfuerzo axil de **compresión** (montante, diagonal, pilar) cuando el enunciado pide considerar los efectos de inestabilidad (o no dice explícitamente que se desprecien).

**Referencias:** S07E01 (fórmula base X_d), S07E04 (k_c).

## Secuencia de pasos

1. **Identificar la directa de diseño N_d** (compresión) para la combinación que la maximiza (ver S06E02: probar cada acción variable como principal, quedarse con la peor).
2. **Tensión de cálculo:** σ_c,0,d = |N_d|/A (A=sección bruta, o neta si hay taladros no compensados).
3. **Buscar valores característicos** de la clase resistente (f_c,0,k, f_m,k, E_0,05) en `TABLAS.md` (EN 338 madera aserrada, o EN 14080 GL).
4. **Resistencia de cálculo sin pandeo:** f_c,0,d = k_sys·k_mod·f_c,0,k/γ_M.
   - γ_M: 1.3 madera aserrada, 1.25 GL (tabla en `TABLAS.md`).
   - k_mod: según clase de servicio y duración de la acción **principal** de la combinación (tabla en `TABLAS.md`).
   - k_sys: 1 salvo que aplique carga compartida y el enunciado no lo excluya.
5. **Esbeltez mecánica:** λ = l_ef/i, con i=radio de giro (i_y=0.289h, i_z=0.289b en sección rectangular b×h) y l_ef=longitud de pandeo (=longitud real si biarticulada sin arriostrar intermedio; verificar arriostramientos del enunciado). Calcular en **ambas direcciones principales** si la esbeltez o las condiciones de apoyo difieren entre ejes.
6. **¿λ_rel≤0.3?** λ_rel = (λ/π)·√(f_c,0,k/E_0,05). Si λ_rel≤0.3 → **k_c=1**, no hace falta más (ir directo al paso 8). Si no, seguir.
7. **Curva de pandeo:**
   - e = 1/400 (madera aserrada) o 1/1000 (MLE/GL/LVL).
   - β_c = e·π·√(3·E_0,05/f_c,0,k)·(f_c,0,k/f_m,k) — ⚠️ el segundo factor (f_c,0,k/f_m,k) **no** lleva raíz.
   - φ_c = 0.5·[1+β_c·(λ_rel−0.3)+λ_rel²]
   - k_c = 1/(φ_c+√(φ_c²−λ_rel²))
8. **Verificación:** σ_c,0,d ≤ k_c·f_c,0,d → coeficiente de verificación = σ_c,0,d/(k_c·f_c,0,d).

## Mini-ejemplo de referencia (verificado — Examen EM 2026-03, Parte a, diagonal BD)

Datos: diagonal C14, sección 140×140 mm², L_pandeo=2052 mm (biarticulada), N_d=−57.50 kN (compresión), k_sys=1, k_mod=0.9 (corta duración), γ_M=1.3.

- σ_c,0,d = 57.50e3/(140·140) = 2.934 MPa
- f_c,0,k=16.0, f_m,k=14.0, E_0,05=4700 MPa (C14)
- f_c,0,d = 1·0.9·16.0/1.3 = 11.08 MPa
- λ = 2052/(140/√12) = 50.77
- λ_rel = (50.77/π)·√(16/4700) = 0.943 (>0.3, sigue el cálculo)
- e=1/400 (aserrada); β_c = (1/400)·π·√(3·4700/16)·(16/14) = 0.2665
- φ_c = 0.5·[1+0.2665·(0.943−0.3)+0.943²] = 1.030
- k_c = 1/(1.030+√(1.030²−0.943²)) = 0.692
- Verificación: 2.934 ≤ 0.692·11.08=7.66 MPa → coeficiente = 2.934/7.66 ≈ **0.38 (38%). CUMPLE.**

(Ver desarrollo completo, con la obtención de N_d desde la estructura, en `resueltos/Examen EM 2026-03/RESOLUCION.md`, Parte a.)
