# Examen EM 2026-03 — Resolución

Fuente: `Examenes/Examen EM 2026-03 - Letra.pdf` (3 páginas). Existe solución oficial en el repo: `Examenes/Examen EM 2026-03 - Solución.pdf` (se comparará en cada parte donde aplique).

## Datos generales del examen

**Parte teórica** (33 puntos):
1. Proceso de obtención de madera aserrada, desde la tala hasta piezas clasificadas visualmente según UNIT 1261 (7 pts)
2. Diferencias entre clasificación visual y clasificación mecánica (5 pts)
3. Ensayo de flexión en 4 puntos: descripción, objetivo y variantes (5 pts)
4. Verificaciones estructurales necesarias en viguetas de un entrepiso simplemente apoyado (8 pts)
5. Parámetros de la verificación de vibraciones de un entrepiso y medidas de corrección (8 pts)

**Parte práctica** (67 puntos): cubierta cerrada resuelta con pórticos principales tipo cercha, separados 4.00 m entre sí.

### Geometría de la cercha (de la figura, pág. 2 de la letra)

Cercha simétrica, apoyos simples en A (izquierda) y C (derecha), luz total 10.0 m, altura de cumbrera 2.0 m sobre la línea de apoyos:

- A = (0, 0) — apoyo fijo (articulado)
- C = (10.0, 0) — apoyo móvil
- B = (5.0, 0) — nudo central del cordón inferior (a media luz)
- E = (5.0, 2.0) — cumbrera (apex)
- D = (3.5, 1.4) — nudo sobre el cordón superior izquierdo (a 1.5 m horizontales de B)
- F = (6.5, 1.4) — nudo sobre el cordón superior derecho (simétrico de D)

Barras:
- Cordón inferior: A–B–C (horizontal)
- Cordón superior: A–D–E (rafter izquierdo) y E–F–C (rafter derecho), pendiente = 2.0/5.0 → ángulo α = atan(2/5) = 21.80°
- Montante central (pendolón): B–E, vertical, longitud 2.0 m
- Diagonales: D–B (long. 2.052 m) y F–B (simétrica)

Todos los nudos arriostrados lateralmente (Parte a). Separación entre pórticos: 4.00 m.

### Materiales

| Elemento | Material | Clase resistente | Sección |
|---|---|---|---|
| Cordón superior e inferior | Madera laminada encolada (GL), conífera | GL24h | 140×300 mm² |
| Montante central y diagonales | Madera aserrada, conífera | C14 | 140×140 mm² |

### Cargas (sobre la cubierta, en kN/m², según el enunciado se aplican simplificadamente sobre el cordón superior de forma uniformemente distribuida — Parte a)

| Carga | Valor | Tipo / duración | Factores de combinación |
|---|---|---|---|
| Permanente (q_CP) | 2.0 kN/m² | Permanente. **γ_inf = 0.8** (coef. parcial inferior, favorable) | — |
| Sobrecarga de uso (q_SCU) | 1.0 kN/m² | Sobrecarga, origen gravitatorio, **duración media** | ψ₀=0.7, ψ₁=0.5, ψ₂=0.3 |
| Viento, presión (q_W) | 0.9 kN/m² | **Duración corta** | ψ₀=0.4, ψ₁=0.2, ψ₂=0 |

Nota: el enunciado da γ_inf = 0.8 para la carga permanente (coeficiente parcial de seguridad inferior/favorable de S06E02); esto sugiere que la combinación crítica para las verificaciones de compresión en el montante y las diagonales requiere evaluar cuál acción variable es la principal, y que la permanente puede actuar con su valor inferior cuando sea favorable a la combinación considerada. Se retoma en la Parte a.

---

## Parte teórica

### Pregunta 1 (7 puntos)

**Enunciado:** "Describa el proceso de obtención de madera aserrada desde la tala de los árboles hasta la producción de piezas clasificadas visualmente conforme a UNIT 1261."

**Concepto:** la madera aserrada estructural uruguaya proviene casi exclusivamente de plantaciones forestales de rápido crecimiento (pino y eucalipto), consecuencia de la Ley Forestal N.º 15.939 de 1987, que impulsó forestación con especies de rápido crecimiento sobre suelos de prioridad forestal (S01E01 - Introducción; S01E03 - Contexto nacional, p.15-16). Más del 70% de esas plantaciones cuenta con certificación FSC/ISO 14001. Las especies principales para madera aserrada estructural son *Pinus taeda* y *Pinus elliottii* (coníferas de rápido crecimiento), que son justamente las especies cubiertas por la norma UNIT 1261.

**Desarrollo — Etapas del proceso** (S03E01 - Madera aserrada 1, p.3, diagrama de proceso industrial; S01E03 contexto nacional):

1. **Silvicultura y tala (cosecha forestal):** manejo del rodal (raleos, podas) durante el turno de crecimiento y corta final (tala) de los árboles en el monte. Los rollizos se apean, desraman y trozan a las longitudes comerciales requeridas por el aserradero.
2. **Transporte y recepción (*Intake & rough sorting*):** los rollizos se transportan al aserradero y se clasifican preliminarmente por diámetro y calidad (rectitud, presencia de nudos gruesos, curvatura) antes de ingresar a la línea de proceso.
3. **Descortezado (*Debarking*):** se retira la corteza del rollizo mediante descortezadoras rotativas o de cuchillas; la corteza retirada se reutiliza como biomasa/subproducto.
4. **Aserrado (*Sawing*):** el rollizo descortezado se sierra longitudinalmente (sierras principales, tipo sinfín o de cinta, y reaserradoras) obteniendo tablas/tablones según el patrón de corte del aserradero; se generan subproductos (chips, aserrín) que se valorizan (celulosa, tableros, energía).
5. **Clasificación y apilado (*Sorting & stacking*):** las piezas verdes (con alto contenido de humedad) se clasifican por dimensión y se apilan con separadores para permitir la circulación de aire.
6. **Secado (*Drying*):** secado natural (al aire) y/o artificial en cámaras (secaderos) hasta alcanzar el contenido de humedad objetivo (compatible con la clase de servicio de uso final), reduciendo el riesgo de deformaciones, fisuras de secado y ataques biológicos.
7. **Escuadrado y reclasificación dimensional (*Adjustment & sorting*):** cepillado/escuadrado de las piezas secas a las dimensiones finales (canteado, cepillado) y reclasificación por dimensiones.
8. **Clasificación estructural visual (UNIT 1261:2018):** sobre la pieza ya seca y escuadrada se realiza la clasificación resistente visual pieza por pieza, verificando los criterios de calidad de la Tabla 1 de UNIT 1261:2018 (diámetro de nudos en cara y canto, desviación de fibra, fisuras/rajaduras, deformaciones —curvatura, torcedura, alabeo—, arista faltante, alteraciones biológicas, bolsas de resina, etc.), asignando cada pieza a la calidad visual **EC1** (más exigente) o **EC0** (S03E01, p.9-24 y p.45-46). Mediante la norma de asignación EN 1912 (equivalente a la correlación aplicada en el marco UNIT/CETEMAS: S03E01 p.66-67), la calidad EC1 se corresponde con la clase resistente **C14** para pino taeda/elliotti de procedencia uruguaya (con f_m,k=15.52 MPa medido ≥ f_m,k=14 MPa exigido por EN 338 para C14), que es la clase usada, por ejemplo, en el montante y las diagonales de la cercha de la Parte práctica de este examen.
9. **Marcado, embalaje y despacho (*Wrapping & packaging, Storage, Loading for delivery*):** las piezas clasificadas se marcan con la clase resistente/calidad visual asignada (marcado CE o nacional según corresponda), se empaquetan, almacenan y se despachan (camión, tren o barco) al mercado.

**Criterios de calidad de UNIT 1261:2018 (Tabla 1)** aplicados en el paso 8 — se transcriben a `RESUMEN EXAMEN/Formulario/TABLAS.md` para referencia rápida en el examen; incluyen, entre otros: diámetro de nudos d≤(1/4)h en cara para EC1 y d≤(2/3)h para EC0; desviación de fibra ≤1:8 (12.5%) para EC1 y ≤1:6 (16.7%) para EC0; fisuras de secado pasantes ≤0.75 m o ≤(1/4)L; deformaciones (curvatura de cara/canto ≤8 mm para EC1 y ≤16 mm para EC0, torcedura ≤1 mm/25mm de h para EC1 y ≤2mm/25mm de h para EC0); alteraciones biológicas: hongos de pudrición no permitidos, galerías de insectos con diámetro de orificio <2 mm.

**Comparación con solución oficial:** la solución oficial en PDF (`Examen EM 2026-03 - Solución.pdf`) no incluye desarrollo de la parte teórica (contiene solo la resolución numérica de la parte práctica), por lo que no hay contraste directo disponible para esta pregunta.

**Referencias:** S01E01 - Introducción; S01E03 - Contexto nacional (p.15-16, Ley Forestal 15.939/1987); S03E01 - Madera aserrada 1 (p.3 proceso industrial, p.9-24 singularidades/criterios visuales, p.45-46 Tabla 1 UNIT 1261:2018, p.66-67 Tabla A.1 y asignación a clase resistente EN 338); UNIT 1261:2018 "Madera aserrada de uso estructural. Clasificación visual. Madera de pino taeda y pino elliottii".

---

*(Próximas preguntas y partes se agregarán en corridas sucesivas.)*
