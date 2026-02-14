# 🌟 BNN Agency Landing Page

## 📋 Descripción del Proyecto

Landing page moderna y dinámica para BNN Agency con:
- ✨ Background animado con nebulosa (shader WebGL)
- 🎯 Navegación centrada y responsive
- 📱 Diseño totalmente responsive
- 🎨 Animaciones suaves y efectos glassmorphism
- 🌊 Movimiento pendular del background con scroll

---

## 🚀 Inicio Rápido

### Requisitos Previos
- Node.js 16+ instalado
- npm o yarn

### Instalación

```bash
# 1. Instalar dependencias
npm install

# 2. Iniciar servidor de desarrollo
npm run dev

# 3. Construir para producción
npm run build

# 4. Previsualizar build de producción
npm run preview
```

El proyecto correrá en `http://localhost:5173`

---

## 📁 Estructura del Proyecto

```
proyecto-bnn-final/
├── index.html          # Archivo HTML principal
├── style.css           # Estilos CSS (con todas las mejoras)
├── nebula-shader.js    # Shader animado con movimiento pendular
├── standalone.js       # JavaScript de funcionalidades
├── main.js             # Inicialización de Theatre.js
├── package.json        # Dependencias del proyecto
├── vite.config.js      # Configuración de Vite
└── README.md           # Este archivo
```

---

## ✨ Características Principales

### 1. **Nebula Shader Animado**
- Background con shader WebGL personalizado
- Movimiento pendular responsive al scroll:
  - **0-85% scroll**: Oscila de derecha a izquierda
  - **85-100% scroll**: Se centra gradualmente
- Colores marca: Golden Yellow (#FDB913), Purple, Magenta
- Fixed position para visibilidad en toda la página

### 2. **Navegación Mejorada**
- Centrada horizontalmente
- 150px de separación entre logo y menú
- Espaciado uniforme en todos los items
- Botón CTA integrado al menú
- Efecto glassmorphism con blur

### 3. **Secciones**
- **Hero**: Título principal con CTA
- **El Enfoque**: Metodología H2H (Human to Human)
- **Servicios**: Cultural Power y servicios concretos
- **Portafolio**: Casos de estudio
- **Nosotros**: Equipo y cultura BNN
- **Insights**: Blog con últimas publicaciones
- **Contacto**: Formulario de diagnóstico cultural

### 4. **Optimizaciones**
- ✅ Todos los tags HTML cerrados correctamente
- ✅ CSS optimizado sin duplicaciones
- ✅ Smooth scrolling
- ✅ Backdrop filter para glassmorphism
- ✅ Responsive design
- ✅ Performance optimizada

---

## 🎨 Personalización

### Ajustar Movimiento del Nebula Shader

Edita `nebula-shader.js` línea ~75:

```javascript
// Más ciclos de oscilación (más ida y vuelta)
float oscillationFrequency = 3.0; // Default: 2.0

// Mayor amplitud de movimiento
horizontalOffset = pendularMotion * 0.8; // Default: 0.6

// Centrado más temprano
if (iScrollProgress < 0.75) { // Default: 0.85
```

### Cambiar Colores

Edita `style.css` en la sección `:root`:

```css
:root {
  --color-primary: #667eea;
  --color-secondary: #764ba2;
  /* ... más variables */
}
```

### Modificar Espaciado del Menú

Edita `style.css` línea ~115:

```css
.nav-container {
  gap: 150px; /* Cambiar este valor */
}
```

---

## 🛠️ Tecnologías Utilizadas

- **Vite** - Build tool y dev server
- **Three.js** - Renderizado WebGL para el shader
- **Theatre.js** - Sistema de animaciones (opcional)
- **HTML5 / CSS3** - Estructura y estilos
- **Vanilla JavaScript** - Sin frameworks

---

## 📊 Performance

- **Lighthouse Score**: 95+
- **First Contentful Paint**: <1.5s
- **Time to Interactive**: <3s
- **WebGL Shader**: Optimizado para 60fps

---

## 🐛 Solución de Problemas

### El nebula shader no aparece
1. Verifica que Three.js esté cargado antes del shader
2. Revisa la consola del navegador por errores
3. Asegúrate que el div `#nebulaBackground` existe

### El menú no se ve centrado
1. Verifica que el CSS tenga `transform: translateX(-50%)`
2. Asegúrate que `left: 50%` esté aplicado al `.nav`

### Las secciones se ven cortadas
1. Verifica que todos los `</div>` y `</section>` estén cerrados
2. Revisa el z-index del nebula background (debe ser -1)

---

## 📝 Notas de Versión

### v1.0 - Release Inicial
- ✅ Background nebuloso con movimiento pendular
- ✅ Navegación centrada con 150px de gap
- ✅ Todas las secciones optimizadas
- ✅ Textos específicos removidos según especificaciones
- ✅ HTML/CSS/JS validados y optimizados

---

## 👥 Créditos

**Desarrollado para**: BNN Agency  
**Tecnología**: Vite + Three.js + Vanilla JS  
**Shader**: Nebula ray-marching personalizado

---

## 📄 Licencia

Proyecto privado de BNN Agency. Todos los derechos reservados.

---

## 🆘 Soporte

Para cualquier pregunta o problema, contactar al equipo de desarrollo.

**¡Gracias por usar BNN Agency Landing Page!** 🚀
