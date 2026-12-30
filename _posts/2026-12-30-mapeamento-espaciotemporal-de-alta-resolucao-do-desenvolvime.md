---
layout: post
title: "Mapeamento Espaciotemporal de Alta Resolução do Desenvolvimento Embrionário Humano por Meio de Banco de Dados Integrado de Transcriptômica Espacial"
date: 2026-12-30 08:00:00 -0300
categories: ["bioinformatica", "transcriptomica"]
tags: ["spatial-transcriptomics", "stereo-seq", "single-cell-rna-seq", "database", "gene-regulatory-networks"]
journal: "GigaScience"
doi: "10.1093/gigascience/giag108"
original_url: "https://doi.org/10.1093/gigascience/giag108"
original_title: "HESTA: a curated and reusable database for the human early organogenesis spatiotemporal transcriptome atlas"
authors: "Xu Z, Li Y, Wang W, Zhang Y, Fan L, et al."
year: 2026
---

A compreensão detalhada da organogênese humana inicial representa um dos maiores desafios da biologia do desenvolvimento, sendo orquestrada por uma complexa regulação da expressão gênica espaciotemporal. O grande gargalo metodológico residia na ausência de recursos computacionais e bancos de dados integrados que preservassem o contexto anatômico nativo ao longo de estágios contínuos do desenvolvimento embrionário (CS12-CS23). Para superar essa lacuna, o desenvolvimento de ferramentas de mineração de dados e visualização interativa torna-se imprescindível para decodificar redes regulatórias e dinâmicas transcricionais em escala unicelular e espacial.

### O Pipeline, Algoritmo ou Abordagem Computacional
O estudo apresenta o banco de dados HESTA (Human Early Organogenesis Spatiotemporal Transcriptome Atlas), construído a partir do processamento massivo de dados gerados por tecnologia Stereo-seq e single-nucleus RNA-seq (snRNA-seq). O pipeline computacional envolveu o alinhamento, controle de qualidade e segmentação de 77 secções sagitais provenientes de 13 embriões euploides, resultando na quantificação de 14.708.858 *spots* (bin50). Através de algoritmos avançados de aprendizado de máquina e bioinformática espacial, o banco de dados mapeou 50 órgãos e 198 subestruturas molecularmente distintas. A arquitetura computacional do HESTA é estruturada em dois módulos principais: o módulo de Exploração Espacial (*Spatial Exploration*), dedicado à localização de secções e visualização da distribuição espacial de tecidos; e o módulo de Atlas de Órgãos (*Organs Atlas*), que emprega modelos estatísticos para a análise integrada da expressão gênica, atividades de *regulons* e enriquecimento de vias metabólicas e de desenvolvimento em nível de órgão único.

### Conexão com as Linhas de Pesquisa do LaBiOmicS
Este trabalho dialoga diretamente com a Linha de Pesquisa **2. Transcriptômica e Expressão Gênica (RNA-Seq, redes de co-expressão, splicing alternativo, lncRNAs, biomarcadores)** e com a **5. Biologia Computacional e IA (desenvolvimento de algoritmos e ferramentas, machine learning, deep learning)** do LaBiOmicS. Ao integrar dados espaciais em larga escala com inferência de redes regulatórias e disponibilizar uma infraestrutura computacional baseada em web para exploração de dados ômicos, o estudo exemplifica o papel central da bioinformática no processamento, modelagem estatística e visualização interativa de dados biológicos complexos, fornecendo um arcabouço computacional robusto para a ciência aberta e reprodutível.
