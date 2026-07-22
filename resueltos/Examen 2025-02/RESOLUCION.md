# Examen 2025-02 — Resolución

Fuente: `Examenes/Examen-2025-02-Letra.pdf` (3 páginas). No hay solución oficial en el repo para este examen (no existe archivo "Solución" asociado) — no se dispone de contraste directo para ninguna parte.

## Datos generales del examen

**Parte teórica** (35 puntos):
1. Diferencias visibles conífera/frondosa: en el árbol, a nivel macroscópico y microscópico (7 pts)
2. Evaluación de la durabilidad natural y tratamientos protectores para clases de uso 3.1+ (12 pts)
3. Parámetros de las ecuaciones de Johansen y el efecto soga (8 pts)
4. Modos de falla de una unión a corte doble madera-madera-madera con un perno (8 pts)

**Parte práctica** (65 puntos): pórtico plano formado por una viga AB (madera laminada encolada de conífera, GL24h, sección 120×400 mm²) y un pilar doble CD (madera aserrada de frondosa, D18, sección compuesta 2×(60×200) mm², cordones separados 120 mm, separadores con pernos cada 625 mm — sección total inscripta en un rectángulo de 240×200 mm²).

### Esquema estructural (de la figura, pág. 3 de la letra)

- **A** (extremo izquierdo de la viga): apoyo **fijo/articulado** (restringe horizontal y vertical).
- **B** (extremo derecho de la viga): apoyo **móvil/rodillo** (restringe solo vertical).
- **C**: punto sobre la viga AB, a 1.50 m de A (y, por simetría de la figura, a 1.50 m de B — luz total A–B = 3.00 m), donde la cabeza del pilar doble CD se conecta a la viga mediante un **único perno de 16 mm de diámetro** (f_u,k=800 MPa) mostrado en el detalle "ALZADO UNIÓN / PLANTA UNIÓN". Esta unión presenta una **holgura vertical de 0.5 mm**: la viga puede descender hasta 0.5 mm en C sin transmitir esfuerzo al pilar (el pilar no colabora, la viga se comporta como biapoyada A-B); superada esa holgura, el perno empieza a tomar esfuerzo y la estructura pasa a comportarse como **hiperestática** (viga apoyada en A, B y, adicionalmente, sobre el pilar en C).
- **D** (pie del pilar CD): apoyo fijo/articulado en el terreno.
- Altura del pilar C–D: **2.50 m**.

### Cargas

| Carga | Valor | Aplicación | Tipo/duración | Factores de combinación |
|---|---|---|---|---|
| Permanente (q_PP) | 40 kN/m | Distribuida sobre toda la viga AB | Permanente, **γ_inf=0.8** | — |
| Sobrecarga de uso (P_SCU) | 20 kN | Puntual sobre la viga, en C | Media duración | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento (q_v) | 8 kN/m | Distribuida sobre el pilar CD, horizontal | Corta duración | ψ₀=0.6, ψ₁=0.2, ψ₂=0 |

Se desprecia el peso propio de la estructura. Estructura protegida al interior (**Clase de Servicio 1**).

**Nota sobre la holgura y las combinaciones pedidas:** las tres partes prácticas (a, b, c) piden combinaciones cuya acción variable principal es, en dos casos, la sobrecarga de uso (Partes a y b) — que actúa precisamente en el punto C, sobre la viga, en el sentido de cerrar la holgura — y en un caso (Parte c) el viento como principal minimizando las cargas gravitatorias. Corresponde, en cada parte, determinar si la carga vertical neta en C (permanente + sobrecarga, con sus coeficientes de la combinación en cuestión) supera el umbral que cierra la holgura de 0.5 mm y activa el comportamiento hiperestático del pilar, o si —como en la Parte c, que minimiza las cargas gravitatorias— el pilar permanece descargado y la viga se comporta como biapoyada simple A-B. Este análisis se retoma en el desarrollo de cada parte práctica.

---

## Parte teórica

### Pregunta 1 (7 puntos)

**Enunciado:** "Antes de que un experto identifique la especie, se desea determinar si se trata de una conífera o una frondosa. ¿Cuáles son las principales diferencias visibles en el árbol? ¿Y a nivel macroscópico y microscópico?"

**Concepto:** coníferas (gimnospermas, *softwood*) y frondosas (angiospermas, *hardwood*) son los dos grandes grupos botánicos de especies madereras (de ~16 000 especies madereras conocidas, ~2000 comerciales: ~500 coníferas y ~1500 frondosas — boreales, australes y tropicales, S02E01 p.4). La distinción puede hacerse en tres niveles de observación crecientes en detalle, sin necesidad de identificar la especie: en el árbol en pie, en la sección de madera a simple vista/lupa (macroscópico), y al microscopio (microscópico).

**Desarrollo:**

**1) Diferencias visibles en el árbol (en pie, sin cortar)** (S02E01 p.5-8):
- **Hojas:** coníferas presentan hojas **aciculares** (acículas, lineales, tipo "aguja"), generalmente perennes; frondosas presentan **hojas anchas** (laminares), típicamente caducas (se pierden estacionalmente) — de ahí el nombre inglés *deciduous* para frondosas.
- **Órganos reproductivos/semillas:** coníferas son gimnospermas, con semillas desnudas agrupadas en **piñas o conos**; frondosas son angiospermas, con **flores, frutos y semillas** (semilla protegida dentro del fruto).
- **Presencia de resina:** muchas coníferas (p.ej. género *Pinus*) presentan **madera con resina** (canales resiníferos, detectable incluso en el árbol en pie por exudación); las frondosas, en general, son **sin resina** (S02E01 p.8).

**2) Diferencias a nivel macroscópico (sección de madera, a simple vista o lupa)** (S02E01 p.42-47):
- **Anillos de crecimiento — presencia/ausencia de poros (vasos) visibles:** las coníferas no poseen vasos (su tejido es más homogéneo, ver estructura microscópica abajo), por lo que el anillo de crecimiento se percibe solo por el contraste de densidad entre madera de primavera (más clara) y madera de verano (más oscura), con transición **gradual**. Las frondosas sí poseen vasos, visibles a simple vista como poros — según su distribución dentro del anillo se clasifican en:
  - **Anillo poroso:** concentración de vasos de gran diámetro en la madera de primavera (transición abrupta primavera→verano); a mayor anchura del anillo, **mayor** densidad (más proporción de madera de verano, de espesor de pared variable pero mayor densidad relativa).
  - **Anillo difuso:** vasos distribuidos de forma más uniforme en todo el anillo, sin concentración marcada (p.ej. *Eucalyptus globulus*), transición menos marcada entre primavera y verano.
  
  En contraste, en **coníferas** a mayor anchura del anillo de crecimiento, **menor** densidad (mayor proporción relativa de madera de primavera, de pared delgada) — relación de densidad-anchura de anillo **opuesta** a la de las frondosas de anillo poroso.
- **Canales resiníferos:** visibles macroscópicamente en coníferas resinosas (*Pinus*), longitudinales y radiales; ausentes en frondosas.
- **Radios leñosos:** presentes en ambos grupos, pero relativamente más conspicuos en el corte radial de muchas frondosas (p.ej. *Quercus*, robles, con radios anchos característicos) que en la mayoría de las coníferas.

**3) Diferencias a nivel microscópico** (S02E01 p.64-69; ver tema 12 de `RESUMEN_TEORICO.md` para el desarrollo completo de coníferas):
- **Coníferas:** estructura celular **homogénea y simple** — un único tipo celular, la **traqueida** (90-95% del volumen), cumple **ambas** funciones estructurales, sostén **y** conducción de savia, orientada longitudinalmente; se diferencia en traqueidas de madera de primavera (pared delgada, lumen amplio, función conductora) y de madera de verano (pared gruesa, lumen reducido, función de sostén) dentro de cada anillo. El 5-10% restante son **radios leñosos** (traqueidas/parénquima orientado radialmente, función de almacenamiento y de trabazón entre traqueidas longitudinales), y en el género *Pinus* existen además **canales resiníferos** (longitudinales y radiales).
- **Frondosas:** estructura celular **heterogénea y compleja** — a diferencia de las coníferas, las funciones de sostén y conducción están **separadas en dos tipos celulares distintos**: **fibras** (paredes gruesas, lumen reducido, función de sostén mecánico) y **vasos o tráqueas** (elementos de gran diámetro, dispuestos longitudinalmente y comunicados entre sí en toda la altura del árbol, función exclusiva de conducción de savia — son los poros visibles macroscópicamente). También poseen radios leñosos (más desarrollados que en coníferas) y parénquima axial de almacenamiento.
- **Consecuencia para la anisotropía:** en ambos casos, la orientación predominantemente longitudinal de los elementos celulares (traqueidas en coníferas, fibras+vasos en frondosas) es la causa microscópica de que E_L≫E_R>E_T en la madera (comportamiento ortótropo, ver tema 12/13 de `RESUMEN_TEORICO.md`), pero la mayor complejidad/heterogeneidad celular de las frondosas explica por qué su estructura microscópica es más variable entre especies que la de las coníferas.

**Tabla resumen:**

| Nivel | Conífera (gimnosperma, *softwood*) | Frondosa (angiosperma, *hardwood*) |
|---|---|---|
| En el árbol — hojas | Acículas (lineales) | Hojas anchas (laminares) |
| En el árbol — semillas | Piñas/conos (semilla desnuda) | Flores, frutos y semillas |
| En el árbol — resina | Con resina (frecuente, p.ej. *Pinus*) | Sin resina (en general) |
| Macroscópico — vasos/poros | Ausentes (sin vasos) | Presentes (poros visibles), anillo poroso o difuso |
| Macroscópico — densidad vs. anchura de anillo | A mayor anchura, menor densidad | A mayor anchura, mayor densidad (anillo poroso) |
| Macroscópico — canales resiníferos | Presentes en especies resinosas | Ausentes |
| Microscópico — función longitudinal | Traqueidas (90-95%): sostén **y** conducción | Fibras (sostén) y vasos (conducción) **separados** |
| Microscópico — heterogeneidad | Estructura homogénea y simple | Estructura heterogénea y compleja |

**Comparación con solución oficial:** no hay solución oficial disponible en el repo para este examen.

**Referencias:** S02E01 - Anatomía y especies (p.4-8 especies y diferencias visibles en el árbol; p.42-47 anillos de crecimiento y estructura macroscópica; p.64-69 estructura microscópica); S01E03 - Contexto nacional (especies principales explotadas en Uruguay); `RESUMEN_TEORICO.md` §12 (estructura microscópica/sub-microscópica y constantes elásticas ortótropas, desarrollo previo centrado en coníferas).

---
