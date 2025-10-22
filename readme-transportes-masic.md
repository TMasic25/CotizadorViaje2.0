# 🚗 Calculadora de Viajes - Transportes Masic

Sistema web completo para calcular tarifas de transporte, generar cotizaciones profesionales con mapas interactivos y sincronizar automáticamente con Google Sheets.

![Versión](https://img.shields.io/badge/versión-1.0.0-blue)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)
![Estado](https://img.shields.io/badge/estado-producción-success)

---

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Vista Previa](#-vista-previa)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [Configuración Google Sheets](#-configuración-google-sheets)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Tecnologías](#-tecnologías)
- [Personalización](#-personalización)
- [Solución de Problemas](#-solución-de-problemas)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)

---

## ✨ Características

### 🎯 Funcionalidades Principales

- **📊 Cálculo Automático de Tarifas**
  - Sistema de tarifas escalonadas por distancia (km)
  - Tarifas variables según tiempo de viaje (minutos)
  - Tarifa base configurable
  - Inclusión de peajes y ferry/transbordador

- **🗺️ Mapas Interactivos**
  - Cálculo automático de rutas usando OpenStreetMap
  - Visualización de trayecto en mapa interactivo
  - Marcadores personalizados para origen y destino
  - Mapas estáticos en cotizaciones para impresión

- **💼 Gestión de Costos Operacionales**
  - Seguimiento de costos de diesel
  - Costos de mantenimiento (aceite, pastillas, neumáticos)
  - Cálculo automático de utilidad bruta
  - Tabla detallada de costos por viaje

- **📄 Cotizaciones Profesionales**
  - Generación de cotizaciones con numeración automática
  - Inclusión de mapa de ruta
  - Diseño profesional listo para imprimir
  - Compartir vía WhatsApp con un clic

- **🎁 Sistema de Descuentos**
  - Hasta 4 niveles de descuento configurables
  - Aplicación porcentual sobre tarifa total
  - Edición rápida desde formulario principal

- **☁️ Sincronización con Google Sheets**
  - Respaldo automático de todos los viajes
  - Exportación CSV/Excel del historial
  - Base de datos en la nube sin servidor

- **💾 Almacenamiento Local**
  - Historial de hasta 50 viajes más recientes
  - Configuraciones guardadas en el navegador
  - Funciona sin conexión (excepto mapas)

---

## 🖼️ Vista Previa

### Interfaz Principal
```
┌─────────────────────────────────────────────────────────┐
│  [Logo Transportes Masic]        [⚙️ Configuración]     │
│                                                          │
│  📋 Formulario          │  🗺️ Mapa Interactivo         │
│  ┌──────────────┐       │  ┌────────────────────┐      │
│  │ Cliente      │       │  │                    │      │
│  │ Origen       │       │  │   [Mapa con ruta]  │      │
│  │ Destino      │       │  │                    │      │
│  │ Distancia    │       │  │   O ━━━━━━━━━━ D   │      │
│  │ Tiempo       │       │  │                    │      │
│  │ Peaje/Ferry  │       │  └────────────────────┘      │
│  │ Descuento    │       │                              │
│  └──────────────┘       │                              │
│  [💰 Calcular] [🗺️ Ruta]                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  💼 COSTOS OPERACIONALES DEL VIAJE                      │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  Item              │  Km     │  Costo  │  x viaje      │
│  🛢️ Diesel         │   -     │  $1,080 │  $3,240      │
│  🔧 Aceite         │ 10,000  │ $350,000│  $7,000      │
│  🔴 Pastillas      │ 20,000  │ $180,000│  $1,800      │
│  🚗 Neumáticos     │ 40,000  │ $300,000│  $1,500      │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  TOTAL COSTOS:                          $13,540         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  📄 Generar Cotización Profesional                      │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 Instalación

### Opción 1: Uso Directo (Recomendado)

1. **Descarga el archivo HTML**
   ```bash
   # Clona el repositorio
   git clone https://github.com/tu-usuario/transportes-masic.git
   cd transportes-masic
   ```

2. **Abre en tu navegador**
   - Simplemente abre `index.html` con tu navegador favorito
   - ¡Listo! No requiere instalación ni servidor

### Opción 2: Servidor Local

```bash
# Usando Python 3
python -m http.server 8000

# Usando Node.js
npx http-server

# Abre http://localhost:8000 en tu navegador
```

### Opción 3: Despliegue en Vercel/Netlify

1. Crea una cuenta en [Vercel](https://vercel.com) o [Netlify](https://netlify.com)
2. Conecta tu repositorio
3. Despliega con un clic
4. Obtén tu URL personalizada

---

## 📖 Uso

### 1. Configuración Inicial de Tarifas

```
1. Clic en "✏️ Editar Tarifas y Descuentos"
2. Configura:
   - Tarifa base
   - Tarifas por kilómetro (4 rangos)
   - Tarifas por minuto (3 rangos)
   - Descuentos disponibles (4 niveles)
   - Costos operacionales
3. Clic en "💾 Guardar Tarifas"
```

### 2. Calcular una Tarifa de Viaje

```
1. Ingresa datos del viaje:
   📝 Cliente (opcional)
   📍 Origen
   📍 Destino
   
2. Opción A - Calcular ruta automáticamente:
   🗺️ Clic en "Calcular Ruta"
   → Se llenan automáticamente distancia y tiempo
   
3. Opción B - Ingresar manualmente:
   📏 Distancia en km
   ⏱️ Tiempo en minutos
   
4. Agregar extras (opcional):
   🛣️ Peaje
   ⛴️ Ferry/Transbordador
   🎁 Descuento
   
5. Clic en "💰 Calcular Tarifa"
```

### 3. Generar Cotización Profesional

```
1. Después de calcular tarifa:
   📄 Clic en "Generar Cotización Profesional"
   
2. La cotización incluye:
   ✓ Logo de la empresa
   ✓ Número de cotización automático
   ✓ Datos del cliente y viaje
   ✓ Mapa de la ruta
   ✓ Desglose de costos
   ✓ Total a pagar
   
3. Opciones:
   📤 Compartir vía WhatsApp
   🖨️ Imprimir (vista optimizada)
```

### 4. Revisar Historial

```
📋 El historial muestra automáticamente:
   - Últimos 50 viajes
   - Fecha y hora
   - Cliente, origen, destino
   - Distancia, tiempo, total
   - Descuentos aplicados
   
🗑️ Eliminar viaje individual
🧹 Limpiar todo el historial
📊 Exportar a CSV/Excel
```

---

## ☁️ Configuración Google Sheets

### Paso 1: Preparar Google Sheet

1. Crea una nueva hoja de cálculo en Google Sheets
2. Nómbrala (ej: "Viajes Transportes Masic 2025")

### Paso 2: Crear Google Apps Script

1. En tu Google Sheet: **Extensiones → Apps Script**
2. Borra todo el código existente
3. Copia y pega este código:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
    var data = JSON.parse(e.postData.contents);
    
    // Crear encabezados si es la primera vez
    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        'Fecha', 
        'N° Cotización', 
        'Nombre Cliente', 
        'Origen', 
        'Destino', 
        'Distancia', 
        'Tiempo', 
        'Tarifa/Km Aplicada', 
        'Tarifa/Min Aplicada', 
        'Peaje', 
        'Ferry/Transbordador', 
        'Subtotal', 
        'Descuento aplicado', 
        'Total a Pagar'
      ]);
    }
    
    // Agregar fila con datos del viaje
    sheet.appendRow([
      data.date, 
      data.quotationNumber || '', 
      data.client || 'Sin nombre', 
      data.origin,
      data.destination, 
      data.distance, 
      data.duration,
      data.rateKm, 
      data.rateMin, 
      data.toll || 0, 
      data.ferry || 0,
      data.fare, 
      data.discountAmount || 0, 
      data.total
    ]);
    
    return ContentService.createTextOutput(
      JSON.stringify({success: true})
    ).setMimeType(ContentService.MimeType.JSON);
    
  } catch(error) {
    return ContentService.createTextOutput(
      JSON.stringify({success: false, error: error.toString()})
    ).setMimeType(ContentService.MimeType.JSON);
  }
}
```

4. **Guardar**: `Ctrl+S` o `Archivo → Guardar`
5. Nombra el proyecto (ej: "API Transportes Masic")

### Paso 3: Implementar como Web App

1. Clic en **Implementar → Nueva implementación**
2. Configuración:
   - **Tipo**: Aplicación web
   - **Ejecutar como**: Yo (tu email)
   - **Quién tiene acceso**: Cualquier persona
3. Clic en **Implementar**
4. **Copiar la URL** que aparece (ej: `https://script.google.com/macros/s/.../exec`)

### Paso 4: Conectar con la Calculadora

1. En la calculadora web: clic en **⚙️ Configuración**
2. Pega la URL en el campo correspondiente
3. Clic en **💾 Guardar URL**
4. El botón ⚙️ se pondrá verde ✓

### Paso 5: Verificar

1. Calcula un viaje de prueba
2. Revisa tu Google Sheet
3. Debería aparecer una nueva fila con todos los datos

---

## 📁 Estructura del Proyecto

```
transportes-masic/
├── index.html              # Aplicación principal (archivo único)
├── README.md              # Este archivo
├── LICENSE                # Licencia del proyecto
└── assets/               # Carpeta opcional para recursos
    ├── logo.png          # Logo de la empresa
    └── screenshots/      # Capturas de pantalla
```

### Características del Código

- **✅ Single File Application**: Todo en un solo HTML
- **📦 Sin dependencias NPM**: Usa CDN para librerías
- **🔌 Offline-Ready**: Funciona sin internet (excepto mapas)
- **📱 Responsive**: Adaptado para móviles y tablets
- **🎨 CSS Moderno**: Gradientes, sombras, animaciones
- **♿ Accesible**: Botones táctiles mínimo 44x44px

---

## 🛠️ Tecnologías

### Frontend

| Tecnología | Versión | Uso |
|------------|---------|-----|
| HTML5 | - | Estructura |
| CSS3 | - | Estilos y animaciones |
| JavaScript | ES6+ | Lógica de aplicación |
| Leaflet.js | 1.9.4 | Mapas interactivos |
| OpenStreetMap | - | Tiles de mapas |
| OSRM | - | Cálculo de rutas |

### APIs Externas

- **Nominatim**: Geocodificación de direcciones
- **OSRM**: Router de rutas por carretera
- **OpenStreetMap**: Tiles de mapas
- **Google Apps Script**: Backend para Google Sheets

### Almacenamiento

- **LocalStorage**: Historial y configuración local
- **Google Sheets**: Respaldo en la nube

---

## 🎨 Personalización

### Cambiar Colores Principales

```css
/* Busca en <style> y modifica: */

/* Color principal (turquesa) */
#1B9AAA → tu color

/* Color secundario (hover) */
#157A87 → tu color

/* Gradientes de fondo */
linear-gradient(135deg, #E8F4F6 0%, #D1EEF2 100%)
```

### Cambiar Logo

```html
<!-- Busca en el HTML: -->
<img src="https://hebbkx1anhila5yf.public.blob.vercel-storage.com/Logo%201..." 
     alt="Transportes Masic">

<!-- Reemplaza con tu logo: -->
<img src="ruta/a/tu/logo.png" alt="Tu Empresa">
```

### Ajustar Tarifas por Defecto

```javascript
// Busca en <script>:
let rates = {
    baseFare: 3000,              // Tarifa base
    kmRanges: [
        { max: 15, price: 350 },   // Hasta 15km
        { max: 50, price: 500 },   // 15-50km
        { max: 99, price: 700 },   // 51-99km
        { max: Infinity, price: 1030 } // ≥100km
    ],
    minRanges: [
        { max: 20, price: 100 },   // Hasta 20min
        { max: 59, price: 300 },   // 20-59min
        { max: Infinity, price: 400 } // ≥60min
    ],
    discounts: [5, 10, 15, 20],    // Descuentos disponibles
    operationalCosts: {
        diesel: 1080,              // Por 7km
        oil: 350000,              // Por 10,000km
        brakes: 180000,           // Por 20,000km
        tires: 300000             // Por 40,000km
    }
};
```

### Cambiar Número de Cotización Inicial

```javascript
// Busca:
let quotationNumber = 300;

// Cambia por el número que desees:
let quotationNumber = 1;
```

### Modificar Región de Búsqueda de Mapas

```javascript
// Busca en calculateRoute():
const originResponse = await fetch(
  `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(origin)}, Chile`
);

// Cambia "Chile" por tu país:
&q=${encodeURIComponent(origin)}, Argentina
```

---

## 🐛 Solución de Problemas

### El mapa no se muestra

**Problema**: El mapa aparece en blanco o con errores

**Soluciones**:
```
1. Verifica conexión a internet
2. Revisa consola del navegador (F12)
3. Asegúrate que Leaflet.js carga correctamente
4. Prueba en modo incógnito (puede ser cache)
```

### La ruta no se calcula

**Problema**: "No se pudo calcular la ruta"

**Soluciones**:
```
1. Verifica que las direcciones sean completas
2. Incluye ciudad/comuna en la dirección
3. Intenta con direcciones más específicas
4. Verifica conexión a internet
5. OSRM puede tener límite de rate (espera 1 minuto)
```

### No se guarda en Google Sheets

**Problema**: Los datos no aparecen en la hoja

**Soluciones**:
```
1. Verifica que la URL termina en "/exec" (no "/dev")
2. Revisa permisos: "Cualquier persona" puede acceder
3. Ejecuta el script manualmente una vez para autorizar
4. Revisa que el script esté implementado (no guardado solo)
5. Mira logs en Apps Script: Ver → Registros
```

### La impresión está en blanco

**Problema**: Al imprimir no aparece nada

**Soluciones**:
```
✓ YA CORREGIDO en esta versión
- Asegúrate de tener generada una cotización primero
- Usa Chrome o Firefox (mejor soporte de @media print)
- Verifica que no hay bloqueadores de contenido
```

### El historial no se guarda

**Problema**: Al recargar se pierde todo

**Soluciones**:
```
1. Verifica que tu navegador permite LocalStorage
2. No uses modo incógnito/privado
3. Revisa configuración de cookies/almacenamiento
4. Algunos navegadores móviles tienen limitaciones
```

### Errores de JavaScript

**Problema**: La aplicación no funciona

**Soluciones**:
```
1. Abre consola del navegador (F12 → Console)
2. Lee el mensaje de error completo
3. Verifica que el HTML está completo (no cortado)
4. Prueba en navegador diferente
5. Limpia caché y recarga (Ctrl+Shift+R)
```

---

## 📊 Casos de Uso

### Empresa de Transporte

```
✓ Calcular tarifas en tiempo real
✓ Generar cotizaciones profesionales
✓ Enviar cotizaciones por WhatsApp
✓ Llevar registro de todos los viajes
✓ Analizar costos operacionales
✓ Calcular utilidad por viaje
```

### Freelancer / Transportista Individual

```
✓ Profesionalizar servicio con cotizaciones
✓ Control de gastos operacionales
✓ Historial de clientes y viajes
✓ Respaldo automático en Google Sheets
✓ Aplicar descuentos a clientes frecuentes
```

### Logística y Envíos

```
✓ Cotizar múltiples rutas rápidamente
✓ Comparar costos vs. tarifas
✓ Optimizar rutas con mapa visual
✓ Exportar datos para análisis
```

---

## 🔐 Privacidad y Datos

### Almacenamiento Local

- Los datos se guardan **solo en tu navegador**
- **No se envían a servidores externos** (excepto Google Sheets si configuras)
- Puedes usar la app completamente offline (excepto mapas)

### Google Sheets (Opcional)

- **Tú controlas** tu Google Sheet
- Los datos van **directamente** de tu navegador a tu Sheet
- **No pasan por servidores intermedios**
- Puedes desconectar en cualquier momento

### Seguridad

- No requiere login ni contraseñas
- No recopila datos personales
- No usa cookies de terceros
- Todo el código es visible y auditable

---

## 📈 Roadmap Futuro

### Versión 1.1 (Planeada)

- [ ] Múltiples vehículos con tarifas diferentes
- [ ] Cálculo de rutas con múltiples paradas
- [ ] Exportación a PDF de cotizaciones
- [ ] Plantillas personalizables de cotización
- [ ] Modo oscuro

### Versión 1.2 (Considerada)

- [ ] Gestión de clientes con historial
- [ ] Facturación electrónica
- [ ] Reportes y estadísticas avanzadas
- [ ] API REST para integración
- [ ] App móvil nativa

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! 

### Cómo contribuir

1. **Fork** el proyecto
2. **Crea** una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'Add: amazing feature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. Abre un **Pull Request**

### Guías de Estilo

```javascript
// Variables: camelCase
let userName = "Juan";

// Funciones: camelCase con verbos
function calculateTotal() { }

// Constantes: UPPER_SNAKE_CASE
const MAX_DISTANCE = 1000;

// Comentarios claros y concisos
// Calcula la tarifa total del viaje
```

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Copyright (c) 2025 Transportes Masic

Se concede permiso, de forma gratuita, a cualquier persona que obtenga una copia
de este software y archivos de documentación asociados (el "Software"), para
utilizar el Software sin restricción, incluyendo sin limitación los derechos
de usar, copiar, modificar, fusionar, publicar, distribuir, sublicenciar, y/o
vender copias del Software...
```

---

## 👨‍💻 Autor

**Transportes Masic**
- 📧 Email: contacto@transportesmasic.cl
- 🌐 Website: www.transportesmasic.cl
- 📱 WhatsApp: +56 9 XXXX XXXX

---

## 🙏 Agradecimientos

- **Leaflet.js** - Por la excelente librería de mapas
- **OpenStreetMap** - Por los mapas y datos geográficos
- **OSRM** - Por el motor de rutas
- **Nominatim** - Por el servicio de geocodificación
- **Google** - Por Google Sheets y Apps Script
- **Comunidad Open Source** - Por todo el apoyo

---

## 📞 Soporte

¿Necesitas ayuda? 

1. **📖 Lee la documentación** completa arriba
2. **🔍 Busca** en [Issues](https://github.com/tu-usuario/transportes-masic/issues)
3. **❓ Abre un issue** si tu problema persiste
4. **💬 Contáctanos** directamente

---

## 📝 Changelog

### [1.0.0] - 2025-01-XX

#### ✨ Agregado
- Calculadora de tarifas con sistema escalonado
- Mapas interactivos con Leaflet.js
- Cálculo automático de rutas
- Generación de cotizaciones profesionales
- Sistema de descuentos configurable
- Costos operacionales detallados
- Sincronización con Google Sheets
- Historial local de viajes
- Exportación a CSV/Excel
- Compartir por WhatsApp
- Impresión optimizada de cotizaciones
- Numeración automática de cotizaciones
- Diseño responsive para móviles

#### 🔧 Corregido
- Problema de impresión en blanco (media queries)
- Botón "Generar Cotización" más visible
- Mapa incluido en vista de impresión

---

## 🌟 ¡Gracias por usar Transportes Masic!

Si este proyecto te fue útil, considera:
- ⭐ Darle una estrella en GitHub
- 🐛 Reportar bugs que encuentres
- 💡 Sugerir nuevas funcionalidades
- 📣 Compartir con otros transportistas

**¡Buena ruta! 🚗💨**