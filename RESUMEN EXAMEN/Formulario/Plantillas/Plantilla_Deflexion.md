# Plantilla — Estado Límite de Servicio de deflexiones (flecha)

**Cuándo usar:** se pide calcular una flecha (instantánea, diferida o total/final) y, habitualmente, compararla contra un límite normativo (L/300 apariencia, u otros límites según el elemento — ver `FORMULARIO.md` §"Estado límite de deflexiones").

**Referencias:** S08E01 (fórmulas, k_def, límites), S06E02 (combinaciones — característica/frecuente/cuasi-permanente).

## Secuencia de pasos

1. **Identificar qué flecha se pide:** instantánea (w_inst, bajo una combinación dada, sin diferir), o total/final a largo plazo (w_fin=w_inst+w_creep). El criterio de **apariencia de la obra** (L/300) usa la flecha final bajo la combinación **cuasi-permanente**.
2. **Construir la carga de la combinación pedida** (S06E02): cuasi-permanente → ΣG_k+Σψ₂,i·Q_k,i. Si hay más de una acción variable con distinto ψ₂, sumarlas todas con su propio ψ₂ (no solo la "principal" — a diferencia de las combinaciones ELU, en ELS **todas** las variables presentes entran, ponderadas por su ψ correspondiente).
3. **Determinar si la estructura es isostática o hiperestática:**
   - **Isostática** (p.ej. pórtico triarticulado): usar el **método de la carga unitaria** (trabajo virtual) — aplicar una carga ficticia unitaria en el punto y dirección de interés, obtener los esfuerzos M(s), N(s) reales y m(s), n(s) virtuales en cada barra, e integrar δ=Σ∫[Mm/(EI)+Nn/(EA)]ds.
     - Si la carga unitaria cae **exactamente en una rótula** y no hay otras cargas en las barras que concurren en ella (estado virtual), esas barras quedan como barras de dos fuerzas → m(s)≡0, solo aporta el término axial.
     - Si el punto de interés **no** es la rótula, buscar primero si alguna barra queda "descargada" lateralmente en ambos estados (real y virtual) — si es así, esa barra sigue siendo de dos fuerzas (solo aporta axial, un desplazamiento de cuerpo rígido del extremo de la otra barra) y la barra con el punto de interés se resuelve con la fórmula estándar de viga (biapoyada, en voladizo, etc.) para el término de flexión.
   - **Hiperestática:** usar el método de las fuerzas (ver `FORMULARIO.md` §"Vigas hiperestáticas con apoyo elástico") u otro método de compatibilidad, según el grado de hiperestaticidad.
4. **Propiedades de sección/material para ELS:** usar **E_mean** (no E_0,05 — ese es para ELU/pandeo), I=b·h³/12, A=b·h (o la suma de áreas si es sección compuesta).
5. **Calcular w_inst** con la carga y el método del paso 2-3.
6. **Aplicar k_def** (Tabla 3.2 EC5, función de la Clase de Servicio — `TABLAS.md`): w_creep=w_inst·k_def ; **w_fin=(1+k_def)·w_inst**.
7. **Comparar contra el límite normativo** (p.ej. L/300 para apariencia, CTE) — usar como "L" la **luz del elemento que se está verificando** (no necesariamente la dimensión global de toda la estructura, si el punto de interés pertenece a un tramo/barra con su propia luz).
8. **Coeficiente de verificación** = w_fin/(L/300) (o el límite que corresponda).

## Mini-ejemplo de referencia — carga unitaria en la rótula (verificado — Examen 2024-12, Parte a)

Pórtico triarticulado A-B-C (B=rótula/cumbrera), GL32h, sección 100×350 mm², carga cuasi-permanente simétrica en ambas barras (q_qp=2.64 kN/m), se pide la flecha vertical de B (=la propia rótula).

- Carga unitaria vertical en B → **m(s)≡0** en ambas barras (barras de dos fuerzas, resultado notable) → solo aporta el axil.
- δ_inst(H) = q_qp·L_barra(H)⁴/(2·E·A·H²), con L_barra=√((L/2)²+H²)
- k_def=0.60 (GL, CS1) → δ_total=(1.60)·δ_inst
- Resultado: H≈0.2025 m tal que δ_total=L/300.

(Ver desarrollo completo en `resueltos/Examen 2024-12/RESOLUCION.md`, Parte a; y el concepto general en `RESUMEN EXAMEN/Teorico/RESUMEN_TEORICO.md` tema 27.)

## Mini-ejemplo de referencia — carga unitaria en un punto que NO es la rótula (verificado — Examen 2024-07, Parte b)

Pórtico triarticulado en escuadra A-B-C (pilar AB vertical + viga BC horizontal), GL24h, se pide la flecha vertical del **punto medio de BC** (no la rótula B). Combinación cuasi-permanente sin viento (ψ₂,viento=0) → el pilar AB queda sin carga lateral → **AB es una barra de dos fuerzas** en ambos estados (real y virtual), mientras BC desarrolla flexión propia como viga biapoyada.

- N_AB=2.70 kN (real), n_AB=0.50 kN (virtual, carga unitaria en el punto medio de BC) → δ_axial=N·n·H/(E·A_AB)=**0.029 mm** (desplazamiento rígido de B, casi despreciable)
- δ_bending=5·q_BC,qp·L⁴/(384·E·I_BC)=**2.476 mm** (fórmula estándar de viga biapoyada bajo UDL, término dominante)
- δ_inst=δ_axial+δ_bending=**2.506 mm**
- k_def=2.00 (GL, **CS3** — estructura exterior) → δ_total=(3.00)·δ_inst=**7.517 mm**
- L/300=3000/300=10.0 mm → η=7.517/10.0=**0.752 (75.2%). CUMPLE.**

(Ver desarrollo completo en `resueltos/Examen 2024-07/RESOLUCION.md`, Parte b.)
