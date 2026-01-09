# Fire Detection System

Sistema de detección de incendios mediante visión computacional, desarrollado con TensorFlow y desplegado en navegador usando TensorFlow.js.

## 🎯 Objetivo

Crear un prototipo de alerta temprana capaz de identificar focos de incendio en tiempo real a través de cámaras convencionales, optimizado para ejecutarse directamente en el navegador sin necesidad de servidor backend.

## 🧠 Enfoque del Proyecto

### Fase 1: Entrenamiento Personalizado (Notebook)
Entrenamiento de una Red Neuronal Convolucional (CNN) con un dataset personalizado de **+1,500 imágenes** clasificadas en:
- Fuego detectado
- Sin fuego

**Tecnologías:** Python, TensorFlow/Keras, Google Colab

**Resultado:** Modelo entrenado con alta precisión, pero con limitaciones de compatibilidad para despliegue web directo debido al tamaño del modelo y requisitos de conversión a TensorFlow.js.

### Fase 2: Implementación Web (Producción)
Debido a desafíos de portabilidad del modelo personalizado, se optó por utilizar un **modelo pre-entrenado de TensorFlow.js** optimizado para detección de objetos en navegador.

**Tecnologías:** HTML5, JavaScript, TensorFlow.js

**Ventajas:**
- Ejecución 100% en cliente (sin servidor)
- Baja latencia (<100ms)
- Compatible con cualquier navegador moderno
- No requiere instalación

## 📂 Estructura del Proyecto

notebooks/

└── fire_detection_training.ipynb # Entrenamiento CNN personalizado

web/

└── index.html # Demo interactiva con TF.js



## 🚀 Demo Web

### Ejecutar localmente


# Opción 1: Python
cd web
python -m http.server 8000

# Opción 2: Node.js
npx http-server web -p 8000
Abre http://localhost:8000 en tu navegador y permite el acceso a la cámara.

Uso
Otorga permisos de cámara al navegador

El sistema analiza el feed en tiempo real

Detecta objetos y clasifica posibles focos de fuego

## 🛠️ Tecnologías
Training: Python, TensorFlow 2.x, Keras, NumPy, Matplotlib

Web App: TensorFlow.js, HTML5 Canvas, WebRTC

Platform: Google Colab (entrenamiento), Browser (inferencia)

## 📊 Dataset
El modelo personalizado fue entrenado con un dataset propietario de 1,500+ imágenes recolectadas y etiquetadas manualmente, combinando:

Imágenes de incendios forestales y urbanos

Escenas sin fuego (controles)

Variaciones de iluminación y contextos

## 🔮 Trabajo Futuro
Optimizar conversión del modelo personalizado a TensorFlow.js

Implementar backend con FastAPI para modelos más pesados

Integración con sistemas de alertas (email, SMS)

Fine-tuning del modelo pre-entrenado con dataset propio

## 👤 Autor
Nicolás Medina - @nico22tt

Año: 2025
Contexto: Proyecto de investigación y desarrollo en Computer Vision