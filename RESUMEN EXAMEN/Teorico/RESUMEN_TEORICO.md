# Resumen Teórico — Estructuras de Madera (norma vigente 2025)

Documento vivo, construido a partir de la resolución incremental de exámenes. Cada tema cita la sesión del Teórico-2025 (S##E##) y la norma correspondiente. No se duplican temas: si un tema ya preguntado reaparece en otro examen, se enriquece y se suma a la frecuencia.

## Índice de temas | veces preguntado | exámenes

| Tema | Veces preguntado | Exámenes |
|---|---|---|
| Proceso de obtención de madera aserrada y clasificación visual UNIT 1261 | 1 | EM 2026-03 (P1) |

---

## 1. Proceso de obtención de madera aserrada y clasificación visual UNIT 1261

**Referencias:** S01E03 (contexto nacional), S03E01 (madera aserrada 1), UNIT 1261:2018.

### Contexto forestal nacional
Uruguay depende casi exclusivamente de plantaciones forestales de especies de rápido crecimiento (pino y eucalipto) para su producción de madera estructural, al amparo de la **Ley Forestal N.º 15.939 (1987)**. Más del 70% de las plantaciones tiene certificación FSC/ISO 14001. Especies principales: *E. globulus* (38%), *E. grandis* (24%), *Pinus taeda* (20%), *Pinus elliottii* (5%). Las coníferas (pino taeda/elliottii) son la base de UNIT 1261; el eucalipto grandis tiene su propia norma, UNIT 1262.

### Cadena de producción (tala → pieza clasificada)
1. Silvicultura y tala del rodal (apeo, desrame, trozado).
2. Transporte y recepción / clasificación preliminar de rollizos (*Intake & rough sorting*).
3. Descortezado (*Debarking*).
4. Aserrado longitudinal (*Sawing*), con generación de subproductos (chips, aserrín).
5. Clasificación dimensional y apilado en verde (*Sorting & stacking*).
6. Secado (natural o en cámara) hasta el contenido de humedad objetivo.
7. Escuadrado/cepillado y reclasificación dimensional (*Adjustment & sorting*).
8. **Clasificación estructural visual pieza a pieza según UNIT 1261:2018** (Tabla 1) → asigna calidad **EC1** o **EC0**.
9. Marcado, embalaje, almacenamiento y despacho.

### UNIT 1261:2018 — Tabla 1 (criterios de calidad visual, pino taeda/elliottii)
Ver tabla completa de valores en `RESUMEN EXAMEN/Formulario/TABLAS.md`. Resumen de criterios: diámetro de nudos (cara y canto), presencia de médula (permitida en ambas calidades), desviación de la dirección de fibras, ancho de anillo (sin limitación), fisuras de secado (pasantes/no pasantes), bolsa de resina, madera de reacción, alteraciones biológicas (azulado permitido; hongos de pudrición no permitidos; galerías de insectos <2 mm), deformaciones (curvatura de cara/canto, torcedura, abarquillado), arista faltante.

- **EC1**: calidad superior (límites más estrictos). Vía asignación EN 1912/correlación UNIT, EC1 con f_m,k=15.52 MPa se asigna a la clase resistente **C14** de EN 338:2010 (f_m,k=14 MPa exigido).
- **EC0**: calidad inferior (límites más laxos, p.ej. d≤(2/3)h en nudos de cara vs. d≤(1/4)h en EC1); f_m,k=11.01 MPa.

### Clasificación visual vs. clasificación mecánica (ver también norma de asignación EN 1912, EN 338, EN 14081-1/-2)
- **Visual**: un operario mide/observa singularidades (nudos, desviación de fibra, fisuras, deformaciones, alteraciones biológicas) y las compara contra límites tabulados de una norma de clasificación visual (p.ej. UNIT 1261). Es indirecta: no mide resistencia, sino defectos correlacionados estadísticamente con la resistencia.
- **Mecánica**: se mide de forma no destructiva un parámetro físico correlacionado con la resistencia —típicamente el módulo de elasticidad local, mediante flexión continua bajo un rodillo de carga (*load roller*) que mide la deflexión pieza a pieza (máquinas de clasificación continua), o velocidad de propagación de onda/ultrasonido (E_din = ρ·v²)— y se asigna una clase resistente según los límites de EN 14081-2. Permite mayor rendimiento (aprovechamiento) porque discrimina mejor la resistencia real de cada pieza que la sola inspección visual, aunque requiere calibración estadística (ensayo inicial de tipo) para cada combinación máquina-especie-procedencia.

**Formulario asociado:** fórmula general de verificación de resistencia — ver `FORMULARIO.md` §"Comprobación de resistencia (formato general)".
