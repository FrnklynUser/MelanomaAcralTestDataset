# melanoma-acral-validation-set

Conjunto de imágenes utilizado para validar el modelo híbrido de detección de melanoma acral. Estas imágenes no fueron empleadas durante el entrenamiento del modelo.

## Estructura

```
melanoma-acral-validation-set/
│
├── README.md
├── validation-images/
│   ├── benign_01.jpg
   ├── benign_02.jpg
   ├── melanoma_01.jpg
   └── melanoma_02.jpg
│
└── results/
	└── prediction_results.csv
```

## Nota para la demostración

El conjunto de validación incluido ha sido revisado y cuenta con diagnósticos verificados. Disponer de casos con diagnóstico conocido facilita la interpretación de los resultados y permite explicar rápidamente cualquier discrepancia —por ejemplo, un falso negativo— evitando la impresión de un fallo sin control. Esto contribuye a generar mayor confianza en la demostración.

> "Conjunto de imágenes utilizado para validar el modelo híbrido de detección de melanoma acral. Estas imágenes no fueron empleadas durante el entrenamiento del modelo."

