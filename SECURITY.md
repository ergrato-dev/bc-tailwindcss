# 🔒 Política de Seguridad

## Versiones Soportadas

| Versión | Soportada |
| ------- | --------- |
| main    | ✅        |

---

## Reportar una Vulnerabilidad

La seguridad de este proyecto es importante para nosotros. Si encuentras un problema de seguridad (por ejemplo, contenido malicioso en el material educativo, scripts dañinos en código de ejemplo, o vulnerabilidades en las instrucciones de configuración de Vite/TailwindCSS), te pedimos que lo reportes de manera responsable.

### ⚠️ NO hacer público el reporte

Por favor, **NO** abras un issue público para reportar vulnerabilidades de seguridad.

### 📧 Cómo Reportar

1. **Abre un Security Advisory privado** en GitHub:
   - Ve a la pestaña **"Security"** del repositorio
   - Haz clic en **"Report a vulnerability"**
   - Completa el formulario con los detalles

2. **Incluye en tu reporte**:
   - Descripción detallada del problema
   - Archivo(s) afectado(s) y número de línea si aplica
   - Impacto potencial para los estudiantes o el proyecto
   - Sugerencias de solución (si las tienes)

### ⏱️ Tiempo de Respuesta

- **Confirmación inicial**: 48 horas
- **Evaluación**: 7 días
- **Resolución**: Dependiendo de la severidad

### 🎁 Reconocimiento

Agradecemos a todos los que reportan vulnerabilidades de manera responsable. Tu nombre será incluido en nuestros agradecimientos (si lo deseas).

---

## Mejores Prácticas en el Material Educativo

Este bootcamp enseña las siguientes prácticas de seguridad web:

### Prevención de XSS en Contenido HTML

```html
<!-- ✅ Usar textContent en lugar de innerHTML cuando el contenido viene de usuarios -->
<!-- Este concepto se enseña como introducción al pensamiento de seguridad -->

<!-- ✅ Escapar caracteres especiales en atributos -->
<img src="foto.jpg" alt="Descripción segura sin &lt;script&gt;" />
```

### Atributos de Seguridad en Links

```html
<!-- ✅ Usar rel="noopener noreferrer" en links externos con target="_blank" -->
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  Recurso externo
</a>
```

### Validación de Formularios HTML

```html
<!-- ✅ Usar atributos de validación nativos -->
<input
  type="email"
  name="email"
  required
  maxlength="254"
  pattern="[^@]+@[^@]+\.[^@]+"
  autocomplete="email"
/>

<!-- ❌ Jamás confiar solo en validación del lado del cliente -->
<!-- Siempre validar en el servidor también -->
```

### Privacidad en Formularios

```html
<!-- ✅ Usar autocomplete correctamente para no exponer datos sensibles -->
<input type="password" name="password" autocomplete="current-password" />

<!-- ✅ No usar autocomplete="off" indiscriminadamente (mala práctica de UX) -->
```

---

## Dependencias

A diferencia de un proyecto de producción, este repositorio no versiona `package.json` ni lockfiles propios — el contenido enseña a los estudiantes a crear sus propios proyectos de práctica con Vite + TailwindCSS (`pnpm create vite@latest`, `pnpm add -D tailwindcss @tailwindcss/vite`) en su copia local.

Recomendaciones de seguridad para los proyectos de práctica de los estudiantes:

- Usar **`pnpm audit`** periódicamente para detectar vulnerabilidades conocidas en las dependencias instaladas.
- Mantener `pnpm-lock.yaml` versionado en los proyectos propios para builds reproducibles.
- No usar `npm`/`npx` (política del bootcamp) — `pnpm` resuelve dependencias de forma más estricta y auditable.

El único componente con superficie de supply-chain dentro de este repositorio es el workflow de GitHub Actions (`.github/workflows/close-prs.yml`), que fija las acciones de terceros por SHA de commit (no por tag mutable) para prevenir ataques de la cadena de suministro.

---

Gracias por ayudar a mantener este proyecto seguro. 🛡️
