---
layout: post
title: "Aprendizado Profundo de Similaridade de Pacientes a partir da Genômica Tumoral para Oncologia de Precisão"
date: 2026-12-12 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia", "genomica"]
tags: ["deep-learning", "precision-oncology", "clinicogenomic-data", "tumor-genomics", "machine-learning"]
journal: "Cell"
doi: "10.1016/j.cell.2026.11.017"
original_url: "https://doi.org/10.1016/j.cell.2026.11.017"
original_title: "Learning patient similarity from tumor genomics for precision oncology"
authors: "Shady M, Reardon B, Jiang S, Pimenta E, O'Meara T, et al."
year: 2026
---

A oncologia de precisão enfrenta barreiras significativas no manejo clínico de pacientes que não apresentam biomarcadores acionáveis conhecidos ou que desenvolvem resistência a terapias direcionadas. Embora vastos conjuntos de dados clinicogenômicos do mundo real sejam gerados rotineiramente, a extração de insights acionáveis a partir de perfis genômicos tumorais complexos e multidimensionais permanece um gargalo computacional e analítico. A ausência de abordagens capazes de integrar dados clínicos e moleculares em escala para estimar a proximidade terapêutica entre diferentes perfis de tumores limita o avanço de estratégias preditivas, especialmente em casos de câncer de origem desconhecida ou em subtipos raros.

### O Pipeline, Algoritmo ou Abordagem Computacional
Para superar essas limitações, foi desenvolvido um arcabouço inovador baseado em deep learning capaz de quantificar a similaridade entre pacientes a partir da incorporação (*embedding*) de perfis genômicos tumorais. O pipeline computacional processa dados clinicogenômicos em larga escala de coortes de câncer de mama e pan-câncer, mapeando perfis complexos em um espaço latente de baixo dimensionalidade. Utilizando modelos avançados de aprendizado profundo, o algoritmo reconstrói vizinhanças específicas para cada paciente, correlacionando clusters genômicos com desdobramentos terapêuticos compartilhados. O fluxo de dados integra variantes somáticas, número de cópias e dados clínicos estruturados, permitindo a validação cruzada robusta e a descoberta não supervisionada de subgrupos clínicos significativos, mesmo na ausência de diretrizes terapêuticas prévias.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este estudo dialoga diretamente com a Linha 5 (Biologia Computacional e IA) e com a Linha 2 (Transcriptômica e Expressão Gênica / Biomarcadores) do LaBiOmicS (Menegidio Lab). O desenvolvimento de arquiteturas de aprendizado profundo para modelagem de dados ômicos complexos reflete o compromisso do laboratório com o avanço de algoritmos de inteligência artificial aplicados à saúde. Ao transformar dados brutos e ruidosos em representações latentes interpretáveis que auxiliam na tomada de decisão clínica, a abordagem computacional demonstra o poder da bioinformática translacional na construção de plataformas de medicina de precisão baseadas em aprendizado de máquina.
