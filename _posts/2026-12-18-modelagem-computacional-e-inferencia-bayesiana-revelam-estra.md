---
layout: post
title: "Modelagem Computacional e Inferência Bayesiana Revelam Estratégias Distintas no Processamento de Erros de Movimento"
date: 2026-12-18 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["computational-modeling", "bayesian-inference", "algorithms", "statistical-models"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015013"
original_url: "https://doi.org/10.1371/journal.pcbi.1015013"
original_title: "Distinct computations underlie movement error parsing during implicit motor adaptation and perturbation detection"
authors: "Kim HE, Darley JO, Landy MS, Chua R, Fox DJ"
year: 2026
---

A capacidade do sistema sensório-motor humano de decompor erros de movimento em componentes devidos a perturbações externas ou a ruídos motores internos representa um desafio clássico na modelagem de sistemas biológicos complexos. A lacuna central reside na compreensão de como diferentes estratégias computacionais operam na tomada de decisão motora e na percepção consciente. Embora estudos comportamentais prévios indiquem uma dissociação entre a percepção para ação e a percepção para reconhecimento consciente, faltavam modelos matemáticos integrados capazes de formalizar esses algoritmos subjacentes e explicar a divergência entre a adaptação implícita e a detecção explícita de estímulos.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para desvendar os princípios algorítmicos subjacentes a esses comportamentos, o estudo empregou um design experimental intra-sujeito associado a uma rigorosa modelagem computacional e inferência estatística. O fluxo de análise utilizou algoritmos de ajuste de curvas e otimização de parâmetros para comparar diferentes hipóteses arquiteturais. Para a tarefa de adaptação motora, o modelo de melhor ajuste assumiu que o sistema compara pistas proprioceptivas e visuais para detectar a perturbação e corrigir uma proporção fixa do erro. Em contraste, para a modelagem da detecção de sinal, os autores implementaram uma estrutura de inferência causal bayesiana, na qual as pistas sensoriais são integradas de forma ótima com uma distribuição a priori sobre suas causas subjacentes. A validação dos modelos foi conduzida por meio de métricas de ajuste estatístico e simulações computacionais de Monte Carlo para avaliar a robustez das previsões frente aos dados empíricos.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a linha de pesquisa de **Biologia Computacional e IA** do LaBiOmicS. O laboratório foca no desenvolvimento e na aplicação de modelos estatísticos avançados, algoritmos de aprendizado e estruturas de inferência probabilística para decodificar sistemas complexos. Embora o foco tradicional do laboratório esteja em dados ômicos em larga escala, a modelagem matemática de sistemas biológicos utilizando abordagens bayesianas e algoritmos preditivos compartilha a mesma fundação computacional essencial para a bioinformática moderna: a tradução de fenômenos biológicos complexos em arquiteturas algorítmicas rigorosas e testáveis.
