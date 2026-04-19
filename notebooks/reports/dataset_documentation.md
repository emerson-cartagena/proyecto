# Documentación del Dataset (Imágenes)

## Fuente
- URL Croissant: https://www.kaggle.com/datasets/anieetorudofia/skin-diseases-cancer-comprehensive-dataset/croissant/download
- Kaggle slug: anieetorudofia/skin-diseases-cancer-comprehensive-dataset
- Ruta local: C:\Users\emers\.cache\kagglehub\datasets\anieetorudofia\skin-diseases-cancer-comprehensive-dataset\versions\7

## Inventario de imágenes
- Total imágenes: 13034
- Número de clases (carpeta padre): 24
- Extensiones detectadas: .jpeg, .jpg, .png
- Modos detectados: P, RGB

## Calidad de datos
- Errores de lectura de imagen: 0
- Duplicados por ruta: 0

## Recomendaciones previas al entrenamiento
- Validar desbalance de clases y usar class_weight si aplica.
- Estandarizar tamaño de entrada (ej. 128x128 o 224x224).
- Definir split estratificado train/val/test por clase.
- Añadir data augmentation solo en entrenamiento.