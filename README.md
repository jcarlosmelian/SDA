# 🚀 Sistema SDA - Simuladores de Contratación Pública con IA

Sistema de simuladores interactivos para demostrar las capacidades de automatización inteligente en procesos de contratación pública.

## 📁 Archivos del Sistema

- **`index.html`** - Página principal con menú de navegación
- **`simulador-evaluacion.html`** - Simulador de Evaluación Automática con IA
- **`simulador-validacion.html`** - Sistema Agéntico de Validación Documental
- **`dashboard-control.html`** - Centro de Control IA-SDA en tiempo real

## 🌐 Configuración en GitHub Pages

### Paso 1: Crear un nuevo repositorio

1. Ve a [GitHub](https://github.com) y haz login
2. Click en el botón verde **"New"** o **"New repository"**
3. Nombre del repositorio: `sda-simuladores` (o el nombre que prefieras)
4. Descripción: "Simuladores interactivos del Sistema SDA de Contratación Pública con IA"
5. Selecciona **Public** (para usar GitHub Pages gratis)
6. NO inicialices con README (ya tenemos uno)
7. Click en **"Create repository"**

### Paso 2: Subir los archivos

#### Opción A: Usando la interfaz web de GitHub
1. En tu nuevo repositorio, click en **"uploading an existing file"**
2. Arrastra los 4 archivos HTML y este README.md
3. Escribe un mensaje de commit: "Inicial: Sistema SDA con simuladores interactivos"
4. Click en **"Commit changes"**

#### Opción B: Usando Git desde terminal
```bash
git init
git add .
git commit -m "Inicial: Sistema SDA con simuladores interactivos"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/sda-simuladores.git
git push -u origin main
```

### Paso 3: Activar GitHub Pages

1. En tu repositorio, ve a **Settings** (Configuración)
2. Scroll hacia abajo hasta la sección **Pages** en el menú izquierdo
3. En **Source**, selecciona:
   - **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
4. Click en **Save**
5. Espera 1-2 minutos para que se despliegue

### Paso 4: Acceder a tu sitio

Tu sitio estará disponible en:
```
https://TU-USUARIO.github.io/sda-simuladores/
```

## 💻 Uso para Presentaciones

### Opción 1: Desde GitHub Pages (Recomendado)
- **Ventaja**: Accesible desde cualquier dispositivo con internet
- **URL única**: Comparte el enlace con cualquier persona
- **Sin instalación**: Funciona en cualquier navegador moderno
- **Siempre actualizado**: Los cambios se reflejan automáticamente

### Opción 2: Ejecución Local
```bash
# Opción A: Con Python (si lo tienes instalado)
python -m http.server 8000
# Luego abre: http://localhost:8000

# Opción B: Con Node.js (si lo tienes instalado)
npx http-server
# Luego abre: http://localhost:8080

# Opción C: Abrir directamente
# Simplemente abre index.html en tu navegador
```

### Opción 3: Desde Dropbox/Google Drive
1. Sube los archivos a una carpeta en Dropbox/Drive
2. Genera enlaces públicos para compartir
3. Para Dropbox, cambia `?dl=0` por `?raw=1` en la URL

## 🎯 Características de los Simuladores

### 1. Simulador de Evaluación Automática
- Evaluación en tiempo real de ofertas
- Detección automática de bajas anormales
- Criterios de evaluación configurables
- Generación de clasificación automática
- Log detallado del proceso

### 2. Sistema Agéntico de Validación Documental
- 4 agentes inteligentes especializados
- Verificación exhaustiva de documentación
- Generación automática de requerimientos
- Análisis de coherencia con IA
- Trazabilidad completa del proceso

### 3. Dashboard de Control IA-SDA
- Monitorización en tiempo real
- KPIs actualizados automáticamente
- Estado de sistemas IA
- Gestión de expedientes activos
- Métricas de rendimiento

## 📱 Compatibilidad

✅ **Navegadores soportados:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

✅ **Dispositivos:**
- Desktop/Laptop
- Tablets (iPad, Android tablets)
- Móviles (diseño responsive)

## 🎨 Personalización

### Cambiar colores corporativos
En cada archivo HTML, busca la sección de estilos CSS y modifica los colores principales:

```css
/* Colores principales del sistema */
--color-primary: #4f46e5;    /* Azul/Púrpura */
--color-secondary: #7c3aed;  /* Púrpura */
--color-success: #10b981;    /* Verde */
--color-warning: #f59e0b;    /* Naranja */
--color-danger: #ef4444;     /* Rojo */
```

### Modificar datos de ejemplo
Los datos están en las secciones JavaScript de cada archivo. Busca arrays como:
- `ofertasEjemplo`
- `empresasEjemplo`
- `expedientesActivos`

## 🔒 Seguridad

- Los simuladores funcionan completamente en el cliente
- No se envían datos a ningún servidor
- No se requiere autenticación
- Los datos son de ejemplo y se reinician al recargar

## 📊 Uso en Presentaciones

### PowerPoint/Keynote
1. Insertar como Web Object/Web Viewer
2. Usar la URL de GitHub Pages
3. O capturar pantallas para slides estáticos

### Presentación en vivo
1. Abre el sitio en una pestaña del navegador
2. Usa modo presentación (F11 para pantalla completa)
3. Navega entre simuladores usando el menú principal

### Videoconferencia
1. Comparte pantalla mostrando el navegador
2. Los simuladores funcionan en tiempo real
3. Los participantes pueden acceder simultáneamente

## 🆘 Solución de Problemas

### Los simuladores no cargan
- Verifica que estés usando un navegador moderno
- Limpia caché del navegador (Ctrl+F5)
- Verifica que JavaScript esté habilitado

### GitHub Pages no funciona
- Espera 10 minutos después de activar Pages
- Verifica que el repositorio sea público
- Revisa la URL correcta en Settings > Pages

### Problemas de visualización
- Ajusta el zoom del navegador (Ctrl+0 para reset)
- Prueba en modo incógnito
- Desactiva extensiones del navegador

## 📈 Métricas y Analytics

Para agregar analytics (opcional):
```html
<!-- Google Analytics - Agregar antes de </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🚀 Mejoras Futuras

- [ ] Integración con API real del sistema SDA
- [ ] Persistencia de datos con localStorage
- [ ] Exportación de informes en PDF
- [ ] Modo oscuro
- [ ] Multiidioma (ES/EN/CA)
- [ ] Dashboard analytics avanzado
- [ ] Integración con bases de datos reales

## 📄 Licencia

Este proyecto es una demostración con fines educativos y de presentación.

## 👥 Soporte

Para preguntas o soporte sobre el sistema SDA, contacta con el equipo de desarrollo.

---

**Sistema SDA** - Transformando la Contratación Pública con Inteligencia Artificial 🚀
