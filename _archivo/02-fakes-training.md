---
id: "fakes-training"
num: "02"
title: "Fakes (Muestras de entrenamiento)"
category: "Procesos"
categoryTag: "Algoritmos & procesos"
year: "2019–2021"
client: "Independiente"
image: "assets/archivo/fakes-training/fakes-training-04.jpg"
tools: "StyleGAN2, StyleGAN2-ADA, RunwayML, Google Colab, Python, PyTorch"
status: "Terminado"
media:
  - type: image
    src: "assets/archivo/fakes-training/fakes-training-01.jpg"
  - type: image
    src: "assets/archivo/fakes-training/fakes-training-02.jpg"
  - type: image
    src: "assets/archivo/fakes-training/fakes-training-03.jpg"
  - type: image
    src: "assets/archivo/fakes-training/fakes-training-04.jpg"
  - type: image
    src: "assets/archivo/fakes-training/fakes-training-05.jpg"
---

## Concepto

*Fakes (Muestras de entrenamiento)* documenta archivos de prueba generados durante el entrenamiento de modelos de inteligencia artificial con datasets creados a medida, entre 2019 y 2021. Estas cuadrículas permiten observar la evolución visual del aprendizaje: del ruido aleatorio a la reconstrucción de los patrones estéticos del conjunto original.

Las retículas comparan distintos ciclos de entrenamiento y muestran cómo las imágenes de una misma semilla fija transforman y refinan sus formas. Errores, mutaciones y estados intermedios quedan registrados como parte del recorrido, antes de alcanzar un resultado final.

## Proceso

Se entrenaron modelos generativos desde cero o mediante transferencia de aprendizaje con datasets propios. Durante cada sesión, el sistema exportaba periódicamente archivos denominados *fakes* para seguir el progreso visual y detectar fallos o sobreajuste.

El trabajo incluyó la recolección y curaduría de los datasets, el ajuste de resolución y parámetros de entrenamiento, la generación automática de muestras y la selección de las cuadrículas más representativas. Se utilizaron StyleGAN2 y StyleGAN2-ADA, RunwayML, Google Colab y scripts en Python con PyTorch para gestionar los entrenamientos.

[Referencia: How to Train StyleGAN2-ADA with Custom Dataset](https://medium.com/data-science/how-to-train-stylegan2-ada-with-custom-dataset-dc268ff70544){:target="_blank"}
