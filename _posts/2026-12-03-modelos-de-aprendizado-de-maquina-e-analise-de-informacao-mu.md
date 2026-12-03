---
layout: post
title: "Modelos de Aprendizado de Máquina e Análise de Informação Mútua na Identificação de Compostos Bioativos para Bebidas Não Alcoólicas"
date: 2026-12-03 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["machine-learning", "feature-selection", "biologia-computacional", "modelagem-estatistica", "analise-multivariada"]
journal: "Nature communications"
doi: "10.1038/s41467-026-79234-w"
original_url: "https://doi.org/10.1038/s41467-026-79234-w"
original_title: "Machine learning models identify compounds that mimic alcoholic flavor perception in alcohol-free beverages"
authors: "Schreurs M, Piampongsant S, Theßeling FA, Mazzotti G, de Paula Telini B, et al."
year: 2026
---

A transição global para hábitos de consumo mais saudáveis tem impulsionado a demanda por bebidas sem álcool que preservem a complexidade sensorial e a percepção de corpo das bebidas tradicionais. No entanto, o etanol desempenha um papel físico-químico crucial na modulação do paladar, aroma e sensação térmica, cuja ausência resulta em produtos frequentemente descritos como insípidos ou desestruturados. O grande gargalo científico reside na alta dimensionalidade dos perfis químicos e sensoriais, tornando a descoberta empírica de substitutos naturais um processo ineficiente e de baixa escalabilidade. Para superar esse desafio, abordagens computacionais baseadas em aprendizado de máquina emergem como ferramentas indispensáveis para decodificar as interações complexas entre a matriz química e a percepção sensorial.

### O Pipeline, Algorítmo ou Abordagem Computacional
O estudo integrou um pipeline analítico robusto combinando volumosos conjuntos de dados químicos (224 parâmetros físico-químicos mensurados) e sensoriais (81 descritores) obtidos a partir de amostras de cervejas alcoólicas ($n = 136$) e não alcoólicas ($n = 38$). A estratégia computacional baseou-se em algoritmos de aprendizado de máquina supervisionado acoplados a análises de correlação por informação mútua (	extit{mutual information correlation analyses}). Essa abordagem permitiu lidar com a não-linearidade dos dados sensoriais e mapear correlações complexas entre concentrações de compostos voláteis/não voláteis e os atributos de corpo, aroma alcoólico e sensação de aquecimento. Através de seleção de características e modelagem preditiva, o pipeline isolou marcadores moleculares específicos — como glicerol e dextrinas para corpo, álcoois superiores e ésteres para o perfil aromático, e piperina/niacina para a sensação térmica — validando os modelos preditivos por meio de ensaios de suplementação em matrizes reais de lagers, ales e gin-tônicas.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 5: **Biologia Computacional e IA (desenvolvimento de algoritmos e ferramentas, machine learning, deep learning, modelos preditivos)**. Embora tradicionalmente voltada para a genômica e biologia molecular, a biologia computacional no LaBiOmicS abrange a modelagem matemática de sistemas complexos e o uso de aprendizado de máquina para extração de conhecimento em grandes massas de dados. A aplicação de algoritmos de correlação estatística e aprendizado supervisionado para desvendar padrões moleculares e prever fenótipos sensoriais reflete o núcleo da nossa atuação: o desenvolvimento e a aplicação de modelos computacionais avançados para decodificar sistemas químicos e biológicos em larga escala, promovendo avanços metodológicos na ciência de dados aplicada.
