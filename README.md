# Control de Presentaciones mediante Gestos con IA

## Descripción del Proyecto
Sistema de control de diapositivas usando reconocimiento de gestos en tiempo real mediante cámara web. Desarrollado con *Teachable Machine* y *TensorFlow.js*.

El proyecto permite controlar una presentación sin necesidad de usar teclado o mouse, mejorando la experiencia del expositor.

## Gestos Reconocidos
- *👋 Mano Abierta* → Siguiente diapositiva
- *👍 Pulgar Arriba* → Diapositiva anterior
- *✋ Señal de Stop* → Pausar / Reanudar presentación

## Dataset Utilizado
- *Total de imágenes:* 143
- Mano Abierta: 48 imágenes
- Pulgar Arriba: 45 imágenes
- Señal de Stop: 50 imágenes

*Características del dataset:*
- Variedad de ángulos, distancias y fondos
- Diferentes condiciones de iluminación
- Imágenes capturadas con webcam

## Enlace del Modelo
[Teachable Machine - Control de Gestos](https://teachablemachine.withgoogle.com/models/YzefgVqj1/)

## Tecnologías Utilizadas
- Teachable Machine (Google)
- TensorFlow.js
- JavaScript + HTML5
- Webcam API

## Cómo Probar el Sistema

1. Clona este repositorio
2. Abre el archivo index.html usando *Live Server* (extensión de VS Code recomendada)
3. Permite el acceso a la cámara
4. Realiza los gestos frente a la webcam

## Explicación Técnica

La red neuronal no "entiende" los gestos. Lo que realmente procesa son *píxeles* (valores numéricos RGB). Durante el *Forward Pass, estos valores se multiplican por los **pesos neuronales* aprendidos, pasando por varias capas hasta obtener probabilidades de clasificación mediante *Softmax*.

## Análisis de Resultados

### Casos donde funciona correctamente:
- Buena iluminación
- Gestos claros y completos
- Mano centrada en la imagen

### Casos donde falla:
- Iluminación insuficiente o sombras fuertes
- Mano demasiado cerca o lejos de la cámara
- Dedos no completamente extendidos
- Fondos con mucho movimiento o patrones similares a la mano

*Causa principal:* Limitaciones en la variedad del dataset y sensibilidad a condiciones ambientales.

## Imagenes adjuntas
![Imagen 1](images/Imagen1.jpeg)
![Imagen 2](images/Imagen2.jpeg)
![Imagen 1](images/Imagen3.jpeg)
![Imagen 1](images/Imagen4.jpeg)
![Imagen 1](images/Imagen5.jpeg)
![Imagen 1](images/Imagen6.jpeg)


## Reflexión Crítica

*¿La IA realmente entiende lo que ve?*

*No.* La inteligencia artificial no comprende el significado de los gestos ni el contexto de una presentación. Solo detecta patrones estadísticos en los píxeles de la imagen que correlacionan con las etiquetas proporcionadas durante el entrenamiento. Esto demuestra tanto las capacidades como las limitaciones actuales de las redes neuronales convolucionales en tareas de clasificación visual.

## Estructura del Repositorio
- index.html → Aplicación web principal
- Capturas de pantalla del entrenamiento
- Video de demostración (opcional)
- README.md (este archivo)

## Integrantes
- Nombre del Estudiante 1
- Nombre del Estudiante 2
- Nombre del Estudiante 3

---

*Fecha de entrega:* Julio 2026