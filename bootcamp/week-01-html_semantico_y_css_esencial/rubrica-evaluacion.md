# 📊 Rúbrica de Evaluación — Semana 1

**Bootcamp TailwindCSS Zero to Hero** | Semana 1: HTML Semántico y CSS Esencial

---

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## 🧠 Conocimiento (30%)

Evaluación teórica sobre los conceptos de la semana.

| Criterio | Excelente (100%) | Satisfactorio (70%) | Insuficiente (<70%) |
|----------|-----------------|---------------------|---------------------|
| **HTML Semántico** | Identifica y explica correctamente todas las etiquetas semánticas de HTML5 y su propósito | Conoce las principales etiquetas (`header`, `nav`, `main`, `footer`) pero confunde algunas | No distingue etiquetas semánticas de etiquetas genéricas (`div`, `span`) |
| **Box Model** | Explica las 4 capas (content, padding, border, margin), `box-sizing` y margin collapsing | Conoce las 4 capas pero no sabe calcular el tamaño total de un elemento | Confunde padding con margin o no conoce `box-sizing` |
| **Cascade y Especificidad** | Calcula correctamente la especificidad e identifica qué regla CSS prevalece en un conflicto | Sabe que ID > clase > elemento pero no puede calcular con exactitud | No comprende por qué una regla CSS tiene prioridad sobre otra |
| **Unidades CSS** | Explica `px`, `em`, `rem`, `%`, `vh`, `vw` y cuándo usar cada una | Conoce `px` y `rem` pero no domina `em` o las unidades de viewport | Solo conoce `px` o usa todas las unidades indistintamente |
| **Intro Tailwind** | Explica la filosofía utility-first, sus ventajas y diferencias con CSS tradicional | Entiende el concepto general pero no puede argumentar sus ventajas | Desconoce qué es TailwindCSS o confunde su propósito |

---

## 💪 Desempeño (40%)

Evaluación de los ejercicios prácticos realizados en clase.

| Criterio | Excelente (100%) | Satisfactorio (70%) | Insuficiente (<70%) |
|----------|-----------------|---------------------|---------------------|
| **Ejercicio 1: Estructura HTML** | Estructura semántica perfecta, `lang`, `meta`, `alt` en imágenes, roles y `aria-label` correctos | Estructura semántica básica presente, algunos atributos de accesibilidad faltantes | Usa mayormente `div`s sin semántica o falta estructura HTML básica |
| **Ejercicio 2: Box Model** | Controla margin, padding, border con precisión; aplica `box-sizing: border-box` globalmente | Aplica margin y padding correctamente pero tiene errores con `border-box` | No logra controlar el espaciado de los elementos |
| **Ejercicio 3: Cascade** | Identifica y resuelve conflictos de especificidad; evita `!important` | Entiende la especificidad básica (ID > clase > elemento) | No puede predecir qué regla CSS aplicará en un conflicto |
| **Ejercicio 4: Página Personal** | Integra correctamente todos los conceptos; código limpio e indentado | Aplica la mayoría de conceptos pero omite alguno; código leve desorden | Código desordenado o ausencia de conceptos clave de la semana |

---

## 📦 Producto (30%)

Evaluación del proyecto entregable: **Landing Page Estática**.

| Criterio | Excelente (100%) | Satisfactorio (70%) | Insuficiente (<70%) |
|----------|-----------------|---------------------|---------------------|
| **HTML Semántico** | Uso correcto de `header`, `nav`, `main`, `section`, `article`, `footer`; sin `div`s innecesarios | Estructura semántica presente con 1-2 usos incorrectos de etiquetas | Estructura basada en `div`s sin semántica |
| **Accesibilidad** | Todas las imágenes con `alt` descriptivo; navegación por teclado funcional; contraste adecuado | La mayoría de imágenes con `alt`; algunos elementos no navegables por teclado | Imágenes sin `alt`; sin consideración de accesibilidad |
| **CSS y Box Model** | Espaciado consistente; `box-sizing: border-box` aplicado; sin overflow no intencionado | Espaciado funcional; algún overflow menor; `box-sizing` no global | Espaciado inconsistente; elementos desbordados |
| **Código Limpio** | Indentación consistente; comentarios donde es necesario; convenciones seguidas | Indentación mayoritariamente correcta; pocos inconsistencias | Código sin indentación o muy difícil de leer |
| **Diseño Visual** | Diseño cohesivo: colores consistentes, tipografía legible, proporciones correctas | Diseño funcional pero con inconsistencias visuales | Diseño sin coherencia o elementos visualmente rotos |

---

## 📈 Cálculo de Calificación

```
Nota final = (Conocimiento × 30%) + (Desempeño × 40%) + (Producto × 30%)
```

**Ejemplo:**
- Conocimiento: 85/100 → 85 × 0.30 = 25.5
- Desempeño: 75/100 → 75 × 0.40 = 30.0
- Producto: 80/100 → 80 × 0.30 = 24.0
- **Nota final: 79.5/100** ✅ (aprueba — mínimo 70%)

---

## ⚠️ Criterios de No Aprobación

El estudiante **no aprueba** la semana si:

- Calificación en cualquier tipo de evidencia es **menor a 70%**
- No entrega el proyecto dentro del plazo establecido
- El proyecto no corre correctamente en el browser
- Se detecta código copiado sin comprensión demostrable

---

## 🔁 Recuperación

El estudiante que no aprueba puede:

1. Revisar el material de teoría correspondiente
2. Corregir los ejercicios con las observaciones del instructor
3. Re-entregar el proyecto con las mejoras indicadas
4. Presentar una evaluación oral de los conceptos clave

---

_Rúbrica válida para: Bootcamp TailwindCSS · Semana 1 · Versión 1.0_
