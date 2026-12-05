---
layout: post
title: "Aprimoramento de Modelos QSAR para Inibidores da Acetilcolinesterase via Aumento de Dados RA-SMOGN e Aprendizado de Máquina Explicável"
date: 2026-12-05 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["machine-learning", "qsar", "explainable-ai", "drug-discovery", "feature-engineering"]
journal: "BMC bioinformatics"
doi: "10.1186/s12859-026-06719-2"
original_url: "https://doi.org/10.1186/s12859-026-06719-2"
original_title: "Enhancing QSAR-based prediction of acetylcholinesterase inhibitors via RA-SMOGN data augmentation and explainable machine learning"
authors: "Ghanem I, Ayyad SM, Fouad KM, Saafan MM"
year: 2026
---

A descoberta acelerada de inibidores potentes para a acetilcolinesterase (AChE), um alvo terapêutico crítico para doenças neurodegenerativas como o Alzheimer, enfrenta barreiras significativas no design de fármacos impulsionado por computação. Modelos de Relação Quantitativa Estrutura-Atividade (QSAR) baseados em regressão frequentemente sofrem com a assimetria na distribuição de atividades biológicas, sobre-representação de descritores químicos e poder preditivo restrito. Este estudo aborda esses gargalos computacionais fundamentais ao introduzir um sistema inovador de aumento de dados sensível à regressão, superando as limitações dos modelos tradicionais de aprendizado de máquina sem recorrer ao aumento excessivo da complexidade algorítmica.

### O Pipeline, Algoritmo ou Abordagem Computacional
O fluxo de trabalho desenvolvido integra a técnica RA-SMOGN (*Residual Adaptive Synthetic Minority Over-Sampling Technique with Gaussian Noise*), um paradigma avançado de aumento de dados projetado especificamente para corrigir o desbalanceamento em tarefas de regressão contínua. O pipeline computacional compreende curadoria sistemática de dados, normalização rigorosa, redução de dimensionalidade e análise detalhada do espaço químico. Vários algoritmos de aprendizado de máquina supervisionado foram treinados e comparados, incluindo Random Forest, Support Vector Regression (SVR), XGBoost, K-Nearest Neighbor (KNN) e modelos baseados em *ensemble*. Para garantir a interpretabilidade e a confiabilidade dos resultados no pipeline de descoberta de fármacos, o estudo incorporou técnicas de Inteligência Artificial Explicável (XAI), especificamente análises SHAP (*SHapley Additive exPlanations*), permitindo decodificar as predições do modelo e identificar os descritores moleculares primários que governam a inibição da AChE. O modelo otimizado alcançou excelente poder de generalização, exibindo valores elevados de $R^2$ ($> 0.91$) e redução drástica nos erros RMSE e MAE em comparação às linhas de base.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a linha de pesquisa em **Biologia Computacional e IA** do LaBiOmicS, evidenciando como o desenvolvimento de algoritmos robustos, estratégias de engenharia de dados e modelos de aprendizado de máquina são cruciais para superar limitações estatísticas em dados biológicos e químicos complexos. Além disso, ao integrar abordagens de interpretabilidade de modelos e automação de pipelines preditivos, a metodologia reforça a missão do laboratório em promover a eficiência computacional, a interpretabilidade e o rigor metodológico na prospecção de alvos moleculares e processamento de dados ômicos em larga escala.
