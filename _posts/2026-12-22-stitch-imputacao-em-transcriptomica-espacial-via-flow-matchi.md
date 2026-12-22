---
layout: post
title: "STITCH: Imputação em Transcriptômica Espacial via Flow Matching e Aprendizado Interno em Larga Escala"
date: 2026-12-22 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica", "ia-em-biologia"]
tags: ["spatial-transcriptomics", "flow-matching", "graph-autoencoder", "machine-learning", "single-cell"]
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015028"
original_url: "https://doi.org/10.1371/journal.pcbi.1015028"
original_title: "STITCH: Spatial transcriptomics imputation via flow matching with internal learning"
authors: "Wang S, Wang X, Peng Q, Li T"
year: 2026
---

A transcriptômica espacial revolucionou a biologia molecular ao preservar a arquitetura tecidual e a expressão gênica in situ. Contudo, artefatos de secção, danos teciduais e as limitações de cobertura impostas pelo alto custo de sequenciamento geram lacunas espaciais críticas e regiões ausentes nos datasets. A ausência de abordagens computacionais escaláveis para a reconstrução tridimensional contínua e reparo bidimensional de tecidos sem a dependência estrita de atlas de referência externos motivou o desenvolvimento do STITCH (Spatial Transcriptomics Imputation via Flow Matching with Internal Learning), um arcabouço generativo robusto para a reconstrução virtual multidimensional de dados de transcriptômica espacial.

### O Pipeline, Algoritmo ou Abordagem Computacional
O STITCH adota uma arquitetura desacoplada que separa a restauração da morfologia espacial da geração transcriptômica propriamente dita. Inicialmente, o pipeline comprime perfis transcriptômicos de alta dimensão em uma representação latente de baixa dimensão utilizando um autoencoder gráfico sensível ao espaço (*spatial-aware graph autoencoder*). Para o tratamento de lacunas tridimensionais entre fatias (*cross-slice*), a ferramenta emprega um modelo de *flow matching* condicionado por transporte ótimo para a reconstrução espacial. Por sua vez, o reparo de danos bidimensionais intracamada (*in-slice*) é solucionado por meio de uma estratégia inovadora de aprendizado interno baseada na própria amostra tecidual, eliminando a necessidade de priors de imagens histológicas externas.
Para gerar os perfis transcriptômicos correspondentes, o STITCH estabelece um modelo de *flow matching* condicional pontual no espaço latente. Essa modelagem matemática atinge complexidade computacional linear, viabilizando a reconstrução contínua de atlas 3D com mais de 11 milhões de células em cerca de 5 horas utilizando uma única GPU comercial. Validações extensivas em diversas plataformas de transcriptômica espacial — abrangendo tecnologias de célula única e baseadas em *spots* — demonstram que o algoritmo preserva com alta fidelidade as identidades transcriptômicas, as topologias espaciais e a continuidade anatômica.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este estudo dialoga diretamente com a linha de pesquisa de **Transcriptômica e Expressão Gênica** e **Biologia Computacional e IA** do LaBiOmicS. Ao introduzir modelos estatísticos avançados, algoritmos de aprendizado profundo, transporte ótimo e *flow matching* para processamento de dados ômicos em larga escala, o STITCH resolve um gargalo computacional fundamental na análise espacial. A capacidade de processar milhões de células eficientemente reforça a importância da modelagem algorítmica rigorosa e do desenvolvimento de ferramentas computacionais de código aberto essenciais para a exploração de mapas celulares complexos no laboratório.
