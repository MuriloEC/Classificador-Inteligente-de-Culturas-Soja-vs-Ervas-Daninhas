# 🌿 Smart AgTech: Classificação de Soja e Ervas Daninhas com IA

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/Model-YOLOv8--cls-green.svg)](https://ultralytics.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Este repositório contém um projeto de Visão Computacional focado no agronegócio, utilizando Deep Learning para classificar imagens de plantações de soja, identificando plantas invasoras e solo.

## 📌 Visão Geral do Projeto

A identificação precisa de ervas daninhas é o primeiro passo para a **agricultura de precisão**. Este modelo permite que sistemas automatizados identifiquem onde há necessidade de aplicação de herbicidas, reduzindo o desperdício de insumos e o impacto ambiental.

### Classes Identificadas:
* **Soybean**: Planta de interesse (Soja).
* **Broadleaf**: Erva daninha de folha larga.
* **Grass**: Erva daninha tipo gramínea.
* **Soil**: Solo exposto.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python
* **IA/ML:** Ultralytics YOLOv8 (Classificação)
* **Processamento de Dados:** Pandas, Scikit-learn, Split-folders
* **Visualização:** Matplotlib, Seaborn, PIL
* **Ambiente:** Google Colab (GPU T4)

## 📊 Dataset

O projeto utiliza o dataset [Weed Detection in Soybean Crops](https://www.kaggle.com/datasets/fpeccia/weed-detection-in-soybean-crops). 
* As imagens originais estão em formato `.tif`.
* O dataset foi dividido em **80% para treinamento** e **20% para validação**.

## 🚀 Metodologia

1. **Setup:** Instalação das dependências e download do dataset via `kagglehub`.
2. **Organização:** Estruturação das pastas em formato compatível com o YOLO (`train/` e `val/`).
3. **Treinamento:** Utilização de *Transfer Learning* com o modelo `yolov8n-cls` por 10 épocas.
4. **Avaliação:** Análise de performance através da Matriz de Confusão e métricas de precisão.

## 📈 Resultados

O modelo demonstrou uma performance excepcional, atingindo **acurácia superior a 99%**.

### Matriz de Confusão
Abaixo, a performance detalhada em cada classe:

![Matriz de Confusão](confusion_matrix.png) 

> **Análise:** O modelo apresentou apenas 2 erros em mais de 3.000 amostras. O ponto mais importante para o negócio é a baixa taxa de falsos negativos para soja, garantindo que a cultura principal não seja confundida com ervas invasoras.
