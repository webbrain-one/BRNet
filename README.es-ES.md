# BRNet

La Red de Eliminación de Bloques (BRNet) se propone para reducir los artefactos de bloques en videos comprimidos mediante una mejora de calidad.

![BRNet](BRNet.png)

Inspirado en EDSR y FFDNet, BRNet utiliza primero un módulo de desplazamiento medio (Mean Shift) para normalizar el marco de entrada, y luego emplea una operación reversible de reducción de muestreo (Pixel Unshuffle) para procesar el marco, lo que divide el marco comprimido en cuatro submarcos con reducción de resolución. Luego, los submarcos se alimentan de una red convolucional mostrada en la figura siguiente, donde se utilizan 8 bloques residuales. Finalmente, se emplea una operación de aumento de resolución (Pixel Shuffle) y un módulo de desplazamiento medio para reconstruir el marco mejorado. Tenga en cuenta que la operación de aumento de resolución (Pixel Shuffle) es la operación inversa de la reducción de muestreo (Pixel Unshuffle).

Durante la fase de entrenamiento, se recortan los marcos comprimidos dados a 64×64 y se alimentan a la red con un tamaño de lote de 64. Se adopta el algoritmo Adam para optimizar la pérdida L1, y la tasa de aprendizaje se establece en 10−4. El modelo se entrena durante 100,000 épocas.

### Uso

Para obtener los resultados de restauración, se pueden modificar L_path y E_path en las líneas 20~21 del archivo test.py, y luego ejecutar el código:

```
python test.py
```

### Trabajo Relacionado

Este trabajo está relacionado con NTIRE2021. Para obtener más información, visite https://github.com/RenYang-home/NTIRE21_VEnh.
