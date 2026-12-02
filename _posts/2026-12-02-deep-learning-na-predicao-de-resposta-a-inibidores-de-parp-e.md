---
layout: post
title: "Deep Learning na Predição de Resposta a Inibidores de PARP em Câncer de Ovário via Lâminas de Histopatologia Digital"
date: 2026-12-02 08:00:00 -0300
categories: ["bioinformatica", "ia-em-biologia"]
tags: ["deep-learning", "machine-learning", "biomarcadores", "processamento-de-imagens", "oncologia-computacional"]
journal: "Nature communications"
doi: "10.1038/s41467-026-79239-5"
original_url: "https://doi.org/10.1038/s41467-026-79239-5"
original_title: "Deep learning-based analysis of routine histopathology slides predicts response to PARP inhibitors in high grade serous ovarian cancer"
authors: "Nakhli R, Rhind M, Leung E, Farahani H, Zhang AW, et al."
year: 2026
---

A implementação clínica de inibidores de PARP (PARPi) revolucionou o manejo terapêutico do câncer de ovário seroso de alto grau (HGSOC). Contudo, a ausência de biomarcadores preditivos altamente acurados, escaláveis e de ampla disponibilidade limita a seleção otimizada de pacientes. A lacuna central reside no fato de que os testes genômicos convencionais para instabilidade genômica e status de BRCA frequentemente enfrentam gargalos de tempo, custo e escassez de tecido. Para superar esse obstáculo, este estudo desenvolveu e validou uma estrutura de inteligência artificial de ponta capaz de inferir diretamente a resposta aos inibidores de PARP a partir de lâminas coradas rotineiramente com hematoxilina e eosina (H&E).

### O Pipeline, Algoritmo ou Abordagem Computacional
O fluxo de trabalho computacional foi desenhado para contornar a escassez de grandes conjuntos de dados clínicos com desfechos diretos para PARPi, utilizando a resposta à quimioterapia baseada em platina-taxano como desfecho substituto (surrogate endpoint). O modelo de deep learning foi treinado em uma coorte robusta de 519 pacientes tratados com platina-taxano e, subsequentemente, validado em duas coortes independentes totalizando 3.905 pacientes, demonstrando forte capacidade de generalização frente a variabilidades entre centros médicos. Para comprovar a eficácia clínica da abordagem, o algoritmo foi aplicado a uma coorte independente de 118 pacientes com o genótipo BRCA selvagem (wildtype) submetidas à terapia de primeira linha com niraparib. Os resultados confirmaram que as predições de risco geradas pelo modelo correlacionam-se significativamente com a sobrevida livre de progressão e a sobrevida global, mantendo-se independentes de covariáveis clínicas tradicionais.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa 5 (Biologia Computacional e IA) do LaBiOmicS, que enfatiza o desenvolvimento de algoritmos avançados, modelos de machine learning e deep learning aplicados à biomedicina. A integração de abordagens de visão computacional com dados ômicos e clínicos em larga escala exemplifica o compromisso do laboratório com a vanguarda da bioinformática translacional, criando ferramentas computacionais capazes de extrair assinaturas biológicas complexas de dados rotineiros e transformar o panorama da medicina de precisão.
