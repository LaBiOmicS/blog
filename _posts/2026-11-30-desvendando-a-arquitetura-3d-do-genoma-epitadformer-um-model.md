---
layout: post
title: "Desvendando a Arquitetura 3D do Genoma: EpiTADformer, um Modelo Transformer para Detecção de Limites de TADs com Precisão Epigenômica"
date: 2026-11-30 08:00:00 -0300
categories: ["ia-em-biologia", "genomica"]
tags: ["transformer-model", "tad-boundaries", "epigenomica", "deep-learning", "genoma-3d"]
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag892"
original_url: "https://doi.org/10.1093/bioinformatics/btag892"
original_title: "EpiTADformer: A Transformer-Based Model for High-Resolution TAD Boundary Detection Us-ing Epigenomic Signal Embeddings"
authors: "Nguyen M, Tang S, McClay JL, Harrell JC, Dozmorov MG"
year: 2026
---

A organização tridimensional do genoma humano em Domínios Associados Topologicamente (TADs) é fundamental para a regulação gênica e a manutenção da integridade celular. A desregulação ou ruptura dos limites de TADs tem sido consistentemente associada a uma gama de patologias, incluindo câncer, distúrbios neurológicos e de desenvolvimento. Contudo, os métodos atuais para a detecção desses limites, predominantemente baseados em mapas de contato Hi-C, oferecem uma resolução limitada (geralmente entre 1 kb e 10 kb). Paralelamente, tecnologias de perfilamento epigenômico, como o ChIP-seq, capturam informações funcionais do DNA em uma escala muito mais fina (100-200 bp). A lacuna reside na capacidade de integrar e interpretar esses sinais epigenômicos de alta resolução para refinar a predição dos limites de TADs, um gargalo computacional e biológico que impede uma compreensão mais profunda da arquitetura genômica e suas implicações funcionais.

### O Pipeline, Algoritmo ou Abordagem Computacional

Em resposta a essa necessidade, foi desenvolvido o EpiTADformer, um modelo inovador baseado na arquitetura Transformer, que representa um avanço significativo na bioinformática genômica. O EpiTADformer é projetado para receber como entrada os sinais de modificação de histonas e transcricionais de regiões vizinhas, centradas em torno dos limites de TADs. A premissa central é que os padrões desses sinais epigenômicos podem ser interpretados como *embeddings* de regiões genômicas, permitindo a definição de sua similaridade funcional e estrutural. O modelo Transformer, conhecido por sua capacidade de processar sequências e capturar relações de longo alcance, é particularmente adequado para modelar as complexas relações posicionais e interações entre esses *embeddings* epigenômicos.

O desempenho do EpiTADformer foi rigorosamente avaliado, demonstrando superioridade em comparação com arquiteturas de redes neurais mais tradicionais, como *feed-forward neural networks*, *convolutional neural networks* (CNNs) e redes *bidirectional long short-term memory* (BiLSTM), além de superar métodos estabelecidos de chamada de TADs. Essa robustez computacional permite uma predição de limites de TADs com uma precisão sem precedentes. Além da detecção, o modelo também possibilitou a priorização de fatores de transcrição mais atentivos aos limites de TADs, identificando motivos como Zinc Finger (Zf), E26 transformation-specific (ETS) e Basic Leucine Zipper (bZIP) como características definidoras. Notavelmente, o estudo revelou papéis previamente não reconhecidos para ZZZ3 e UBTF no estabelecimento dos limites de TADs. A disponibilidade do código e dos dados no GitHub (https://github.com/dozmorovlab/EpiTADformer) e Zenodo (https://doi.org/10.5281/zenodo.20439670) reforça o compromisso com a ciência aberta e a reprodutibilidade.

### Conexão com as Linhas de Pesquisa do LaBiOmicS

Este trabalho se alinha diretamente com múltiplas linhas de pesquisa do LaBiOmicS, com um foco proeminente na **Biologia Computacional e IA** e **Genômica Estrutural e Funcional**. O desenvolvimento do EpiTADformer, um modelo de *deep learning* baseado em Transformer, exemplifica a aplicação de algoritmos avançados e *machine learning* para resolver problemas complexos na biologia. A utilização de *embeddings* de sinais epigenômicos e a modelagem de suas relações posicionais representam uma abordagem inovadora para a mineração de dados ômicos, um pilar da nossa linha de **Biologia Computacional e IA**.

Adicionalmente, a capacidade de detectar limites de TADs em alta resolução e desvendar os fatores de transcrição e proteínas envolvidas no estabelecimento desses domínios contribui diretamente para a nossa linha de **Genômica Estrutural e Funcional**. Compreender a organização 3D do genoma, a anotação gênica e a identificação de elementos regulatórios funcionais são objetivos centrais desta linha. A descoberta de novos papéis para ZZZ3 e UBTF enriquece nosso conhecimento sobre a regulação da estrutura genômica.

Por fim, a disponibilização do código e dos dados em plataformas abertas como GitHub e Zenodo ressoa com a nossa linha de **Reprodutibilidade e Replicabilidade**. Essa prática não só facilita o *benchmarking* e a validação por outros pesquisadores, mas também promove a ciência aberta, um princípio fundamental para o avanço colaborativo do conhecimento científico.
