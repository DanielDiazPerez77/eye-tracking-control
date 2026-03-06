# 👁️ Eye Tracking Control - Control por Seguimiento de Mirada

Una aplicación web interactiva que utiliza **MediaPipe FaceMesh** para controlar un cursor virtual mediante el seguimiento de la dirección de la mirada del usuario.

![Eye Tracking Demo](https://img.shields.io/badge/Status-Active-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?logo=google&logoColor=white)

## 🎯 Características

### ✨ Funcionalidades Principales

- **👁️ Detección de Mirada en Tiempo Real**: Tracking preciso de ambos ojos e iris usando MediaPipe FaceMesh
- **🎯 Sistema de Calibración Personalizada**: Calibración de 5 puntos (Centro, Izquierda, Derecha, Arriba, Abajo)
- **📊 Test de Calidad Inicial**: Evaluación automática antes de la calibración:
  - Tamaño óptimo del ojo (800-3500 px²)
  - Estabilidad del tracking
  - Calidad de iluminación y contraste
  - Recomendaciones automáticas
- **🔄 Compensación de Giro de Cabeza**: Cálculo de rotación 3D (Yaw, Pitch, Roll) para mejor precisión
- **📈 Indicadores de Calidad en Tiempo Real**:
  - Estabilidad del tracking
  - Calidad de iluminación
  - Giro de cabeza
  - Alertas visuales cuando la calidad es baja
- **🎵 Feedback Auditivo**: Sonidos de confirmación durante la calibración
- **🔍 Control de Zoom de Cámara**: Ajuste dinámico del zoom (si la cámara lo soporta)
- **🎮 Control del Cursor**: Movimiento del cursor virtual mediante "mirada fija"

## 🚀 Cómo Usar

### Instalación

No requiere instalación. Solo necesitas:

1. **Clonar el repositorio**:
```bash
git clone https://github.com/DanielDiazPerez77/eye-tracking-control.git
cd eye-tracking-control
```

2. **Abrir el archivo HTML**:
   - Simplemente abre `index.html` en tu navegador (Chrome o Edge recomendados)
   - O usa un servidor local:
   ```bash
   # Con Python
   python -m http.server 8000
   
   # Con Node.js
   npx serve
   ```

3. **Permitir acceso a la cámara** cuando el navegador lo solicite

### Uso

1. **Test de Calidad Inicial**:
   - La aplicación evalúa automáticamente la calidad del tracking
   - Sigue las recomendaciones para optimizar la detección
   - Haz clic en "Continuar a Calibración"

2. **Calibración**:
   - Mira fijamente cada punto rojo durante 3 segundos
   - 5 puntos: Centro, Izquierda, Derecha, Arriba, Abajo
   - Escucharás sonidos de confirmación

3. **Controlar el Cursor**:
   - Mira hacia: **Arriba** / **Abajo** / **Izquierda** / **Derecha**
   - Mantén la mirada fija en una dirección para mover el cursor
   - El cursor se moverá en pasos de 40px

4. **Ajustes**:
   - **🎯 Recalibrar**: Repetir la calibración si es necesario
   - **🔍 Zoom**: Ajustar el zoom de la cámara (botones +/-/Reset)

## 📋 Requisitos

- **Navegador**: Chrome 90+ o Edge 90+ (recomendado para mejor soporte de MediaPipe)
- **Cámara web**: Integrada o externa
- **Iluminación**: Buena iluminación frontal (evitar contraluz)
- **Distancia**: 40-60 cm de la cámara (óptimo)

## 🎨 Interfaz

```
┌─────────────────────────────────────────────┐
│  Panel Izquierdo    │    Panel Derecho      │
│  ────────────────   │   ───────────────     │
│  • Video + Canvas   │   • Cursor Virtual    │
│  • Visualización    │   • Indicadores de    │
│    de ojos e iris   │     calidad           │
│  • Datos de debug   │   • Controles         │
└─────────────────────────────────────────────┘
```

### Indicadores de Calidad

| Color | Rango | Significado |
|-------|-------|-------------|
| 🟢 Verde | >75% | Óptimo |
| 🟠 Naranja | 50-75% | Aceptable |
| 🔴 Rojo | <50% | Necesita ajuste |

## 🔧 Tecnologías

- **[MediaPipe Face Mesh](https://google.github.io/mediapipe/solutions/face_mesh)**: Detección facial y tracking de iris
- **HTML5 Canvas**: Visualización y debugging
- **Web Audio API**: Feedback auditivo
- **MediaStream Image Capture API**: Control de zoom de cámara
- **getUserMedia API**: Acceso a la cámara web

## 📊 Arquitectura

```
┌──────────────────────────────────────────────┐
│         Captura de Video (getUserMedia)       │
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│         MediaPipe Face Mesh                   │
│    • 468 landmarks faciales                   │
│    • Tracking de iris (refineLandmarks)       │
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│         Procesamiento de Mirada               │
│    • Cálculo de gaze (X, Y)                  │
│    • Compensación de head pose                │
│    • Suavizado exponencial                    │
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│         Control del Cursor                    │
│    • Clasificación direccional                │
│    • Sistema de mirada fija                   │
│    • Aplicación de movimiento                 │
└──────────────────────────────────────────────┘
```

## 🎯 Calibración Personalizada

El sistema de calibración captura datos durante 3 segundos en cada posición:

1. **Centro**: Referencia base
2. **Izquierda**: Umbral horizontal izquierdo
3. **Derecha**: Umbral horizontal derecho
4. **Arriba**: Umbral vertical superior
5. **Abajo**: Umbral vertical inferior

Los umbrales se calculan como punto medio entre el centro y cada dirección.

## 🐛 Troubleshooting

### El tracking no funciona bien

- ✅ Mejora la iluminación (luz frontal, no contraluz)
- ✅ Acércate o aléjate de la cámara (40-60 cm óptimo)
- ✅ Mantén la cabeza más estable
- ✅ Limpia el lente de la cámara
- ✅ Realiza una nueva calibración

### El zoom no funciona

- ℹ️ No todas las cámaras soportan zoom programático
- ℹ️ Funciona mejor en Chrome/Edge
- ℹ️ Algunas cámaras integradas tienen zoom limitado

### El cursor se mueve lento

- ⚙️ Ajusta el valor `alpha` (línea ~546) para mayor sensibilidad
- ⚙️ Modifica `FIXED_PERCENT` o `HISTORY_SIZE` para respuesta más rápida

## 📝 Configuración Avanzada

### Ajustar Sensibilidad Vertical

```javascript
// Línea ~1085 en index.html
gazeY = gazeY * 1.5; // Incrementa para más sensibilidad vertical
```

### Cambiar Velocidad del Cursor

```javascript
// Línea ~1151 en index.html
const step = 40; // Píxeles por movimiento (aumenta para más velocidad)
```

### Modificar Requisitos de Mirada Fija

```javascript
// Líneas ~1000-1001 en index.html
const HISTORY_SIZE = 8; // Frames de historial
const FIXED_PERCENT = 0.7; // 70% del tiempo en la misma dirección
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

Desarrollado con ❤️ para demostrar las capacidades de eye tracking en el navegador.

## 🙏 Agradecimientos

- **Google MediaPipe**: Por su excelente biblioteca de ML
- **TensorFlow.js**: Por hacer posible el ML en el navegador
- La comunidad de desarrolladores web

---

⭐ Si te gusta este proyecto, dale una estrella en GitHub!

## 📚 Recursos Adicionales

- [MediaPipe Face Mesh Documentation](https://google.github.io/mediapipe/solutions/face_mesh.html)
- [Web APIs para getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
- [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
