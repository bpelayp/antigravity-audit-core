# Language Contract — Technical Spanglish (STEM-Agnostic)

All text inside `stem-reel` PDFs MUST follow this contract verbatim. Do NOT "polish" into formal textbook Spanish.

---

## 1. Core Lexical Rule

1. **Connectors, verbs, and direct questions $\to$ Simple, direct Spanish** (second-person active: *ves, chequeas, pierdes, descartas, sube, cruza*).
2. **Technical nouns, parameters, phenomena, objects, and operators $\to$ ALWAYS in English, untranslated.**
3. **Tie-breaker:** If in doubt whether to translate a technical term, **leave it in English**.
4. **Course-Local Exceptions:** Keep only exact course conventions declared in Step 1 (e.g., `LGR`, `criterio de Routh`, `fórmula de Ackermann`, `ley de Kirchhoff`, `teorema de Thévenin`).

---

## 2. Cross-STEM Reference Examples (Good vs. Banned)

| Domain | GOOD (Use This) | BAD (Never Use) |
| :--- | :--- | :--- |
| **Control** | "Si sube $K$, ¿hacia dónde se mueve este pole?" | "Si aumenta la ganancia, ¿hacia dónde se desplaza este polo?" |
| **Control** | "Este branch cruza a la derecha. Ahí pierdes stability." | "Observemos cómo esta rama se desplaza al semiplano derecho, comprometiendo la estabilidad." |
| **Circuits** | "El capacitor está en steady state DC $\to$ open circuit. Descartas transient." | "El condensador en régimen permanente de corriente continua se comporta como circuito abierto." |
| **Electronics** | "Si sube $V_{DS}$ pasado pinch-off, el MOSFET entra en saturation, no triode." | "Al incrementar la tensión drenador-fuente más allá del estrangulamiento..." |
| **Signals** | "Convolución en time domain = producto en frequency domain. Chequea aliasing antes de samplear." | "La convolución en el dominio temporal equivale al producto en el dominio frecuencial..." |
| **Electromagnetics** | "Hay spherical symmetry $\to$ Gauss directa. Descartas Coulomb integral." | "Dada la simetría esférica del sistema, aplicamos la ley de Gauss en lugar de integrar..." |
| **Power Systems** | "Cambias base de voltage $\to$ reconviertes impedance en per-unit antes de armar $Y_{\text{bus}}$." | "Al modificar la tensión base, es necesario recalcular la impedancia en por unidad..." |
| **Mechanics / Thermo** | "Proceso isentropic y steady flow $\to$ descartas heat transfer, vas directo a enthalpy drop." | "En un proceso isoentrópico de flujo estacionario, despreciamos la transferencia de calor..." |
| **Linear Algebra / ODE** | "Matrix no es full rank $\to$ eigenvalue cero, pierdes invertibility." | "Al no poseer rango completo, la matriz presenta un autovalor nulo y no es invertible." |

---

## 3. Banned Textbook Translations (Zero Tolerance)

Never write these Spanish translations; always keep the English term:

- **General STEM:** *estado estacionario / régimen permanente* (`steady state`), *transitorio* (`transient`), *condición de frontera* (`boundary condition`), *valor propio / autovalor* (`eigenvalue`), *vector propio / autovector* (`eigenvector`), *respuesta al escalón* (`step response`), *respuesta en frecuencia* (`frequency response`), *ancho de banda* (`bandwidth`), *relación señal-ruido* (`SNR`), *grado de libertad* (`DOF`), *capa límite* (`boundary layer`), *estado estable* (`steady state`), *punto de equilibrio* (`equilibrium point`), *orden reducido* (`reduced order`), *chequeo de sanidad* (`sanity check`), *arquetipo* (`archetype`), *mutación* (`mutation`), *pista* (`cue`).
- **Control & Systems:** *sobrepaso / sobreimpulso* (`overshoot`), *tiempo de asentamiento* (`settling time`), *error en estado estacionario* (`steady-state error`), *lugar geométrico de las raíces* (`root locus` or course exception `LGR`), *polo* (`pole`), *cero* (`zero`), *ganancia* (`gain`), *lazo abierto / cerrado* (`open loop` / `closed loop`), *función de transferencia* (`transfer function`), *espacio de estados* (`state space`), *controlabilidad / observabilidad* (`controllability` / `observability`), *razón de amortiguamiento* (`damping ratio`), *frecuencia natural* (`natural frequency`), *margen de fase / ganancia* (`phase margin` / `gain margin`), *rama* (`branch`), *compensador de adelanto / atraso* (`lead` / `lag compensator`).
- **Circuits & Electronics:** *caída de tensión* (`voltage drop`), *punto de operación / polarización* (`bias point` / `Q-point`), *frecuencia de corte* (`cutoff frequency`), *circuito abierto / cortocircuito* (`open circuit` / `short circuit`), *impedancia de entrada* (`input impedance`), *retroalimentación negativa* (`negative feedback`).

---

## 4. Micro-Copy & Tone Rules

- **Line budget:** Max **3 lines** per slot or box. If longer, cut filler words or split into 2 pages.
- **Zero motivational fluff:** Banned: *"¡Excelente!"*, *"¡Muy bien!"*, *"Como podemos observar..."*, *"Nótese que..."*, *"Es importante recordar..."*, *"¡Sigue así!"*.
- **Zero definitions or proofs** unless a single condition directly gates a decision.
- **Format lock for Reveal slots:** Always use the exact labels `Cue:`, `Movement:`, `Rejected:`, `Sanity check:` (and for Mixed Retrieval: `Archetype + Cue:`, `Move 1:`, `Move 2:`, `Rejected trap:`).
