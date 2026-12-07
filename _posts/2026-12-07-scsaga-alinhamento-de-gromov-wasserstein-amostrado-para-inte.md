---
layout: post
title: "scSAGA: Alinhamento de Gromov-Wasserstein Amostrado para Integração Escalável e Eficiente em Memória de Dados Ômicos de Célula Única"
date: 2026-12-07 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["single-cell", "otimizacao", "machine-learning", "bioinformatica", "algoritmo"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag883"
original_url: "https://doi.org/10.1093/bioinformatics/btag883"
original_title: "scSAGA: Single-cell Sampled Gromov Wasserstein Alignment for Scalable and Memory-efficient Integration of Multi-modal Single Cell Data"
authors: "Bhattaram S, Chockalingam SP, Aluru M, Aluru S"
year: 2026
---

A integração multimodal de dados de célula única, combinando perfis de expressão gênica (scRNA-seq) e acessibilidade à cromatina (scATAC-seq), representa um dos maiores gargalos computacionais na biologia moderna. Embora existam diversas abordagens, os métodos baseados em transporte ótimo frequentemente sofrem com complexidade quadrática de tempo e memória, limitando sua aplicação em atlases de escala organismal. A perda de fidelidade geométrica em prol da eficiência computacional compromete a acurácia na identificação de tipos celulares em datasets disjuntos. Para superar essa lacuna, o desenvolvimento de algoritmos escaláveis que preservam a estrutura manifold de múltiplos dados ômicos torna-se indispensável na vanguarda da bioinformatica computacional.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta o **scSAGA** (*Single-Cell Sampled Gromov-Wasserstein Alignment*), um arcabouço computacional baseado em otimização de transporte ótimo projetado para a integração eficiente de datasets pareados e não pareados de scRNA-seq e scATAC-seq. O algoritmo fundamenta-se em três pilares metodológicos principais: (i) a construção de uma geometria de grafo esparsa baseada em $k$-NN (*k-Nearest Neighbors*) integrada ao cálculo sob demanda de distâncias geodésicas; (ii) uma rotina de otimização de Gromov-Wasserstein amostrada e guiada por planos de transporte; e (iii) o cálculo de um *embedding* conjunto livre de matrizes (*matrix-free*) utilizando álgebra linear iterativa esparsa. Essa arquitetura algorítmica permite que o scSAGA processe mais de um milhão de células com crescimento quase linear no tempo de execução e no consumo de memória, superando ferramentas tradicionais como Seurat, LIGER, GLUE, Pamona e SCOT em acurácia de pareamento e mistura de modalidades.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este avanço dialoga diretamente com a Linha de Pesquisa **5. Biologia Computacional e IA** e com a Linha **2. Transcriptômica e Expressão Gênica** do LaBiOmicS (Menegidio Lab). O laboratório enfatiza que a bioinformática e a biologia computacional são o elo principal de todas as análises ômicas, sendo o desenvolvimento de algoritmos escaláveis e modelos matemáticos avançados essenciais para desvendar a complexidade regulatória em larga escala. Ao introduzir uma abordagem otimizada por algebra linear e aprendizado computacional para dados de célula única, o scSAGA capacita pesquisadores a realizarem análises robustas de transcriptômica e epigenômica em atlases celulares complexos, alinhando-se à missão do laboratório de fomentar o desenvolvimento e a aplicação de ferramentas de código aberto de alto desempenho.
