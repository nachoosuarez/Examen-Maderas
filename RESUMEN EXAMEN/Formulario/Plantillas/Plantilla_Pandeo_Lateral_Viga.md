# Plantilla — Vuelco lateral en vigas flexionadas (pandeo lateral-torsional, k_crit)

**Cuándo usar:** viga/vigueta/correa sometida a **flexión según su eje fuerte** (y) cuando el borde comprimido **no** está garantizado como impedido de desplazarse lateralmente en toda su longitud (si lo está —p.ej. entablonado clavado, o nudos de cercha arriostrados según el enunciado—, k_crit=1 y esta plantilla no hace falta). Si además hay flexión según el eje débil (z) simultánea (flexión esviada, p.ej. correas inclinadas), combinar con la interacción de S07E06 (paso 8).

**Referencias:** S07E05 (k_crit, M_crit de Flint 1950), S07E06 (fórmula combinada con flexión esviada), S02E03 (G≈E_0/16 si G_0,05 no está tabulado).

## Secuencia de pasos

1. **Identificar M_y,d (y M_z,d si hay flexión esviada)** para la combinación de acciones que gobierna (S06E02).
2. **Tensiones de diseño:** σ_m,y,d=M_y,d/W_y (W_y=b·h²/6); si hay flexión esviada, σ_m,z,d=M_z,d/W_z (W_z=h·b²/6).
3. **Resistencias de diseño sin inestabilidad:** f_m,y,d=k_mod·k_sys·(f_m,k·k_h,y/γ_M); análogo f_m,z,d con k_h,z (k_h: factor de altura/canto, EN 338/EN 14080; k_sys=1 salvo carga compartida indicada en el enunciado).
4. **Longitud eficaz de vuelco:** l_ef=L/(k₁·k_ecc), con k₁ de la Tabla B.3 EC5 según la forma de la ley de momentos y las condiciones de apoyo (k₁=1.13 para viga biapoyada, carga uniforme, extremos "fork-supported" — caso habitual de correas/viguetas) y k_ecc=1 si la carga se aplica en el centro de gravedad de la sección.
5. **Tensión crítica de vuelco (sección rectangular, simplificación EC5):**
   σ_m,crit = [π·b²/(4·h·l_ef)]·√(1−0.63·b/h)·E_0,05
6. **Esbeltez relativa a flexión:** λ_rel,m=√(f_m,k/σ_m,crit).
   - Si **λ_rel,m≤0.75** → **k_crit=1** (verificación de vuelco automáticamente satisfecha, ir al paso 8 con k_crit=1).
   - Si no, seguir al paso 7.
7. **Curva de inestabilidad (formato Ayrton-Perry):**
   - θ_twist=L/(1500·h) (imperfección de giro/alabeo).
   - β_θ=θ_twist·(h/b).
   - e=1/400 (madera aserrada) ó 1/1000 (MLE/GL/LVL) (Tabla 8.2, factor de imperfección lateral).
   - β_m=e·(h/b)·(π/2)·√(E_0,k/G_0,k) (si G_0,05 no está tabulado para el material, usar G_0,05≈E_0,05/16, S02E03).
   - φ_m=0.5·[1+β_θ+β_m·(λ_rel,m−0.55)+λ_rel,m²]
   - **k_crit=1/(φ_m+√(φ_m²−λ_rel,m²))**
8. **Verificación:**
   - Sin flexión esviada (N_d=0, M_z,d=0): σ_m,y,d ≤ k_crit·f_m,y,d → coeficiente = σ_m,y,d/(k_crit·f_m,y,d).
   - Con flexión esviada (S07E06, fórmula combinada DIN 1052:2008, k_m=0.7 secciones rectangulares — **no confundir con k_crit**, ver nota de notación abajo), verificar las **dos** combinaciones y quedarse con la peor:
     - σ_m,y,d/(k_crit·f_m,y,d) + k_m·(σ_m,z,d/f_m,z,d) ≤ 1
     - k_m·(σ_m,y,d/f_m,y,d) + σ_m,z,d/f_m,z,d ≤ 1

**Nota de notación (ambigüedad del propio teórico):** S07E05 llama a este coeficiente "k_m" en la derivación (p.11-16) pero "k_crit" en el resumen final (p.33) y en S07E06 (p.16-17) — donde, en la MISMA fórmula combinada, "k_m" se reutiliza con otro significado (el 0.7 de flexión esviada). Usar siempre **k_crit** para vuelco lateral y **k_m/k_red=0.7** solo para la interacción biaxial.

## Mini-ejemplo de referencia (verificado — Examen EM 2025-03, Parte a, correa 60×200mm² C24)

Datos: correa biapoyada L=4.00m, tributaria 1.677m, carga q_d=1.41kN/m² (combinación persistente SCU principal sin viento), α=26.565° (flexión esviada), k_sys=1.1, k_mod=0.80 (C24, CS1, media duración), γ_M=1.3.

- M_y,d=4.230 kN·m (eje fuerte, h=200mm) ; M_z,d=2.115 kN·m (eje débil, b=60mm)
- σ_m,y,d=4.230e6/400000≈10.58 MPa ; σ_m,z,d=2.115e6/120000≈17.63 MPa
- k_h,y=1.0 (h=200mm≥150mm, sin corrección) ; k_h,z≈1.201 (b=60mm<150mm, madera aserrada)
- f_m,y,d=0.80×1.1×(24.0×1.0/1.3)≈16.25 MPa ; f_m,z,d=0.80×1.1×(24.0×1.201/1.3)≈19.51 MPa
- k₁=1.13 (Tabla B.3, caso (g), biapoyada carga uniforme), l_ef=4000/1.13≈3540mm
- E_0,05=7400 MPa (C24); σ_m,crit=[π·60²/(4×200×3540)]·√(1−0.63×60/200)×7400≈26.61 MPa
- λ_rel,m=√(24.0/26.61)≈0.950 (>0.75, sigue el cálculo)
- θ_twist=4000/(1500×200)=0.01333 ; β_θ=0.01333×(200/60)≈0.0444
- e=1/400 (aserrada); β_m=(1/400)×(200/60)×(π/2)×√(7400/462.5)≈0.0524 (G_0,05≈E_0,05/16=462.5 MPa)
- φ_m=0.5×[1+0.0444+0.0524×(0.950−0.55)+0.950²]≈0.984
- **k_crit=1/(0.984+√(0.984²−0.950²))≈0.807**
- Verificación 1: 10.58/(0.807×16.25)+0.7×(17.63/19.51)=0.807+0.633=**1.439**
- Verificación 2: 0.7×(10.58/16.25)+17.63/19.51=0.456+0.904=**1.359**
- **Gobierna Verificación 1 ≈ 1.44 → 144%. NO CUMPLE** (dominado por el eje débil z, no por la inestabilidad en sí).

(Ver desarrollo completo, con la obtención de M_y,d/M_z,d desde la descomposición de cargas, en `resueltos/Examen 2025-03/RESOLUCION.md`, Parte a.)
